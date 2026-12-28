# vault secret store + blocking human-request primitive

provenance: `spec-provenance/vault-secret-store-provenance.md`.

status: ratified 2026-12-23 (oz, 12:14 cst). build authorized: minimal vault slice first (fill + ciphertext store + pull + doctor), porkbun pair as first real secret; request/wake core extraction second, proven by second tenant.

provenance: [provenance/vault-secret-store.provenance.md](provenance/vault-secret-store.provenance.md)

## ratified defaults (tacitus defaults, oz can veto)

these four were tacitus-labeled defaults at ratification, not oz-originated
rulings; oz can veto any of them and the spec amends:

- **name: vault** — service and host (`vault.casuconsulto.click` canonical,
  dev first). conversation collision with the muse secure vault accepted.
- **wake: pollable state + long-poll** — request state is the truth;
  `GET /api/requests/<id>/wait` long-polls until filled/expired/cancelled.
  no webhook/wake-bus in the first slice; push remains an optimization
  over pollable truth, never the only copy.
- **expiry: 72h** — unfilled requests expire after 72 hours by default
  (per-request override at creation); expiry is a visible state, not a
  deletion. doctor flags unfilled requests approaching expiry (<24h left).
- **no escrow** — there is no master/escrow key. recipient key loss =
  secret loss, plainly: if a recipient's private key is lost, its sealed
  secrets are unrecoverable and re-fill from source is the only recovery
  path. an escrow key would reintroduce the filing-cabinet problem below.

## fill surfaces

- **fill page**: `GET /fill/<id>` on the vault host, oz passcode session
  or a one-time fill token. shows name, purpose, recipient, scope, and
  declared fields plainly before anything is handed over; encrypts in the
  browser (aes-gcm-256 data key, scope as aad, data key wrapped
  rsa-oaep sha-256 to the recipient public key); server receives
  ciphertext only.
- **widget fill**: an in-chat html widget may render the same declared
  fields and encrypt in the widget iframe, posting ciphertext only to the
  token-only fill endpoint (`POST /api/requests/<id>/fill`, cors any
  origin, no credentials — the one-time fill token is the auth).
  plaintext never enters widget state or the transcript: field values
  live only in the iframe's inputs until submit, are encrypted there,
  and are cleared after submit; widget state carries at most the
  sealed ciphertext envelope, never a secret value. manifest and
  identity endpoints carry the same cors as fill (any origin, no
  credentials, errors and preflight included) — the ios chat widget
  iframe fetch fails opaque ("Load failed") without it. no
  paste-back fallback: post must work, with the ciphertext
  state bridge as the in-chat transport if a post is blocked.
  the widget performs zero manifest fetch (v4, 2026-12-23): the
  generator fetches the vault-signed manifest envelope from vault
  and embeds it verbatim in the widget, which verifies the
  signature against the pinned identity before rendering inputs.
  observed failure behind this: the widget sat at its initial
  "fetching signed manifest" status >40 minutes on ios while
  preflight, manifest, and health endpoints all verified healthy
  server-side. two defects compounded: the load-time manifest
  fetch had no timeout (an ios iframe fetch can hang
  indefinitely with no error), and the generated widget script
  did not parse at all (mis-escaped quotes in field rendering),
  so it never ran regardless. consequences: no widget fetch is
  ever unbounded, data that can ride signed at generation time
  is never fetched at load, and a regression test parses the
  generated script. the one remaining widget network call, the fill POST,
  carries a 10s abort timeout, a visible error, and a retry that
  re-posts the same sealed ciphertext without re-entry.

## generic widget form builder (oz, 2026-12-23)

one callable builder presents every vault request in chat; the form
is never rebuilt per request.

- **builder**: `casu vault widget <id> [--out path]`
  (`renderVaultWidget` in casu `src/vault.js`,
  `VAULT_FORM_BUILDER` descriptor). output is the fixed versioned
  template (`vault-widget/7`, sha256 of template body in footer)
  with per-request cfg substituted into one slot only:
  `{requestId, fillToken, base, identityPubkey, manifestEnvelope,
  templateVersion, templateHash}`. `manifestEnvelope` is the
  vault-signed manifest envelope the generator fetched from vault
  and embedded verbatim — the only place field names, scope,
  recipient key, or algorithm appear in the generated html, and
  trustworthy only because the widget verifies the vault
  signature against the pinned identity before inputs render;
  the generating agent cannot forge or alter it. no envelope,
  no widget: generation fails closed.
- **form definition**: the embedded signed manifest, verified
  in-widget at load with zero network fetch — name, purpose,
  recipient and scope displayed before inputs as labeled chips
  (v5, oz 2026-12-23: title, one-line purpose, chips, fields,
  submit — no raw json, no explanation copy; v7 same day:
  muse secure-entry visual language — centered lock icon,
  title, muted purpose subtitle, small scope chips under it,
  grouped rounded surface fields with placeholder labels and
  dividers, ~20px padding, big pill primary submit,
  cancel affordance, tiny hash footer; sent collapses
  to title + chips + ● sent and persists across replay;
  v9 (oz redesign 2026-12-23): cancel requires no
  communication — local terminal state only. widget state
  `{status: cancelled, request_id}` persists across replay
  and is the agent's cancel signal; no server POST, no
  retry/error surface (nothing can fail); the server
  request closes itself via expiry if never filled and
  doctor reconciles expired-unfilled. no reopen. (server
  `POST .../cancel` + `cancelled` status remain for agent
  reconciliation; widget never calls it.)
  declared fields rendered by kind: `secret` (password input),
  `text`, `textarea`; label defaults to name, required defaults
  true, optional marked. unknown kind, duplicate or malformed
  field name, or empty field list refuses with no inputs
  (`normalizeVaultFormFields`, source embedded verbatim in the
  widget so it runs the tested code).
- **submit**: required-empty refuses without sealing; values
  sealed client-side (suite from manifest), inputs cleared once
  sealing succeeds, ciphertext POSTed to `fill_endpoint` with
  the one-time fill token under a 10s abort timeout; a timeout
  or http failure shows a visible error and a retry button that
  re-posts the same sealed ciphertext byte-for-byte, no
  re-entry and no re-seal. sealed envelope also rides widget
  state (ciphertext only) as in-chat transport. plaintext never
  in widget state, transcript, or localStorage; no paste-back.
- **wake on form interaction**: submit and cancel are both
  submissions; acting on the form must wake + react the agent
  (oz 2026-12-23). presenting a widget without a watcher is a
  defect. presenting pattern, same turn as embedding: spawn one
  watcher subagent polling widget state (widget.state /
  muse.db runtime.widgets) + `casu vault status <id>` every
  ~10-15s until filled/cancelled/expired; its return is the
  wake, parent reacts (pull+verify / acknowledge cancel / name
  expiry) without oz announcing done. background exec cannot
  read widget state and `casu vault wait` never sees local
  cancel, hence agent-side watcher. doctor filled-never-pulled
  is backstop, not mechanism.
- **reuse**: any new secret request is data (fields/scope/
  recipient declared at request creation), not new widget code.
  template changes bump the version + hash; already-generated
  widgets keep working until their fill token is superseded.

## default routing: dogfood vault first (oz, 2026-12-23 17:33 cst)

the vault widget is the default fill surface for secrets tacitus
needs to use: api keys, key pairs, tokens, env-shaped secrets.
presenting agent creates the request, embeds the widget, and starts
the wait in the same turn. the muse secure vault remains the route
for website logins the browser fills (saved-login sign-in), and
stays available generally — vault-first is deliberate dogfooding,
so friction in real fills is vault work, not a reason to route
around it. provenance twin holds the originating message.

## encryption location: client-side, signed manifest (oz, 2026-12-23 12:18 cst)

decided: **client-side encryption**. details are retrieved from the
vault as a **signed manifest**; the fill surface verifies, then
encrypts. plaintext never leaves the fill surface, and the fill
endpoint accepts ciphertext envelopes only — a plaintext submission
is refused with a named error.

- **vault identity key**: ecdsa p-256 (browser webcrypto verifies it),
  generated on first boot, persisted beside the db outside the deploy
  dist, mode 600. `GET /api/identity` publishes
  `{identity_pubkey_spki_b64, alg: "ECDSA-P256-SHA256"}`.
- **manifest**: `GET /api/requests/<id>/manifest`, authed by the
  one-time fill token or oz session, returns `{manifest,
  signature_b64, identity_pubkey_spki_b64}`. the manifest carries
  `request_id, name, purpose, fields, scope, recipient,
  recipient_pubkey_spki_b64, suite
  ("RSA-OAEP-3072-SHA256+AES-256-GCM"), fill_endpoint, expires_at,
  template_version: 1, sig_format: "ecdsa-der"`. the signature is
  ecdsa p-256 sha-256 (der form; webcrypto consumers convert der to
  raw r||s) over the canonical json of the manifest — recursive
  sorted keys, compact separators.
- **fill surfaces** (fill page and in-chat widget alike) obtain
  the signed manifest, verify the signature against the vault
  identity public key, refuse on mismatch or unknown suite,
  render the declared fields, encrypt client-side (aes-gcm-256,
  canonical scope as aad, data key wrapped rsa-oaep sha-256 to
  the recipient key from the manifest), and post ciphertext only
  to `fill_endpoint`. the fill page pins the identity key
  embedded at render, since vault serves the page itself; the
  widget pins the identity key it was handed with the request
  and carries the manifest envelope embedded verbatim at
  generation (generator fetched it from vault; zero manifest
  fetch in the widget, per the ios iframe fetch hang above), so
  a swapped manifest or recipient key fails verification before
  any secret is typed.
- plaintext never enters widget state or the transcript under this
  design either: values live only in the iframe inputs until submit
  and are cleared after; widget state may carry the sealed
  ciphertext envelope only.

## idea in one paragraph

elicit asks oz structured questions and answers come back as labeled data. vault is the same shape pointed at secrets: an agent creates a structured **secret request** (declared fields, arbitrary format), sends oz a link, oz fills it in, the browser encrypts before anything leaves the page, and the store holds **ciphertext only**. the secret stays sealed until a named recipient pulls it, decrypts at the point of use, and injects it into a process env, a 600 file the consumer already expects, or an api call — plaintext is never persisted by the vault. underneath both, and under local-agent approvals, sits one **blocking human-request primitive**: agent creates a request, sends a link, waits; oz submits; the backend wakes the agent immediately to react or continue. elicit session, vault drop, and approval grant are three tenants of that one request/wake shape.

## verified starting state (2026-12-22)

- **keydrop** (`~/workspace/keydrop/`, built 2026-12-21): static page, browser-side encryption to tacitus's public key, `KEYDROP1:` ciphertext pasted in chat, vm-side decrypt + installer. the same keys also need to land in the 343 harness, which muse vault credentials cannot be filled into arbitrarily. proof of concept for the fill/encrypt/install leg; transport (ciphertext through chat) and custody (private key on the vm) are the parts this spec replaces.
- **muse secure vault**: one secret per provider, surrogate-swap on approved requests to registered hosts. declines multi-secret schemes (porkbun key pair is the live example, 2026-12-22). vault here is not a replacement for it; it covers arbitrary-format, multi-field, install-where-needed secrets the muse vault cannot express. name collision in conversation is real; "keydrop" already means this thing in our vocabulary (open call below).
- **casu secrets ruling** (2026-12-19): secrets inventory-only in v1 — names/required/owner/last rotation, presence check, leak scan, **values never in casu**; rotation workpath v2. this spec reconciles rather than breaks it: casu/vault holds ciphertext + inventory, never plaintext values. casu knows `porkbun-dns` exists, who it is for, when it rotated, who pulled it last; it never knows the value.
- **provisioning-gap failure mode** (observed 2026-12-22): a module built but left unprovisioned, provisioning choice hanging, nothing nagging; the env file *was* the provisioning step and its absence was invisible until needed. a vault request makes "requested, never filled" a doctor-visible state from day one.
- **local-agent approvals**: agent creates a proposal, oz approves/denies, agent responds immediately once the approval lands. existing tenant of the request/wake shape, currently its own implementation.
- **elicit** (live 2026-12-22): agent creates session via api/mcp, oz taps through items, says "done", agent reads results server-side. second tenant; the done/submit moment is the wake event, currently polled or oz-announced rather than pushed.
- **auth precedents**: passkey per-host rp, passcode bootstrap/fallback, enrollment session-only; infra panel session-gated payloads absent logged out.

## part 1: vault secret store

### secret request

an agent declares what it needs; the declaration is the provenance record.

- `request_id`, `name` (stable, namespaced by consumer: `casu-dns.porkbun`, `harness.gemini-pool`), `purpose` (one line, what it unlocks — numbers a choice needs, no mechanism narration).
- `fields[]`: declared shape for the fill page — label, kind (single-line / multiline / file), required. fields are presentation + validation hints only; the payload is **opaque bytes** to the vault. key pair, env file, json blob, pem — vault never parses it, consumer does.
- `recipients[]`: who may pull (see below). declared at request time, amendable by oz.
- `scope`: structured claim set the secret is bound to (see scope, below). declared at request time, shown to oz at fill, presented by the consumer at pull.
- `expires_at`: unfilled requests expire; expiry is a visible state, not a silent deletion. one-time semantics: a filled request cannot be re-filled in place — rotation is a new request/version, old version retired explicitly.
- requester identity from registry/auth, never self-asserted in payload alone.

### fill

- oz opens the link, passkey-gated (per-host rp, passcode fallback), sees exactly the declared fields + purpose + recipients + **scope** — what he is handing over, to whom, and for what use, before he hands it. consent binds to the scope shown; a scope he did not see is a scope he did not grant.
- encryption happens **in the browser** to the recipient public keys (envelope, below). plaintext exists in exactly two moments: oz's browser at fill, and the consuming process at pull. the server receives ciphertext + inventory metadata only.
- submit fires the blocking-request wake (part 2): the requesting agent learns "filled" immediately and can pull + continue in the same breath.

### storage: envelope encryption

- per-secret data key, generated in the browser at fill; payload encrypted under it; data key **wrapped to each recipient's public key**. rotate a recipient = re-wrap data keys, no payload re-encryption. revoke a recipient = delete their wrapped copy; they lose future pulls (already-pulled plaintext is, as always, already out).
- store: per-service sqlite (wal), ciphertext + wrapped keys + inventory (name, owner, recipients, created/rotated, last pull). no plaintext column exists to leak.
- versions retained for rollback until retired; corrections/rotations are new versions, never edits.

### scope

generalizes muse vault host binding / bitwarden uri-host association into a general claim set. a secret is not just *for* a recipient; it is for a **use**, and anything using it must present that scope.

- **shape**: structured claims declared at request/drop time — `service`/`property`, `host`/`origin`, `purpose`, `environment` (prod/preview/dev), `consumer` identity, `operations` (read/write, specific verbs), plus arbitrary associated data as much as the use requires. multi-component secrets (a four-component api key) carry one scope over the whole component set; components are fields of one secret, not four secrets with four scopes to drift apart.
- **examples**: porkbun pair — `{service: casu-dns, domain: casuconsulto.click, ops: [dns-read, dns-write], env: prod}`; gemini pool — `{service: harness, purpose: inference, env: prod}`. scope says what the secret may be spent on, in terms a checker can verify, not prose a reader must interpret.
- **binding**: scope is part of the envelope metadata and the AEAD additional authenticated data (aad) over the payload, so it cannot be silently widened, swapped between secrets, or stripped without decryption failing. the stored inventory copy and the aad copy must agree; disagreement is a finding, not a fallback.
- **pull presentation**: pull requires recipient auth **plus** presenting a scope that matches (is contained by) the declared scope. mismatch — wrong host, broader operations, wrong environment, different consumer — is refused and audited by name. presenting no scope is a mismatch.
- **widening**: never an edit. broader scope = new version + re-consent on the fill page showing the new scope; narrowing likewise a new version (cheap, and keeps history honest). old versions retire explicitly.
- **doctor**: scope drift is a named nag — consumer presenting broader than declared, repeated pull attempts outside scope, scope naming a dead service/host/environment, declared operations never exercised (over-broad grant worth narrowing).

### recipients

- recipients are **services/agents, not "tacitus" generally**: `casu-dns` pulls porkbun, `harness` pulls the gemini pool. a compromised service yields its own secrets, not the vault.
- recipient private keys live **with recipients** (box service holds its own, vm holds its own). the vault server holds ciphertext only and cannot decrypt anything itself. a vault breach is a pile of sealed envelopes.
- **the filing-cabinet warning**: if a master private key on the vm unwraps everything, encryption-at-rest protects only against a database leak, not a vm compromise — a well-organized plaintext store with extra steps. keydrop today has exactly this shape; it is acceptable for a proof of concept and not acceptable as the vault's end state. custody is the hard part; the encryption is not.

### pull

- pull = decrypt + inject at point of use: process env, a mode-600 file the consumer already expects, or straight into an api call. **never persist plaintext** as vault state; an env file written by a pull is a cache of that pull, not the source of truth — regenerable, doctor-checkable, disposable.
- every pull audit-logged **by name, never value**: secret name, recipient, time, outcome. failed pulls (revoked, expired, wrong recipient) logged and surfaced, never silent.
- pull auth: recipient credential scoped to its own secrets; a recipient cannot enumerate or pull another recipient's secrets. cors is never auth; tokens never reach a browser.
- pull presents scope (above); the vault checks presented ⊆ declared before releasing the wrapped data key. refusal is audited with the presented scope, so drift attempts are visible rather than silent.

### doctor surface

the reporting hole is the point. doctor nags, by name:

- requested-never-filled (with age; expiry approaching).
- filled-never-pulled (provisioned into a void — either the consumer died or the request was wrong).
- stale rotation (age vs declared rotation cadence).
- dead recipient (recipient service gone from registry, wrapped key still held).
- env-cache drift where checkable (consumer's cached file hash vs current vault version, hash only).
- scope drift: out-of-scope pull attempts, presented-broader-than-declared, scope pointing at dead service/host/env, declared ops never used.

## part 2: blocking human-request primitive

generalizes local-agent approvals + elicit done + vault fill into one shape.

### shape

1. agent creates a **request**: kind (elicit session / vault drop / approval grant / future tenants), payload reference, human-facing link, timeout/expiry, wake target.
2. agent sends oz the link (chat, push, wherever the conversation already is) and **waits**: long-poll, webhook, or wake-bus subscription — transport is an implementation choice, semantics are not.
3. oz submits (taps done / fills fields / approves-or-denies). backend records the outcome and **wakes the agent immediately**; agent reacts/continues without oz having to announce "done" in chat.
4. outcomes are first-class and distinct: `submitted`, `denied`, `expired`, `cancelled`. denial is an answer, not an error; expiry is a state the agent handles, not a hang. partial progress (elicit partial saves) is a tenant-level state, not a wake outcome, unless the tenant declares otherwise.
5. idempotent wake: replayed/duplicate submit events wake once; agent re-reading request state always sees the same outcome. a missed wake is recoverable by reading state — push is an optimization over a pollable truth, never the only copy.

### tenants

| tenant | request payload | oz action | wake outcome carries |
|---|---|---|---|
| elicit session | items + decision rule | tap through, done | results reference |
| vault drop | declared fields + recipients + scope | fill + encrypt in browser | filled (ciphertext stored; agent pulls presenting scope) |
| approval grant | proposed action + scope | approve / deny | grant or denial, scope shown = scope consented |

consent rule carries over: yes binds to what was shown. the link page shows the actual request — fields, recipients, action scope — never a summary of it.

### what this is not

- not a general task queue: requests are human-blocking by design, small, and expire. agent-to-agent work stays with bidipoqo/delegate shapes.
- not a notification system: it wakes the requesting agent; how oz is reached (chat link, push) is the caller's existing channel.
- not a replacement for the muse secure vault or 1password: website logins the browser fills stay there; per the dogfooding default above, secrets tacitus needs to use route through vault first even when they would fit elsewhere.

## migration sketch (unratified)

1. **request/wake core** over the existing approval path: extract shape, local-agent approvals as first tenant, parity proven before anything new rides it.
2. **vault fill + store** as second tenant, keydrop page generalized (declared fields, envelope to recipient keys), porkbun pair as first real secret — replacing the manual keydrop paste.
3. **elicit done-wake** as third tenant; sessions gain immediate agent reaction.
4. **doctor nags** + infra panel surface (inventory only: names, recipients, ages, pull log — values absent by construction, not by filtering).

## open calls (recommendation first)

- **name**: keydrop (existing vocabulary for this) vs vault (collides with muse secure vault in conversation). recommendation: keydrop for the service, "vault" as the concept in prose.
- **recipient key custody for vm-side consumers**: per-consumer keys on the vm (better blast radius, more keys to manage) vs one vm recipient key (keydrop status quo). recommendation: per-consumer from the start; re-wrapping makes it cheap.
- **wake transport**: long-poll (simple, agent holds connection) vs webhook/wake-bus (agent can die and be revived). recommendation: pollable state + wake-bus push; long-poll as the degenerate case of the same api.
- **request expiry default**: 24h vs 7d. recommendation: 72h, doctor nag at 24h unfilled.
- **recovery**: if recipient private keys are lost, ciphertext is unrecoverable by design — re-fill from source is the recovery path. recommendation: accept and document; an escrow key reintroduces the master-key problem.
- **scope grammar expressiveness vs checkability**: free-form claim map (any associated data the use requires) vs closed claim vocabulary (service/host/purpose/env/consumer/ops only). recommendation: closed core claims that the vault itself checks, plus an opaque `extra` map carried in aad and shown at fill but not interpreted — expressiveness where needed, checkability where the vault enforces it. a scope claim nobody checks is documentation, and should be labeled as such.
- **build order**: request/wake core first vs vault first (porkbun provisioning pain is live). recommendation: vault fill/store minimal slice on the existing approval wake if it generalizes cleanly, core extraction second — pain first, abstraction proven by second tenant.

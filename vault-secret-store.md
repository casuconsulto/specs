# vault secret store + blocking human-request primitive

status: spec capture, 2026-12-22. discussion formalized; nothing built, no build authorization implied by this document alone.

provenance: oz, 2026-12-22, elicit chat, verbatim (dictation noise preserved):

- 23:48 cst: "We could also make like another API thing for sharing soups like this where they can be secrets with any arbitrary format and you can just use that to pull the information in sort of like what we can elicits but you can call it like a vault or something."
- 23:49 cst: "Well I was looking at the ads and actually vault potentially like store the stuff in encrypted and then anytime you need it you can pull it out of the vault you just decrypt it."
- 23:51 cst: "Yeah it would also be cool if we could have it like you know when you send approvals to the local agent you can immediately respond once the approvals there it would be useful for this if it could be the same thing where you can pull on a thing and like just send a link to me to collective data and then you pull on it and when I submit it it would like do something in the back end and you see it's there and then you can respond or react to it immediately."
- 23:52 cst: "I think we need a way or a notion of like having a scope for the secret too just like a news vault does or like Bitwarden has a a host associated to a username and password but this should be like a more general general scope and you can associate any sort of data with the scope and as much as is necessary to do the thing. So if it's like an API key that has like four components for some reason it could have four components and scope to be used in a very specific scope or whatever. And then anything that uses it has to present that scope."

dictation read as: "sharing soups" = sharing secrets; "looking at the ads" = looking at it as (tacitus reading); "collective data" = collect the data; "news vault" = muse vault. everything below beyond those quotes — entity shapes, crypto choices, seams, migration order — is tacitus inference, unratified, until oz or a build slice ratifies it at point of use.

## idea in one paragraph

elicit asks oz structured questions and answers come back as labeled data. vault is the same shape pointed at secrets: an agent creates a structured **secret request** (declared fields, arbitrary format), sends oz a link, oz fills it in, the browser encrypts before anything leaves the page, and the store holds **ciphertext only**. the secret stays sealed until a named recipient pulls it, decrypts at the point of use, and injects it into a process env, a 600 file the consumer already expects, or an api call — plaintext is never persisted by the vault. underneath both, and under local-agent approvals, sits one **blocking human-request primitive**: agent creates a request, sends a link, waits; oz submits; the backend wakes the agent immediately to react or continue. elicit session, vault drop, and approval grant are three tenants of that one request/wake shape.

## verified starting state (2026-12-22)

- **keydrop** (`~/workspace/keydrop/`, built 2026-12-21): static page, browser-side encryption to tacitus's public key, `KEYDROP1:` ciphertext pasted in chat, vm-side decrypt + installer. oz chose it over one-at-a-time secure credential cards because the same keys also need to land in the 343 harness, which vault credentials cannot be filled into arbitrarily. proof of concept for the fill/encrypt/install leg; transport (ciphertext through chat) and custody (private key on the vm) are the parts this spec replaces.
- **muse secure vault**: one secret per provider, surrogate-swap on approved requests to registered hosts. declines multi-secret schemes (porkbun key pair is the live example, 2026-12-22). vault here is not a replacement for it; it covers arbitrary-format, multi-field, install-where-needed secrets the muse vault cannot express. name collision in conversation is real; "keydrop" already means this thing in our vocabulary (open call below).
- **casu secrets ruling** (oz, 2026-12-19): secrets inventory-only in v1 — names/required/owner/last rotation, presence check, leak scan, **values never in casu**; rotation workpath v2. this spec reconciles rather than breaks it: casu/vault holds ciphertext + inventory, never plaintext values. casu knows `porkbun-dns` exists, who it is for, when it rotated, who pulled it last; it never knows the value.
- **the failure mode that prompted it** (2026-12-22 night): casu dns module built dec 20, left unprovisioned — no porkbun key ever created, provisioning choice left hanging, nothing nagging. the env file *was* the provisioning step, and its absence was invisible until elicit prod needed a dns record. a vault request would have made "requested, never filled" a doctor-visible state from day one.
- **local-agent approvals**: agent creates a proposal, oz approves/denies, agent responds immediately once the approval lands. existing tenant of the request/wake shape, currently its own implementation.
- **elicit** (live 2026-12-22): agent creates session via api/mcp, oz taps through items, says "done", agent reads results server-side. second tenant; the done/submit moment is the wake event, currently polled or oz-announced rather than pushed.
- **auth precedents**: passkey per-host rp (oz 2026-12-22), passcode bootstrap/fallback, enrollment session-only; infra panel session-gated payloads absent logged out.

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

generalizes muse vault host binding / bitwarden uri-host association into a general claim set (oz 2026-12-22 23:52 cst). a secret is not just *for* a recipient; it is for a **use**, and anything using it must present that scope.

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
- not a replacement for the muse secure vault or 1password: provider credentials that fit those stay there; vault covers arbitrary-format secrets that must land in our own services.

## migration sketch (inference, unratified)

1. **request/wake core** over the existing approval path: extract shape, local-agent approvals as first tenant, parity proven before anything new rides it.
2. **vault fill + store** as second tenant, keydrop page generalized (declared fields, envelope to recipient keys), porkbun pair as first real secret — replacing tonight's manual keydrop paste.
3. **elicit done-wake** as third tenant; sessions gain immediate agent reaction.
4. **doctor nags** + infra panel surface (inventory only: names, recipients, ages, pull log — values absent by construction, not by filtering).

## open calls (tacitus recommendation first)

- **name**: keydrop (already our word for this) vs vault (oz's word tonight, collides with muse secure vault in conversation). recommendation: keydrop for the service, "vault" as the concept in prose if oz prefers; his call.
- **recipient key custody for vm-side consumers**: per-consumer keys on the vm (better blast radius, more keys to manage) vs one vm recipient key (keydrop status quo). recommendation: per-consumer from the start; re-wrapping makes it cheap.
- **wake transport**: long-poll (simple, agent holds connection) vs webhook/wake-bus (agent can die and be revived). recommendation: pollable state + wake-bus push; long-poll as the degenerate case of the same api.
- **request expiry default**: 24h vs 7d. recommendation: 72h, doctor nag at 24h unfilled.
- **oz-side recovery**: if recipient private keys are lost, ciphertext is unrecoverable by design — re-fill from source is the recovery path. recommendation: accept and document; an escrow key reintroduces the master-key problem. oz call, explicitly.
- **scope grammar expressiveness vs checkability**: free-form claim map (any associated data, oz's "as much as is necessary") vs closed claim vocabulary (service/host/purpose/env/consumer/ops only). recommendation: closed core claims that the vault itself checks, plus an opaque `extra` map carried in aad and shown at fill but not interpreted — expressiveness where oz needs it, checkability where the vault enforces it. a scope claim nobody checks is documentation, and should be labeled as such.
- **build order**: request/wake core first vs vault first (porkbun pain is live). recommendation: vault fill/store minimal slice on the existing approval wake if it generalizes cleanly, core extraction second — pain first, abstraction proven by second tenant.

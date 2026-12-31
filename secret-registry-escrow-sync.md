# secret registry + escrow sync agent — spec

status: spec draft 2026-12-31. direction as briefed that day;
mechanism detail between the briefed points is tacitus
inference, amended as a build teaches. provenance:
[provenance/secret-registry-escrow-sync.provenance.md](provenance/secret-registry-escrow-sync.provenance.md)

language: registry is an estate module, javascript on bun,
behind unified auth. sync agent is go, same binary family as
usb-secret-escrow, running only on an enrolled machine. no
new python.

related specs: [usb-secret-escrow.md](usb-secret-escrow.md)
(the escrow bundle, doors, entry model, and bitwarden backup
this spec builds on — its rules stand unless this spec says
otherwise), [unified-auth.md](unified-auth.md) (the identity
provider and scope model the registry sits behind),
[local-agent.md](local-agent.md) (the grant shape the sync
authorization copies), [vault-secret-store.md](vault-secret-store.md)
(the ciphertext store for secrets in active use; the registry
points at it, never replaces it).

## idea

two pieces, one seam:

1. a **secret registry**: the estate's map of where every
   long-lived secret lives. locations only, never values.
   it answers "what secrets exist, where is each one kept,
   who consumes it, when was it last rotated or verified,
   and how would it be reissued if lost" — the questions
   that today get answered from memory, chat history, or
   not at all.
2. an **escrow sync agent**: a local program on an enrolled
   machine that reconciles the usb escrow bundle against
   the registry and the machine's other secret stores,
   under a scoped, expiring, per-sync grant, showing a
   manifest diff for local confirmation before it writes
   anything.

the registry is the map; escrow stays the vault; sync is
the only road between them, and it is gated at both ends.

## registry: locations only, no values

- an entry records: `provider/name` identity (same shape as
  escrow entries), location kind (`escrow`, `bitwarden`,
  `vault`, `muse-vault`, `machine-file`, `provider-console`,
  `paper`, other named kinds as they arise), a locator
  sufficient to find it (host, path, entry name, account
  label — a pointer, not the thing pointed at), custodian
  machine where relevant, status (`active|retired|compromised`,
  same vocabulary as escrow), created / last-rotated /
  rotation-due dates, last-verified and last-synced
  timestamps, consuming properties or scopes, the reissue
  path if the secret is lost (provider console, recovery
  phrase, re-enrollment, unrecoverable — said plainly), and
  a freeform non-secret note.
- **no values, ever.** no secret value, no fragment of one,
  no hash of one, in any field, at any tier. the write api
  rejects fields outside the schema rather than storing
  them, so a value cannot be smuggled in through a note
  field by a careless client; notes are length-capped and
  the cap is part of that defense, not just tidiness.
  fingerprints and content hashes live in sync manifests
  (below), which stay local or inside escrow — the registry
  holds versions and dates, not digests. a digest in the
  registry would let anyone with registry read access test
  guesses offline; locations-only means locations only.
- multiple locations per secret are first-class: one
  `provider/name`, several location rows, each with its own
  status and last-verified. "the porkbun key is in vault
  and escrow, verified in vault last week, escrow copy
  three months stale" is a normal registry answer, and the
  staleness is visible instead of discovered during a
  disaster.
- the registry is metadata, and metadata is still
  sensitive: a complete map of where every key lives is a
  targeting list. it is never public, never in git, never
  in docs or logs beyond entry identity. exports are
  treated as secret-adjacent material and stay inside
  escrow or on an enrolled machine.

## registry behind unified auth

- the registry is an estate property behind unified auth
  (auth.casuconsulto.click): no property-local passcode, no
  second login shape. scope checks, never identity checks,
  per the unified-auth principles: proposed scopes
  `secrets:read` (list entries, locations, staleness) and
  `secrets:write` (create/update entries, record rotation
  or verification). scope names are tacitus inference until
  the build names them against the live scope registry.
- fail closed: unconfigured idp, unknown scope, expired or
  revoked session refuse; there is no fallback read path
  and no anonymous health detail beyond up/down.
- the sync agent does not hold a standing registry session.
  it reaches the registry only inside a per-sync grant
  (below), with a token minted for that grant, scoped to
  the grant's entry patterns, dead when the grant dies.
- every registry read and write is audited by entry
  identity, scope, and timestamp. audit rows carry no
  values because the registry holds none; the audit exists
  so "who looked at the map, when" is answerable.
- a casu verb fronts the registry for terminal use
  (`casu secrets list|show|stale` shape, exact verbs at
  build time), authenticating as oz through unified auth
  like every other property client. the verb prints
  locations and staleness, which is safe to show in a
  transcript; it has no command that prints a value,
  because it cannot reach one.

## sync agent: authentication

sync writes to escrow, so sync unlock is stricter than
escrow read. reading escrow prompt-free with drive +
enrolled machine is an accepted convenience trade
(usb-secret-escrow spec); writing under sync is not
prompt-free. a sync run requires all of:

1. **the drive**, present and identified by its marker,
   holding the bundle being synced.
2. **the key door**: the enrolled machine's dedicated
   escrow key matching a wrap on the drive. this binds
   sync to a known machine; a borrowed computer with the
   drive and the passphrase can read escrow by hand but
   cannot run sync.
3. **oz present**: passphrase + totp, entered locally at
   sync time, never stored, never passed through an agent,
   a transcript, argv, or the environment. this is the
   same bar as minting or revoking a door, for the same
   reason: a stolen drive-plus-machine must not be able to
   rewrite the bundle, and a compromised machine session
   must not sync unattended.

any factor missing or wrong: refuse with the same generic
refusal escrow already uses, no partial output, no
distinction between which factor failed. recovery-phrase
unlock never authorizes sync; recovery implies
loss/compromise, doors get re-minted deliberately first,
then sync can run.

## sync agent: authorization (local-agent grant shape)

authentication says who is present; authorization says
what this run may touch. it copies the local-agent grant
model rather than inventing a second one:

- a sync starts as a **proposal**: exact scope naming
  direction (registry→escrow, escrow→registry metadata,
  machine store→escrow, or a named subset), entry patterns
  (`provider/*`, `provider/name`), source and destination
  stores, and a reason. an agent may propose; only oz's
  local action or oz's signature over that exact scope
  issues the grant. if tacitus could grant itself sync
  access, the gate would be theater (local-agent rule,
  carried verbatim in spirit).
- **scoped and expiring, per sync.** default ttl 30
  minutes, matching local-agent grants; the grant is
  consumed by one completed sync run or dies at expiry,
  whichever comes first. no standing grant, no "sync
  whenever the drive appears" mode, no widening mid-run:
  entries outside the granted patterns are invisible to
  the run, not merely unwritten.
- grants live in memory only on the sync machine.
  restarting the agent revokes everything. denial and
  expiry are visible states with the local-agent cooldown
  behavior, not silent drops.
- the grant, the diff it produced, and the receipt of what
  was written are audited by entry identity, version
  numbers, and timestamps — never values, never hashes in
  any record that leaves the machine.

## sync flow: manifest diff before writing

1. **manifest both sides.** for each store in scope, build
   a manifest: entry identity, version count and latest
   version, size, sha256, status, dates. manifests are
   built and compared locally; the escrow manifest comes
   from inside the unlocked bundle, the registry side from
   registry metadata, a machine store from its own listing.
   content hashes exist only in these local manifests and
   inside escrow.
2. **diff, presented before any write.** the diff sorts
   every in-scope entry into: `add` (present one side,
   absent the other), `update` (newer version one side),
   `unchanged`, `conflict` (both sides changed since last
   sync), and `removal-flagged` (present in escrow or
   registry, absent at the source it was synced from).
   the presentation shows identities, versions, dates,
   sizes, and statuses — enough to judge, nothing that is
   a value.
3. **local confirmation.** oz confirms on the sync machine
   itself, against the diff as shown; confirmation binds
   to the diff's hash, so what was shown is what runs
   (unified-auth consent rule applied locally). no remote
   confirm, no agent confirm, no confirm-by-timeout.
   declining or walking away writes nothing and the grant
   expires unused.
4. **write append-only.** confirmed adds/updates land as
   new escrow versions under the existing v2 entry model:
   push never overwrites, identical content is a no-op,
   history stays visible. registry metadata updates
   (last-synced, location rows, staleness cleared) apply
   only for entries actually written or verified unchanged.
5. **verify and receipt.** after writing, the bundle
   manifest is rebuilt and checked against the confirmed
   diff; mismatch aborts with the bundle left at its
   pre-sync state or the discrepancy named, never silently
   half-applied. the receipt (entries, versions, outcome
   per entry, grant id, timestamps) is shown locally and
   recorded in registry audit. the proposing agent, if
   any, receives the receipt metadata only.

conflicts stop the run for those entries: no
last-writer-wins, no timestamp-wins. a conflict is resolved
by oz choosing a side per entry at confirmation time, or
the entry is skipped and stays conflicted, visibly, for the
next run.

## removals: flagged, never auto-deleted

- sync never deletes. an entry missing at a source is
  `removal-flagged` in the diff and stays exactly where it
  is; the flag is the whole action.
- retirement is a status change (`retired`/`compromised`),
  proposed in the diff like any other change and confirmed
  locally like any other change. escrow's no-delete rule
  stands: wipe + re-enroll remains the only escape hatch,
  and sync has no path to it.
- a removal flag that persists across runs stays in every
  diff until oz retires the entry, restores the source, or
  records in the registry that the absence is expected.
  flags do not age out silently; a secret that vanished
  from its source is either a loss to investigate or a
  decision to record, and sync cannot tell which.

## bitwarden: two artifacts, two postures

the existing two-artifact backup (usb-secret-escrow spec)
keeps its shape; sync treats the artifacts according to
their different postures:

- **plain json lives inside escrow only.** the normalized
  local database (`bitwarden/local-db`) is plaintext vault
  contents and exists solely inside the age-encrypted
  bundle, plus the mode-700 temp file during the backup
  ritual, deleted on every exit path. sync never copies
  plain json to the registry, to a machine store, or
  anywhere else in plaintext; the registry records only
  that the local-db location exists, its version, and its
  age. the portable-bitwarden read path (`bw list`/`bw get`)
  is unchanged and stays read-only.
- **the password-protected export is a standalone
  artifact.** `bitwarden/vault-export` is opaque to escrow
  and importable into any bitwarden account with its own
  export password, no escrow involvement. because it
  stands alone, sync may copy it as an opaque blob to a
  second location named in the grant (another enrolled
  machine, a second drive) — that redundancy is the point
  of a standalone artifact — after verifying its envelope
  is password-protected, exactly as the backup ritual
  already checks before the official slot. sync never
  decrypts it and never needs the export password.
- **both-or-neither stands.** a sync run that refreshes
  bitwarden artifacts refreshes both from the same ritual
  run or neither; the two artifacts never describe
  different vault states. a stale-bitwarden warning
  (>30 days, existing rule) surfaces in the sync diff as a
  flagged line, not a blocker.
- fully unattended bitwarden export remains rejected: it
  would require the master password stored
  machine-readable, a standing exfiltration path for the
  whole vault. sync does not reopen that ruling; the
  backup ritual stays oz-fired.

## threat model, in priority order

ranked by expected harm to oz, highest first. the ranking
drives the design: defenses against a lower threat do not
get bought with exposure to a higher one.

1. **loss.** drive lost, machine dead, passphrase
   forgotten, backup stale, secret existing in exactly one
   place nobody remembers. this is the disaster escrow
   exists for, and the registry exists to make it
   survivable: locations and reissue paths recorded before
   the loss, multiple doors (key, passphrase+totp,
   recovery phrase), append-only versions so a bad sync
   cannot destroy the last good copy, removals never
   auto-deleted, staleness visible in the registry and in
   every diff, monthly bitwarden cadence with the age
   printed where oz will see it. a sync design that risks
   destroying copies to gain tidiness fails this threat
   first.
2. **compromise.** a machine or account taken over: malware
   on the lenovo, a hijacked session, a stolen unlocked
   laptop. defenses: sync requires oz's passphrase+totp
   present at run time, so a compromised session alone
   cannot rewrite escrow; grants are scoped, expiring, and
   single-run, so there is no standing sync authority to
   inherit; the registry holds no values, so compromising
   it yields a map, not the secrets; entry status
   `compromised` plus the registry's consumer list is the
   rotation checklist when compromise is confirmed.
   accepted residue: drive + enrolled machine together
   still read escrow prompt-free (existing convenience
   trade, unchanged here); compromise of that pair is
   contained by the sync bar and by rotation, not by
   pretending the read door is stronger than it is.
3. **drive theft.** the drive alone, found or taken,
   without an enrolled machine and without oz. the bundle
   is age-encrypted, wraps need passphrase+totp, recovery
   phrase, or an enrolled key the thief does not have;
   plaintext metadata on the drive is limited to what the
   escrow spec already accepts (marker, key fingerprints
   and dates, non-secret config). sync adds nothing
   readable to the drive: no manifest, no registry extract,
   no grant record lands on it in plaintext. deniability
   remains explicitly not a goal.
4. **agent exfiltration.** tacitus or another agent —
   manipulated, prompt-injected, or simply overreaching —
   trying to extract values or widen its own access.
   defenses: agents propose grants, only oz issues them;
   the diff and receipt an agent sees are metadata only;
   values never enter a transcript, log, argv, or agent
   context during sync (plaintext exists only in the sync
   process's memory, same rule as escrow operations);
   confirmation is local and binds to the shown diff, so
   an agent cannot confirm its own proposal or swap the
   diff after confirmation; the registry api has no value
   to leak and rejects value-shaped writes. ranked last
   not because it is impossible but because the first
   three threats are likelier and the controls above
   (scoped grants, local confirm, no values in the map)
   already bound what an agent can reach.

out of scope: coercion, a compromised bitwarden account
itself (its own master password and totp are bitwarden's
surface; escrow holds backups, not the account), and
side channels on the sync machine while oz types the
passphrase.

## non-goals

- no runtime secret source: services and agents do not
  pull values from the registry (it has none) or from
  escrow via sync. vault remains the store for secrets in
  active use; escrow remains disaster recovery plus
  hand-operated retrieval.
- no cloud sync of the bundle, no registry replication to
  third parties, no multi-user registry: principals and
  scopes exist because unified auth has them, oz is the
  only principal this spec designs for.
- no automatic rotation, no automatic deletion, no
  unattended sync on drive insertion. the watcher may
  launch the interface as today; it may not start a sync.
- no new crypto: age bundle, existing wraps, existing
  totp. sync and registry add authorization and metadata,
  not primitives.

## acceptance / proof

a build slice is done when, with synthetic entries only:

- registry write with an out-of-schema field is rejected;
  registry read without the read scope is refused; audit
  shows both attempts by identity and scope.
- sync proposal from an agent cannot self-issue; expired
  grant refuses; grant scoped to `provider-a/*` cannot see
  `provider-b` entries in its diff.
- sync without any one of drive, key door, or
  passphrase+totp refuses generically; recovery unlock
  refuses sync.
- diff shows add/update/unchanged/conflict/
  removal-flagged correctly against a seeded bundle;
  declining confirmation writes nothing (bundle hash
  unchanged); confirming writes append-only versions and
  the post-write manifest matches the confirmed diff.
- a removal-flagged entry survives a confirmed sync
  untouched and reappears flagged next run.
- bitwarden refresh keeps both-or-neither under injected
  failure; plain json appears nowhere outside the bundle
  and the ritual temp dir; the standalone export copies
  as an opaque blob only after envelope verification.
- no value, hash, or passphrase appears in registry rows,
  audit, receipts, logs, or the proposing agent's view of
  any of the above.

## open questions

- registry hosting: own estate module vs a module inside
  an existing property; scope names against the live
  unified-auth scope registry.
- which machine stores are sync sources in slice 1
  (machine-file locations on the lenovo and vm are the
  obvious candidates; each store needs a manifest reader
  that never prints values).
- whether the registry itself gets a locations-only export
  inside escrow on each sync, so the map survives registry
  loss — leaning yes under threat 1, shape undecided.
- diff presentation surface: terminal first, casu-deck
  card later, or both; confirmation input shape on each.

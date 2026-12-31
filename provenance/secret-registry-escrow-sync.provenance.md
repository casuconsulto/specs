# secret registry + escrow sync agent — provenance

spec: [../secret-registry-escrow-sync.md](../secret-registry-escrow-sync.md).
this document holds origin/discourse only; the specification
lives in the spec.

origin: briefed 2026-12-31 as a delegated spec-writing task.
the brief's content points, paraphrased: a secret registry
holding locations only and no values, behind unified auth; an
escrow sync agent whose authentication is drive key door +
machine + oz passphrase/totp and whose authorization is a
scoped, expiring, per-sync grant in the local-agent style;
manifest diff before writing, local confirmation, removals
flagged and never auto-deleted; bitwarden plain json inside
escrow with the password-protected export as a standalone
artifact; threat model ranked loss > compromise > drive
theft > agent exfiltration. lowercase except proper nouns,
no secret values anywhere in the spec.

attribution: the content points above are the brief's.
everything between them — registry schema, scope names,
grant ttl, diff categories, confirmation binding to the diff
hash, conflict handling, acceptance tests, open questions —
is tacitus inference, unratified, until oz or a build slice
ratifies it at point of use. no verbatim oz discourse was
available to the spec writer; none is quoted or invented
here.

interpretation recorded: "sync authn drive key door +
machine + oz passphrase/totp" is read as all factors
required for a sync run, stricter than escrow's prompt-free
key-door read. rationale in the spec: sync writes, and the
existing escrow spec already sets passphrase+totp as the bar
for door-minting writes. if the brief meant the doors as
alternatives, that section is the one to amend.

sources consulted in this repo: usb-secret-escrow.md (doors,
v2 entry model, two-artifact bitwarden backup, no-delete
rule — all carried forward, not re-decided),
unified-auth.md (scope checks over identity checks, fail
closed, consent binds to what was shown; note it was an
untracked working file in the repo at writing time, read for
shape, not committed or edited by this task),
local-agent.md (grant model: agents propose, only oz issues;
narrow, mortal, memory-only grants; 30-minute default ttl),
vault-secret-store.md (registry points at vault, does not
replace it; provenance-separate convention), README.md
(new specs at repo root, one file per feature, decisions vs
proposals vs open questions labeled honestly).
provenance-file placement follows the current
`provenance/<name>.provenance.md` pattern used by
vault-secret-store, unified-auth, and rag-scan-propose.

state at writing: the specs repo working tree carried
unrelated modifications and untracked files; this spec and
its provenance were committed by explicit path only, leaving
that state untouched.

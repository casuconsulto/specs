# tri-surface provenance

twin of `tri-surface.md`. body states the current rule;
decisions, dates, and inference labels live here.

## decisions (oz, 2026-12-28)

source of truth: `~/workspace/response-queue/README.md`,
pipeline section (acquire/delegation), recorded the same
day, plus the surfaces section already ratified into
`delegate-fetch.md`. summary of the settled design the
spec formalizes:

- pattern generalizes: paste, go, any artifact-producing
  service gets casu verb + mcp surfaces over its api core;
  delegate-fetch is the reference implementation.
- tri-surface library: declare operations once, generate
  api/cli/mcp surfaces where possible. specialized
  services vendor their own adapter/extension; casu
  modules/submodules carry extensions casu reads to learn
  interaction; casu knows nothing up front.
- declaration in code beside handlers; manifest generated
  for casu to read.
- schema-first; js + go libraries primary; python
  retrofit shim at most. language rule (oz, 2026-12-28):
  go and javascript primary, nothing new in python unless
  explicitly directed or python specifically benefits,
  justification stated in the brief.
- sensitivity tiers: basic tiers inherited/enforced by
  the library; specialized tiers per-handler via vendored
  extension.
- async declared, job shape generated
  (submit/status/result/cancel/subscribe, artifact+hash
  envelope).
- spec go given 2026-12-28 16:58 cst, with the design
  points in the brief: declaration shape, tier list
  (read/create/publish/send/destructive/oz-session-only),
  modifiers (dry-run/apply, draft-forced, token-scope),
  generated doctor/list, duplicate names fail loud,
  dispatch tables, tier change = scope widening doctor
  flags, domain gates additional never instead, retrofit
  ordering and dismissals from the inventory, open calls
  as listed.

## grounding

- inventory: `~/workspace/response-queue/tri-surface-inventory.md`
  (2026-12-28, read-only, verified live that session):
  15 api+mcp services missing a verb; go and diglet top
  retrofit candidates; dismissed list (journal-reader,
  sigsegv, essays-reader, music, ozmos-343 never;
  daily, projects-hub trimmed — dismissals oz,
  2026-12-23); stateful/other-people surfaces stay hand
  adapters.
- prototypes landed before the spec, hand-built in casu:
  `src/fetch-operations.js` and `src/go-operations.js`.
  the spec generalizes their shape; neither is claimed as
  the library.

## inference (tacitus framing, unratified)

- slice ordering (js/bun first, async second, retrofit
  wave, go parity) is tacitus sequencing from the
  inventory ordering, not an oz ruling.
- confirmation mechanics sketched in the tier section
  (confirmation argument on mcp, flag on cli, audit
  entry) formalize the brief's "confirmation
  argument/flag, audit entry"; exact mechanics are an
  open call in the body.
- doctor's generated checks (manifest freshness,
  extension load state, tier-change flagging) extend the
  brief's generated doctor/list + tier-change rule;
  check list itself unratified.

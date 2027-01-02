# corebump — reactive: field guide

parent project spec: `../../../../corebump.md`.
feature index: `../index.md`. reactive index: `index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: proposed, draft for oz review, 2027-01-01. not build authorization; ratification of this discrete spec moves it to pending.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: `machine-core.md` and `callbacks.md`.

## goal

working memory across llm instances: per-game guide plus overarching process guide, context rotated out of callbacks, embeddings search.

## behavior

- guide holds hypotheses, dead ends, procedures, encoding notes, scene tells, memory sections, offsets, locations; never raw bytes, decoded text holder-local only.
- learnings sync game guide to overarching guide in decomp-skill shape, provenance/confidence labeled; process lesson is not an atlas fact.
- atlas candidate entries and attempt outcomes are recorded with entry state; guide knowledge and atlas claims stay distinct.

## acceptance

- inventory lists existing guide/memory substrate passing/partial/missing.
- tests prove per-game/overarching guides, embedding search over rotated context, provenance-labeled sync-back.
- custody test: no rom/save bytes, long base64, or decoded dialogue in exports.

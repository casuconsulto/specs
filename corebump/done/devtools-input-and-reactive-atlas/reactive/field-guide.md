# corebump — reactive: field guide

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done 2027-01-02, ratified by oz 2027-01-01 with relevance fixture.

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
- relevance fixture: known related entries rank above known unrelated entries for representative queries; empty/no-match search is labeled, not padded.
- custody test: no rom/save bytes, long base64, or decoded dialogue in exports.

## acceptance evidence

- inventory `docs/field-guide-inventory.md` against `0047883`:
  callback guide map/substring search and atlas proposal entry
  state passing; per-game/overarching scope, kinds, provenance,
  embedding search, rotation archive, sync-back, custody export
  missing.
- built `src/field-guide.js`: per-game + overarching guides, typed
  entries (hypothesis/dead-end/procedure/encoding/scene-tell/
  memory-section/offset/location/process-lesson/rotated-context),
  sparse lexical embedding search (pluggable embedder, labeled
  local-lexical), rotated-context archive, atlas candidates with
  entry state distinct from guide claims, provenance-labeled
  sync-back as process lesson not atlas fact, custody export with
  holder-local text withheld. callback guide tools wired to field
  guide when provided.
- relevance fixture: locked-door and heal-spring rank first for
  related queries, unrelated below threshold; empty/no-match
  labeled not padded.
- tests: targeted field-guide 6/6, reactive combined 20/20, full
  suite 568/568, bundle + manifest check pass, secret scan clean.
- corebump `874132c` pushed main; dev deploy token 404 known
  placeholder defect, commit-serving verified `?commit=874132c`
  x-commit header + FieldGuide marker live, canonical 200
  untouched.
- eyeball residue: guide usefulness across real llm instances,
  whether local-lexical embedding suffices or real embedder wanted.

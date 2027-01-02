# corebump — analyzer: scene classification

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01 with extensible scene taxonomy. awaiting work; blocked on text decode, entities, changed regions.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: `text-decode.md`, `entities.md`, and `changed-regions.md` in this pending directory.

## goal

name the current scene — battle, overworld, menu, dialogue, or unknown — with evidence and confidence.

## behavior

- scene labels cite the text, entity, and changed-region evidence behind them.
- unknown is a valid labeled result; conflicting evidence is reported, not averaged into a confident label.
- scene transitions are events with before/after labels and the evidence that changed.

## starter taxonomy

scene labels are extensible; unknown is always available and preferred over a forced label. starter labels: battle, overworld, menu, dialogue, title, cutscene, shop, inventory, map, loading, game-over, unknown. genre/game packs may add labels with evidence recorded in the feature index; consumers must tolerate unknown and new labels.

## expectations

- atlas loop: contributes scene tells as atlas candidates; consumes atlas scene evidence as priors. entry state and attempt ledger per parent spec.

- inventory first; any existing scene/state classification is reused.
- no scene label without cited evidence.

## acceptance

- inventory lists existing scene capability as passing, partial, or missing with evidence.
- synthetic fixtures classify battle, overworld, menu, dialogue, unknown, and conflicting-evidence scenes.
- transition fixtures emit before/after scene events with evidence.
- custody test: exported scene reports contain no rom/save bytes or long base64.

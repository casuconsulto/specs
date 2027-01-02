# corebump — analyzer: scene classification

parent project spec: `../../../../corebump.md`.
feature index: `../index.md`. analyzer index: `index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: proposed, draft for oz review, 2027-01-01. not build authorization; ratification of this discrete spec moves it to pending.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: `text-decode.md`, `entities.md`, and `changed-regions.md`.

## goal

name the current scene — battle, overworld, menu, dialogue, or unknown — with evidence and confidence.

## behavior

- scene labels cite the text, entity, and changed-region evidence behind them.
- unknown is a valid labeled result; conflicting evidence is reported, not averaged into a confident label.
- scene transitions are events with before/after labels and the evidence that changed.

## expectations

- inventory first; any existing scene/state classification is reused.
- no scene label without cited evidence.

## acceptance

- inventory lists existing scene capability as passing, partial, or missing with evidence.
- synthetic fixtures classify battle, overworld, menu, dialogue, unknown, and conflicting-evidence scenes.
- transition fixtures emit before/after scene events with evidence.
- custody test: exported scene reports contain no rom/save bytes or long base64.

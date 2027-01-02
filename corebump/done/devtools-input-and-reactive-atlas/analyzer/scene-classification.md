# corebump — analyzer: scene classification

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done 2027-01-02, ratified by oz 2027-01-01 with extensible scene taxonomy. dependencies text decode, entities, changed regions done before this lane.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: `text-decode.md`, `entities.md`, and `changed-regions.md` in this done directory.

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

## acceptance evidence

- inventory: `docs/analyzer-scene-inventory.md` in corebump against
  `46b2be8` — dependencies passing, no scene classification existed,
  delta built only.
- built: `src/analyzer-scene.js` extensible taxonomy registry,
  evidence-scored classification over text/entity/changed reports,
  atlas scene-tell priors weighted by entry state (refuted ignored),
  unknown preferred, conflicting evidence reported as unknown with
  candidates, transition events with appeared/disappeared evidence,
  scene-tell atlas candidates unverified with empty attempt ledger,
  custody export without decoded text/bytes/long base64. bundled.
- tests: synthetic cross-seam fixtures using real text/entities/
  changed modules classify battle, overworld, menu, dialogue,
  unknown, conflicting evidence; transition and custody tests pass.
  targeted analyzer suite 29/29; full suite 530/530 pre-rebase,
  scene 11/11 post-rebase; bundle and manifest checks passed.
- corebump commit `a83f184` pushed main. dev commit-serving verified:
  `?commit=a83f184` serves bundle containing classifyScene;
  casu deploy driver refused orient receipt on remote session, so
  no default-channel pill claim. canonical untouched (200).
- oz eyeball residue: real-game scene labels/confidence feel,
  conflict threshold, whether evidence citations read usefully in
  devtools/reactive payloads.

# corebump — analyzer: changed regions

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01 with starter taxonomy. awaiting work; unblocked.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: existing differential/atlas substrate. no dependency on text decode, entities, scene, or strings.

## goal

diff live state over an action window and classify what moved, in the cheat-engine shape: watch the diff, manipulate the game, watch the diff change, reason.

## behavior

- diffs aggregate over press-to-settle windows and quantum checkpoints, not an unbounded per-quantum stream.
- changed regions carry location, before/after summary at earned detail, classification, and confidence.
- unchanged regions are evidence too and are distinguishable from unobserved regions.

## starter taxonomy

classification labels are extensible; unknown is always available and preferred over a forced label:

- counter: monotonic or bounded numeric increase/decrease.
- position: coordinate-like delta correlated with movement.
- flag: boolean or small-enum toggle.
- timer-phase: cyclic or countdown progression.
- pointer-bank: address, bank, or page switch.
- text-tilemap: displayed text/tile region change.
- sprite-oam: entity/sprite state change.
- unknown: changed, classification not earned.

new labels are added with evidence and recorded in the feature index; consumers must tolerate unknown and new labels.

## expectations

- atlas loop: contributes changed-region classifications as atlas candidates; consumes known regions as watch priors. entry state and attempt ledger per parent spec.

- inventory first; existing differential watching is reused and extended, not rebuilt.
- diff output is bounded and drill-down is explicit.

## acceptance

- inventory lists existing differential capability as passing, partial, or missing with evidence.
- synthetic action-window fixtures prove changed-region extraction, classification, aggregation bounds, and unchanged vs unobserved distinction.
- repeated manipulation narrows candidate regions in a recorded diff sequence.
- taxonomy fixtures cover each starter label plus unknown fallback; new-label tolerance is tested.
- custody test: exported diffs contain no rom/save bytes or long base64.

# corebump — analyzer: changed regions

parent project spec: `../../../../corebump.md`.
feature index: `../index.md`. analyzer index: `index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: proposed, draft for oz review, 2027-01-01. not build authorization; ratification of this discrete spec moves it to pending.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: existing differential/atlas substrate. no dependency on text decode, entities, scene, or strings.

## goal

diff live state over an action window and classify what moved, in the cheat-engine shape: watch the diff, manipulate the game, watch the diff change, reason.

## behavior

- diffs aggregate over press-to-settle windows and quantum checkpoints, not an unbounded per-quantum stream.
- changed regions carry location, before/after summary at earned detail, classification, and confidence.
- unchanged regions are evidence too and are distinguishable from unobserved regions.

## expectations

- inventory first; existing differential watching is reused and extended, not rebuilt.
- diff output is bounded and drill-down is explicit.

## acceptance

- inventory lists existing differential capability as passing, partial, or missing with evidence.
- synthetic action-window fixtures prove changed-region extraction, classification, aggregation bounds, and unchanged vs unobserved distinction.
- repeated manipulation narrows candidate regions in a recorded diff sequence.
- custody test: exported diffs contain no rom/save bytes or long base64.

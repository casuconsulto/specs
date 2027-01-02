# corebump — analyzer: entities

parent project spec: `../../../../corebump.md`.
feature index: `../index.md`. analyzer index: `index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: proposed, draft for oz review, 2027-01-01. not build authorization; ratification of this discrete spec moves it to pending.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: existing static analyzer and machine state inspection. no dependency on text decode, changed regions, scene, or strings.

## goal

report who or what is on screen from sprite/oam-like live state.

## behavior

- entities carry position and sprite/tile identity at only the confidence evidence earns.
- identity labels distinguish observed tile/sprite facts from atlas-derived names.
- offscreen, hidden, and overflow entities are labeled by state, not silently dropped or invented.

## expectations

- inventory first; existing oam/state surfaces are reused.
- entity identity never upgrades beyond evidence.

## acceptance

- inventory lists existing entity/oam capability as passing, partial, or missing with evidence.
- synthetic sprite fixtures extract entities, positions, hidden/offscreen states, and confidence labels.
- atlas-named and unnamed entities render distinctly by provenance/confidence.
- custody test: exported entities contain no rom/save bytes or long base64.

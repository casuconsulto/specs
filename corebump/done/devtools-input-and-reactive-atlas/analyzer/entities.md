# corebump — analyzer: entities

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done, implemented 2027-01-01 parallel loop lane, tx tx-6215eeecdc51. snapshot-only; stable-within-scene handles remain aspiration, not claimed.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: existing static analyzer and machine state inspection. no dependency on text decode, changed regions, scene, or strings.

## goal

report who or what is on screen from sprite/oam-like live state.

## behavior

- entities carry position and sprite/tile identity at only the confidence evidence earns.
- identity labels distinguish observed tile/sprite facts from atlas-derived names.
- offscreen, hidden, and overflow entities are labeled by state, not silently dropped or invented.

## expectations

- atlas loop: contributes entity identity claims as atlas candidates; consumes atlas names as priors, labeled by entry state. entry state and attempt ledger per parent spec.

- snapshot-only claim: entities are reported per observation; identity persistence across time is not claimed. aspiration, not acceptance: stable-within-scene handles if they fall out naturally, recorded as such and never silently upgraded to a claim.

- inventory first; existing oam/state surfaces are reused.
- entity identity never upgrades beyond evidence.

## acceptance

- inventory lists existing entity/oam capability as passing, partial, or missing with evidence.
- synthetic sprite fixtures extract entities, positions, hidden/offscreen states, and confidence labels.
- atlas-named and unnamed entities render distinctly by provenance/confidence.
- custody test: exported entities contain no rom/save bytes or long base64.

## acceptance evidence

- inventory: `docs/analyzer-entities-inventory.md` in corebump —
  oam in state schemas passing, atlas priors partial, live entity
  extraction missing; delta only built.
- built: `src/analyzer-entities.js` snapshot extraction
  gameboy/gbc/nes/snes/gba, hidden/offscreen/overflow labeled,
  atlas names by entry state, unknown identity labeled, atlas
  identity candidates contributed, custody-validated export.
- tests: targeted entities 6/6; bundle+entities 11/11 after bundle
  regeneration; manifest check passed; secret scan clean. full
  suite first run exposed stale bundle only, fixed by regeneration.
- corebump commit `9756f05` pushed main; dev pill verified
  `◆ dev · corebump-t6fzqp c086a6d` (entities ancestor, parallel
  lane head); canonical untouched; deploy token 404 known defect.
- oz eyeball residue: entity report usefulness in real play,
  atlas-name prior quality per game.

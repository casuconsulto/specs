# corebump — analyzer: text decode

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done, parallel lane 2027-01-01. mapping discovery out of scope, owned by strings.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: existing static analyzer and atlas/tools substrate. no dependency on entities, changed regions, scene, or strings.

## goal

read displayed text from live tilemaps through a font or encoding mapping, including dynamically built menus.

## behavior

- tilemap decode reads what is actually displayed, labeled by source.
- rom-string-derived encodings may teach mappings; agreement or mismatch between displayed decode and string-derived expectation is a labeled signal: compression, custom encoding, or dynamic text.
- undecodable tiles are reported as unknown with location, never guessed into text.

## expectations

- atlas loop: contributes mapping/mismatch claims as atlas candidates; consumes encoding candidates as priors. entry state and attempt ledger per parent spec.

- mapping discovery is out of scope: this spec applies and verifies mappings; the strings spec owns inducing candidate encodings.

- inventory first; existing static string/font capability is reused, not duplicated.
- a fresh implementer can build this without the other analyzer specs.

## acceptance

- inventory lists existing text/string capability as passing, partial, or missing with evidence.
- synthetic tilemap/font fixtures decode displayed text including a dynamically built menu.
- mismatch and unknown-tile fixtures produce labeled signals, not guessed text.
- custody test: exported decode contains no rom/save bytes or long base64.

## acceptance evidence

- inventory: `docs/analyzer-text-decode-inventory.md` in corebump —
  static ascii strings passing, tilemap decode/mapping/mismatch missing.
- built: `src/analyzer-text.js` decodeTilemapText through supplied
  mapping prior, dynamic-menu decode, unknown tiles labeled with
  location, agreement/mismatch signal with candidates, atlas
  candidates unverified with empty attempt ledger, export without
  decoded text.
- tests: targeted analyzer-text+analyzer 13/13, full suite 497/497,
  bundle written, manifest check passed, secret scan clean.
- corebump commit `40ad909` pushed main, rebased over entities
  `9756f05` and changed-regions `c086a6d` with bundle list keeping all
  three analyzer modules.
- dev: commit-serving verified `?commit=40ad909` 200,
  `x-commit: 40ad909...`, decodeTilemapText marker present; casu
  deploy driver refused on ec2 orient receipt, canonical 200
  untouched.
- eyeball residue: real-game tilemap decode with a strings-derived
  mapping prior once strings lands; holder-local only.

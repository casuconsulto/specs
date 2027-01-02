# corebump — analyzer: text decode

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01. mapping discovery is out of scope here and owned by the strings spec. awaiting work; unblocked.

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

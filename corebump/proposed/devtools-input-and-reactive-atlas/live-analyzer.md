# corebump — live analyzer

parent project spec: `../../../corebump.md`.
feature index: `index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: draft for oz review, 2027-01-01. not build authorization;
ratification of this discrete spec is.

dependencies: parent atlas/tools specs and existing static analyzer. no dependency on the reactive machine; the machine consumes this spec's reports.

## goal

the analyzer is corebump's perception layer for llm exploration: structured live-state analysis instead of raw memory or screen pixels by default. screen images verify analysis; they are not the source of truth.

## live analyzer

- the analyzer grows from static rom analysis to live-state analysis.
  structure order: text decode, entities, changed regions, scene,
  strings. audio cues come later.
- text decode reads displayed text from tilemaps through a font or
  encoding mapping. rom strings teach the analyzer encodings and
  future dialogue; tilemap decode reads what is actually displayed,
  including dynamically built menus. both paths are labeled by
  source, and agreement or mismatch between them is itself a signal:
  compression, custom encoding, or dynamic text.
- entities come from sprite/oam-like state: who is on screen, where,
  with tile/identity labels only at the confidence the evidence earns.
- changed regions diff state over an action window and classify what
  moved, in the cheat-engine shape: watch the diff, manipulate the
  game, watch the diff change, reason. diffs aggregate over
  press-to-settle windows and quantum checkpoints, not an unbounded
  per-quantum stream.
- scene classification names battle, overworld, menu, dialogue, and
  unknown states with evidence and confidence. unknown is a valid,
  labeled result.
- strings analysis records locations, encodings, and decoded text
  where rights and custody allow holder-local use. field-guide and
  atlas artifacts store locations and encodings, never raw rom bytes.
- every analyzer claim carries source, scope, freshness, and
  confidence. raw-byte drill-down is capped, logged, and available
  when analysis is insufficient. occasional screen pictures verify
  analysis; mismatch among screen, analysis, and atlas is a discovery
  signal, not an error to paper over.

## expectations

- a fresh implementer can build and test this spec without loading the reactive-machine spec.
- every claim is labeled by source, scope, freshness, and confidence; unknown is a valid result.
- exported analysis carries locations, encodings, labels, and evidence, never rom or save bytes.

## acceptance

- synthetic-fixture tests prove text decode from tilemap/font mapping, entity extraction, changed-region diffs over an action window, scene labels including unknown, and string location/encoding reporting.
- custody test: exported analysis contains no rom or save bytes and no long base64 payloads.
- raw-byte drill-down is capped, logged, holder-local, and absent from the default report.
- screen-verification mismatch is reported as a discovery signal with the disagreeing sources named.

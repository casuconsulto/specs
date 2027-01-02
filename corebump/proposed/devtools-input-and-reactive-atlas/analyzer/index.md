# corebump — live analyzer feature index

parent project spec: `../../../../corebump.md`.
parent feature index: `../index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: all five discrete specs pending as of 2027-01-01. feature-set inside the devtools/input/reactive-atlas feature-set. discrete specs ratify and move to pending individually.

the analyzer is corebump's perception layer for llm exploration: structured live-state analysis instead of raw memory or screen pixels by default. screen images verify analysis; they are not the source of truth. audio cues come later and are not in this feature-set.

## analyzer ↔ atlas loop

oz ruling 2027-01-01: analyzer output is atlas candidate content
(unverified, then provisional as attempts accrue), and filled atlas
content is analyzer prior. base notion first, fill atlas, use filled
atlas to fill atlas more effectively. attempt ledger and entry
states are defined in the parent spec inspection atlas section.

## discrete specs

1. `../../../pending/devtools-input-and-reactive-atlas/analyzer/text-decode.md`
   — pending, ratified 2027-01-01, discovery in strings. displayed tilemap/font text, dynamic menus, mismatch signals.
2. `../../../pending/devtools-input-and-reactive-atlas/analyzer/entities.md`
   — pending, ratified 2027-01-01 snapshot-only. sprite/oam entities at earned confidence.
3. `../../../pending/devtools-input-and-reactive-atlas/analyzer/changed-regions.md`
   — pending, ratified 2027-01-01 starter taxonomy. action-window diffs, cheat-engine shape.
4. `../../../pending/devtools-input-and-reactive-atlas/analyzer/scene-classification.md`
   — pending, ratified 2027-01-01 extensible taxonomy, blocked. battle/overworld/menu/dialogue/unknown with evidence.
5. `../../../pending/devtools-input-and-reactive-atlas/analyzer/strings.md`
   — pending, ratified 2027-01-01 decoded text holder-local, blocked on text decode. string locations/encodings, never raw bytes.

## dependency graph

```text
text-decode -------+
entities ----------+--> scene-classification
changed-regions ---+
text-decode ----------> strings
```

build order: text decode, entities, and changed regions may proceed in parallel; scene after those three; strings after text decode. reactive atlas machine consumes analyzer reports and depends on this feature-set.

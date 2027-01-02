# corebump — analyzer: strings

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. analyzer index: `../../proposed/devtools-input-and-reactive-atlas/analyzer/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done 2027-01-02, ratified by oz 2027-01-01, decoded text holder-local only.

shared invariants: every claim carries source, scope, freshness, and confidence; unknown is a valid labeled result. exported artifacts carry locations, encodings, labels, and evidence, never rom or save bytes. raw-byte drill-down is capped, logged, holder-local, and absent from default reports. screen images verify analysis; they are not the source of truth. inventory existing analyzer behavior against acceptance before implementation; build only the delta.

dependencies: `text-decode.md` in this done directory for encoding labels and displayed-text verification. scene classification does not block this spec.

## goal

record string locations and encodings from holder-local analysis, teaching future text decode without exporting raw bytes. this spec owns mapping discovery: inducing candidate encodings from the string corpus, with confidence, for text decode to apply and verify.

## behavior

- strings analysis records locations, encodings, and decoded text only where rights and custody allow holder-local use.
- field-guide and atlas artifacts store locations and encodings, never raw rom bytes. decoded text is holder-local evidence only and is not exported in field-guide/atlas artifacts.
- candidate encodings carry confidence and evidence; discovery success is claimed as candidates produced, not guaranteed cold-start decode.
- string-derived encoding claims are verified against displayed text decode where possible; mismatch is a labeled signal.

## expectations

- atlas loop: contributes string locations/encodings as atlas candidates; consumes displayed-text verification attempts. entry state and attempt ledger per parent spec.

- inventory first; existing static strings analysis is reused.
- locations/encodings are the exportable artifact, not bytes.

## acceptance

- inventory lists existing strings capability as passing, partial, or missing with evidence.
- synthetic fixtures report string locations/encodings and verify encoding claims against displayed decode.
- mismatch fixtures produce labeled compression/custom-encoding/dynamic-text signals.
- custody test: exported strings artifacts contain no rom/save bytes, no long base64, and no decoded dialogue text.

## acceptance evidence

- inventory: `docs/analyzer-strings-inventory.md` in corebump —
  passing ascii runs + text-decode mismatch comparison, partial
  text-free export/claim metadata, missing candidate-encoding
  induction/atlas candidates/verification attempts/custody export.
- built delta: `src/analyzer-strings.js` candidate shift-encoding
  induction with corroboration, confidence/evidence, verification
  attempts against displayed decode, atlas candidates, text-free
  export. non-contiguous charmaps unknown, not guessed.
- tests: targeted strings+text+analyzer 20/20, full suite 526/526,
  manifest check passed, secret scan clean.
- corebump commit `65c54dc` pushed main; dev pill verified
  `corebump-fzkud5 a83f184` (strings commit ancestor, scene lane
  on top), analyzeStrings present in live bundle, canonical 200
  untouched. deploy driver token-observed check 404 is known
  placeholder defect; pill is live evidence.
- oz eyeball residue: candidate quality on a real holder-local
  game corpus; whether shift-only induction is enough before
  non-contiguous charmap work.

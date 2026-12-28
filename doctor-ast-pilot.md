# doctor ast pilot

provenance: `spec-provenance/doctor-ast-pilot-provenance.md`.

status: formalized 2026-12-28 from `doctor-ast-evaluation.md` (all opens settled oz 2026-12-28). slice 1 built same day.

## shape

doctor-central: one check definition, estate coverage, baselines central in casu snapshots git-versioned, adapters per language behind findings interface `{repo, file, line, kind, hash, flagClass}`. pilot adapter: js on casu itself, typescript compiler api. tree-sitter eventual with unifying adapter layer; c# ci-ingestion until sitter; python adapter next, then go.

## checks

- `empty-catch`: catch clause with empty block. comment inside does not exempt; deliberate best-effort goes through exception adjudication.
- `switch-over-kind`: switch whose discriminant is `.kind`/`.type` property access or kind/type-named identifier, with string-literal cases. open sets belong in dispatch tables; closed sets annotate `// closed-set: <reason>` — annotation proposes, baseline entry records adjudication; annotated+adjudicated flags informational, annotated-unadjudicated warning.

## flag classes

error (blocks per gate), warning (nag, deadline to error), informational (visible, never blocks, reviewable). general doctor machinery, not pilot-local.

## baseline + block-new

baseline record `{repo, file, kind, hash, first_seen, rationale?, adjudication?}` in `snapshots/doctor-ast-baseline.json`. hash = normalized node text, whitespace/comments stripped, identifiers kept. finding with no baseline match = new. baseline growth itself flags; entries only with adjudication note; baseline shrinks by default, convert-on-touch.

gate: pilot nag-tier one business week (5 business days mon-fri, weekends don't increment), then block-new. preview nag one business week then block, prod blocks immediately; missing readme new project blocks both. check blocking wrongly twice demotes to nag until fixed.

## success

zero false blocks, baseline shrinks on touch, run time acceptable on casu src. then python adapter, go adapter, c# ingestion; changed-files mode + scheduled full sweep when estate scan grows.

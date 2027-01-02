# corebump — reactive: reverse callbacks and payload

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01 with payload bounds. awaiting work; blocked on machine core and analyzer reports.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: `machine-core.md`; analyzer feature-set reports.

## goal

the tool calls the llm, not only llm calling tool: yield on events, checkpoints, assertions, budgets, surprise, explicit ask; scenario breakpoints into observation and resumes. stall cost accepted.

## behavior

- callback payload tiered working memory: since-last-contact diff, analyzer report, atlas values with entry state/confidence, hooks/hypotheses, recent inputs, budget remaining; screen only verification or sparse analysis.
- payload is bounded per tier with configurable caps labeled implementation choices; truncation is labeled with what was omitted and how to drill down, never silent.
- summary/changed-only by default; drill-down through harness tools inside callback.
- harness tools: field-guide read/write/search, atlas propose/verify, analyzer drill-down, machine test/commit/rollback, input/procedure, checkpoint/rewind, screen verification.

## acceptance

- inventory lists existing callback/payload substrate passing/partial/missing.
- stub-llm test: hook yields tiered payload, stub branches, edits hooks, resumes; branch decisions and payload scope in run log.
- bounds test: oversized guide/hook/diff state truncates with labels and drill-down paths, payload size stays within cap.
- custody test on payload/log exports.

# corebump — reactive: thinking and watching

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01 with degree recording. awaiting work; blocked on machine core, callbacks, field guide.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: `machine-core.md`, `callbacks.md`, and `field-guide.md`.

## goal

thinking hooks distinct from work hooks, compressed stored thinking, and a watchable run within retention bounds.

## behavior

- thinking degree glance/reflect/deep conditions prompt and token allowance; each thinking entry records degree, allowance, and tokens spent, so degree effect is checkable.
- thinking output caveman-ultra compressed working memory; expanded narration derived timestamped artifact, never stored thinking itself.
- watchable: game, definitions changing, hooks firing, hypotheses, verdicts, thinking notions, occasional screen verification.
- retention bounded like trace, honest horizons; thinking recorded on callbacks/hook changes/hypotheses, not unbounded stream.

## acceptance

- inventory lists existing thinking/watch substrate passing/partial/missing.
- degree test: glance/reflect/deep entries record distinct allowances and spent tokens.
- recorded run renders events, hook changes, hypotheses, verdicts, compressed thinking in order within retention bounds.
- oz eyeball residue: whether watching the machine learn is compelling.

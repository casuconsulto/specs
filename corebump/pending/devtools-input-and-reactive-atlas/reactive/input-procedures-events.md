# corebump — reactive: input, procedures, and events

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01 with failure-kind distinction. awaiting work; blocked on machine core, speed/keyboard, analyzer.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: `machine-core.md`; speed/keyboard pending spec; analyzer reports.

## goal

compact raw sequences, hybrid timing, transition-predicate events, and ensure/press/wait procedures with named failure.

## behavior

- raw sequences in the shape of `up up leftx3 a`; per-game timing profiles default hold/gap quanta; wait-until-event override when known; discovery graduates profile timing to events as atlas learns them; timing profiles atlas-adjacent, verified by play.
- events are transition predicates over atlas/analyzer values in the hook substrate. events are atlas-encoded content under the same entry-state/attempt-ledger model; exploration starts with no notion of any event for an unmapped game and earns them as unverified → provisional → verified claims.
- procedures compose ensure/press/wait; shape is a vibe to formalize, not literal required syntax.
- failure stops named with causing state and failure kind: timing failure, predicate/ensure failure, timeout, or unknown. timing failures are recorded against the timing profile, not as failed verification attempts against atlas claims; silent continuation after failed ensure/timed-out wait is a defect.

## acceptance

- inventory lists existing input/procedure substrate passing/partial/missing.
- tests prove hybrid timing, wait-until override, named failure with state and failure kind on ensure/timeout, and that timing failures do not pollute claim attempt ledgers.
- custody test on exported procedures/timing profiles.

# casu progress — main spec

status: living overarching spec/index, 2027-01-02. spec 1
ratified into `pending/` and build-authorized 2027-01-02; the
rest remain proposed, not build authorization.

parent specs: `../casu-work-transactions.md`,
`../infra-progress-viewer.md`, `../tx-lifecycle.md`,
`../casu-shell.md`. those carry the dec 28–31 shape; several
statements there now contradict the ratified expectations below
(full-output side store, feature-set push at close, capture
boundary) and are superseded piece by piece as these specs
ratify, not edited blind.

casu progress is the ask-first contract: oz asks mid-work and
gets a detailed, coherent report — where everything is, last
concrete thing done, overall state, surrounding history, planned
next — from queried tx/progress records, never agent liveness.
surface and notifications layer on the same record; asking is
primary.

provenance: expectations seq-ratified by oz 2027-01-01/02 in the
casu progress chat, piece by piece, then measured against live
implementation in delta audit tx `tx-7e7097683078`
(2027-01-02). ratified shapes are stated as expectations;
unratified numbers/details are open questions in each spec,
never rulings. tacitus hypotheses oz adopted are marked as
adopted; layered shapes name their triggers.

lifecycle: `proposed/` is being built up, not build
authorization. ratified specs move to `pending/` awaiting work.
implemented specs move to `done/` after acceptance evidence
passes. feature index carries the dependency graph; work runs
in dependency order.

## slice 0 defects (parallel lane, not a spec)

defects verified in the audit, fix lane running parallel; not
claimed done here, evidence owed from that lane:

- 64k truncation: `casu tx list --json` and
  `casu lifecycle jobs --json` emit exactly 65536 bytes
  mid-json; mechanism `console.log` then `process.exit`
  truncating async pipe stdout (javascript).
- positional tx id not parsed for show/close/children/summary,
  only `--tx` flag; progress/status accept positional.
  `unknown transaction null` is argument-shape inconsistency,
  not session-gone.
- terminal state does not overwrite phase in status projection:
  sealed tx reads `phase: deploy state=running`.

## proposed

feature index:
`proposed/tx-progress-expectations/index.md` — dependency
graph, blocked/unblocked queue.

2. `proposed/tx-progress-expectations/capture-record.md`
   — gloss tiers, scrubbing, streaming output/blob. unblocked.
3. `proposed/tx-progress-expectations/dirty-attribution-owned-set.md`
   — layered dirty detection, contested attribution, tx-owned
   file set. depends on 2.
4. `proposed/tx-progress-expectations/git-close-push-exceptions.md`
   — manual git refused in tx, commit as closing action,
   push by kind + explicit intent. depends on 1, 3.
5. `proposed/tx-progress-expectations/report-assembly-anomaly-widget.md`
   — headline + shallow, anomaly promotion, expandable
   component. ui discussion stage gate before presentation
   build. depends on 1, 2.
6. `proposed/tx-progress-expectations/script-entry.md`
   — layered script entry into tx. depends on 2.
7. `proposed/tx-progress-expectations/notifications-severity-digest.md`
   — severity-layered notifications. depends on 5.

## pending

1. `pending/tx-progress-expectations/owner-binding-stale-reconcile.md`
   — owner-type binding, orphan/idle reconcile. ratified
   2027-01-02 (thresholds, legacy evidence layers, idle
   severity pinned); build authorized. see `pending/index.md`.

## done

none under this discipline yet. earlier progress/tx slices are
recorded in the parent specs; they move here only if backfilled
deliberately. see `done/index.md`.

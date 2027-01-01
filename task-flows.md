# task flows — dependency graph over the task runner

status: implemented slices 1-5, 2027-01-01 (oz build call).
scheduler live ec2 api.casuconsulto.click/task-flows/, proving
edge activated 2027-01-01: backup/scan crons disabled, graph
units enabled, first real run backup seq 1 -> scan seq 1
manifest consumed equal, candidates delivered, budget 2.
criterion 6 closed. shape used was pre-inversion agent-unit;
inverted fetch-backup-content graph migration owed, never both
shapes firing.
provenance: `spec-provenance/task-flows-provenance.md`.
language: javascript (bun), same as the runner it extends.

## problem

units fire on their own schedules and nothing waits on anything.
when unit b consumes what unit a produces, the ordering lives in
two clock times a human picked far enough apart to usually work,
plus hope. a late, failed, or skipped a leaves b running on stale
input, silently, and b's receipt looks identical to a good run.

the fix is declared dependencies: make the units, say what each
unit depends on, schedule only the roots, and let settlement of an
upstream receipt trigger downstream automatically. orchestration
becomes data in the unit files, not a person (or agent) holding
the sequence in their head.

## base: what exists (verified 2027-01-01)

- task runner: `~/tasks.d/*.json` units, 60s systemd tick, dumb
  supervisor, promise receipts (pending at start, resolved /
  rejected on settle, summary required), composition by reference
  (parallel/sequence children, cycle detection at load, depth cap
  5), `casu tasks status|list|run|history`. spec:
  `~/workspace/wake-trigger/docs/task-runner.md`.
- five live units, all script lane: casu-doctor,
  casu-maintenance, lyric-video-timings-ci, tunes-add-rebuild,
  wiki-corpus-publish. no dependency edges; every unit is
  schedule-fired.
- composition is not dependency: a composite owns its children and
  its receipt rolls up theirs. a dependency edge is between
  independent units with independent schedules and owners, where
  downstream consumes upstream's output. flows add the second
  relation; they do not replace the first.

## shape

a unit file gains an optional `depends_on` list. each entry names
an upstream unit and the output capabilities downstream requires
from its receipt (item 6). a unit with `depends_on` and no
`schedule` is a pure downstream: it never fires on a clock, only
on settlement of its dependencies. a unit with both declares
whether its schedule is a floor or fallback; default removed
(item 1).

```
chat-backup (root, scheduled daily)
    │  receipt settles: manifest id + watermark
    ▼
wiki-candidates-scan (downstream, unscheduled)
    receipt names the manifest it consumed
```

the scheduler and graph state live on ec2 (items 7-8): a resident
scheduler blocks to the earliest deadline, publishes due/ready
events into a durable ack-required queue, subscribers on delegate
machines run script units, bidipoqo wakes agent units, receipts
settle the graph. the existing vm task runner is the script-lane
executor the subscriber drives, not the scheduler of record.

graph validation at load: unknown dependency name,
self-dependency, cycles, and unnegotiated capability
requirements are load errors recorded against the offending unit,
never fatal to other units. a unit whose dependency is disabled,
missing, invalid, or unadvertised is blocked, and blocked is a
visible state in status, not silence.

## first proving edge: chat backup → wiki candidates scan

- upstream: chat backup, currently agent cron `chat-backup-daily`
  (daily ~05:27 America/Chicago), incremental export, encrypted
  vault-archive bundle on ec2, plaintext deleted both sides,
  `state.json` watermarks plus manifest id/sha per run
  (`~/workspace/chat-backup/README.md`).
- downstream: wiki candidates scan, currently agent cron
  `wiki-candidates-daily` (daily ~13:52), scans memory by
  watermark, delivers candidates to the wiki candidates chat, no
  corpus writes without promotion.
- the edge: the scan depends on the backup. on backup settlement
  the scan runs against that backup: it decrypts the bundle for
  the processing run, scans the last day of chats (in addition to
  its existing memory scan) for wiki candidates, deletes the
  plaintext when done. encrypted-only storage, decrypt-per-run,
  no standing cleartext corpus — the settled rule from
  2026-12-31, applied, not reopened.
- the scan's receipt names the manifest id and watermark it
  consumed, so a candidate list can always be traced to the exact
  backup it came from, and a scan that ran on yesterday's bundle
  says so instead of looking current.
- neither unit is a tasks.d script today; both are agent crons.
  agent units enter the graph as nodes triggered via bidipoqo,
  receipt settles (item 5) — this edge is the proving case: if
  the model cannot express backup → scan, the model is wrong,
  whatever it does for script units.

## casu registration

a flow declaration is knowledge, not just config: the graph, its
edges, and each unit's last settlement must be queryable through
casu (registry/kb) without reading unit files by hand, so "what
feeds the wiki scan and when did it last actually run on fresh
input" is a casu query with a receipt-backed answer. spec and
rulings land in casu the same day
they settle, per standing rule; a ruling that lives only in chat
does not exist yet.

## flow model: settled items

all eight items settled with oz 2027-01-01, one at a time (seq).
decisions recorded here, provenance in the twin file.

1. **dependency semantics — freshness and watermark. settled
   (oz, 2027-01-01): watermark default, per-edge override to
   per-settlement.** a downstream unit is ready when an upstream
   settlement is newer than the watermark it last consumed; if
   upstream settles twice before downstream runs, one run on the
   newest, older subsumed, receipt naming the settlement
   consumed so subsumption is visible. rationale: dependency
   output is usually state (newest supersedes older), not
   events; an edge whose settlements are distinct work declares
   per-settlement and gets one run per settlement, in order.
   settlement ordering is a per-unit sequence, not wall clock.
   downstream own schedule settled (oz, 2027-01-01): per-unit
   declared, default removed. a pure downstream unit has no
   clock; settlement is its only trigger. a unit may declare a
   floor (minimum interval between runs) or fallback; fallback
   run-stale remains governed by item 2's per-edge declaration.
2. **failure: block loudly vs run stale. settled (oz,
   2027-01-01): block loudly default, per-edge override to
   stale or skip** (`on_upstream_failure: block | stale |
   skip`, default block). upstream rejects, times out, or never
   settles: downstream blocks, blocked is a visible status
   immediately, and escalation to a ping happens when blocked
   past a deadline — the failure surfaced is the upstream one,
   once, not downstream nagging. stale runs only where the edge
   declares it and output labels input age; unlabeled stale is
   provenance lying by omission.    escalation deadline settled (oz, 2027-01-01): fixed 24h
   for daily units, otherwise twice the upstream period, custom
   deadline declarable per edge/unit.
3. **retries. settled (oz, 2027-01-01): per-unit declared
   retry, graph executes, budget-visible.** a unit may declare
   a retry policy (attempts, backoff, which failure classes);
   the graph re-fires per that declaration and counts attempts
   in status; agent-unit retries price against the daily budget
   visibly, same as scheduled runs. no declaration, no retry —
   the graph never invents one. failure classification is the
   unit's contract in its receipt; idempotency remains the
   unit's problem, and declaring retry on a non-idempotent unit
   is the declarer's call, recorded in the unit file. readiness
   re-check each tick is separate and always on. proving edge
   declares no retry initially: agent runs are the expensive
   kind and neither unit classifies failures yet.
4. **cycles and graph limits. settled (oz, 2027-01-01):
   cycles rejected at load; recurrence is time-bound and
   segregated, never a graph cycle.** instead of a->b->c->a,
   the chain is a->b->c and c schedules a again if needed (the
   corner-wakeup pattern: a run schedules its own successor).
   preferred shape: a is scheduled at a regular interval, b
   depends on a, c depends on b, and c may alter a's scheduler
   offset/entry as a declared effect — bounded (offset within a
   declared window, not arbitrary rescheduling), recorded in
   c's receipt, visible in status. scheduler-entry mutation is
   a declared permission on the unit, not a side effect any
   unit may perform. diamond shapes: one trigger, downstream
   ready when every upstream has a settlement newer than its
   watermark. no depth cap on dependency chains (composition
   keeps its cap 5; dependency is readiness propagation, each
   link settles independently). depending on a composite is
   allowed; cycle detection sees through composition.
5. **agent units vs script units. settled (oz, 2027-01-01):
   agent units are graph nodes, triggered via bidipoqo, receipt
   settles, budget-visible.** script units run via the local
   subscriber; agent units wake an agent through bidipoqo. the
   agent run writes a receipt (settlement consumed, outputs,
   summary); the receipt landing on ec2 settles the node and
   makes downstreams ready. agent runs triggered by the graph
   count against the daily budget visibly, same as scheduled
   ones, retries included (item 3). lane rule stands: judgment
   inside muse requires an agent unit; a script unit whose
   command spawns an agent is an agent unit with extra steps
   and is priced as one. no declaration-only edges, no shim
   nodes standing in for agent units.
6. **receipt shape. settled (oz, 2027-01-01): outputs as
   declared capabilities, outputs keyed by capability in
   receipts.** a unit advertises output capabilities with
   versions (`backup.manifest@1`); a downstream edge requires
   capabilities; load time negotiates — requirement with no
   provider or version mismatch is a load error on that edge,
   same class as a cycle. the receipt's outputs are keyed by
   capability name, and a receipt missing a required advertised
   output does not settle resolved: negotiation catches contract
   mismatch at load, receipt validation catches a broken
   promise at settle, both run. mandatory receipt core stays
   small and universal: run id, per-unit sequence, status,
   summary. optional capabilities may be advertised and absent
   in a given receipt; an edge requiring one follows item 2
   when absent. free-form detail rides alongside for humans,
   unvalidated. at fire time downstream receives the receipt in
   its payload — receipt is the contract, state files are
   implementation. same caps pattern as delegate advertisement
   (item 8): one pattern, multiple surfaces.
   edges caps does not solve, handled separately: payload
   shape per capability is declared with the capability (shallow
   types, references not blobs — outputs name artifacts, they
   do not inline them); receipt authenticity — only the
   dispatched run may settle its node, receipt carries run id
   issued at dispatch, duplicate/late receipts for a settled
   sequence are recorded and ignored; partial outputs on a
   rejected settlement are visible but never satisfy a
   requirement; sensitive values never ride receipts (manifest
   ids yes, secrets/decrypted content no — receipts are
   queryable through casu); receipt retention follows run
   history retention, watermark state survives receipt pruning.
7. **scheduler layer over the system scheduler. settled (oz,
   2027-01-01): hybrid — block to deadline plus watchdog poll.**
   the estate scheduler is resident on ec2 and owns the
   timeline: per-unit offsets/phase, dependency readiness,
   next-due computation (markus-era split: scheduler decides
   when, workers decide what/where, workers own no timing
   logic). it blocks until the earliest deadline on a monotonic
   clock — no artificial granularity — wakes early on new unit,
   settlement, or scheduler-entry change (item 4), and
   publishes due events into the durable queue (item 8). a
   watchdog poll at a coarse interval checks scheduler liveness
   and recomputes from persisted state, catching wedges and
   clock jumps; systemd's role shrinks to boot and watchdog
   restart. offsets declared per unit, default derived
   deterministically from unit name so periodic units do not
   pile onto the same minute. missed-run: overdue units fire
   once on recovery, not once per missed slot. scheduler state
   persists on ec2; vm replacement does not touch it.
8. **placement: ec2 as source of truth, delegates execute.**
   settled shape (oz, 2027-01-01), sub-questions below remain
   open: the scheduler and graph state
   live on ec2, not on the muse vm — ec2 survives vm replacement
   and muse outages, and already holds the encrypted backup
   bundles. when a unit comes due or a dependency settles, ec2
   notifies the delegate that can run it over tailscale; a
   listener on that machine works the payload and reports its
   receipt back, and that receipt settles the graph on ec2.
   this is the delegate process generalized from fetch kinds to
   arbitrary system tasks. dispatch direction is settled: ec2
   publishes down the connection the subscriber opened (the vm
   tailnet client is outgoing-only through a proxy, accepts no
   inbound connections and hosts nothing — verified 2027-01-01 —
   so ec2 cannot push into the vm at all; per-address approval
   gates first contact with each exact name/ip). the queue on
   ec2 is durable and events require acknowledgement: publish is
   the fast path, the queue is truth, an unacked event is
   redelivered on reconnect, and ack settles it — neither lost
   nor silently dropped. a watchdog keeps the subscriber alive
   and reinstalls it after vm replacement. lease settled (oz,
   2027-01-01): twice the unit's declared expected duration,
   subscriber heartbeat extends it while the run is alive,
   expiry redelivers. expiry is not failure — the original run
   may still complete and its receipt settles; duplicate
   receipts recorded and ignored (item 6). at-least-once
   delivery: units tolerate re-fire, exactly-once not claimed.
   payload trust and capability routing settled (oz,
   2027-01-01): dispatch payload references a registered unit
   with validated args, never arbitrary shell from the wire.
   a unit declares capability needs (agent judgment, muse data
   access, a specific host) and dispatch routes to whichever
   delegate currently advertises them; no advertiser is a
   blocked visible status under item 2. ec2-local vs vm-agent
   is not a hardcoded split, it falls out of capability: chat
   backup needs muse data access, only the vm advertises it,
   so ec2 schedules and triggers, vm performs. arbitrary payloads are not
   a dispatch mode; if ever needed, they become a registered
   unit of their own whose capability requirement is a trusted
   delegate — the trust requirement is declared and negotiated
   like any other, never implicit. for now: well-defined units
   only (oz, 2027-01-01). advertisement model (already settled
   dec 24, applied here not reopened): the delegate core is
   thin — relay, enumeration, capability query, ferrying bytes
   ignorant of consumer logic. what a local delegate-agent
   advertises is determined by extensions/adapters installed
   with it, vendored by the service that wants to delegate:
   kinesys on the lenovo vendors its extension, the local
   agent presents kinesys with the capabilities that install
   actually has (timing providers, license, cost), and
   consumers query for capability, not machine. a task-flow
   unit is then just another consumer: it declares the
   capability it needs and the graph dispatches to whichever
   delegate currently advertises it. dispatch shape (oz,
   2027-01-01): a local subscriber on the vm holds an outbound
   subscription to ec2; ec2 publishes due/ready events to that
   subscriber, which runs script-lane units locally; anything
   needing an agent goes through bidipoqo to wake one. publish
   rides the subscriber connection the vm opened — ec2 still
   never connects inbound. subscriber must self-heal after vm
   replacement (bacalima poller precedent: unit wiped, job
   queued safely on the box, watchdog reinstalled the poller).

## management surface

wired into infra, not a config directory nobody looks at (oz,
2027-01-01): units are explorable and manageable through casu —
list units with graph edges, last settlement, watermark,
blocked state and reason, lease/ack state, declared
capabilities required/advertised, retry and deadline
declarations; drill into a unit for run history and receipts;
add or define a new unit through the same surface, validated
at definition time (cycle, capability negotiation, payload
trust) before it can be scheduled. status output names source,
scope, and freshness, and distinguishes empty, unavailable,
and partial — a unit that cannot be reached is not a unit with
nothing to report.

## acceptance criteria

objective, checkable, each with its evidence. done means these
pass, not approval.

1. **graph loads and validates.** a unit file with `depends_on`
   naming a real unit loads; unknown name, self-dependency, and
   a two-unit cycle each produce a recorded load error naming
   the unit and the offending edge, and other units still fire
   on schedule. evidence: runner test suite output plus
   `casu tasks status` showing the error state.
2. **downstream fires on settlement, not on a clock.** with a
   synthetic root and downstream (script lane), settling the
   root's receipt fires the downstream within two ticks with no
   schedule on the downstream unit. evidence: both run records,
   downstream start time after root settle time, downstream
   receipt naming the root run id it consumed.
3. **no settlement, no fire.** downstream does not run while its
   dependency is pending, disabled, or missing, and status shows
   it blocked with the reason named. evidence: status output
   across at least three ticks with the dependency held pending,
   zero downstream run records in the window.
4. **failure behavior matches the settled rule.** upstream
   forced to reject; downstream blocks loudly by default (per-edge
   stale/skip only where declared), blocked status visible
   immediately, escalation ping at the item 2 deadline naming the
   upstream failure. evidence: forced-failure run records, status
   showing blocked reason, escalation record at deadline.
5. **freshness rule holds.** upstream settles twice before
   downstream can run; watermark edge runs once on newest with
   subsumption visible in receipt, per-settlement edge runs once
   per settlement in order. evidence: run records showing
   consumed sequence/manifest per run.
6. **proving edge end to end.** a real
   chat-backup settlement triggers the wiki candidates scan
   without its 13:52 clock; the scan decrypts that bundle,
   includes the last day of chats in candidate scanning,
   delivers to the wiki candidates chat, deletes plaintext, and
   its receipt names the manifest id consumed. evidence: backup
   manifest id, scan receipt naming the same id, candidate
   delivery in the wiki candidates chat, and no plaintext bundle
   left on vm or ec2 after the run (checked by path listing).
7. **budget honesty.** any agent run the graph triggers is
   counted the same way a scheduled agent run is, visible in
   status. evidence: status output for the proving edge showing
   the triggered run counted, not free.
8. **casu can answer for the graph.** a casu query returns the
   edges, each unit's last settlement, and what the scan last
   consumed, sourced from receipts rather than unit files alone.
   evidence: the query and its output, cross-checked against
   the run records on disk.
9. **existing units untouched.** the five current script units
   keep firing on their schedules with unchanged receipts
   through the change. evidence: `casu tasks status` before and
   after, same next-due cadence, no new failure streaks
   attributable to the graph layer.
10. **scheduler and queue honesty.** due events publish from the
    ec2 scheduler without tick quantization; an event taken by a
    subscriber that dies mid-run redelivers after lease expiry
    and is not lost; ack settles it exactly once in status.
    evidence: event/lease/ack records across a killed-subscriber
    test.
11. **management surface.** units, edges, settlements, blocked
    reasons, and declarations are explorable through casu, and a
    new unit defined through that surface is validated (cycle,
    capability, payload trust) before scheduling. evidence: casu
    query output plus a rejected invalid definition naming why.
12. **rollback is one move.** disabling the graph layer (or
    removing `depends_on` from the proving edge and re-enabling
    the scan's clock schedule) restores today's behavior with no
    unit left unable to fire. evidence: rollback performed in
    test, downstream fires on its restored schedule.

subjective residue, named as subjective: whether the candidate
quality from chat scanning is worth having, and whether the
graph feels legible when oz reads status. neither gates done;
both get an eyeball once the edge runs, and a bad read there is
a new spec question, not a failed criterion.

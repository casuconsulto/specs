# casu-deck — declared state machines

provenance: `spec-provenance/casu-deck-state-machines-provenance.md`.

status: spec seed, 2026-12-28. capture + evaluation
only; no build authorized by this document.
provenance: [provenance/casu-deck-state-machines.provenance.md](provenance/casu-deck-state-machines.provenance.md)

related: [la-logia.md](la-logia.md)
(sink, entry stream, replay),
[casu-deck-surfaces.md](casu-deck-surfaces.md)
(declared surfaces, tray allocator),
[casu-deck-supervisor.md](casu-deck-supervisor.md)
(desired state, lifecycle),
[casu-deck-core-extraction.md](casu-deck-core-extraction.md)
(la.broker capability matching),
[approval-card-identity.md](approval-card-identity.md)
(dedupe identity, consequence line).

## the seed

casu-deck keeps growing paired, hand-wired toggles:
daemon start/stop, shell start/stop, show/hide bar,
pin/unpin, play/pause, mute/unmute, enable/disable,
summon/dismiss, approve/deny. each pair re-derives
the same facts in a new place — what state are we
in, what is the one action worth offering now, what
is it called, is it checked, is it allowed, what
happens if it fires. the daemon toggle slice proved
the shape by hand: one entry, live title calculated
from current state, checked while online. this seed
generalizes that slice so the next pair is a
declaration, not a new seam.

law: a toggle is a state machine its owner declares.
the host calculates what to offer; it never
hardcodes a pair.

## model

an owner (module, shell, supervisor, daemon)
declares, at load/registration time:

```
StateMachine
  Id            "<owner>.<machine>"   shell.daemon
  States        named set, one marked initial,
                terminal states marked
  Current       probe or pushed value -> state id
                + observed-at + source
  Transitions[]
    Id          "<machine>.<verb>"    shell.daemon.start
    From        state set it may fire from
    To          target state (or "unknown until
                observed" for external effects)
    Label       verb phrase, lowercase
    Guard       optional probe: allowed / refused
                with named reason
    Action      command id to dispatch (existing
                command registry; no new dispatch)
    Consequence plain-words what-firing-does,
                approval-card wording rules apply
    Reversible  inverse transition id, if any
```

rules:

- **dynamically populated.** machines register and
  withdraw with their owner: module generation
  cutover swaps declarations atomically, drain
  withdraws, absence is a named state of the
  registry, never a stale entry. external owners
  (supervisor, daemon) publish the same shape over
  their existing channels; one registry, many
  publishers, la.broker matching rules for who may
  provide a machine id.
- **calculated transitions.** what a surface offers
  is derived, never stored: transitions whose
  `From` contains the current state, filtered by
  guard, rendered as one dynamic entry when exactly
  one is offered (the daemon-toggle shape), a
  submenu/list when several are, and a named dead
  entry when none are (state named, reason named —
  silence is a defect). label, checked, enabled,
  and consequence all calculate from the same
  derivation, so tray, bar menu, palette, and
  settings can never disagree about the verb.
- **current state is observed, not assumed.** firing
  a transition does not set state; the owner's next
  observation does. transitional states
  (starting, stopping, applying) are declared
  states with their own offered set — usually
  cancel or nothing, named. a transition whose
  target never observes within its declared budget
  surfaces as a named stuck finding, not a spinner
  forever.
- **provenance on every fact.** each declaration,
  observation, guard refusal, and firing carries
  declarer, generation, source channel, and
  timestamp. diagnostics renders the machine graph
  (states, edges, current, last firing, last
  refusal) the way la.broker renders capabilities;
  an unmet guard or stuck transition is a doctor
  finding. who said we are in this state is always
  answerable.
- **dispatch stays existing.** a transition fires a
  declared command through the command registry /
  broker; approval identity and consequence wording
  ride along unchanged. the machine layer decides
  what is offered, never how it executes.
- **unknown fails loud.** unknown state id, unknown
  transition, duplicate machine id, guard throwing,
  current-probe throwing: named refusal, entry
  collapses to named dead, log line. never a
  silently wrong verb.

## event sourcing: la.logia is the stream

machine facts are la.logia entries, and current
state is a projection folded from them — not a
second store beside the log. la.logia already is
the shape this needs: sink-assigned `seq` (total
order, producer clocks never order anything),
typed `kind` + freeform `fields`, correlation ids,
and broker-with-replay subscribe (`since_seq` +
filter, replay then tail, no gap). the machine
registry is one more consumer of that stream,
filtered to machine kinds.

entry kinds, fields minimal and named:

```
machine.declared    machine id, owner, generation,
                    states, transition ids/labels
                    (static part; probes/actions
                    stay code, surfaces precedent)
machine.observed    machine id, state id, source,
                    generation/boot fence (time is
                    envelope: ts + mono_ms, below)
machine.fired       machine id, transition id,
                    from-state, correlation id
machine.refused     guard/unknown/stuck refusal,
                    named reason, correlation id
machine.withdrawn   machine id, owner, generation
machine.snapshot    projection checkpoint: all
                    declarations + current states +
                    seq watermark (compaction, below)
```

rules:

- **projection is a pure fold.** registry +
  current states + last firing/refusal derive by
  replaying machine entries in `seq` order.
  restart replays instead of trusting a persisted
  hint: last observed state returns labeled with
  its age and source, first fresh observation
  overwrites. diagnostics graph, doctor findings,
  and surface derivation all read the same fold.
- **firing is intent, observation is fact.**
  `machine.fired` never advances current state in
  the fold; only `machine.observed` does. replay
  therefore cannot resurrect a state the owner
  never confirmed, and a fired transition with no
  following observation inside its budget folds
  into the stuck finding mechanically.
- **replay never acts.** the fold is derivation
  only; dispatch happens live through the command
  registry, once, at fire time. no entry kind in
  this set is an instruction to a replayer.
- **generation fences stale facts.** observations
  and declarations carry owner generation +
  boot id; the fold ignores (and counts) facts
  from a superseded generation, so a drained
  module's late spool cannot rewind its successor.
- **observations on change, not on poll.** owners
  emit `machine.observed` when state changes (and
  once at registration); probes answer surfaces
  without writing. same-state re-observation
  collapses at the producer. volume stays at
  human-toggle scale, not heartbeat scale.
- **sink down is stale, not wrong.** owners spool
  machine entries like any other; surfaces keep
  rendering the last fold, labeled stale by
  observation age, until replay catches up.
  silence holds last non-empty state.

### where la.logia is not yet an event store

evaluated against la-logia.md as built, four
existing behaviors break naive event sourcing,
and machine kinds must be exempt from each:

- **retention deletes history.** error/fatal pin
  longer, the rest expires. machine kinds pin
  until a `machine.snapshot` checkpoint covers
  them; only pre-watermark entries prune. without
  checkpoints the store grows at toggle scale —
  acceptable first, compaction is the follow-up,
  not a prerequisite.
- **collapse and drop.** progress spam collapses
  at ingest; debug/info is droppable under flood.
  machine kinds never collapse and never drop —
  warn-and-up treatment regardless of level, spool
  to disk. a dropped observation is a wrong verb
  on every surface.
- **never-reject ingest.** the sink coerces and
  truncates rather than refusing. fine at ingest;
  the fold is the strict layer — a malformed
  machine entry refuses by name in diagnostics
  and does not move state. producer-side schema
  is fixed by this spec, fields are small enough
  that truncation never legitimately applies.
- **late and emergency ingest.** fatal-path and
  spool entries arrive after the fact, out of
  producer order. `seq` orders ingest, generation
  fences order truth; a late observation from a
  dead generation is evidence in the viewer and
  a no-op in the fold.

boundary, same as the seed's: this event-sources
the machine layer only — declarations,
observations, firings. domain state (player queue,
pet, irc buffers) is not rebuilt from the log;
la.logia's own rule stands, objects are evidence,
routinely queried data promotes to a typed table
owned by its module. the fold answers "what state
are we in and what may we offer", nothing more.

verdict: fold it in. replay was already the
subscription shape, the derivation was already
pure, and persistence-across-restart (open below)
stops being a design question. the cost is one
pinned entry class in the sink and producer
discipline on change-only observations. the win
is that "who said we are in this state, when, and
what fired before it" is a viewer filter, and the
whole registry is testable by replaying a recorded
stream into the fold.

## time in the envelope: deltas, not just stamps

the fold needs durations, not just order: dwell in
a state, fired-to-observed latency, stuck budgets,
observation age, stale labels. today the la.logia
envelope carries two wall stamps — producer `ts`,
sink `ts_ingest`, millisecond strings — and wall
clocks are the wrong tool for every one of those:
producers skew against each other, the wall jumps
(ntp, manual set, resume), and a duration computed
across a jump is fiction with a sign. `seq` already
settled ordering; time needs the same treatment.

envelope addition, machine kinds first:

```
mono_ms     producer monotonic milliseconds since
            its boot_id started; never decreases
            within a boot, resets only with boot_id
dt_ms       mono_ms minus the previous entry's
            mono_ms from the same source+boot,
            producer-computed; absent on a boot's
            first entry
mono_clock  suspend-inclusive | suspend-exclusive,
            declared once per source+boot (on
            machine.declared / first entry), not
            per entry
```

`ts` and `ts_ingest` stay. wall time is for humans
(viewer rows, "observed 14:02") and for the one
duration mono cannot give: age across a restart.
everything else derives:

- **durations from mono, never wall.** dwell,
  latency, and stuck budgets compute from
  `mono_ms` differences inside one boot. a wall
  jump mid-transition changes no budget and no
  verb; a negative or absurd wall delta is a
  named clock finding in diagnostics, not a
  state fact.
- **age is labeled by its clock.** within the
  observing boot, age is mono-exact. after a
  restart, last-observed age falls back to wall
  (`ts_ingest` to now) and renders approximate —
  "observed ~3h ago, before restart" — until a
  fresh observation replaces it. stale labels
  never present wall-derived age as exact.
- **ingest lag is derived, not stored.**
  `ts_ingest - ts` at fold/viewer time; negative
  lag means producer clock ahead of sink, named
  as skew, clamped for display, never ordered on.
  spool delay (sink down, late ingest) shows up
  here and in `seq` position, which is where the
  event-sourcing rules already put it.
- **dt_ms is a checksum and a pace, not the
  authority.** the fold reads `mono_ms` stamps
  directly; it never sums `dt_ms`, because
  non-machine entries may collapse or drop and a
  summed delta would silently shrink. where
  `dt_ms` and the mono difference disagree, the
  gap names dropped/collapsed entries between
  the two stamps. for replay, `dt_ms` is the
  recorded pace: a recorded stream replays at
  1x, scaled, or instant, and the fold result is
  identical at every pace — pacing is a viewer
  and test concern, derivation stays pure.
- **boot boundary breaks mono, by name.** no
  `dt_ms` across boot_ids, no mono duration
  spanning a restart; cross-boot durations use
  wall and carry the approximate label. the
  generation fence already decides which facts
  count; the boot fence decides which durations
  are exact.
- **sleep is a declared clock property, not a
  surprise.** suspend-inclusive mono makes a
  laptop asleep overnight look like a transition
  stuck for eight hours; suspend-exclusive makes
  it look instantaneous. neither is wrong, mixing
  them unnamed is. producers declare which clock
  they stamp; the fold treats a mono gap spanning
  a known suspend as unknown-duration for stuck
  purposes — budget pauses, state does not move,
  finding names the suspend instead of the owner.
- **bad time never kills a state fact.** mono
  regression within a boot, negative `dt_ms`, or
  missing stamps on a machine entry: entry still
  ingests (never-reject stands), observation
  still folds in `seq` order, durations derived
  from that stamp mark untrusted and the defect
  names itself in diagnostics. a broken clock
  must not resurrect a wrong verb.
- **snapshot carries both watermarks.**
  `machine.snapshot` checkpoints `seq`, wall
  time, and per-source mono high-water, so dwell
  and stuck budgets survive compaction instead
  of restarting at the checkpoint.

where it lives: la.logia's promotion rule already
answers this — a field everyone queries joins the
envelope at the next `v`. machine producers stamp
`mono_ms`/`dt_ms` in `fields` under envelope v1
(fold requires them on machine kinds, refuses
durations — not state — without them), and the
pair promotes into the reserved envelope at v2
for every kind, because replay pacing and gap
detection are stream properties, not machine
properties. `machine.observed` drops its own
observed-at field in the process: envelope `ts`
plus `mono_ms` is the observation time, stated
once.

verdict: fold it in. the seed was already spending
durations it could not honestly compute — stuck
budgets, stale-by-age, freshness — off wall stamps
from skewed producers. mono + delta in the
envelope makes each of those exact within a boot,
approximate-and-labeled across one, and replay
pace a property of the recording instead of the
replayer.

## evaluation against what exists

- **daemon toggle (built, worktree):** `LiveTitle`
  + `IsChecked` probes on `SurfaceDescriptor`,
  label logic in `TrayMenuAllocator`. works, and is
  exactly one hand-rolled instance: state lives in
  a status poll, the pair is implicit in label
  text, no transitional state, no provenance. under
  this seed it becomes `shell.daemon` with states
  offline/starting/online/stopping and the probes
  retire.
- **supervisor desired-state:** already a machine
  (running/stopped desired, adoption, crash cap,
  degraded named in tray) but private to the
  supervisor; its tray entries are the calculated
  view of it. publishing it makes shell/supervisor
  tray agreement structural instead of mirrored.
- **module dependencies (contract v16):** dependency
  lifecycle (starting/running/stopped/failed,
  restart policy, clean-exit reconciliation) is a
  machine per dependency; today its state surfaces
  only in diagnostics. declared, it feeds tray,
  palette, and doctor from one derivation.
- **la.broker matching:** provides/needs/wants with
  matched/changed/withdrawn deliveries is a machine
  per need. the broker graph view and the machine
  graph view are the same renderer over two
  registries; do not build two.
- **approval cards:** pending/asked-again/resolved/
  expired with dedupe identity is a machine whose
  transitions are yes/no/other; consequence line
  already follows the wording rule this seed
  inherits.
- **module generations:** stage/initialize/cutover/
  drain is the host's own machine; declaring it
  gives the stuck-handoff class (restart-finish-
  update sitting inert) a named state and budget
  instead of a tray label that lies by omission.
- **player transport, la.lay summon, pet acts:**
  play/pause and summon/dismiss are two-state
  machines; pet acts are a larger graph already
  declared as data. transport and lay are cheap
  early adopters; pet stays its own domain, only
  its offered-transition view would calculate.

verdict: the pattern is already load-bearing in at
least six places, each with private state and
private rendering. the seed's value is one
declaration shape + one derivation, not new
behavior. risk is scope creep into a workflow
engine; the boundary is: machines describe offered
transitions for surfaces and diagnostics, they do
not orchestrate multi-step work.

## relay playbook

for any lane adopting this seed:

1. name the machine and its owner; if two owners
   could declare it, la.broker provides/needs
   decides, never both.
2. write states from observation, including
   transitional and failed states; if a state
   cannot be observed, it is not a state, it is a
   hope — name the probe that will observe it.
3. transitions dispatch existing commands only;
   new execution paths are a separate spec.
4. render through the calculated derivation on
   every surface that offers it; deleting the old
   hand-wired pair is part of the same feature set.
5. emit `machine.observed` on change and once at
   registration, never per probe; the fold is the
   only current-state store, no private cache that
   can disagree with replay.
6. acceptance: flip the underlying thing outside
   the deck (kill the daemon, drain the module)
   and watch every surface's offered verb follow
   without a restart; guard refusal and stuck
   transition both name themselves in diagnostics;
   restart the shell and watch the same verbs
   return from replay, labeled by observation age
   until fresh observations land. stamp mono/dt on
   every machine entry; move the wall clock
   mid-transition and sleep the machine through a
   budget — neither may move a verb, expire a
   budget early, or label wall age exact.

suggested order if built: registry + derivation +
fold pure in core with tests (recorded-stream
replay as the test fixture, dt pace scaled to
instant), machine entry kinds pinned in the sink
with mono/dt stamped in fields under envelope v1,
daemon machine first
(retires `LiveTitle`), supervisor desired-state
second, dependencies third, snapshot compaction
only when store growth says so. contract bump once,
manifest mirror for static part (id, states,
transition ids/labels) so absent owners still name
their machines, probes/actions code-only — the
surfaces precedent.

## open

- pushed current-state vs probe-on-open: tray opens
  can probe; bar chips need push. probably both,
  observation timestamp decides freshness, stale
  renders named-stale.
- multi-transition rendering: submenu vs expanded
  entries in tray; palette always lists each
  offered transition as its own command row.
- whether settings rows (enum/bool) calculate from
  machines or stay rows; bool settings are two-state
  machines wearing a checkbox, but folding them in
  may be scope creep — decide with data.
- snapshot checkpoint cadence and who writes it
  (sink on a size/age budget vs registry on
  shutdown); until it exists machine entries pin
  indefinitely, which is fine at toggle scale and
  wrong at dependency-flap scale — measure first.
- mono clock default: suspend-inclusive or
  exclusive per platform clock available to shell
  (wpf), daemon/supervisor (go), and sidecars;
  declaration makes mixing survivable, one
  default makes it rare. pick with the first
  producer, record in la-logia.md.
- whether `dt_ms` scope is per source+boot across
  all kinds (stream pace, gap detection) or
  machine kinds only (smaller, loses both);
  lean all-kinds at envelope v2, machine-only
  fields under v1 either way.

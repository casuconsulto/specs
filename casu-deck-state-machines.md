# casu-deck — declared state machines

status: spec seed, 2026-12-28. capture + evaluation
only; no build authorized by this document.
provenance: [provenance/casu-deck-state-machines.provenance.md](provenance/casu-deck-state-machines.provenance.md)

related: [casu-deck-surfaces.md](casu-deck-surfaces.md)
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
5. acceptance: flip the underlying thing outside
   the deck (kill the daemon, drain the module)
   and watch every surface's offered verb follow
   without a restart; guard refusal and stuck
   transition both name themselves in diagnostics.

suggested order if built: registry + derivation
pure in core with tests, daemon machine first
(retires `LiveTitle`), supervisor desired-state
second, dependencies third. contract bump once,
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
- persistence: last observed state across restart
  as a hint, never as truth; first observation
  overwrites.

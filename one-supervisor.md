# one supervisor — manifest units, scheduler-driven

provenance: `provenance/one-supervisor.provenance.md`.

status: spec draft 2027-01-01. no build authorized by this draft;
open forks in §14 are oz calls before a build slice is formalized.
language for any build: javascript.

## idea in one paragraph

there is one watchdog/installer system per host. everything that
needs to be ensured, guarded, or made durable is a declared unit in
one manifest, not its own installer script, timer, or supervisor.
a scheduler tick drives reconciliation: read manifest, observe
actual state, diff, converge, report. install is adding a unit to
the manifest; uninstall is removing it; audit is manifest versus
reality. the supervisor is dumb — it knows unit types, health
checks, restart budgets, and convergence — and knows nothing about
what any unit means. unit semantics live in the unit declaration.

## why: the state this replaces

audit 2027-01-01 counted 17 distinct installer/watchdog/supervisor
systems by mechanism-owner: 10 vm-side, 5 ec2/box-side, 2 cross-host,
10 of them install.sh-shaped. only systemd timers and the deploy
driver install more than one thing; the rest are bespoke, each with
its own survival story or none.

named soft spots the audit found, which this spec must close:

- task-flows subscriber, task-flows dispatcher, and payload-server
  run detached (ppid 1) on the vm because the vm has no systemd user
  bus; their watchdog timers never fire, so crash or vm replacement
  is silent death. payload-server already died silently twice.
- casu-shell-ensure's timer layer last ran failed (exit 1) with no
  convergence loop noticing.
- the observer stack (delegate, audit, doctor) reports drift; none
  of it fixes anything. observation without convergence is a
  dashboard over rot.

## design invariants

1. **one supervisor per host.** no second watchdog, installer, or
   reconciler for the same host. a thing that needs guarding becomes
   a unit; a mechanism that guards things becomes an adapter (§9),
   never a parallel system.
2. **desired state is declared, level-triggered.** the manifest says
   what should exist. every tick reconciles from observed state;
   startup is the first tick, not a special case. vm replacement,
   crashed unit, cold boot, and forgotten re-arm are the same event:
   observed differs from desired, converge.
3. **scheduler-driven.** the supervisor does not own a private
   polling loop with its own cadence politics. the local scheduler
   ticks it; tick interval is scheduler configuration, visible in
   one place with every other recurring job. missed ticks are
   visible as freshness age in status output (§12), never silent.
4. **dumb core, declared units.** the reconciler knows five unit
   types (§5) and generic health/budget machinery. it never learns
   what a unit is for. domain logic in the core is a defect.
5. **convergence is bounded and loud.** restart budget with backoff;
   budget exhaustion alerts once, deduped, and stops restarting.
   silent retry forever and silent death are both forbidden states.
6. **manifest is the install surface.** no install.sh per thing.
   adding, removing, or changing a guarded thing is a manifest edit
   in version control, reviewed as a diff, converged by the next
   tick. the one irreducible exception is the vm survival installer
   (§9.1), which installs the supervisor itself and nothing else.
7. **status exposes its own evidence.** every status answer carries
   source, scope, freshness, drift, and unknowns (§12). a green
   summary over unobserved units is a defect, not a rounding choice.

## terms (glossed once)

- **supervisor**: the one reconciler per host. reads the manifest,
  observes, converges, reports. stateless between ticks except its
  convergence ledger (§8).
- **manifest**: versioned declaration of units for one host.
  canonical copy in git; live copy converged from it. manifest
  version/hash is reported in every status answer.
- **unit**: one guarded thing: a process, timer, file, service, or
  handler (§5). units are data, not code.
- **adapter**: host mechanism that realizes units — vm adapter,
  ec2/systemd adapter (§9). same manifest shape, different adapter;
  the manifest does not care how convergence happens underneath.
- **tick**: one scheduler-driven reconcile pass. idempotent: a tick
  over converged state does nothing and says so.
- **drift**: observed state differing from declared state, per unit,
  named by kind (missing, dead, stale, wrong-version, wrong-mode,
  unhealthy, unknown).
- **convergence ledger**: append-only record of what ticks observed
  and did — restarts, installs, removals, budget exhaustion — so
  "what did the watchdog do while nobody watched" is a query, not
  archaeology.

## manifest and unit schema

one manifest per host. top level:

```json
{
  "manifest_version": 1,
  "host": "vm",
  "adapter": "vm",
  "units": [ ]
}
```

every unit, regardless of type:

```json
{
  "id": "payload-server",
  "type": "process",
  "enabled": true,
  "desired": "running",
  "health": { "kind": "http", "url": "http://127.0.0.1:8765/health",
              "timeout_ms": 2000 },
  "restart": { "budget": 5, "window_s": 600,
               "backoff": "exponential", "backoff_base_s": 5,
               "backoff_cap_s": 300 },
  "alert": { "on_budget_exhausted": true, "channel": "ntfy:doctor-red" },
  "owner": "bidipoqo",
  "notes": "free text, never parsed"
}
```

field rules:

- `id` unique per manifest, stable across edits; renaming an id is
  remove-plus-add and converges as such.
- `desired` is one of `running`, `present`, `absent`, `disabled`.
  `absent` is how uninstall converges (§7) — removal is declared,
  not just deleted from the file, until convergence is observed.
- `health` optional per type; a unit with no health check is
  reported `health: unobserved`, never assumed healthy.
- `restart` defaults exist (§8) but are declared per unit when they
  differ; invented caps are labeled inference in provenance, never
  presented as ratified numbers.
- `owner` names the lane/chat responsible for the unit, so alerts
  route to someone, not to the void.
- unknown fields are refused by name at manifest load; a manifest
  that fails validation converges nothing and reports the refusal.
  partial convergence from a malformed manifest is forbidden.

### unit types

**process** — a long-running program the supervisor starts and keeps
alive. declares `command` (argv array, never shell string), `cwd`,
`env_file` (path only, values never in manifest), `pid_file` or
identity match rule, optional `log_file`. identity is pid plus
command match; a pidfile pointing at a stranger's process is drift
kind `wrong-identity`, never killed on suspicion.

**timer** — a recurring job. declares `schedule` (interval or cron
shape the scheduler adapter understands), `command` argv, `timeout_s`,
`missed` policy (`run-once-on-recovery` or `skip`). the supervisor
ensures the schedule exists in the scheduler; the scheduler fires
it. timer units are how existing cron/timer sprawl folds in.

**file** — a file or directory that must exist with declared shape:
`path`, `kind` (`file`|`dir`|`symlink`), `mode`, `owner`, optional
`source` (repo path to converge content from) and `checksum`.
content convergence only from a declared source; the supervisor
never invents file contents. mode/owner drift is reported and,
where the adapter can, fixed.

**service** — a systemd service on hosts that have systemd (§9.2).
declares `unit_name`, desired state, and the generated-unit inputs
(exec argv, working directory, environment file, user). the adapter
generates the systemd unit from the manifest; hand-edited generated
units are drift.

**handler** — a standing handler in the bidipoqo sense: watcher
process plus spool/backlog health plus handler chat routing (§10).
declares watcher command, spool dirs, origins, backlog age limits,
kill switch, restart budget. this type exists so the existing
handler registry absorbs into the manifest without losing its
semantics.

types are a closed core set. a new type is a spec amendment, not a
manifest invention; namespaced extension types may be proposed the
same way component roles are, with promotion on second consumer.

## reconciliation semantics

each tick, in order:

1. load and validate manifest; refusal stops the tick, loudly.
2. observe every enabled unit through the adapter: existence,
   identity, health, freshness of last observation.
3. diff observed against desired; classify drift per unit.
4. converge drift within budget: start, restart, install, remove,
   fix mode, regenerate unit — adapter operations only.
5. record observations and actions in the convergence ledger.
6. emit status snapshot (§12) with freshness timestamp.

rules:

- **level-triggered, always.** no edge assumptions: a tick never
  requires knowing what happened since the last tick. ledger is
  evidence, not input.
- **idempotent ticks.** converged state plus a tick equals no
  actions and a status saying so.
- **one unit's failure does not block others.** convergence is
  per-unit; a crash-looping unit burns its own budget, not the tick.
- **unknown is a state, not a pass.** a unit that cannot be observed
  (adapter error, timeout, permission) reports `unknown` with the
  reason; unknown units are never counted as converged.
- **kill switches win.** a unit with an engaged kill switch (file
  flag or manifest `enabled: false`) is observed and reported, never
  restarted. kill switch state appears in status.
- **no surprise kills.** the supervisor stops only processes it
  started or that match declared identity exactly. identity
  mismatch is reported, left alone.

## install and uninstall as manifest edits

- **install**: add unit to manifest, commit, tick converges it into
  existence (process started, timer registered, file placed, service
  generated and enabled). no separate installer run, no paste.
- **uninstall**: set `desired: absent`, commit, tick converges
  removal (stop, deregister, delete generated unit; files removed
  only where the unit declared ownership of the path). once status
  shows absent-converged, the unit may be deleted from the manifest.
  deleting a unit from the manifest without an absent phase is
  refused by manifest lint for process/service/handler types —
  orphaned running things are how the current sprawl happened.
- **change**: edit declaration; tick converges the delta (restart on
  command/env change, regenerate on service input change). what
  counts as restart-worthy change is declared per type in the
  adapter, reported in the ledger.
- manifest edits are ordinary git diffs. review surface is the diff;
  convergence proof is status plus ledger after the tick.

## health, restart budget, backoff, alert

- health check kinds: `process-alive` (identity match), `http`
  (status class + timeout), `tcp` (connect), `file-fresh` (mtime
  age bound), `heartbeat` (unit writes timestamp; age bound),
  `spool-age` (handler backlog, §10), `command` (argv probe, exit
  code, timeout, output captured capped). closed set, same
  amendment rule as unit types.
- unhealthy is drift; convergence for process/handler/service is
  restart within budget. health check failure alone never kills
  without the restart path — one mechanism, one ledger trail.
- restart budget: max restarts per window, exponential backoff with
  cap, budget state persisted in the ledger so supervisor restart
  does not reset a crash loop's allowance.
- budget exhaustion: stop restarting, mark unit `failed-budget`,
  alert once per exhaustion episode (deduped), route by `owner`.
  recovery is manifest edit, kill-switch cycle, or explicit
  `casu supervisor reset <unit>` — never silent auto-forgiveness.
- alerts go through existing channels (ntfy topics, handler chat,
  doctor) declared per unit; the supervisor invents no new alert
  surface. alert payload is operational labels only — unit id, drift
  kind, budget state — never unit payload content.

## adapters

### vm adapter

the vm has no systemd user bus and accepts no inbound connections;
processes it guards run detached. the adapter:

- starts processes detached with pidfile + identity record in a
  supervisor state dir; observes by pid/identity/health probe.
- registers timer units with the local scheduler; scheduler ticks
  the supervisor itself the same way — the supervisor is a timer
  unit in its own manifest, declared like everything else.
- **the one irreducible survival installer**: something must install
  the supervisor + its scheduler entry after vm replacement, before
  any manifest can converge. that installer is tiny, boring, and
  installs exactly two things: supervisor code and its tick entry.
  it guards nothing else, ever. if it grows a second responsibility,
  that responsibility is a unit. vm replacement recovery is:
  run survival installer, first tick converges the manifest.
  whether the survival installer can itself be reduced (image-baked,
  scheduler-native) is an open fork (§14), but the shape — one
  installer, supervisor only — is the invariant.
- detached-process units (task-flows subscriber/dispatcher,
  payload-server) become process units with health checks; silent
  death becomes drift, restart, or budget-exhausted alert.

### ec2 / systemd adapter

ec2 has systemd; the supervisor does not replace it. the adapter:

- generates systemd units from service/process/timer declarations:
  `User=casu`, working directory and environment file under
  `/srv/casu/<service>/` (app/config/secrets/state layout from the
  users + /srv migration), restart policy mapped from budget/backoff
  where systemd expresses it, supervisor ledger covering the rest.
- observes via systemctl state + health probes; hand-edited generated
  units, wrong user, wrong paths are drift kinds, reported with
  diff summary.
- convergence is regenerate + daemon-reload + restart/enable as
  needed, per unit, rollback by manifest revert + tick.
- services not yet migrated to /srv/casu + casu user are declared
  with their current paths/user as observed-truth units first
  (observe-only mode, §11), then migrated by manifest edit. the
  manifest never lies about where things are to look tidier.

### cross-host

cross-host systems (2 in the audit) declare units on each host they
touch plus a named dependency; no host's supervisor reaches into
another host. cross-host health is observed through existing
surfaces (delegate list, doctor, egress-routed probes) and reported
as unknown when the route is down — never converged remotely.
remote convergence waits for the delegate event-queue design;
this spec does not invent a second remote mechanism.

## handler registry absorption

the bidipoqo handler reconciler is the proven special case:
registry-declared handlers, level-triggered passes, watcher
identity checks, restart budget, deduped alert. absorption path:

1. handler units enter the vm manifest mirroring handlers.json
   (bidipoqo, bownser-mention, pair-terminal) in observe-only mode;
   status diffs manifest view against reconciler view until they
   agree for a declared soak period.
2. convergence flips: supervisor owns watcher restart/budget;
   handler reconciler keeps spool routing, claim, delivery — the
   semantics that are actually handler-shaped. spool-age health
   stays a health kind, computed the same way (in-queue age +
   waiting-on-needs age, never raw spool age).
3. handlers.json becomes generated from the manifest or retired;
   one declaration surface remains. kill switches, locality
   (pair-terminal lenovo unreachable-is-normal), and restart budgets
   carry over unchanged — absorption must not weaken proven
   behavior, and the kill-test/crash-loop proofs rerun against the
   supervisor path before the old path is removed.

until step 3 completes, handler reconciler remains authoritative
for handlers; the supervisor never double-restarts a watcher.
double-convergence is the named failure mode of the whole
absorption, guarded by observe-only first.

## migration sequence from the 17

ordered by live risk, each step manifest-first, observe-only before
converging, rollback by manifest revert:

1. **detached three** (payload-server, task-flows subscriber,
   task-flows dispatcher) as vm process units with health checks.
   closes the silent-death class first. proof: kill each, tick
   restarts within budget; crash-loop one, budget exhausts, one
   alert, no further restarts.
2. **casu-shell-ensure** and other vm timer/installer mechanisms as
   timer/file units; their bespoke timers deregister as units
   converge. failed-timer state becomes visible drift.
3. **handler absorption** per §10, soak-gated.
4. **remaining vm install.sh-shaped systems** (rest of the 10):
   each becomes units or is retired by name in the manifest commit
   that replaces it. no mechanism disappears without a manifest
   line saying what replaced it.
5. **ec2 services** (5 box-side systems) as service units,
   observe-only against current paths/user, converging as the
   users + /srv migration moves each service; manifest edit and
   service migration are the same commit where possible.
6. **cross-host pair** declared per §9.3, observe-only until
   delegate queue exists.
7. **retirement sweep**: every one of the 17 audit entries mapped
   to unit(s), adapter, or named retirement in a migration ledger;
   unmapped entries block declaring migration done.

migration is done when the audit rerun finds one supervisor per
host, units in manifests, and the survival installer as the only
install.sh-shaped thing left on the vm.

## status output shape: `casu supervisor status`

one verb, human table default, `--json` same content structured.
every answer exposes:

- **source**: host, adapter, manifest path + version/hash, ledger
  location, supervisor version.
- **scope**: units declared, enabled, disabled, absent-pending;
  observe-only versus converging counts. scope never silently
  narrows: filtered views name the filter.
- **freshness**: last tick time, tick age, scheduler next tick if
  known; stale tick is a headline state, not a footnote.
- **per unit**: id, type, desired, observed, drift kind or
  converged, health state or unobserved, budget remaining,
  last action + time, kill-switch state, owner.
- **drift summary**: counts by drift kind; empty drift and
  unobserved units are different lines, always.
- **unknowns**: units not observed and why; adapter errors; manifest
  validation warnings. unknown section is present even when empty,
  saying so.
- **drill-down**: `casu supervisor status <unit>` shows ledger
  history for that unit; `casu supervisor ledger [--unit id]`
  shows convergence actions. summary never replaces evidence.

companion verbs: `casu supervisor tick` (run one pass now),
`casu supervisor reset <unit>` (budget reset, ledger-recorded),
`casu supervisor manifest check` (validate without converging).
no verb edits the manifest; manifest edits are git.

## acceptance criteria

objective, checkable, evidence required; done means these pass, not
approval. per build slice, the relevant subset gates:

1. manifest validation refuses unknown fields/types/health kinds by
   name; malformed manifest converges nothing (test fixture).
2. tick idempotence: two consecutive ticks over converged fixture
   state; second tick records zero actions.
3. kill proof: each detached-three unit killed; next tick restarts
   it, identity verified, ledger entry present, status converged.
4. crash-loop proof: unit exiting immediately exhausts budget,
   exactly one alert emitted, no restarts after exhaustion until
   reset; reset recorded in ledger.
5. unknown honesty: unit made unobservable (probe target removed);
   status reports unknown with reason, counts it outside converged.
6. uninstall convergence: unit set absent; tick removes it;
   manifest lint refuses deleting process/service/handler unit
   without absent phase.
7. scheduler drive: ticks fire from scheduler entry only; disabling
   the entry makes status freshness age grow and headline stale.
8. vm replacement drill: fresh state dir + survival installer +
   manifest; first tick converges all vm units or names failures.
9. ec2 generation: service unit generates systemd unit with
   User=casu and /srv/casu paths; hand-edit detected as drift;
   revert + tick restores.
10. handler absorption: observe-only soak diff empty for declared
    period; kill-test and crash-loop proofs pass on supervisor
    path; no double-restart observed in ledger during flip.
11. status shape: output contains source, scope, freshness, drift,
    unknowns sections in both human and json forms (fixture test).
12. migration ledger: all 17 audit entries mapped to units/adapter/
    retirement; audit rerun counts one supervisor per host.

criteria needing device/eyeball checks name them as owed; none are
claimed from fixtures.

## open forks for oz

1. scheduler identity on vm: which local scheduler ticks the
   supervisor, and what guarantees that scheduler itself — the
   recursion bottom. candidates named in provenance.
2. survival installer reduction: tiny script as specified, or
   image/scheduler-native route if one exists.
3. manifest location and review: one manifest per host in which
   repo, and whether manifest edits need any gate beyond git diff.
4. default restart budget/backoff numbers and tick interval —
   declared defaults are inference until ratified.
5. alert routing defaults per owner when unit declares none.
6. observe-only soak period length for handler absorption and ec2
   services.
7. whether timer units replace all existing cron/timer entries or
   only supervisor-adjacent ones in slice 1.
8. cross-host dependency declaration shape, or defer until delegate
   event queue is spec'd.

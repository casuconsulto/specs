# one supervisor provenance

twin of `one-supervisor.md`. body states the current rule;
decisions, dates, and inference labels live here.

## decisions (oz, 2027-01-01)

- 19:46 cst, ios programmable surface chat: oz suggested that if
  there are a lot of watchdog/installer things, it should be one
  watchdog or installer, and the things needing to be ensured,
  guarded, or made durable are specific units within that system,
  kind of like the scheduler system; the scheduling system could
  be the thing that does the watchdog work, at least the local
  instance. paraphrased; spec body carries no verbatim discourse.
- 19:48 cst: oz picked "spec one supervisor: manifest units,
  scheduler-driven" from options. spec only, no build call.
- same evening context shaping the spec: users + /srv migration
  picked 19:44 cst (casu service user, tacitus work account,
  /srv/casu layout, ntfy proof first) — ec2 adapter assumes that
  layout; delegate event-queue design discussed 19:42–19:45 cst
  (transport-agnostic queue, vm initiates persistent connection,
  server pushes back) — cross-host convergence deliberately waits
  for it rather than inventing a second remote mechanism.

## evidence base

- installer/watchdog audit 2027-01-01 (bidipoqo chat, oz-asked):
  17 distinct systems by mechanism-owner, 10 vm / 5 ec2 / 2
  cross-host, 10 install.sh-shaped; only systemd-timers and deploy
  driver install more than one thing. detached task-flows
  subscriber/dispatcher + payload-server silent-death (vm no
  systemd user bus, watchdog timers never fire, payload-server died
  silently twice); casu-shell-ensure timer last ran failed exit 1;
  observer stack delegate+audit+doctor fixes nothing. consolidation
  options offered there (fold into handler reconciler / one vm
  supervisor / leave it / all), no pick recorded in that chat; the
  pick landed in ios chat 19:48 cst as spec-first.
- handler reconciler: bidipoqo-handler-reconciliation spec
  2026-12-14, phase 0 live same day (kill proof SIGKILL restart
  1.87s, crash-loop budget one alert), phase 2 per-handler spool
  dirs 2026-12-28. registry handlers.json: bidipoqo,
  bownser-mention, pair-terminal. payload-server fold into handler
  registry proposed 2026-12-29 after second silent death, awaiting
  oz call — this spec supersedes that proposal's shape: payload
  server becomes a process unit, handler registry absorbs as
  handler units; neither stretches the other's semantics.
- ec2 layout audit 2027-01-01 evening: /srv 21 entries,
  /home/ubuntu 78 (~60 service dirs), 75 systemd services sampled
  units working-dir/env in home, deploy-token txt mode 664.
  proposed /srv/casu/<service>/{app,config,secrets,state} scheme
  and user model (casu nologin service user, tacitus work account,
  ubuntu break-glass) presented to oz; users + /srv picked as
  first migration. ec2 adapter in spec assumes that outcome;
  observe-only mode covers services not yet migrated.

## tacitus inference, unratified

- five unit types (process/timer/file/service/handler) and closed
  health-kind set; extension-by-amendment rule borrowed from
  component registry role taxonomy.
- manifest schema field names, desired-state vocabulary
  (running/present/absent/disabled), absent-phase uninstall rule
  and manifest lint refusing orphan deletion.
- restart budget example numbers (5 per 600s, backoff base 5s cap
  300s) echo handler reconciler's proven budget; not oz-ratified
  as supervisor defaults. fork 4.
- convergence ledger, status verb shape, companion verbs
  (tick/reset/manifest check).
- migration ordering (detached three first) and observe-only soak
  mechanism; soak length is fork 6.
- survival installer as the one irreducible vm installer;
  reduction routes are fork 2. scheduler identity/recursion
  bottom is fork 1 — candidates: existing local scheduler/cron
  surface, casu scheduler if/when it exists, hook-driven tick.
  none verified as guaranteeing itself; spec names the recursion
  instead of hiding it.
- alert channel examples (ntfy doctor-red) reuse existing topics;
  default routing is fork 5.

## not decided, not implied

- no build authorized. formalized spec normally means build; this
  draft has open forks (§14 of body) that are oz calls first.
- no change to handler reconciler behavior until absorption steps
  run with soak evidence.
- no remote/cross-host convergence mechanism; delegate queue lane
  owns that design.
- ec2 service migration itself is the users + /srv lane, running
  separately; this spec only declares how supervisor units track it.

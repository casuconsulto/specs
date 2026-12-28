# casu-deck supervisor + daemon modules

provenance: `spec-provenance/casu-deck-supervisor-provenance.md`.

status: spec, 2026-12-26. slice 1 (lifecycle + tray
core only, per evaluation) built 2026-12-27; cutover
flipped on device 2026-12-28. tray rule amended same
day after the flip ate the declared tray: the shell
keeps its tray always (declared items, badge, styling,
icon); the supervisor tray is rescue-only, visible
while the shell is not running or does not report
`tray_present` in its heartbeat, hidden while the
shell runs with its tray. supervisor menu owner-drawn
to the shell tray palette; icon extracted from
casu-deck-shell.exe (casu-deck.exe is the icon-less
bootstrapper). discussion converged
in the la.logia chat; oz approved capturing it in spec
form. build sequencing is oz's call. evaluated
2026-12-27 against casu-deck main `5e40d38` (la.logia
slices 1-4 + sqlite store landed since capture; the
sink runs in-process in the daemon, tier 1 de facto,
without manifest or registry yet).

provenance: [provenance/casu-deck-supervisor.provenance.md](provenance/casu-deck-supervisor.provenance.md)

related: [la-logia.md](la-logia.md) (first consumer),
[hot-swap.md](hot-swap.md), [module-feed.md](module-feed.md).

## the layer

casu-deck is a supervisor process. it maintains the
daemons, ensures the shell runs, and facilitates
reloading where reloading needs to be done. the shell is
responsible for its own logic; when the shell (or a
module in it) needs a sidecar dependency — another
daemon, a brain — it calls the supervisor to get that
working instead of spawning anything itself.

today the fragmented supervisors are: the shell
spawns the daemon and kill-escalates a wedged one
(DaemonService, respawn backoff); the daemon watchdog
relaunches the shell (it runs in the inline daemon or
the brain generation, not the holder); the holder
supervises daemon brain generations and handoff only
when `holder_enabled` + `holder_process_split` are on
(both default off in the shipped ini; the holder is a
mode of casu-daemon.exe, not its own binary); the
shell host supervises module dependencies (contract
v16); the bootstrapper casu-deck.exe parents the shell
and propagates its exit code; the staged updater
(shell exe `--apply-update`) owns whole-zip apply.
this spec unifies them into one dumb process: the
holder, generalized.

## dumb is the requirement

the supervisor stays dumb. it owns facts about processes,
never meaning. test: if it has to understand a payload,
it is in the wrong layer. if its code changes weekly,
it has failed.

its whole job list:

- reconciliation loop: desired state on disk, actual
  state from the process table, converge. level-triggered,
  not event-triggered; missed events and supervisor
  restarts self-heal by re-deriving.
- spawn/reap, exit-code capture, heartbeat staleness,
  crash-loop caps with backoff, restart policy per
  component manifest. clean exits are never resurrected
  unless desired state says running.
- reload facilitation: start new generation, wait for
  its ready signal, flip the registry pointer, tell the
  old generation to drain, enforce timeout, kill tree
  if it will not, roll back if the new one never
  readies. what drain means is the child's business;
  the supervisor enforces the clock. overlap vs
  stop-start is a per-component manifest flag.
- dependency leases (below).
- capture: stdout/stderr of everything it spawns, from
  birth, forwarded to la.logia, spooled capped while
  la.logia is down. it records that a thing died and
  how; why is la.logia/diagnostics territory.
- endpoint allocation: loopback ports handed out and
  published in the registry; components stop hardcoding
  port constants and ask.
- shutdown order (reverse dependency order, timeouts
  enforced), single-instance lock, job-object resource
  guardrails (memory/cpu caps, kill tree).

explicitly not its job: message routing between
components (daemon broker), gating/approvals, log query,
business config interpretation. supervisor reads
manifests and desired state only. a supervisor-adjacent
layer freezing business config at boot caused the
2026-12-25 brain-handoff refusal; that class is designed
out here.

api is lifecycle only: `ensure / stop / restart /
status / lease`. `ensure` takes a declared dependency
id from a hash-verified manifest, never a command line.
a general spawn api for modules is an arbitrary-process
launcher and is refused by construction.

## who supervises the supervisor

desired-state registry on disk; a new supervisor
readopts running children by pid + start-time + hash
where adoption is safe, restarts them cleanly where it
is not. per-component orphan policy: job-object
kill-on-supervisor-death for things that must not
orphan, detached-and-readopted where surviving is
the point (the daemon: the player lives in its
brain). supervisor
self-update is rare and whole-deck-restart-acceptable
precisely because it is dumb. autostart via os
mechanism.

## dependency leases and scopes

a dependency declaration gains an owner scope:

- shell-module scope: dies with the module generation
  (la.logos brain today, contract v16 shape).
- daemon-module scope: survives shell death, module
  unload, viewer swaps; dies with the daemon
  (la.logia sink/store).
- host/shared scope: multiple consumers, refcounted,
  idle-evicted per the laziness rule. not built until
  a real shared dependency exists.

`ensure(dependency-id, scope, owner-generation)`
returns endpoint + state. supervisor refcounts,
restarts on crash, and on owner death applies the
scope rule: module-scoped dies, daemon-scoped persists,
shared idles out. lease transfer across shell
generation swaps keeps heavy state (loaded models)
alive through ui restarts, with a grace period instead
of instant kill.

## daemon modules

a module is one identity with parts placed where their
lifecycle fits: shell part, daemon part, dependencies.
la.logia = shell viewer + daemon sink. la.logos =
shell module + brain dependency.

daemon modules already exist unnamed (shell watchdog,
diagnostics, command gating/routing, audit, player
engine, holder/handoff). naming them modules buys a
uniform manifest — id, version, state dir, topics/
endpoints, gateable commands, health, restart policy,
config section, protocol version — and uniform
diagnostics.

daemon module does not mean hot-loadable go plugin.
two tiers:

1. in-process package with manifest + lifecycle
   interface (start/drain/health/degraded-by-name),
   state externalized to its own dir/db with schema
   migrations. update is a daemon generation swap
   through holder handoff; no shell download dragged
   along.
2. daemon-supervised sidecar process when crash
   isolation or native/heavy work demands it: same
   manifest, own channel, supervisor owns restart.

no generic daemon-module loader for n=1. manifest +
registry + lifecycle, la.logia as first instance, then
retrofit watchdog or diagnostics as the second to prove
the shape is not la.logia-shaped. generic hot-attach
waits for an actual external daemon module.

version skew between halves is a named cost: protocol
version in the manifest, daemon half updates first,
back-compat window, the other half degrades by name
instead of failing weird.

local-agent is the named external instance this shape
is waiting for: ultimately a daemon module integrated
into casu-deck and orchestrated by the supervisor.
tier 2 sidecar, never in-process — it is a trust
boundary (grant authority, passkey-signed proposals,
exec/ssh issuance), so lifecycle integration must not
become trust merger. supervisor owns ensure/stop/
restart/health/capture for it like any subordinate and
interprets none of its commands; ensure takes the
declared, hash-verified dependency id, never a command
line. local-agent keeps its own identity, state dir,
approver registry, audit, and update channel; proposal
creation stays at the casu-mcp local endpoint, the
agent claims outbound, casu-deck shell remains a
display/signing surface for its cards, with no
signing-key custody in the shell.

invariants the integration must preserve, from the
local-agent lane:

- restart clears in-memory grants, the proposal queue,
  and managed authorized_keys. supervisor restart is
  therefore never routine lifecycle: grant-aware and
  deferred until drain/expiry, or an explicit audited
  revoke-all. no silent grant death.
- service identity stays separate: NT SERVICE account
  with acl'd config/audit/approver registry never
  collapses into the deck user process.
- la.logia capture redacts tokens, canonical proposal
  bytes, nonces, signatures, approve urls, and private
  keys; the audit hash chain stays agent-owned,
  supervisor capture does not widen who can read them.
- update stays local-agent's signed self-update
  channel. supervisor ensure must not resurrect a
  revoked or stopped-for-security state, and never
  bypasses the kill switch — desired state records
  stopped-for-security as a state, not a failure to
  reconcile away.

## tray: dispatch table, not logic

the supervisor presents the tray icon; it does not
concern itself with what the tray icon and menu do.
subordinates expose their own control surface as
declarative contributions; the supervisor builds a
dispatch table from what its subordinates tell it,
renders it, and routes clicks back as opaque
`{owner, action_id}` dispatch. same pattern as module
commands and settings rows, at the bootstrap layer.

- fixed small schema: `{section, item_id, label, state,
  order_hint}`; state is enabled/disabled/checked/
  badge-count only. no callbacks, no custom rendering,
  no markup in labels, one submenu level max, item cap
  per subordinate.
- items are static; the list is dynamic. presence,
  enabled, checked, badge change as state pushes.
  content does not change, except rare negotiated
  hooks (below).
- contributions are lease-bound to a subordinate
  generation; subordinate dies, its items vanish.
  supervisor's fixed core section always remains:
  status line, restart shell, restart daemon, open
  la.logia, quit. shell death shrinks the menu, never
  deletes it.
- a subordinate can only register items dispatching to
  itself. state is pushed, never derived by the
  supervisor. icon variant is mechanical aggregation:
  worst declared severity by fixed precedence
  (ok/degraded/down) plus count.
- versioned descriptor sets, atomic swap; stale
  generation contributions refused.
- dynamic content hook, rare and negotiated: provider
  declares in its manifest that an item's label is
  computed; supervisor accepts or refuses at
  registration based on caps, provider degrades to its
  static fallback label if refused. hook is pull on
  menu-open only, tight latency budget (~150ms), menu
  renders last-known label if the hook misses, result
  re-validated against the same schema and caps.
  supervisor invokes, enforces timeout, renders the
  opaque string, logs failure to la.logia. it never
  knows why the label says what it says.
- tray is bootstrap and control, not a primary surface.
  anything needing dynamic content or explanation is a
  shell window.

## slices

1. lifecycle + tray core only (evaluation cut slice 1
   down; capture forwarding deferred, capture = death
   facts only). built 2026-12-27: `casu-supervisor.exe`
   (new small binary, go/cmd/supervisor) owns shell +
   daemon spawn/restart, watchdog logic moved from the
   daemon (stale heartbeat + armed + pid identity +
   crash-loop cap 3/10min), wedged-holder kill, native
   win32 tray core (status with degraded named, restart
   shell/daemon, dynamic start/stop toggles, quit).
   no leases/contributions/endpoints/stream capture.
   default off behind `[hub] supervisor_enabled`;
   shipping is not cutover. supervised shell gets
   `CASU_SUPERVISOR=1` (daemon autolaunch left to
   supervisor; shell tray stays, supervisor rescue
   tray hides while shell heartbeat reports
   `tray_present`: never two tray icons); supervised
   daemon gets
   `LAPLAYA_SHELL_WATCHDOG=false` (supervision moves,
   never doubles). desired state on disk
   (`casu-supervisor-desired.json`); shell exit reason
   (`quit`/`kill`/`handoff` in the heartbeat) is
   translated by the supervisor: quit/kill persist
   desired stopped, handoff keeps desired running and
   a successor that never heartbeats or later dies is
   relaunched. acceptance (device checks owed): shell
   kill -9 self-heals tray present throughout; handoff
   successor dying relaunches, tray-quit does not;
   crash-loop cap names degraded in tray; wedged
   daemon killable from tray with shell dead;
   supervisor restart readopts/clean-restarts; never
   two tray icons after cutover.
2. dependency leases with scopes; shell host dependency
   supervision (contract v16) re-expressed as lease
   requests. acceptance: la.logos brain survives shell
   generation swap with model loaded; module unload
   still kills module-scoped dependencies.
3. daemon-module manifest + registry; la.logia sink
   retrofitted as first instance (it already runs
   in-process in the daemon; the slice adds manifest,
   lifecycle, and registry, not the sink — see
   la-logia.md), watchdog or diagnostics retrofitted
   as second.
4. tray contributions from subordinates + negotiated
   content hooks.

## open questions

slice 1 proceeded on lean defaults where oz had not
yet ruled; each is a reversible choice, not a ruling:

- binary identity: new small binary
  `casu-supervisor.exe`, shipped in the shell
  component. holder stays a daemon mode for now.
- tray: native win32 in the supervisor, no helper.
- quit semantics: tray quit stops shell + daemon,
  persists desired stopped, supervisor exits; next
  supervisor start shows tray start toggles and does
  not resurrect. shell-only quit stays the shell's
  own quit (desired shell stopped, daemon untouched).
- desired-state writer: supervisor (tray + cli verbs)
  plus supervisor translation of shell exit reasons.
  the shell never writes desired state directly.

still open:

- adoption safety per current component (daemon,
  daemon brain, shell): which are readoptable, which
  restart cleanly. slice 1 adopts a fresh-heartbeat
  shell and a probe-answering daemon, clean-restarts
  only desired-stopped or self-spawned-wedged
  components; an adopted wedged daemon is degraded in
  the tray and killed only on tray restart (player
  lives in the daemon brain). an adopted pre-supervisor
  daemon still has its shell watchdog on until tray
  restart replaces it.
- autostart ownership at cutover (run key points at
  casu-deck.exe today), and supervisor self-update
  while it is the running tray/lifecycle owner.

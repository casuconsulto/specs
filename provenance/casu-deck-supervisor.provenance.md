# casu-deck supervisor provenance

- oz, 2026-12-26 ~01:41-01:50 cst, la.logia chat:
  sink is a daemon-side dependency, "now we need to
  have the notion of daemon modules too"; supervisor
  process is what casu-deck actually is, maintains
  daemons, ensures shell runs, shell owns its logic and
  calls supervisor for sidecar dependencies; supervisor
  stays dumb, just keeps things running and facilitates
  reloading; supervisor presents tray icon but does not
  concern itself with what tray/menu do — subordinates
  expose control surface, supervisor builds a dispatch
  table from what subordinates tell it; tray items
  static, list dynamic, content dynamic only via a
  hook the provider negotiates.
- tacitus framing, unratified beyond oz approving spec
  capture 2026-12-26 ~01:55 cst: holder-generalized
  unification, lease scopes, daemon-module tiers,
  tray schema/caps/hook mechanics, slices.
- grounding: holder/brain split live since 2026-12-17;
  daemon watchdog shell relaunch since build 147;
  contract v16 shell dependency supervision snapshot
  445; shell crash-loop night of 2026-12-25/26.

## 2026-12-26 local-agent endgame

oz, la.logia chat ~04:00 cst: "also local-agent is
ultimately going to be a daemon module integrated into
casu-deck and orchestrated with the whole supervisor
structure we were discussign earlier" [sic]. captured
as named external daemon-module instance, tier 2
sidecar. trust-boundary constraints (lifecycle
integration ≠ trust merger, own identity/state/
approver registry/update channel, grant-aware restart)
are tacitus framing, unratified beyond the direction.

local-agent lane conflicts relayed same night and folded
in: restart clears memory grants/queue + managed
authorized_keys (grant-aware/deferred or audited
revoke-all, never routine); NT SERVICE identity + acl'd
config/audit/approver registry cannot collapse into deck
user process; la.logia capture redacts tokens/canonical/
nonce/signatures/approve urls/private keys, audit hash
chain agent-owned; signed self-update channel stays,
ensure must not resurrect revoked/stopped-for-security
state or bypass kill switch; shell no signing-key
custody. otherwise tier 2 sidecar fits, per that lane.

## 2026-12-27 evaluation

evaluated against casu-deck main `5e40d38` (fresh
worktree, read-only). factual corrections folded into
the spec body: fragmented-supervisor inventory (shell
DaemonService, watchdog in brain/inline daemon, holder
flag-gated mode of casu-daemon.exe, v16 host,
bootstrapper parent, staged updater), la.logia sink
already in-process tier 1 de facto, player lives in
daemon brain. conflict verdicts, first-slice and
sequencing recommendations delivered in the evaluation
report, not spec law.

## 2026-12-27 slice 1 build

built on lean defaults named in the spec body (new
binary, native tray, quit semantics, desired-state
writer) because oz's decisions were not yet answered;
tacitus choices, reversible, unratified. default off,
no device cutover. pre-supervisor patches (dependency
clean-exit restart, logia sink single-writer) had
landed in snapshot 520 before the build.

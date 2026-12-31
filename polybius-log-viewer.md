# polybius log viewer — component pair, mounts, agent emit, producer sweep

status: spec draft 2026-12-31, oz approved drafting in polybius
chat. not ratified for build until oz answers the open forks
at the end. direction is oz's; mechanism between his calls is
tacitus inference, labeled where it matters, amended as build
teaches.

provenance: [provenance/polybius-log-viewer.provenance.md](provenance/polybius-log-viewer.provenance.md)

language: javascript on bun (server component as estate
module / casu server module, client component dependency-light
browser js, cli in casu). no new python.

builds on: central-logging.md (event schema, ingest, store,
retention, consult verb), enricher-modules.md (admin/store
component + mount pattern), unified-auth.md (auth.casuconsulto.click
live, infra already behind it).

## idea

polybius central holds structured events; the only viewer
today is the infra panel logs section — aggregate problems +
kinds, no stream, no filtering. structured logs with a
text-era viewer. oz, 2026-12-31: the viewer must sort/filter
by property and the state an event came from, with filtering
options because these are structured logs, not text; one
stream of all events, filterable by property, level, and
object fields; a json predicate filter is a future
possibility, a coherent log browser is now. own property
logs.casuconsulto.click, embedded in the infra panel, and
casu logs cli — "basically yes all the things". and the
viewer/aggregator should be a component that can be wired
into a thing easily — server-side component plus client-side
component working together — with logs.casuconsulto.click
primarily an interface around that component.

so: one query implementation, one viewer implementation,
many mounts. no mount gets its own read path, because a
mount with its own read path is how the panel logs section
spent a night printing "no central log lines yet" over
~2,000 real lines (2026-12-31, fixed casu 292832f/8b9368a).
that failure class — silent local-empty presented as truth —
is the thing this spec is shaped to make structurally
impossible, not merely fixed once.

## verified state at draft time (2026-12-31 ~04:13 cst)

checked live, not from memory:

- central kinds, exactly five: `estate.load` ×2127 / 22
  properties (info), `tenant.log` ×98 / 3 properties (info),
  `logs.enrolled` ×67 / 57 properties (info),
  `central-logging-smoke` ×2 (warning, casu),
  `timer.failure` ×1 (error, infra, synthetic test).
- problems aggregate 30d: 2 fingerprints (the smoke, the
  synthetic timer failure). source labeled central.
- panel: `collectPanelData` carries `logs` from shared
  `consultLogs()` in casu src/logs.js; section renders
  aggregate/kinds with source + fetched-at, distinct
  empty/unavailable states. request-time server-side consult
  on hosted infra, token server-side only.
- registry: no `logs` project, no `auth` project (both 404)
  — logs.casuconsulto.click needs registry identity created
  with the property, same question polybius itself still has
  open (name for the casu logs surface vs own registry
  identity; fork 6).
- infra redirects to auth.casuconsulto.click/authorize
  (oidc code + pkce). unified auth is the gate to build on.
- casu logs verb grammar today: `logs <property> [flags] |
  logs problems | logs rotate | logs ingest | logs enroll |
  logs kinds | logs acknowledge`. no emit, no stream/facet
  flags beyond property/level/kind/fingerprint/since/limit.
- progress apparatus exists: `casu progress report|list|show`
  (class machine|agent, freeform phase/note/meter, push to
  central ec2 apparatus; spec infra-progress-viewer) and
  `casu tx progress|status|witness` (tx progress events,
  staleness, witness probes).

## goal

a coherent structured-log browser over polybius central,
mountable wherever logs are relevant, plus the producer
coverage that gives filtering something to bite on, plus an
agent emit path so agent work enters the same event stream
attached to the tx/progress it belongs to.

non-goals: replacing la.logia local viewer (deck lane,
local info/debug stay local); replacing progress updates
(freeform status, see agent emit); a general query language
in slice 1 (predicate-shaped api now, predicate ui later);
log shipping/ingest changes beyond agent emit attribution.

## component pair

### server component

owns the query/aggregate api. the only component that talks
to central store / read endpoints.

- input: a predicate-shaped filter object (below). facets in
  the ui and a future json predicate box compile to the same
  object; there is no second filter mechanism.
- output: stream page (events, newest first for browsing;
  reading-order toggle is a client concern), facet counts
  for property/level/kind over the filtered set *and* the
  unfiltered-in-scope set (so a filter's exclusions are
  visible as counts, not absence), aggregate mode output
  (below), and a state envelope: source (central|local),
  scope actually applied, fetched_at, state
  (ok|empty|unavailable|partial), unavailable/partial reason
  when present, total matched vs returned, cursor for next
  page.
- holds the central read token server-side only. token never
  in html, client js, git, logs, or any response body.
- enforces scope per mount server-side: mount config +
  caller's auth scopes intersect to an allowed property set
  (and level/kind ceilings if configured); the filter object
  can only narrow inside that set. a client editing its
  filter cannot widen scope — widening attempts are clamped
  and the clamp is reported in the envelope (scope applied
  ≠ scope requested is visible, never silent).
- empty vs unavailable vs partial are server-reported
  states: empty = central queried, scope valid, zero matched
  (facet counts prove the store is non-empty or truly empty);
  unavailable = central unreachable / no read config / auth
  failure, with reason; partial = some sources/mounts
  answered and some did not, named. unavailable never
  renders as empty, in any mount, ever. this is the
  acceptance spine of the whole spec.
- aggregator mode is the same component, problems/
  fingerprint query: per property/kind/fingerprint count,
  first, last, levels, sample — and pivot: fingerprint →
  its events is a filter (fingerprint = F), not a separate
  endpoint family. stream and aggregate are two queries
  over one store.

### client component

stream + facets + drill-down. no data path of its own.

- facet controls: property, level, kind, time window;
  field filtering on `fields.*` keys present in the current
  result set (keys discovered from results, values
  selectable; free-text field predicate is the future json
  box, same filter object).
- each event row: ts, property, level, kind, msg; expandable
  to the full structured object (fields, trace, fingerprint,
  id, received_at, clock-skew visible as ts vs received_at).
  level/kind/property distinguished by label + shape, never
  color alone (protanomaly).
- renders mount config: default filters, scope label (what
  this mount can see), source + fetched-at, state envelope
  verbatim in meaning — unavailable shows reason and a retry,
  empty shows the counts that prove emptiness, partial names
  what is missing. a filter excluding everything says so
  with the unfiltered counts beside it.
- unreachable server component = labeled unavailable. the
  client never fabricates an empty stream, never falls back
  to local data silently. local source, if a mount ever
  configures it, is labeled local in the envelope and ui.
- phone-usable: facets collapse, stream remains readable,
  expand-in-place. embed mounts get the same component at
  constrained width, not a reduced fork.

### filter object (predicate-shaped)

```json
{
  "property": ["paste", "casu"],
  "level": ["error", "warning"],
  "kind": ["estate.load_failed"],
  "since": "2026-12-31T00:00:00Z",
  "until": null,
  "fingerprint": null,
  "trace": null,
  "fields": { "tx": "tx-…", "module": "blog" },
  "text": null,
  "limit": 100,
  "cursor": null
}
```

all keys optional; absent = unconstrained within scope.
`fields` is exact-match per key in slice 1 (values scalar);
operators (exists, prefix, range, not) are the predicate
future and must extend this object, not replace it.
unknown filter keys fail loud with a named error — a typo'd
filter silently returning everything is the empty-lie in
reverse. limit capped server-side; cursor is opaque,
stable under new arrivals (keyset on id, not offset).

## mounts

1. **logs.casuconsulto.click** — own property, primarily a
   shell around the component pair: full facets, aggregate
   mode, saved views later. unified-auth gated, `logs:read`
   scope; oz admin sees all properties. registry identity
   created with it (fork 6 covers naming/identity scope).
2. **infra panel** — embeds the client component, default
   view all-properties problems-first, same server
   component. replaces the current aggregate-only section;
   the section must not keep a private render path.
   embed risk, named: iframe + cross-subdomain auth cookie
   behavior bit admin/datastore mounts before. mitigation:
   unified auth scope-checked token; real phone eyeball
   early in the build, not at the end. fallback if embed
   auth fights: infra renders the same client component
   server-side — never a second viewer implementation.
3. **casu logs cli** — same server api: stream + facet flags
   (`--property` repeatable, `--level`, `--kind`, `--since`,
   `--field k=v`, `--json`), problems aggregate unchanged in
   shape. cli and viewer cannot disagree about central
   because neither has its own read path. existing
   `casu logs <property>` keeps working (property = filter).
4. **tx viewer / progress viewer** — oz, 2026-12-31:
   "things like the progress viewer or the TX viewer can
   like collate... do a foreign key join on the log entries
   that are related to them and that would be one way we
   could substantiate information into those viewers as
   well." so both viewers mount the client component with
   mount config preset to `fields.tx = <tx-id>` /
   `fields.progress = <progress-id>` (settled field names
   below), substantiating their freeform status with the
   structured event stream. join is read-side query only —
   no denormalized copies of log lines into tx/progress
   records, no write coupling. states apply there too: "no
   log lines for this tx" (empty, counts shown) is distinct
   from "central unavailable" (reason shown); neither may
   render as the other, and a tx with no lines is a normal
   state, not an error. drill-down both ways: tx/progress →
   its lines (the mount), line → its tx/progress (fields.tx /
   fields.progress render as links when present).
5. **property-local** (later, not slice 1): /admin/logs
   mount narrowed server-side to that property, same
   declaration seam as admin/store. boundary, non-negotiable:
   log-reading scope is never declared by the property being
   read. a property does not declare who sees its logs;
   scope comes from unified auth + mount config only.
6. **mcp** — oz, 2026-12-31: "There's also probably going
   to be an MCP mount I don't know I figured it might be
   useful to have. That way you could use the MCP thing to
   grip through logs directly." a casu-mcp endpoint
   (`mcp.casuconsulto.click/logs`) exposing the server
   component's query api as tools, so an agent greps
   central logs through mcp instead of shelling to the cli
   or scraping the viewer. same server component, same
   filter object, same state envelope — no second read
   path, same rule as every mount. detail below.

## auth + scope

- unified auth (auth.casuconsulto.click) is the identity
  layer; viewer requires `logs:read`. oz holds admin/all.
  future principals get narrow scopes (property subsets)
  without code changes — scope check is set intersection,
  never an is-oz check.
- read token custody: server component only, env or box
  token file mode 600, same as panel consult today.
- audit: viewer reads are not audited per-event in slice 1
  (fork 4); scope clamps and unavailable states are logged
  as events under the viewer's own property once it is
  enrolled as a producer (dogfood: logs property emits
  `viewer.scope_clamped`, `viewer.central_unavailable`).
  mcp log reads fall under the same fork 4 decision — if
  reads get audited, mcp reads are audited with principal
  identity, not exempted as machine traffic.

## mcp mount — grep central through casu-mcp

verified casu-mcp shape (2026-12-31, live + repo):
streamable-http, one endpoint per property at
mcp.casuconsulto.click/<property>, 23 endpoints today, no
logs endpoint. oauth2 dynamic client registration, oz
consents; scope tiers — full (`mcp`, all endpoints),
operator (`mcp:operator`, allowlisted subset excluding
send-as-oz / laptop / secrets / recovery surfaces), narrow
(`mcp:<property>` parts name endpoints directly).
endpoint enforcement and the casu proxy allowlist share
`oauth.scope_endpoints`; unknown scope reaches nothing,
fail closed. tool naming is `<property>_<verb>` snake_case
(tasks_list, bouncer_search, paste_create), modules in
casu-mcp/casu_mcp/modules/<property>.py, per-tool gating
inside a module exists (paste manage tools). static bearer
is box-loopback tooling only; muse registration is oauth.

### tool surface

endpoint `/logs`, tools (naming per convention):

- `logs_search` — stream search. arguments are the filter
  object (property/level/kind/since/until/fingerprint/
  trace/fields/text/limit/cursor), passed through to the
  server component unchanged in meaning. returns stream
  page + facet counts + state envelope.
- `logs_problems` — aggregate mode: fingerprint rows
  (property/kind/fingerprint/count/first/last/levels/
  sample) + envelope. pivot is logs_search with
  fingerprint set, same as viewer.
- `logs_kinds` — kind inventory with counts/properties/
  levels/last, same data as `casu logs kinds`, for
  vocabulary discovery before searching.
- `logs_event` — one event by id, full structured object,
  for drill-down citation. id outside caller's scope
  returns not-found-in-scope, indistinguishable from
  nonexistent (no existence leak across scope).

no other tools in slice 1 of this mount. in particular no
rotate/acknowledge/enroll over mcp — administration stays
cli/oz-session; the mount is a read face.

### scope enforcement

two layers, both server-side, intersected:

- endpoint layer (casu-mcp oauth): which grants reach
  /logs at all. proposed tier placement (inference, oz
  ratifies): operator-reachable, because log reading is
  the consult practice agents already do via cli, and
  operator tier is defined by excluding send-as-oz /
  laptop / secrets / recovery — logs is none of those.
  but logs can contain sensitive material producers
  emitted (redacted at producer, still estate-wide
  visibility), so the alternative — full-grant only, like
  go/substack — is a real option, not a strawman. this
  placement rides fork 4's audit question: operator +
  audited reads vs full-only + unaudited. not decided
  here.
- mount layer (server component): the mcp principal's
  allowed property set, same intersection/clamp/report
  rule as every mount. a narrow `mcp:logs` grant sees the
  endpoint; property narrowing inside it comes from mount
  config + principal scopes, never from tool arguments.
  widening via filter is clamped and the clamp is in the
  envelope the agent receives — an agent must be able to
  see it was clamped, or it will report "no errors in
  paste" about a scope that never included paste.

### result bounds for agent context

agent context is the scarce resource this mount spends;
bounds are part of the contract, not client politeness:

- default limit small (propose 50), hard cap server-side
  (propose 200); cursor pagination, keyset, same opaque
  cursor as viewer/cli. total matched vs returned always
  in envelope so truncation is visible, never implied
  completeness.
- event rows return full structured object by default —
  grep-through-logs is the point — but fields payloads
  are size-capped per event with truncation labeled
  (`fields_truncated: true` + original size), and
  logs_event is the untruncated drill-down. a truncated
  field presented as whole is the empty-lie at field
  scale.
- facet counts included in logs_search results (filtered
  and unfiltered-in-scope), so an agent can narrow
  intelligently in one round trip instead of paging blind.
- text search is the filter object's `text` key; unknown
  filter keys fail loud named, same as viewer — an agent
  typo must error, not silently match everything.

### states in tool results

the state envelope rides every tool result verbatim:
source, scope applied, fetched_at, state
(ok|empty|unavailable|partial), reason, total vs
returned. empty is a successful result with counts proving
emptiness; unavailable is a successful tool result with
state=unavailable + reason, not a tool error and never an
empty list — an agent reading `[]` concludes "nothing
happened", which is exactly the false conclusion this
spec exists to prevent. tool errors are reserved for
malformed arguments and auth/scope refusal. partial names
what did not answer.

### read-only vs emit

read-only in this mount's first slice. a `logs_emit` tool
is the obvious sibling — agent emits through mcp where it
already holds a credential — but emit attribution depends
on fork 3 (agent credential: per-agent token vs
unified-auth logs:emit principal vs casu-shell session),
and an mcp principal is a fourth candidate shape for that
fork, not a decision smuggled in through this mount.
until fork 3 decides, no emit tool; if fork 3 lands on an
mcp-held credential, logs_emit joins this endpoint with
identity stamped from the oauth principal, never from
tool arguments, same rule as cli emit.

## agent emit — casu logs emit

oz, 2026-12-31: "there could be a thing that could be like
Casu log emit where agents can emit things directly to the
log and there can be like an agent type of log entry for
that you know because we already have the progress thing
where an agent can submit free form updates for a progress
or whatever but then an agent can also emit log lines and
then when they do that it can be attached to a transaction
or a progress thing or whatever."

name: `casu logs emit` — fits existing grammar (`logs
ingest|enroll|kinds|acknowledge` are subcommands; emit is
the agent-facing sibling of ingest). ingest stays the
property-producer path (per-property token, property
attribution); emit is the agent path (agent attribution,
below). whether emit is a distinct subcommand or ingest
with agent attribution is fork 2; the distinction that
matters is attribution, not spelling.

- entry type: agent entries are ordinary central events with
  kind namespace `agent.*` and property `agent` (enrolled
  producer property, own token) — or property = the property
  the work concerns with agent attribution in fields; fork 2.
  either way the viewer gets an agent facet for free via
  kind/property, and problems aggregate can include or
  exclude agent entries by filter, never by special case.
- kind/level vocabulary for agent entries, proposed:
  `agent.note` (info), `agent.decision` (info),
  `agent.blocked` (warning), `agent.failed` (error),
  `agent.proof` (info; fields carry what was verified and
  how). free-form kinds under agent.* allowed but doctor
  new-kind flags apply — vocabulary growth is visible.
  level semantics match central: error/warning enter
  problems aggregate; agent.note spam must not. (inference,
  ratify at build.)
- attachment fields, settled names: `fields.tx` (tx id),
  `fields.progress` (progress id), `fields.chat` (chat id),
  `fields.agent` (agent identity, below), plus `trace`
  correlation as existing schema allows. these are the
  foreign keys the tx/progress viewer join uses. emit
  accepts `--tx`, `--progress`, `--chat` flags and defaults
  tx from the open tx in cwd when casu-shell context exists
  (inference; explicit flag wins, absence is allowed —
  unattached agent lines are legal, just less useful).
- identity attribution, not spoofable free text: fields.agent
  is stamped by the emit path from the caller's credential,
  not accepted from the message body. what credential an
  agent holds is fork 3 (per-agent token enrolled like a
  property; unified-auth principal with `logs:emit` scope;
  or casu-shell session identity). until fork 3 is decided,
  emit must not ship with body-supplied identity — a log
  that anyone can sign as anyone is worse than no agent log.
  chat id likewise stamped from session context where
  available, flag only as a claim labeled unverified.
- distinction from progress: progress = freeform status
  (phase, meter, note; last-known state, heartbeat,
  staleness). log = structured event stream (immutable
  lines, kinds, fingerprints, retention). emit does not
  update progress; progress report does not emit log lines
  (except optionally a terminal `agent.proof`/`agent.failed`
  — fork 5). neither replaces the other; the join is what
  makes each substantiate the other.
- guards: rate/volume bound per agent identity (same shape
  as ingest per-property bound); msg/fields redaction at
  emit (producer helper rules) plus ingest backstop;
  oversized fields fail loud; debug rejected centrally as
  everywhere. retention: agent entries follow level retention
  (info 30d, warning/error 180d) unless fork 5 decides
  agent.note is shorter-lived. tx-attached lines aging out
  at 30d while the tx record persists is a known tension —
  the join then shows empty-with-counts and the envelope
  must be able to say "retention may have aged lines out"
  vs "never had lines" only if first-seen metadata exists;
  slice 1 labels it unknown rather than guessing.

## casu-shell automatic logging — hooks + log-write action

oz, 2026-12-31: "we can have automatic logging occurring
with actions in Casu Shell... almost everything we built
can be integrated within Casu Shell because of the hooks
the conditions and the actions. a logging thing would just
be like we could have a pre exec and a post exec log thing
and then we could have an action that just writes to the
log and it writes whatever you want it to... there's
probably going to be a bunch of system level actions that
get inherited by default in any Casu Shell instance. And
they can probably be opt no they probably shouldn't be
opted outable. But... it shouldn't necessarily log like
every single line that goes in. But there should be some
degree of automated logging of things that's going on and
the facility for the sub agent to also log things as it
goes along."

verified mechanism state (2026-12-31, casu repo): hooks
exist — tx-lifecycle HOOKS registry includes `exec.pre`
(sync, 50ms budget, refuse-capable) and `exec.post`
(async), plus tx.open/turn/action/close-requested/sealed/
abort/stale, time.tick. conditions and an ACTIONS registry
exist in the same module; bindings are hook × conditions →
action, with command classes (read/write/git-push/ssh/
deploy/dns/rm) already classified. exec.post already fires
from casu-shell with {tx, cwd, command, exit, class}
(transactions.js). producer helper src/log-producer.js
exists, redacts msg/fields, never throws at the log site.
so this section is a binding + an action over existing
machinery, not new machinery. (inference: the "system
level actions inherited by default" are core-namespace
bindings shipped with casu-shell itself, present in every
instance without per-instance declaration.)

### what auto-logs, what does not

auto-logged (system bindings, inherited by default):

- `shell.exec` at exec.post for state-changing command
  classes (write, git-push, ssh, deploy, dns, rm) and any
  command that exits nonzero regardless of class. fields:
  command class, exit code, duration_ms, cwd (repo-relative
  where possible), fields.tx when a tx is open, fields.chat
  / fields.agent from session identity (fork 3). level:
  info on success, warning on nonzero exit, error only for
  destructive-class failure (inference; vocabulary ratified
  at build).
- `shell.refused` at exec.pre when a binding refuses a
  command: class, refusing binding id, reason summary.
  warning. a refusal that leaves no trace is the
  silent-empty failure in another costume.
- tx lifecycle transitions already hooked (tx.open,
  tx.sealed, tx.abort) as `shell.tx` info with fields.tx —
  the join then substantiates the tx viewer even when the
  agent never emits manually.

not auto-logged:

- read-class commands that succeed (ls/cat/grep/status
  noise). "not every single line that goes in" is oz's
  bound; read noise is where volume would explode.
- interactive input, stdin content, command output. output
  is never captured into the log by default — it is
  unbounded, secret-bearing, and already in the transcript.
  fields carry exit + duration, not stdout/stderr bodies.
  (a bounded stderr tail on failure is a fork, not a
  default; see fork 9.)
- pre-exec start lines for ordinary commands: one post-exec
  line per command carries start implicitly via duration.
  pre-exec logging exists only for refusals (above) and
  for long-running classes if build proves post-only loses
  crash evidence (unknown, labeled).

### log-write action

an ACTIONS-registry action `log.write` (core namespace)
that writes whatever the binding wants: kind, level, msg,
fields template from hook context. any hook × condition
binding can then log without new code — this is oz's
"action that just writes to the log". the system bindings
above are `log.write` instances; user/agent bindings may
add more. `log.write` goes through the producer helper
(redaction, never-throws) and the same attribution path as
`casu logs emit` — one emit path, two callers (automatic
bindings and deliberate agent emit). subagent facility is
`casu logs emit` (previous section); automatic shell lines
and deliberate agent lines land in one stream, joined by
fields.tx/chat/agent, distinguishable by kind namespace.

### kind vocabulary boundary

`shell.*` = automatic, machine-generated, no judgment
claimed (exec, refused, tx). `agent.*` = deliberate,
agent-authored, judgment claimed (note/decision/blocked/
failed/proof). the boundary matters for trust: a shell.exec
line proves a command ran with that exit; an agent.proof
line claims verification happened. viewer facets and
problems aggregate treat them differently by filter, never
by special case. property attribution follows fork 2
resolution for agent entries; shell entries take the same
answer, not a second one.

### redaction — argv is secret-bearing

commands carry tokens, passwords in urls, paths, env
assignments. producer redaction is mandatory and argv
scrubbing is stricter than msg redaction:

- command string passes redactText plus argv rules: values
  after known secret flags (--token, --password, -p,
  Authorization headers), url userinfo, env-assignment
  values for names matching *KEY/*TOKEN/*SECRET/*PASSWORD*,
  and bearer-shaped strings are replaced with [redacted]
  before emit. the scrubbed command is what is stored;
  there is no unredacted copy anywhere in the pipeline.
- cwd is stored repo-relative or home-relative, never with
  usernames/hostnames beyond what the estate already names.
- redaction failure mode is fail-closed: if scrubbing
  errors, the line emits with command omitted and
  fields.redaction_failed=true (warning), never raw.
- acceptance includes a canary: a command containing a
  fake token must not be findable in central by that token
  string (grep proof over the stored line).

### recursion guard

logging must not log itself. `casu logs emit`, `log.write`
action execution, and the producer helper's own ingest call
are excluded from shell.exec auto-logging by command class
marking (the emit path marks its exec context
fields.suppress_auto_log, checked at exec.post binding
conditions), not by string-matching the command — string
matching is spoofable and brittle. a binding whose action
is log.write does not re-trigger exec hooks. volume guard
below is the backstop if the guard fails: a recursion bug
hits the rate bound and surfaces as dropped-lines count,
not an unbounded flood.

### failure behavior

logging failure never blocks, delays beyond hook budget,
or fails the command. producer helper never-throws rule
applies; exec.pre refusal bindings are the only sync path
and log.write is never a refusal reason. ingest
unreachable: lines buffer bounded locally or drop with a
counted `shell.log_dropped` summary on next success —
never silent loss, never command failure. (buffer vs drop
is inference; counted-drop proposed, buffer is more
machinery for info-class lines.)

### volume / rate bound

per-session bound on shell.* lines (same shape as ingest
per-property bound); state-changing classes are naturally
low-volume, nonzero-exit read commands are the flood risk
(a failing loop). bound behavior: coalesce repeats by
fingerprint (same command+exit within window → count field
on next line), then drop with counted summary. the bound
is a safety net, not a filter — vocabulary discipline
(read-class success not logged) is the primary control.

### identity + retention

identity attribution ties to fork 3 exactly: shell lines
are stamped from the same credential as agent emit
(per-agent token / unified-auth logs:emit principal /
casu-shell session). until fork 3 decides, automatic
logging does not ship with body- or env-supplied identity
either — same rule as emit, same reason. retention:
shell.exec info follows info retention (30d), warning/
error 180d; tx-attached shell lines aging out while tx
persists is the same known tension as agent lines, labeled
unknown in the join envelope, not papered over.

### opt-out tension

oz lean: system actions "probably shouldn't be opted
outable". tension: sensitive contexts (credential handling
commands, recovery/health material in a command line,
another person's business) where even a redacted command
line is too much. proposed resolution (inference, fork 9):
no opt-out of the facility — bindings cannot be removed
per-instance, because an opt-outable audit trail audits
only what was convenient — but redaction and scope rules
are the protection instead: argv scrubbing above, output
never captured, read-class success never logged, and a
command-class rule that credential-handling classes log
class+exit only with command string omitted entirely.
what would change this: a concrete context where
class+exit+tx alone leaks; then that class gets omitted-
command treatment, still not an opt-out switch.

## producer sweep (audit run 2026-12-31, proposal only)

oz: "everything on the site and all the properties should
probably have logging wired into them now" and "do the
producer sweep too yeah." rule (tacitus pushback, unvetoed):
per-producer kind/level vocabulary before wiring — wiring
without vocabulary fills the stream with undifferentiated
info and filtering has nothing to bite on.

### who emits today (verified)

- estate host-router: 23 modules mapped in LOG_PROPERTY
  (admin→estate-admin, affect→affect-api, agenda, aohell,
  blog, blog-web→blog-shell, cads, casu, daily, dashboard,
  digest→digest-api, discourse, hub→projects-hub, music,
  paste, player→player-prod, ransom, registry, rng,
  store→estate-store, switch-writer, tasks, themes).
  host events forwarded: load (info, `estate.load`),
  load_failed/worker_error/enricher_failed/dispose_failed
  (error), header_timeout/pin_expired (warning).
  22 properties actually emitted estate.load in the last
  1000 lines; tasks mapped but silent since enrollment
  probe (only its logs.enrolled line exists — module not
  loaded recently or not loading; unknown, named).
- tenant ctx.log: paste only in practice (`tenant.log`
  ×96 paste, ×1 each estate-admin/estate-store probes).
  every other tenant has the seam and doesn't use it.
- systemd timers: 4 timers emit `timer.failure` (error)
  under property infra via polybius-emit; failures.log kept
  as local fallback. only line so far is the synthetic test.
- casu server: enrollment probe + smoke only. the apparatus
  does not log itself.
- enrolled but silent (57 enrolled; emitting = 22 estate +
  infra): aohell-shell, approve, blog-api, casu-api,
  casu-clown, casu-gitlog, casu-shell-toy, dashboard-grammar,
  deploy-budget, diglet, elicit, euthymia, go, hardchats,
  hardchats-relay, harness-gate, host-router, lazy-node-host,
  markus-judge, markus-mirror, metapoiesis, player-api,
  preview-host, rd2000-image-player, reaction-prosthesis,
  retention-pond, sigsegv, ssr-host, trackist, tunes-shell,
  up, vault, wanderlust-private, tasks. enrollment without
  a producer is a token, not coverage.
- not enrolled / not mapped: estate modules auth and
  secrets exist in router/modules/ but have no LOG_PROPERTY
  entry (auth is new, unified-auth slice; secrets presumably
  deliberate — unknown, named). la.logia not enrolled,
  forwarder queued deck-lane (contract
  casu/kb/la-logia-forwarder-relay.md, enroll at build).
  python tenants (affect, agenda, aohell, blog, blog-web,
  cads, casu, digest, discourse, ransom, registry,
  switch-writer, tasks) emit only via host-router load
  events; tenant-internal errors have no path central.

### proposed vocabulary per producer class (proposal, not wiring)

- estate tenants (ctx.log): `<module>.<event>` kinds,
  error for request/handler failure, warning for degraded
  dependency, info sparingly for state transitions worth
  citing later. tenant.log as a kind retires in favor of
  real kinds; paste first as proof.
- casu server: `casu.ingest_rejected`, `casu.rotate`,
  `casu.consult_unavailable`, deploy/doctor failure kinds —
  the apparatus logs itself or its silence means nothing.
- auth module: `auth.login_failed` (warning, rate-shaped,
  no credential material ever), `auth.scope_clamped`,
  `auth.session_revoked`. enroll as property auth; secrets
  module: decision needed whether it emits at all — if yes,
  kinds only, never values, and that boundary is spec'd
  before wiring (fork 7).
- python tenants: host-mediated capture (host-router
  forwards tenant stderr/exception as `tenant.error` under
  the tenant's property) vs per-tenant helper; host-mediated
  first, vocabulary `tenant.error|tenant.warning` with
  fields.module — one seam, thirteen tenants.
- systemd services beyond the 4 timers: unit failure →
  `unit.failed` (error) under infra, same emit helper;
  enumerate units in the wiring slice, not here.
- deck/la.logia: existing contract stands
  (`logia.<source>.<event>`, error+warning up).
- agent emit: vocabulary above.

sweep output is this section; wiring is slice 4 below, per
producer, vocabulary ratified per producer at wiring time.
doctor gains a silent-producer flag: enrolled property with
no non-enrollment line in N days is named, not assumed
healthy (N is inference, propose 14).

## slices

1. server component query/aggregate api + filter object +
   state envelope; client component stream/facets/drill-down;
   logs.casuconsulto.click shell; unified-auth logs:read.
   acceptance below.
2. infra embed replacing panel section; casu logs cli stream
   + facet flags on same api; phone eyeball. mcp mount
   (/logs endpoint, logs_search/problems/kinds/event) can
   ride this slice or follow it — it is a thin face over
   the slice-1 api; tier placement decided with fork 4.
3. casu logs emit + agent vocabulary + attribution (fork 3
   decided first); tx/progress viewer mounts with preset
   join filter; line→tx/progress links.
3b. casu-shell automatic logging: log.write action +
   system bindings (shell.exec/refused/tx), argv scrubbing,
   recursion guard, rate bound. after fork 3 (shared
   attribution) and fork 9 (opt-out resolution).
4. producer wiring per sweep, vocabulary per producer,
   silent-producer doctor flag; la.logia forwarder remains
   deck lane in parallel.

## acceptance / proof

- facet counts in viewer match `casu logs kinds` central
  output for the same window; cli stream and viewer stream
  return identical event ids for identical filter objects.
- empty, unavailable, partial each demonstrated live:
  filter matching nothing (empty + counts), central read
  config removed in a test mount (unavailable + reason,
  never empty), one source down in a multi-source mount if
  such exists (partial, named).
- scope clamp proof: property-narrowed mount cannot widen
  via edited filter; clamp reported in envelope.
- read token absent from html/client js/response bodies
  (grep proof), present only server-side.
- fingerprint pivot: problems row → its events, counts agree.
- tx join proof: emit agent line attached to a real tx,
  tx viewer mount shows it; tx with no lines shows
  empty-with-counts; central unavailable in tx mount shows
  unavailable, not empty.
- emit attribution proof: body-supplied fields.agent is
  ignored/overwritten by stamped identity; spoof attempt
  visible as such or rejected.
- shell auto-log proof: state-changing command produces
  exactly one shell.exec line with exit+duration+tx;
  read-class success produces none; refused command
  produces shell.refused; casu logs emit produces no
  shell.exec line for itself (recursion guard); canary
  token in argv is not findable in the stored line;
  ingest down does not fail or materially delay a command,
  and dropped lines are counted, not silent.
- mcp mount proof: logs_search with a filter object
  returns identical event ids + envelope state as cli/
  viewer for the same filter; narrow grant clamped with
  clamp visible in envelope; central unavailable returns
  state=unavailable result, not empty list, not tool
  error; limit cap + truncation labeling demonstrated;
  logs_event out-of-scope id indistinguishable from
  nonexistent.
- phone eyeball of logs property + infra embed by oz;
  eyeball owed is named, not blocking other slices.
- output everywhere exposes source, scope applied,
  freshness (fetched_at), state, unknowns labeled unknown,
  drill-down to raw event id + fingerprint for citation
  under log-consult practice.

## edge / failure cases

- central down / slow: unavailable with reason + last
  fetched_at if cached; cache, if any, labeled snapshot
  with age, never presented as live.
- clock skew: ts vs received_at both shown; sorting by
  received_at default so skew can't reorder history silently
  (fork 8).
- retention aging: old filters return empty; envelope notes
  retention windows so empty-old ≠ never-happened, labeled
  unknown where indistinguishable.
- volume: estate.load already ×2127 and growing; pagination
  keyset, facet counts computed server-side, client never
  pulls unbounded stream. info flood from a newly wired
  producer is a vocabulary failure, caught by kinds review,
  not by viewer throttling alone.
- redaction: fields may contain producer-redacted values;
  viewer renders as stored, no un-redaction path exists.
- auth expiry mid-session: re-auth redirect preserving
  filter state in url; filter state is url-shareable in
  logs property mount (deep link to a filtered stream is a
  citation).

## open forks for oz (not silently decided)

1. viewer home order: logs property first (proposed) vs
   infra embed first vs cli first. all three are in scope;
   order is the fork.
2. agent entry attribution shape: property `agent` +
   agent.* kinds vs property = work's property + fields.agent;
   and emit as own subcommand vs ingest variant.
3. agent credential: per-agent enrolled token vs unified-auth
   principal with logs:emit scope vs casu-shell session
   identity. emit does not ship before this is decided.
4. viewer read auditing: none in slice 1 (proposed) vs
   audit reads under logs property. carries mcp mount
   tier placement: operator-reachable + audited mcp reads
   vs full-grant-only /logs endpoint.
5. progress↔log coupling: terminal progress optionally emits
   agent.proof/agent.failed (proposed optional) vs fully
   separate; agent.note retention 30d standard vs shorter.
6. registry identity: logs property + polybius itself —
   own registry entries (proposed for logs; polybius open
   since 2026-12-30) vs names on the casu logs surface.
7. secrets module: emits kinds-only vs stays silent by
   design; auth module enrollment naming (auth).
8. stream sort: received_at (proposed) vs producer ts.
9. casu-shell auto-log opt-out: no opt-out of the facility,
   redaction/scope/class-omission rules as protection
   (proposed) vs per-instance or per-command opt-out;
   bounded stderr tail on failure vs no output ever
   (proposed no output); buffer vs counted-drop when
   ingest unreachable (proposed counted-drop).

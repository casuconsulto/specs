# delegate system

provenance: `spec-provenance/delegate-system-provenance.md`.

status: ratified 2026-12-23, amended 2026-12-24 (thin core: relay +
discovery; job lifecycle is a consumer pattern), amended
2026-12-28 (scoped fetch delegation, § amendment). slice 1 shipped;
slice 1.5 is the thin-core refactor this amendment specifies. later
slices named below build when their prerequisites land; canonical
flips, deploys, and touching the lenovo are oz's calls, never implied
by this spec.

provenance: [provenance/delegate-system.provenance.md](provenance/delegate-system.provenance.md)

## idea in one paragraph

oz's services sometimes need more compute than the box they run on —
a kinesys render, a gigglebitch image, a pond download. a delegate is
another machine oz controls (first: the lenovo over tailscale, while
oz is using it) that can take that work. the delegate system itself
does two things: it relays messages to delegate instances, and it
enumerates those instances and answers queries about their
capabilities. a consumer that wants work done queries for a delegate
advertising the right capabilities, picks one, and ships it a control
message plus payload. what the work means — renders, jobs, retries —
is the consumer's business, layered on top. only oz can trigger
delegate compute. ever. a public user of any consumer service must
never be able to spend laptop cycles, and whether a delegate is even
online is oz-only information.

## design invariant: communication + discovery only

the core is infrastructure for communication and discovery. it knows
addressing, presence, capability advertisement and query, delivery,
and auth. capability names, control messages, and payloads are
opaque to it: the core knows nothing about what a kinesys render or a
gigglebitch job is, and no consumer semantics live in it. it ferries
bytes blissfully ignorant. a property that wants the protocol to
speak something specific about its domain vendors its own extension
(§ extensions); the core never learns the vocabulary. anything
that interprets a payload — job lifecycle, routing policy, retry,
failure classes — lives in a consumer pattern layer above the relay
(§ consumer pattern layer). the core relay must not depend on any
pattern layer; a consumer with no job concept at all can use the
relay directly.

## terms (glossed once)

- **delegate instance**: one registered agent instance in the
  registry, with a name, capability advertisements, speed profile,
  presence, and a state. every execution site is a delegate entry —
  lenovo, vm, ec2, cloudzy, macbook — none is a special case outside
  the system. the vm is a delegate.
- **agent**: the program on the delegate machine. it registers,
  heartbeats, polls its inbox outbound, and dispatches each delivered
  message to a locally registered handler by capability. one agent
  binary serves every consumer; handlers are named and
  pre-authorized, never arbitrary shell.
- **handler**: a named local program/function on the agent
  (`echo`, `kinesys-render`, …) that receives a control message +
  payload and replies. handlers advertise the capabilities they
  serve; a message names a capability, never a command line.
- **extension**: a property's vendored delegate vocabulary —
  handler + capability schema + message shapes for its domain
  (e.g. a kinesys-render extension), plugged into the agent and
  consumer without core changes (§ extensions).
- **capability advertisement**: what a delegate claims it can do — a
  named, versioned capability plus attributes (§ registration). the
  name is opaque to the core; consumers query on it.
- **consumer**: a service using the system (kinesys, gigglebitch,
  pond). it queries capabilities, sends control messages + payloads,
  and receives replies. consumers hold all semantics.
- **control message + payload**: the unit the relay moves. the
  control message carries addressing, capability, correlation and
  idempotency ids, and artifact references; the payload is opaque
  bytes/json the core never inspects.
- **artifact**: a file moving either direction (package in, result
  out), referenced from a control message, transferred in chunks,
  verified by sha256.
- **relay**: the core delivery path — accept a message addressed to
  a delegate (by id/name, or by capability criteria resolved at send
  time), queue it if the delegate is offline, deliver it to the
  agent's inbox, and route replies back to the consumer.
- **enumeration/query**: the core discovery surface — list delegate
  instances, filter by capability criteria, read live status.
- **consumer pattern layer**: semantics built on relay + query by
  consumers. `delegate_jobs` (§ consumer pattern layer) is the
  reference pattern: the job lifecycle slice 1 shipped, retained
  above the core.
- **delegate-zero**: the generalized local form — a consumer's own
  local workers are its local delegate entry, reached through the
  same relay, and "run it here" is just addressing the local
  delegate.
- **master vs delegate (oz, 2026-12-31)**: convention/role, not
  instance kind. a delegate instance is one delegated *to*; the
  master is the one that delegated. the same instance can be master
  in one relationship and delegate in another; nothing in the
  instance itself makes it either. the canonical OG master is the
  ec2 instance (deployed 2026-12-31, tailnet-only); other masters
  are roles taken relative to it, not rival kinds.

## language choices

- **agent: go, single static binary, windows + linux.** matches
  local-agent (go stdlib, windows service on the lenovo), so the
  delegate grant kind (§ local-agent composition) lands in a codebase
  that already speaks the language, and one binary cross-compiles
  with no runtime install on the laptop.
- **core/consumer library: python first.** kinesys and gigglebitch
  are both python/fastapi; pond's master is python stdlib. the python
  library is stdlib-only so pond can adopt it without new deps.
- **wire protocol: language-neutral http + json + raw chunk bodies.**
  a javascript consumer library for gigglebitch's js surfaces is the
  named next slice (§ slices); it implements the same protocol,
  proven by the same contract tests. no language owns the protocol.

## core model

### registration, heartbeat, capability advertisements

a delegate instance registers (hello, on start and reconnect) and
heartbeats to stay present. hello advertises: agent + protocol
version, hostname, os/arch, capability advertisements, self
concurrency cap, handler/service versions (e.g. kinesys pipeline git
sha — version identity is reported, never assumed), and host facts.
the registry replies with heartbeat timings and a minimum agent
version; below the floor is `426` with an explanation, not a silent
refusal.

a capability advertisement is a named, versioned capability with
attributes. attributes describe the delegate, not the work: os,
cpu count/model, ram total/free, disk free/total, tools present with
versions (ffmpeg, python, …), the service handlers registered for
the capability and their versions, speed profile (concurrency,
measured handler timings as they accumulate), and presence/load.
consumers match on any of these; the core stores and filters them
without knowing what any capability name means.

capabilities live in three separate fields, never conflated:
**granted** (operator/casu allows), **advertised** (agent hello
claims), **effective** (intersection — what query may return and
relay may address). same three-way split for concurrency. a hello
that advertises less today narrows effective today and widens again
when the agent advertises more; it never permanently rewrites the
grant. (pond conflated these and hello narrowed forever; that
behavior is not extracted.)

heartbeat every 30s carries: active handler count + message ids,
load, disk free/total bytes, cpu count, ram total/free, os, ffmpeg
version, python version, service/handler versions, paused flag, and
self-reported handler availability per capability (a delegate
reporting itself walled/unavailable for a capability is honoured —
it knows its own egress/machine). presence is derived from heartbeat
age: 30s heartbeat, 120s silence = offline; `busy` when active
handler executions reach effective concurrency.

### enumeration/query

the query api is how consumers find work a home:

- list delegate instances with identity, state, presence, load, and
  effective capability advertisements.
- filter by capability criteria: capability name and version range,
  attribute predicates (os, tool present/version, ram/disk floors,
  speed profile), presence (online only, not busy), explicit
  delegate id/name.
- live status per delegate: presence, load, last seen, agent +
  protocol version.

query returns effective capabilities only, and only to
oz-authenticated/submitter callers (§ auth) — availability is
oz-only information. query is read-only; choosing among matches and
deciding what a match means is consumer policy.

### discovery feeds enumeration

three sources feed the registry the query api reads. they differ in
trust, and the difference is the design:

1. **seeded**: an explicit config list (name, url or tailnet name,
   granted capabilities, concurrency cap). seeded delegates persist
   in the list through any network loss, shown offline. enrollment
   is the pond shape: operator creates the delegate, token shown
   once, sha256 stored, token placed in the agent's env by hand.
2. **tailscale**: tailnet presence is a strong trust signal — the
   tailnet is oz's devices only. a tailnet peer that answers the
   delegate hello probe auto-adds to the maintained list as usable,
   with at most a one-time first-use approval by oz; after that it
   is trusted, with no heavyweight enrollment ceremony. a scoped
   token still exists (minted at approval, delivered to the agent
   over the tailnet, stored 0600 agent-side, sha256 registry-side) —
   it is invisible in normal use, and it is what makes revocation
   and per-delegate scoping possible. peer enumeration is
   `/opt/hatch/bin/tailscale status` text output (no `--json`
   exists; name + addresses, tab/comma separated), then a hello
   probe per peer (`GET /delegate/hello` on the agent's probe
   listener) — appearing in status proves enrollment, not
   reachability or that a delegate service is running. only a peer
   that answers as a delegate service is listed.
3. **mDNS / local network**: candidate-only. a locally discovered
   agent appears as a candidate and can receive nothing until oz
   approves it explicitly and it enrolls with a token. local network
   presence is not identity.

the agent's inbound surface is the hello probe + one-time enrollment
delivery only. messages are never pushed inbound: the agent polls
its inbox outbound, so nat, sleep, and a laptop on coffee-shop wifi
need zero inbound plumbing beyond the tailnet probe. enrollment
delivery is accepted only while unenrolled (or from the
already-pinned registry for rotation), and an agent may pin an
allowed registry url in config; a local reset (delete the stored
credential) is the escape hatch. on the lenovo this whole path
composes with local-agent (§ local-agent composition) rather than
standing beside it.

### registry: the maintained delegate list

casu's delegate module is the registry/list maintainer of record
(§ casu); each consumer keeps its own operational registry
instantiated from the same library shapes, seeded from casu's list.

a delegate record carries:

- identity: `delegate_id` (`dlg_` + 12 hex), name, origin
  (`seeded|tailscale|mdns|zero`), endpoint/tailnet name, hostname.
- state: `candidate` (mdns, unapproved) → `discovered` (tailscale,
  awaiting first-use approval) → `enrolled` (token minted, trusted);
  seeded delegates are enrolled at creation. liveness is separate:
  `online|offline` from heartbeat age, plus `busy` at effective
  concurrency. revoked is terminal for new delivery (§ auth).
- `last_seen`, agent version, protocol version.
- granted/advertised/effective capabilities and concurrency
  (§ registration), load + host facts from heartbeat, and the speed
  profile — query input, so "juice certain things more heavily" is
  consumer policy over named entries with known speeds, not folklore
  about which box is fast.

maintenance rules:

- discovery adds; falling off the network removes. an unapproved
  discovered/candidate delegate that vanishes from discovery is
  deleted from the list. an enrolled delegate that vanishes goes
  `offline` and leaves the available projection, but its enrollment
  record persists so trust and token survive a laptop sleep; seeded
  delegates persist identically. revocation deletes trust, not
  history: the record stays, marked revoked, for audit.
- corrupt registry state is quarantined (moved aside with a
  timestamp, logged loudly), never silently reset to empty. (pond's
  `delegates.json` silent-loss behavior is the one pond behavior
  explicitly not extracted; the pond agent's hold-store quarantine
  is the pattern.)
- availability reporting is oz-only (§ auth). no public endpoint
  reveals delegate presence, load, or capabilities.

### relay

a consumer sends a control message + payload + artifact references,
addressed one of two ways:

- **by delegate**: explicit `delegate_id` or name. only that
  delegate's inbox receives it — the local delegate included;
  addressing the vm is the same act as addressing the lenovo.
- **by capability criteria**: the same criteria shape as query,
  resolved to one delegate at send time. the delivery receipt names
  the delegate chosen, so the consumer always knows where its
  message went.

the control message carries: `message_id`, idempotency key,
capability name, submitter identity, reply routing (consumer
identity + correlation id), artifact references, ttl/deadline, and
the opaque payload. the core validates shape, auth, and addressing;
it never interprets capability or payload.

delivery semantics, explicit:

- **at-least-once** delivery to the agent inbox, with the
  idempotency key deduplicated agent-side (a redelivered message
  does not re-dispatch its handler) and reply-side (a redelivered
  reply does not re-fire the consumer callback).
- **offline queue with ttl**: a message for an offline delegate (or
  criteria matching no online delegate) queues until the delegate
  polls or the ttl expires; expiry is a named nack back to the
  consumer (`delegate_unavailable` / `no_delegate_matches`), never a
  silent drop and never a silent reroute. a sender may set
  no-queue and get the nack immediately.
- **ack/nack**: the relay acks acceptance (queued or deliverable)
  with the resolved delegate named; the agent acks inbox receipt
  and handler dispatch, or nacks with a named reason (unknown
  capability, handler unavailable, caps refused, grant refused).
  nacks are relay messages back to the consumer, not log lines.
- **reply routing**: handler output returns as reply messages
  addressed to the sending consumer by correlation id — result
  replies, and **progress/event** replies as first-class relay
  message types (`{correlation_id, stage, fraction?, note?}`,
  payload opaque beyond that). progress is advisory; heartbeat and
  inbox polling are the liveness signals.
- **cancel is a control message**: the consumer sends a cancel
  naming the original `message_id`; the agent kills the handler
  tree if running, drops it if still queued, and replies with the
  disposition. cancelling is not a privileged core verb — it is
  addressed, queued, acked, and idempotent like any message.

agent side: the agent polls its inbox outbound (nat/sleep), takes
messages up to its effective concurrency, and dispatches each to the
locally registered handler for its capability. handlers advertise
capabilities at registration; a message for a capability with no
local handler (stale advertisement, grant narrowed since) is nacked
named, not executed some other way. finished handler output is held
durably before the first reply/upload attempt (pond hold-store
pattern: persist-before-delivery, bounded persisted retries,
stranded-with-reason, never delete held bytes).

payload/artifact transfer is chunked and resumable in both
directions, with no 50mb pond cap (kinesys proof package: 26mb;
outputs run to 231mb). protocol per artifact: declare
`{name, bytes, sha256, chunk_bytes}`, upload/download chunks by
index (each chunk independently acknowledged, re-sending a chunk is
idempotent), query received-chunk status to resume after a drop,
complete only when the assembled sha256 matches. chunk size default
4mib; per-handler package caps still apply (§ resource caps) —
chunking removes the transport ceiling, not the policy ceiling.
staged artifacts live outside any consumer library dir; a startup
sweep deletes staging no live message can complete;
delegate-supplied paths are never trusted (names are validated,
storage paths are derived registry/consumer-side).

delegate-zero, generalized: every execution site is a delegate
entry with capabilities, speed profile, and presence; "run it here"
is addressing the local delegate. the consumer's own workers are
that local entry (`dlg_zero`, named for the site — vm, ec2, … — no
token, never revocable), dispatched in-process through the same
relay: same addressing, queueing, caps, and reply path, no priority
shortcut. capability restriction + one-shot probe levers are config
(pond precedent).

result delivery names where the work ran: every reply/delivery view
carries `delegate_name` and a `result_delivery` naming the delegate
that handled it plus, per output artifact, the consumer-side path
and the delegate-local path where the artifact lives on that
machine. an artifact on the vm is not openable by oz locally, and
one on the lenovo is — delivery says which, with the path, instead
of leaving oz to guess which machine holds the file. agents keep
outputs under their workdir `results/<message_id>/` so the named
path stays true.

## extensions: properties vendor their own vocabulary

a property may vendor its own delegate extension if it wants the
delegate protocol to speak something specific about its domain. it
does not have to: plain relayed control messages + payloads are
enough, and core ferries the bytes blissfully ignorant either way.

an extension is three things, all owned by the property: a handler
registered on the agent under a capability name, a capability
schema (what the advertisement's version/attributes mean), and a
message vocabulary (control message, progress, and reply payload
shapes). the seam is fixed so extensions plug in without core
changes: agent side, registering a handler advertises its
capability and receives relayed messages addressed to it, with
progress/cancel reporting and reply + output artifacts; consumer
side, querying by the extension's capability criteria and shipping
control messages is the whole integration. versioning is the
extension's problem, advertised as capability version/attributes
so consumers can check compatibility through enumeration. unknown
capabilities nack dead-letter with a named error; handlers stay
named and pre-authorized, never caller-supplied command lines, and
the local-agent grant (§ local-agent composition) authorizes
extension capabilities by name. builtin `echo` and `render-stub`
are extensions in exactly this shape; `delegate_jobs` is a consumer
pattern that extensions may speak or ignore.

## amendment: scoped fetch delegation (delegate-fetch.md)

`delegate-fetch.md` is the contract for one scoped consumer of
this system: read-only public acquire (youtube-transcript,
article-text, media) through registered kind adapters. three
rules there supersede the general shapes above, for fetch jobs
only:

- **no per-job approval.** the kind adapter's payload schema and
  caps are the scope, and scope is the control. installing a
  capability or widening an adapter is the oz decision; jobs
  inside an installed adapter never ask. publishing and other
  side-effecting extensions keep the approval binding
  (`delegate-extensions.md`).
- **transitive delegation.** fetch instances delegate to each
  other from the delegate list, envelope carrying the visited
  chain: never the same job back to the delegating source (or
  any visited instance), hop cap bounds the chain. routing
  filters by capability + wall state, preference order
  prioritizes.
- **tailnet presence is the auth** for fetch instances:
  enrollment is installing on a tailnet machine, no token
  ceremony or first-use approval. the three-layer auth below
  still governs general delegate compute.

everything else above stands: relay + discovery core, oz-only
availability, resource caps, breaker dialect, artifact rules.

## consumer pattern layer: delegate_jobs (reference pattern)

job semantics are a consumer pattern on top of relay + query, not
core. `delegate_jobs` is the reference pattern — the slice 1
implementation retained above the thin core, so kinesys/pond job
semantics remain available without the core knowing what a job is.
the core relay must not depend on this layer; consumers may use it,
fork it, or ignore it and speak relay directly.

the pattern gives a consumer: submit creates a job
`{job_id, capability, handler, payload (opaque), input_artifacts[],
routing_policy, submitter, deadline?, max_attempts}`. assignment is
consumer-side: the pattern queries enumeration for delegates
effective for the capability, applies routing policy, picks one,
and sends it a control message + payload. there is no core claim
race — no delegate claims from a shared queue; the consumer assigns
by querying + sending, and the delivery receipt names the assignee.

routing policy, per job, chosen by oz's option in the consumer ui.
a job may also name an explicit target delegate (by name or id):
only that delegate is assigned, the local delegate included. with
`prefer`, an offline explicit target falls back named
(`target_delegate_offline`); with `require` it queues to deadline.

- `auto`: delegate if one is available and effective for the
  capability, else delegate-zero/local, else queue.
- `prefer`: delegate preferred; if none is available, fall back to
  local — and the fallback is **named** in job status
  (`backend: local, fallback_reason: no_delegate_online`), never
  silent.
- `require`: delegate only. queues until a delegate is assigned or
  the job deadline passes, then fails named
  (`delegate_unavailable`). never quietly runs locally.
- `never`: local only; delegates never see it. (public-user jobs are
  effectively `never`, enforced by the auth gate, not by trusting a
  flag.)

lease is a consumer-side timeout, not a core claim: assignment
starts a 600s lease in the pattern, renewed by progress/event reply
messages from the handler. lease expiry means the delegate vanished,
not that the job failed: the pattern reassigns (query + send again,
same `job_id`, attempt unchanged) or requeues; a job cancelled while
leased is dropped on expiry, not reassigned. assignment counts
already-active leases against effective concurrency from query, so a
restarted consumer cannot over-assign past a delegate's live work.

progress replies update job status for the consumer ui. cancel sends
the relay cancel control message; a job cancelled while queued is
never sent. completion racing a cancel resolves
first-complete-wins vs tombstone rules in the consumer callback
(pond precedent: discard with a named reason).

complete: the handler's result reply carries output artifact
references (chunked, sha256-verified) and an opaque result. the
consumer registration callback runs inside the pattern's atomic
section and may veto with `discarded: <reason>` (tombstone veto).
idempotent: retry with the same sha acks `already_done`; first
complete wins; a second delegate's bytes are discarded.

failure classes: fail replies carry a class; the pattern may
re-derive it from evidence rather than trusting the agent's flag
(pond re-derives its wall signature):

- **environment** (machine/egress poisoned, job innocent — pond's
  wall): reassign immediately, attempt unchanged, per-(delegate,
  capability) streak increments, and that delegate is excluded from
  reassignment of that job for 900s (another delegate may take it at
  once; exclusion always expires so a lone delegate is never
  starved).
- **ordinary** (job bad): attempt increments, requeue until
  `max_attempts` (default 3), then `failed`.
- **terminal** (no retry can help): fail now, no attempts burned.

breaker per (delegate, capability), held consumer/pattern-side: 5
consecutive environment failures pause that capability on that
delegate 30m, doubling to a 4h cap, exactly one half-open probe job
after the pause; success fully resets; ordinary failure only
releases the probe slot. the pattern never assigns a paused
capability except the probe; the agent independently nacks if handed
work its grant/caps forbid. dispositions reply
`requeued|failed|cancelled`; every assign/complete/fail/hello/revoke
is one grep-able audit line with delegate name + job id +
disposition.

## auth: oz only, three layers

delegate compute is oz's, and the gate is enforced at three
independent layers so one bug does not burn the laptop:

1. **consumer session gate**: the per-job use-delegate option exists
   only for an oz-authenticated session in the consumer service,
   checked server-side on every delegate send, fail closed.
   use-delegate on a public/unauthenticated/non-oz request is `403`,
   never a silent local fallback (silent fallback hides gate bugs)
   and never a silent delegate run. caller-asserted identity fields
   (form `user_id`, etc.) never satisfy the gate — only the session
   account.
2. **submitter credential**: each consumer service holds its own
   scoped credential for relay send, enumeration/query, reply
   receipt, and artifact transfer, hashed at rest, rotatable per
   service. a shared service api token that frontends/bots also hold
   is not a submitter credential.
3. **signed grant scope** (lenovo): local-agent's passkey-signed
   delegate grant names the allowed handler capabilities,
   submitters, caps, and workspace (§ local-agent composition). the
   laptop re-checks everything; discovery can be stale or wrong,
   submit cannot.

delegate agent tokens are scoped by endpoint (hello, heartbeat,
inbox, reply, artifacts) and rejected everywhere else, including
public status. revocation stops new delivery immediately; reply and
artifact transfer under an already-delivered message still land, so
in-flight artifacts are not stranded. tokens are shown once (seeded
path) or delivered invisibly (tailscale path), stored only as
sha256, compared constant-time. no consumer secret (harness token,
groq key, …) ever ships inside a payload; handler env is scrubbed,
named inheritance only.

availability, registry, enumeration, and assignment detail are
reported only to oz-authenticated callers. telling the public
internet whether oz's laptop is awake and idle is free
reconnaissance.

## resource caps (the laptop stays oz's)

caps are enforced delegate-side, by the agent/handler host, whatever
pattern or consumer sent the message:

- concurrency: default 1 handler execution at a time, global across
  capabilities (not per grant), hard cap 2. effective concurrency
  is min(granted, advertised) (§ registration).
- disk floor: refuse/queue when free space would fall under the
  floor plus package size; checked pre-send (query attributes) and
  pre-start (agent). delegate workspace is quota'd; message dirs are
  cleaned after fetch or expiry, success and failure both.
- per-handler caps: max package bytes, max execution seconds (tree
  kill at the cap), max output bytes.
- pause/kill: oz can pause delegation (stop new starts; optionally
  kill running) locally and by signed action; revoke-all remains the
  blunt kill switch and needs no network.
- courtesy: delegate work runs below-normal process priority so the
  laptop stays usable while oz is on it; idle/battery gating is a
  later refinement, named not built.
- duration/deadline interplay: work that outlives its consumer
  deadline gets a cancel control message, not orphaned; laptop
  sleep/restart mid-execution surfaces as a named nack/timeout to
  the consumer, never a hang.

## local-agent composition (lenovo)

on the lenovo, delegate is a **new grant kind inside local-agent** —
not a separate daemon with its own trust root, and not the exec
allowlist as steady state (exec grants' 60m ttl turns oz's phone into
a render queue; exec-allowlist remains the slice-1 proof/fallback
shape under existing grants).

- standing delegate grant: passkey-signed once through the existing
  proposal/approve ceremony, authorizing handler capabilities (exact
  program entries + argv templates per handler, exec-entry shape)
  and submitter identities, plus workspace root and the
  § resource caps. ttl long but finite (30d default), renewable by
  re-signing, revocable anytime (signed revoke, local cli,
  revoke-all).
- persistence exception, named: a standing grant survives restart,
  so signed bytes + signature persist to disk and are re-verified at
  startup against pinned approver keys; corrupt/unverifiable = no
  delegate. every other grant kind stays memory-only.
- job tools `delegate_submit|status|fetch|cancel` are
  consumer-pattern surface (`delegate_jobs`), not core: they join
  the existing tool surface for consumers using the pattern, while
  the core underneath is query + relay send + inbox/reply.
  submitter token authenticates the service, the grant authorizes
  the handler capability, both required. bulk transfer is chunked,
  sha256-manifested blobs landing only in the delegate workspace
  (or a pull from a casu-side package store with a per-message
  capability; either way manifest verified before exec, result fetch
  symmetric).
- audit: every send/dispatch/start/exit/reply/fetch/cancel/refusal
  in the existing hash-chained log with handler capability,
  submitter, package hash, execution seconds. one log, one verify
  command. audit-before-mutation and unwritable-audit-refuses hold
  as they do today.
- the go agent in this library is the same code shape local-agent
  absorbs: hello/heartbeat/inbox-poll/transfer/handler runtime as a
  library, grant verification + audit from local-agent. until that
  slice lands, the standalone agent runs only where oz explicitly
  starts it; it does not get installed on the lenovo by this spec.

## casu: registry maintainer + workpath route-as-data

casu's delegate module (today observation-only: signed host reports,
no execution) grows the maintained list: discovery sources (seeded
config, tailscale peer scan + hello probe, mdns candidates),
first-use approvals, enrollment records, capability advertisements,
and live status/load — the enumeration source consumers query. the
library implements relay + query; casu maintains the list and
remembers; consumer patterns decide assignment. heavy renders never
land on ec2 by accident (existing ruling, now enforceable as
capability criteria + routing data).

workpaths stop being prose about routes: a workpath record carries
`route` as data — current route (`vm|delegate:<id>|local`), possible
delegates (resolved live from the registry), and the
capability/resource requirements a consumer matches on. route
resolution is a capability query against enumeration, not a stored
pointer: kinetic-video's route resolves from the live delegate list
instead of pointing at a kb topic. doctor flags join the delegate
verb's existing set: delegate candidate awaiting approval,
enrolled-but-offline past a threshold, pattern-reported breaker
open, disk floor breached.

## consumer enactments

### kinesys (first python consumer)

prerequisite, blocking: kinesys has **no auth at all** today — no
session exists to gate on. the oz gate must be built first (durable:
real session auth, passkey rp = property host per standing rule, or
the planned discord oauth; bridge: a short-lived signed assertion
from a surface that already knows oz, verified server-side). until
then a `use_delegate` flag would be curl-able by anyone, so it does
not ship. fail closed, server-side, every delegate render; the job
being delegated is bound to oz.

enactment shape once auth exists, on the `delegate_jobs` pattern:
`RenderBody.use_delegate` (plus routing policy), checked in
`render_job()` after existing validation/compilation (cheap,
fail-fast, stays on the box); delegate render task beside the local
one at the `enqueue_render`/`run_render` seam. assignment queries
enumeration for capability `kinesys-render` with ffmpeg present
(plus os/ram/disk criteria), picks the lenovo, and ships a control
message + package payload: `render_plan.py` argv + the files it
names + whole `pipeline/` (2.1mb, minus tests/pycache) + font file
passed via `--font` + pipeline git branch/sha, which the delegate
reports back. render only — prepare (transcribe/align) stays on the
box with its groq/cache. package-size cap well under the upload
caps, checked before transfer (assets worst case ~5gb must never
ship). progress/event replies feed render status; status records
backend + delegate id + package bytes + transfer/render seconds;
`video.mp4` + `render-timing.json` + log tail return as artifacts in
the result reply, delivery naming delegate + artifact paths. ui
toggle renders only for oz sessions when a delegate is available;
server re-checks regardless.

### gigglebitch (js consumer is the named next slice)

gigglebitch already has sessions + owners; its gate is session
account ∈ delegate accounts (dedicated env, not the caller-asserted
form `user_id`, not the shared api token). renders are synchronous
with no job model, so delegate renders become its one async job type
on the `delegate_jobs` pattern (submit → poll → fetch); sync local
path untouched, previews never delegate. package = {image, resolved
dsl/steps, seed, engine preference}; `PYTHONHASHSEED=0` or rust
engine, and which engine rendered is reported back. the javascript
consumer library implementing this protocol for gigglebitch's js
surfaces is the named next slice after the thin-core refactor
(§ slices) — the wire protocol is language-neutral, and the js
library is contract-tested against it; the python library can serve
the api side first if oz wants the feature before the js lib.

### pond (adoption, not rewrite)

pond's protocol is the ancestor of this one; pond adopts the library
behind its existing endpoints (capabilities = sources, payload =
track identity, complete callback = pattern registration with
tombstone veto) when oz calls it. nothing in slice 1 or 1.5 modifies
pond.

## slices

1. **shipped**: spec + repo `casuconsulto/delegate`: python library
   + go agent, registry + discovery (seeded + tailscale scan/probe +
   first-use approval state; mdns candidate ingest),
   heartbeat/capabilities, job claim/lease/progress/cancel, chunked
   artifact round trip both directions with sha256, echo/render-stub
   handlers, proven end to end vm-locally (real http, >50mb
   artifact, offline fallback cases named; the vm-local agent is a
   delegate entry named for the vm, delivery naming delegate +
   path). no deploy, no lenovo contact.
1.5. **thin-core refactor** (this amendment): core reduced
   to registration/heartbeat + enumeration/query + relay (addressing
   by id/name or capability criteria, at-least-once + idempotency,
   offline queue with ttl, ack/nack, progress/event + cancel as
   relay messages, chunked transfer, delegate-zero in-process
   dispatch); slice 1 job lifecycle retained as the `delegate_jobs`
   consumer pattern above it, core with no dependency on the
   pattern; contract tests cover relay/query directly and the
   pattern on top. no deploy, no lenovo contact.
2. gigglebitch enactment + javascript consumer library
   (contract-tested against this protocol).
3. casu registry maintainer + workpath route-as-data; kinesys auth
   prerequisite, then kinesys enactment; local-agent delegate grant
   kind on the lenovo (oz-approved install, signed grant).
4. pond adoption; mdns listener; idle/battery gating; priority
   scheduling beyond fifo assignment order.

## open calls for oz

- first-use approval surface: casu panel, phone approve page (reuse
  local-agent proposal queue), or cli — slice 1 implements the state
  machine + api, surface is oz's pick.
- standing grant ttl default (30d proposed) and whether renewal is
  silent-if-unchanged or always a ceremony.
- kinesys auth route: passkey session vs discord oauth vs signed
  assertion bridge.
- gigglebitch delegate renders: async job type (recommended) vs
  sync with a named longer timeout.
- discord git feed for the delegate repo: #git-projects (new project
  repo, all commits served) unless oz wants it in #git-log.

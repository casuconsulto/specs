# delegate system

status: ratified 2026-12-23, build slice 1 (spec + library + tests + repo).
later slices named below build when their prerequisites land; canonical
flips, deploys, and touching the lenovo are oz's calls, never implied
by this spec.

provenance: [provenance/delegate-system.provenance.md](provenance/delegate-system.provenance.md)

## idea in one paragraph

oz's services sometimes need more compute than the box they run on —
a kinesys render, a gigglebitch image, a pond download. a delegate is
another machine oz controls (first: the lenovo over tailscale, while
oz is using it) that takes that work as jobs. one shared library owns
the whole shape — discovery, the maintained delegate list, enrollment,
heartbeat/capabilities, job claim/lease, chunked artifact transfer,
failure classes, resource caps — so each service adds a per-job
use-delegate option instead of growing its own remote-execution code.
only oz can trigger delegate compute. ever. a public user of any
consumer service must never be able to spend laptop cycles, and
whether a delegate is even online is oz-only information.

## terms (glossed once)

- **master**: the library half inside a consumer service (kinesys,
  gigglebitch, pond). it queues jobs, routes them, verifies results.
- **agent**: the program on the delegate machine. it claims jobs,
  runs a named workload, returns artifacts. one agent binary serves
  every consumer; workloads are named handlers, not arbitrary shell.
- **delegate**: one enrolled agent instance in the registry, with a
  name, capabilities, speed profile, presence, and a state. every
  execution site is a delegate entry — lenovo, vm, ec2, cloudzy,
  macbook — none is a special case outside the system. the vm is a
  delegate. delegate-zero is the generalized form: a master's own
  local workers are its local delegate entry, claiming through the
  same path (pond precedent), and "run it here" is just routing to
  the local delegate.
- **capability**: an opaque string the master routes on, e.g.
  `kinesys-render`, `gigglebitch-render`, `pond-download`. the library
  never inspects job payloads.
- **artifact**: a file moving either direction (job package in,
  result out), transferred in chunks, verified by sha256.
- **lease**: a time-boxed claim on one job by one delegate. expiry
  returns the job to the queue; the job did not fail, the delegate
  vanished.
- **workload**: a named, pre-authorized handler on the agent
  (`echo`, `kinesys-render`, …). a job names a workload + capability;
  it never carries a command line.

## language choices

- **agent: go, single static binary, windows + linux.** matches
  local-agent (go stdlib, windows service on the lenovo), so the
  delegate grant kind (§ local-agent composition) lands in a codebase
  that already speaks the language, and one binary cross-compiles
  with no runtime install on the laptop.
- **master library: python first.** kinesys and gigglebitch are both
  python/fastapi; pond's master is python stdlib. the python master
  is stdlib-only so pond can adopt it without new deps.
- **wire protocol: language-neutral http + json + raw chunk bodies.**
  a javascript master library for gigglebitch's js surfaces is a named
  later slice (§ slices); it implements the same protocol, proven by
  the same contract tests. no language owns the protocol.

## discovery

three sources feed the registry. they differ in trust, and the
difference is the design:

1. **seeded**: an explicit config list (name, url or tailnet name,
   granted capabilities, concurrency cap). seeded delegates persist
   in the list through any network loss, shown offline. enrollment is
   the pond shape: operator creates the delegate, token shown once,
   sha256 stored, token placed in the agent's env by hand.
2. **tailscale**: tailnet presence is a strong trust signal — the
   tailnet is oz's devices only. a tailnet peer that answers the
   delegate hello probe auto-adds to the maintained list as usable,
   with at most a one-time first-use approval by oz; after that it is
   trusted, with no heavyweight enrollment ceremony. a scoped token
   still exists (minted at approval, delivered to the agent over the
   tailnet, stored 0600 agent-side, sha256 master-side) — it is
   invisible in normal use, and it is what makes revocation and
   per-delegate scoping possible. peer enumeration is
   `/opt/hatch/bin/tailscale status` text output (no `--json` exists;
   name + addresses, tab/comma separated), then a hello probe per
   peer (`GET /delegate/hello` on the agent's probe listener) —
   appearing in status proves enrollment, not reachability or that a
   delegate service is running. only a peer that answers as a
   delegate service is listed.
3. **mDNS / local network**: candidate-only. a locally discovered
   agent appears as a candidate and can claim nothing until oz
   approves it explicitly and it enrolls with a token. local network
   presence is not identity.

the agent's inbound surface is the hello probe + one-time enrollment
delivery only. jobs are never pushed inbound: the agent polls the
master outbound (claim), so nat, sleep, and a laptop on coffee-shop
wifi need zero inbound plumbing beyond the tailnet probe. enrollment
delivery is accepted only while unenrolled (or from the already-pinned
master for rotation), and an agent may pin an allowed master url in
config; a local reset (delete the stored credential) is the escape
hatch. on the lenovo this whole path composes with local-agent
(§ local-agent composition) rather than standing beside it.

## registry: the maintained delegate list

casu's delegate module is the registry/list maintainer of record
(§ casu); each consumer master keeps its own operational registry
instantiated from the same library shapes, seeded from casu's list.

a delegate record carries:

- identity: `delegate_id` (`dlg_` + 12 hex), name, origin
  (`seeded|tailscale|mdns|zero`), endpoint/tailnet name, hostname.
- state: `candidate` (mdns, unapproved) → `discovered` (tailscale,
  awaiting first-use approval) → `enrolled` (token minted, trusted);
  seeded delegates are enrolled at creation. liveness is separate:
  `online|offline` from heartbeat age (30s heartbeat, 120s silence =
  offline), plus `busy` when active leases reach effective
  concurrency. revoked is terminal for new work (§ auth).
- `last_seen`, agent version, protocol version.
- capabilities in three separate fields, never conflated:
  **granted** (operator/casu allows), **advertised** (agent hello
  claims), **effective** (intersection — what routing may use). same
  three-way split for concurrency. a hello that advertises less today
  narrows effective today and widens again when the agent advertises
  more; it never permanently rewrites the grant. (pond conflated
  these and hello narrowed forever; that behavior is not extracted.)
- load + host facts from heartbeat (§ heartbeat), and a speed
  profile (cpu, concurrency, os/arch, measured job timings as they
  accumulate) — routing input, so "juice certain things more
  heavily" is policy over named entries with known speeds, not
  folklore about which box is fast.
- breaker state per capability (§ failure classes).

maintenance rules:

- discovery adds; falling off the network removes. an unapproved
  discovered/candidate delegate that vanishes from discovery is
  deleted from the list. an enrolled delegate that vanishes goes
  `offline` and leaves the available projection, but its enrollment
  record persists so trust and token survive a laptop sleep; seeded
  delegates persist identically. revocation deletes trust, not
  history: the record stays, marked revoked, for audit.
- corrupt registry state is quarantined (moved aside with a timestamp,
  logged loudly), never silently reset to empty. (pond's
  `delegates.json` silent-loss behavior is the one pond behavior
  explicitly not extracted; the pond agent's hold-store quarantine is
  the pattern.)
- availability reporting is oz-only (§ auth). no public endpoint
  reveals delegate presence, load, or capabilities.

## heartbeat and capabilities

agent hello (on start and reconnect) advertises: agent + protocol
version, hostname, os/arch, capabilities, self concurrency cap,
workload versions (e.g. kinesys pipeline git sha — version identity
is reported, never assumed), and host facts. master replies with
heartbeat/lease timings and a minimum agent version; below the floor
is `426` with an explanation, not a silent refusal.

heartbeat every 30s carries: active job count + ids, load, disk
free/total bytes, cpu count, ram total/free, os, ffmpeg version,
python version, service/workload versions, paused flag, and
self-reported breaker state per capability. master-observed outcomes
win over reported breaker state, except a delegate reporting itself
walled is honoured — it knows its own egress/machine.

## job lifecycle

submit (consumer-side, oz-gated — § auth) creates a job:
`{job_id, capability, workload, payload (opaque), input_artifacts[],
routing_policy, submitter, deadline?, max_attempts}`.

routing policy, per job, chosen by oz's option in the consumer ui.
a job may also name an explicit target delegate (by name or id):
only that delegate may claim it, the local delegate included —
routing to the vm is the same act as routing to the lenovo. with
`prefer`, an offline explicit target falls back named
(`target_delegate_offline`); with `require` it queues to deadline.

- `auto`: delegate if one is available and effective for the
  capability, else delegate-zero/local, else queue.
- `prefer`: delegate preferred; if none is available, fall back to
  local — and the fallback is **named** in job status
  (`backend: local, fallback_reason: no_delegate_online`), never
  silent.
- `require`: delegate only. queues until a delegate claims it or the
  job deadline passes, then fails named
  (`delegate_unavailable`). never quietly runs locally.
- `never`: local only; delegates never see it. (public-user jobs are
  effectively `never`, enforced by the auth gate, not by trusting a
  flag.)

claim/lease: agent polls claim with its free slots; master assigns
leases under one lock, honouring effective concurrency, per-capability
concurrency + cooldown pacing, breaker state, and environment-failure
re-claim exclusion. lease is 600s, renewed at half-life by the agent;
renewal answers `404` unknown / `409` expired. expiry requeues with
attempt unchanged; a cancelled-while-leased job is dropped on expiry,
not requeued. claim counts already-active leases against the cap, so
a restarted agent cannot over-claim past its own live leases.

input transfer: the job package (kinesys proof package: 26mb; outputs
run to 231mb) moves as chunked artifacts in both directions — there
is no 50mb pond cap. protocol per artifact: declare
`{name, bytes, sha256, chunk_bytes}`, upload/download chunks by index
(each chunk independently acknowledged, re-sending a chunk is
idempotent), query received-chunk status to resume after a drop,
complete only when the assembled sha256 matches. chunk size default
4mib; per-workload package caps still apply (§ resource caps) — chunking
removes the transport ceiling, not the policy ceiling. staged
artifacts live outside any consumer library dir; a startup sweep
deletes staging no live lease can complete; delegate-supplied paths
are never trusted (names are validated, storage paths are derived
master-side).

progress: agent reports `{lease_id, stage, fraction?, note?}`; master
stores it on the job for the consumer ui. progress is advisory;
lease renewal is the liveness signal.

cancel: consumer/oz cancels → job marked cancelled; agent learns on
its next progress/renew response (`cancelled: true`) and kills the
workload tree; a job cancelled while queued never leases. completion
racing a cancel resolves first-complete-wins vs tombstone rules in
the consumer callback (pond precedent: discard with a named reason).

complete: agent uploads output artifacts (chunked, sha256-verified),
then completes with `{lease_id, artifacts: [{name, sha256, bytes}],
result (opaque)}`. the consumer registration callback runs inside
the master's atomic section and may veto with `discarded: <reason>`.
idempotent: retry with the same sha acks `already_done`; first
complete wins; a second delegate's bytes are discarded. agent-side,
finished work is held durably before the first upload attempt
(pond hold-store pattern: persist-before-delivery, bounded persisted
retries, stranded-with-reason, never delete held bytes).

delegate-zero, generalized: every execution site is a delegate
entry with capabilities, speed profile, and presence; masters route
by policy/capability/target, and "run it here" is routing to the
local delegate. the master's own workers are that local entry
(`dlg_zero`, named for the site — vm, ec2, … — no token, never
revocable) claiming through the identical path: same leases, caps,
pacing, breakers, no priority. capability restriction + one-shot
probe levers are config (pond precedent).

result delivery names where the work ran: every job view carries
`delegate_name` and a `result_delivery` naming the delegate that ran
it plus, per output artifact, the master-side path and the
delegate-local path where the artifact lives on that machine. an
artifact on the vm is not openable by oz locally, and one on the
lenovo is — delivery says which, with the path, instead of leaving
oz to guess which machine holds the file. agents keep outputs under
their workdir `results/<job_id>/` so the named path stays true.

## failure classes and breakers

fail reports carry a class; master may re-derive it from evidence
rather than trusting the agent's flag (pond re-derives its wall
signature):

- **environment** (machine/egress poisoned, job innocent — pond's
  wall): requeue immediately, attempt unchanged, per-(delegate,
  capability) streak increments, and that delegate cannot re-claim
  that job for 900s (another delegate may claim at once; exclusion
  always expires so a lone delegate is never starved).
- **ordinary** (job bad): attempt increments, requeue until
  `max_attempts` (default 3), then `failed`.
- **terminal** (no retry can help): fail now, no attempts burned.

breaker per (delegate, capability): 5 consecutive environment
failures pause that capability on that delegate 30m, doubling to a 4h
cap, exactly one half-open probe job after the pause; success fully
resets; ordinary failure only releases the probe slot. routing never
offers a paused capability except the probe. agent mirrors the
breaker and declines-and-defers if handed forbidden work.

dispositions reply `requeued|failed|cancelled`; every claim/complete/
fail/hello/revoke is one grep-able audit line with delegate name +
job id + disposition.

## auth: oz only, three layers

delegate compute is oz's, and the gate is enforced at three
independent layers so one bug does not burn the laptop:

1. **consumer session gate**: the per-job use-delegate option exists
   only for an oz-authenticated session in the consumer service,
   checked server-side on every delegate job, fail closed. use-delegate
   on a public/unauthenticated/non-oz request is `403`, never a
   silent local fallback (silent fallback hides gate bugs) and never
   a silent delegate run. caller-asserted identity fields (form
   `user_id`, etc.) never satisfy the gate — only the session account.
2. **submitter credential**: each consumer service holds its own
   scoped credential for delegate submit/status/fetch/cancel, hashed
   at rest, rotatable per service. a shared service api token that
   frontends/bots also hold is not a submitter credential.
3. **signed grant scope** (lenovo): local-agent's passkey-signed
   delegate grant names the allowed workloads, submitters, caps, and
   workspace (§ local-agent composition). the laptop re-checks
   everything; discovery can be stale or wrong, submit cannot.

delegate agent tokens are scoped by endpoint (hello, heartbeat, claim,
renew, progress, artifact chunks, complete, fail) and rejected
everywhere else, including public status. revocation stops new work
immediately; renew/upload/complete/fail under an already-held lease
still land, so in-flight artifacts are not stranded. tokens are shown
once (seeded path) or delivered invisibly (tailscale path), stored
only as sha256, compared constant-time. no consumer secret (harness
token, groq key, …) ever ships inside a job package; workload env is
scrubbed, named inheritance only.

availability, registry, and job-routing detail are reported only to
oz-authenticated callers. telling the public internet whether oz's
laptop is awake and idle is free reconnaissance.

## resource caps (the laptop stays oz's)

- concurrency: default 1 delegate job at a time, global across
  workloads (not per grant), hard cap 2. effective concurrency is
  min(granted, advertised) (§ registry).
- disk floor: refuse/queue when free space would fall under the floor
  plus package size; checked pre-submit and pre-start. delegate
  workspace is quota'd; job dirs are cleaned after fetch or expiry,
  success and failure both.
- per-workload caps: max package bytes, max job seconds (tree kill
  at the cap), max output bytes.
- pause/kill: oz can pause delegation (stop new starts; optionally
  kill running) locally and by signed action; revoke-all remains the
  blunt kill switch and needs no network.
- courtesy: delegate jobs run below-normal process priority so the
  laptop stays usable while oz is on it; idle/battery gating is a
  later refinement, named not built.
- duration/lease interplay: a job that outlives its consumer deadline
  is cancelled, not orphaned; laptop sleep/restart mid-job surfaces
  as failed/interrupted to the consumer, never a hang.

## local-agent composition (lenovo)

on the lenovo, delegate is a **new grant kind inside local-agent** —
not a separate daemon with its own trust root, and not the exec
allowlist as steady state (exec grants' 60m ttl turns oz's phone into
a render queue; exec-allowlist remains the slice-1 proof/fallback
shape under existing grants).

- standing delegate grant: passkey-signed once through the existing
  proposal/approve ceremony, naming allowed workloads (exact program
  entries + argv templates, exec-entry shape), allowed submitter
  identities, workspace root, and the § resource caps. ttl long but
  finite (30d default), renewable by re-signing, revocable anytime
  (signed revoke, local cli, revoke-all).
- persistence exception, named: a standing grant survives restart, so
  signed bytes + signature persist to disk and are re-verified at
  startup against pinned approver keys; corrupt/unverifiable = no
  delegate. every other grant kind stays memory-only.
- job tools `delegate_submit|status|fetch|cancel` join the existing
  surface; submitter token authenticates the service, the grant
  authorizes the workload, both required. bulk transfer is chunked,
  sha256-manifested blobs landing only in the delegate workspace
  (or a pull from a casu-side package store with a per-job capability;
  either way manifest verified before exec, result fetch symmetric).
- audit: every submit/start/exit/fetch/cancel/refusal in the existing
  hash-chained log with workload, submitter, package hash, job
  seconds. one log, one verify command. audit-before-mutation and
  unwritable-audit-refuses hold as they do today.
- the go agent in this library is the same code shape local-agent
  absorbs: hello/heartbeat/claim/transfer/handler runtime as a
  library, grant verification + audit from local-agent. until that
  slice lands, the standalone agent runs only where oz explicitly
  starts it; it does not get installed on the lenovo by this spec.

## casu: registry maintainer + workpath route-as-data

casu's delegate module (today observation-only: signed host reports,
no execution) grows the maintained list: discovery sources (seeded
config, tailscale peer scan + hello probe, mdns candidates),
first-use approvals, enrollment records, capabilities, live
status/load, and routing policy — what/when to delegate. the library
implements execution; casu decides and remembers. heavy renders never
land on ec2 by accident (existing ruling, now enforceable as routing
data).

workpaths stop being prose about routes: a workpath record carries
`route` as data — current route (`vm|delegate:<id>|local`), possible
delegates (resolved live from the registry by capability), and the
capability/resource requirements a router matches on. kinetic-video's
route resolves from the live delegate list instead of pointing at a
kb topic. doctor flags join the delegate verb's existing set:
delegate candidate awaiting approval, enrolled-but-offline past a
threshold, breaker open, disk floor breached.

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

enactment shape once auth exists: `RenderBody.use_delegate` (plus
routing policy), checked in `render_job()` after existing
validation/compilation (cheap, fail-fast, stays on the box); delegate
render task beside the local one at the `enqueue_render`/`run_render`
seam; package = `render_plan.py` argv + the files it names + whole
`pipeline/` (2.1mb, minus tests/pycache) + font file passed via
`--font` + pipeline git branch/sha, which the delegate reports back.
render only — prepare (transcribe/align) stays on the box with its
groq/cache. package-size cap well under the upload caps, checked
before transfer (assets worst case ~5gb must never ship). status
records backend + delegate id + package bytes + transfer/render
seconds; `video.mp4` + `render-timing.json` + log tail return as
artifacts. ui toggle renders only for oz sessions when a delegate is
available; server re-checks regardless.

### gigglebitch (js master is a named next slice)

gigglebitch already has sessions + owners; its gate is session account
∈ delegate accounts (dedicated env, not the caller-asserted form
`user_id`, not the shared api token). renders are synchronous with no
job model, so delegate renders become its one async job type
(submit → poll → fetch); sync local path untouched, previews never
delegate. package = {image, resolved dsl/steps, seed, engine
preference}; `PYTHONHASHSEED=0` or rust engine, and which engine
rendered is reported back. the javascript master library implementing
this protocol for gigglebitch's js surfaces is slice 3 (§ slices);
the python master can serve the api side first if oz wants the
feature before the js lib.

### pond (adoption, not rewrite)

pond's protocol is the ancestor of this one; pond adopts the library
behind its existing endpoints (capabilities = sources, payload =
track identity, complete callback = library registration with
tombstone veto) when oz calls it. nothing in slice 1 modifies pond.

## slices

1. **this slice**: spec + repo `casuconsulto/delegate`: python master
   (the vm-local agent in the e2e is a delegate entry named for the
   vm, routed to explicitly, delivery naming delegate + path)
   library + go agent, registry + discovery (seeded + tailscale scan/
   probe + first-use approval state; mdns candidate ingest),
   heartbeat/capabilities, claim/lease/progress/cancel, chunked
   artifact round trip both directions with sha256, echo/render-stub
   handlers, proven end to end vm-locally (real http, >50mb artifact,
   offline fallback cases named). no deploy, no lenovo contact.
2. casu registry maintainer + workpath route-as-data; kinesys auth
   prerequisite, then kinesys enactment.
3. gigglebitch enactment + javascript master library (contract-tested
   against this protocol); local-agent delegate grant kind on the
   lenovo (oz-approved install, signed grant).
4. pond adoption; mdns listener; idle/battery gating; priority
   scheduling beyond fifo claim order.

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

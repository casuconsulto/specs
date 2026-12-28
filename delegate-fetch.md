# delegate fetch

provenance: `spec-provenance/delegate-fetch-provenance.md`.

status: ratified 2026-12-28. nothing built; slices below build in
order, installs on each machine are named steps in the slice that
reaches that machine. amends `delegate-system.md` (scoped fetch
delegation: no per-job approval, transitive delegation,
tailnet-presence auth) — the amendment section there is the
summary, this spec is the contract.

provenance: [provenance/delegate-fetch.provenance.md](provenance/delegate-fetch.provenance.md)

## idea in one paragraph

some fetches fail because of where they run, not what they ask:
youtube walls datacenter ips, so a transcript fetch from ec2 or
the vm dies while the same fetch from a residential connection
works. blocked acquire is a routing problem. delegate fetch is
one fetch service, installed on every machine it should run on,
with a registered adapter per source kind. a consumer submits a
fetch job; the instance holding it runs it locally if it can, or
delegates it to another instance that can. instances delegate to
each other. the result comes back as an artifact with a hash.

## scope is the control

delegation needs no approval. a fetch job is a specific,
constrained type of work: the kind adapter's payload schema and
caps are the scope, and scope is the control. no per-job card, no
standing-grant renewal for jobs inside an installed adapter.

the oz decisions are the scope changes: installing the service
(or a new kind adapter) on a machine, widening an adapter's
schema or caps, adding a machine to the delegate list. jobs
inside installed scope never ask.

this carve-out is for read-only public acquire. publishing and
other side-effecting delegate work keeps its approval binding
(`delegate-extensions.md`); fetch adapters never write anywhere
except their own result store, never carry credentials, and
never fetch non-public content.

## terms

- **instance**: one installed copy of the fetch service on one
  machine, named (`vm`, `ec2`, `cloud`, `flyusa-32`, later
  `macbook`). every instance is both a worker and a delegator.
- **kind adapter**: the registered handler for one source kind,
  with a payload schema, result shape, caps, and error
  classification. the adapter registry is the scope.
- **job**: one fetch request, async, identified by `job_id`,
  carrying the envelope below.
- **delegate list**: the maintained list of instances —
  identity, tailnet name, advertised kinds + versions, wall
  state, preference order. casu maintains it (§ casu); instances
  read it, consumers route from it.
- **wall**: the source refusing this instance's egress or
  identity (datacenter-ip block, rate wall, login wall on public
  content). a wall indicts the route, not the job.
- **source**: for breaker purposes, kind + source host/platform
  (`youtube-transcript:youtube.com`). walls are per source, not
  per kind in general.

## kind adapters

dispatch is a table, populated by declaration. unknown kind
fails loud with a named refusal (`unknown_kind`), never a
best-effort fetch. there is no arbitrary-url kind: a url only
enters through a kind whose schema constrains its shape.
adding a kind is widening scope.

payloads are structured fields only. unknown fields refuse,
missing required fields refuse, refusals are result data with a
named reason. adapters construct their own argv; callers never
supply shell strings, flags, headers, or cookies.

initial kinds:

### youtube-transcript

payload: `{url | video_id, lang?}`. url host must be a youtube
host; video id extracted and validated, the rest of the url
discarded. result artifact: transcript text with timestamps;
result data: video id, title, duration, language, caption kind
(manual|auto), canonical url. no captions in any language is
permanent (§ failure), not a wall.

### article-text

payload: `{url}`. http/https only, ssrf guard as media below.
result artifact: extracted article text (markdown); result
data: title, author and date when the page states them,
canonical url, final url after redirects. extraction that finds
no article body is permanent with reason, never a silent empty
artifact.

### media

the mu /dl omnibox, generalized into a delegable kind. payload:
`{url, format}` with format `auto|video|audio|image|text`.
yt-dlp for video/audio, gallery-dl for images/carousels,
metadata + og scrape for text. public only, no credentials
ever; login-walled content is a wall or permanent per adapter
classification, named plainly in the result either way.

ssrf guard, inherited from /dl: http/https only, no url
credentials, host is a known platform suffix or resolves only
to public addresses, redirects re-validated, private /
loopback / link-local / metadata addresses refused. caps
inherited as defaults: 300mb max download, 150s execution,
per-kind caps in the adapter declaration override by name.
attachment-size caps are the consumer's (discord's 25mb is
/dl's problem, not the fetch's).

/dl becomes a consumer of this kind; its local download path
retires once the media kind serves it (§ slices).

## envelope and job lifecycle

submit returns a `job_id` immediately. jobs are async;
consumers subscribe for the result (push on completion, poll as
fallback), and the result is an artifact reference + sha256 +
result data, or a named failure. artifact transfer is chunked
and hash-verified per `delegate-system.md`; small text results
may inline under a declared byte cap, hash still carried.

envelope fields: `job_id`, `kind`, payload, `submitter`
(consumer identity), `origin` (`oz|public-consumer`, § auth),
idempotency key, `visited` (instance names that have held the
job, in order), `hops`, `attempts`, deadline, reply routing.
the envelope is the job's whole state for routing purposes; an
instance needs nothing else to decide run, delegate, or fail.

idempotency: same key + same payload returns the recorded job,
never a second fetch. result delivery is at-least-once;
subscribers dedupe by `job_id` + hash.

cancel is a control message naming the `job_id`, routed to the
holding instance; queued jobs drop, running fetches kill their
process tree, disposition replies named. deadline expiry fails
the job named (`deadline_exceeded`), never silently.

## routing and transitive delegation

on receiving a job an instance decides, in order:

1. run locally if it advertises the kind, is not walled for the
   source, and accepts the job's origin class.
2. else delegate: filter the delegate list by capability (kind
   advertised, version compatible), wall state for the source,
   and origin acceptance; preference order prioritizes among
   the survivors. preference order is delegate-list data, per
   kind where kinds differ (residential first for
   youtube-transcript), never hardcoded in an instance.
3. else fail named (`no_instance_available`) or queue to
   deadline, per the job's routing policy field; default queue.

delegates can delegate. the visited chain is the loop guard: a
job never goes back to any instance already in `visited`, and
never back to the delegating source in particular. hop cap
(default 4) bounds the chain; exhausting it fails named
(`hop_cap_exceeded`) with the visited chain in the result.
hops and attempts are separate counters: delegating is not an
attempt (§ failure).

local execution is not a special case: an instance submitting
its own consumer's job routes by the same filter, itself
included as a candidate.

## failure taxonomy and circuit breaker

adapters classify source errors into three shared classes; the
class, not the error text, drives routing:

- **wall** (environment: this instance's route is refused, job
  innocent): re-delegate immediately, attempt not consumed,
  per-instance-per-source breaker streak increments, and this
  instance is excluded from this job's routing for the
  exclusion window (900s). another instance may take it at
  once.
- **permanent** (no retry can help: gone, private, no
  captions, no article body, schema refusal): fail immediately
  with the reason named. no attempts burned, no re-delegation.
- **transient** (timeout, connection reset, 5xx): attempt
  consumed, retry — locally or re-delegated by the same routing
  filter — until the attempt cap (default 3), then fail named
  with the last error.

breaker per (instance, source), held in the delegate list so
every router sees it: 5 consecutive wall failures pause that
source on that instance 30m, doubling to a 4h cap; exactly one
half-open probe job after the pause; success fully resets;
permanent and transient failures do not trip it. a walled
instance also self-reports wall state in its capability
advertisement — it knows its own egress — and routers honour
both signals. exclusion and pause always expire: a lone
instance is never starved forever, it is retried after the
window.

every submit/delegate/run/fail/complete is one grep-able audit
line: job id, kind, source, instance chain, class, disposition.

## auth: tailnet presence

tailscale presence is the auth. instances bind the tailnet
interface only; there is no public listener, no public status,
no availability information off the tailnet. enrollment is
installing on a tailnet machine and adding it to the delegate
list; removal from the tailnet or the list revokes. no token
ceremony, no first-use approval for fetch instances — the
tailnet is oz's devices, and the adapter registry bounds what
a job can ask for.

origin class still binds: envelope `origin` is set by the
submitting consumer, instances advertise which origins they
accept, and residential/personal machines accept `oz` only. a
public consumer (/dl serving discord users) routes only to
instances that accept `public-consumer`; public traffic never
spends laptop egress. origin is routing data, not a credential
— the tailnet boundary is what keeps submitters honest, and
consumers off the tailnet submit through a tailnet instance
that stamps origin for them.

## deployment

installed everywhere it runs: vm, ec2, cloud, lenovo
(`flyusa-32`), macbook when it joins. the delegate library is
wired into the service — submit/subscribe for consumers,
routing/delegation for instances, one library, both roles.
instances advertise: name, version, kinds + adapter versions,
wall state per source, concurrency, load, accepted origins.

always-on, named reason: an instance must be reachable to
receive delegated jobs and to hold subscriptions; a fetch
instance that sleeps through its queue is a wall of another
kind. idle cost is a listening socket and a breaker table;
caps keep the work bounded — per-instance concurrency cap
(default 2, lenovo 1), disk quota for the result store with
expiry sweep, below-normal process priority on the lenovo,
per-kind execution and byte caps enforced instance-side
whatever the envelope claims.

## self-update

instances self-update from releases. updating what is deployed
is edit, commit, push, release; instances converge themselves.
version is advertised in the capability list, so fleet skew is
visible in the delegate list and named by doctor.

guardrails, inherited from local-agent: release artifact
hash-verified before anything swaps, staged swap (new version
beside old, never in place), boot health check on the new
version before it takes jobs, rollback to the previous version
on health failure, downgrade refused unless it is that
rollback. in-flight jobs finish on the old version or
re-delegate before swap; an update never strands a job
silently. a failed update is audit-logged and doctor-visible,
not retried in a hot loop.

## casu

born visible: registry entry `delegate-fetch` in the
deploy-budget registry (always-on reason recorded there), casu
verb `fetch` (`list|doctor`), doctor debt by name until
instances are installed and reporting. doctor flags, once
instances exist: instance offline past threshold, version skew
across the fleet, breaker open per instance/source, result
store over quota. casu maintains the delegate list; instances
and consumers read it.

## consumers

- response-queue acquire: youtube-transcript and article-text
  jobs; blocked acquire routes instead of sitting owed.
- mu /dl: media jobs; /dl keeps discord shaping, attachment
  caps, and origin stamping, loses its local download path.
- later consumers adopt by submitting jobs; no consumer gets a
  private fetch path around the registry of kinds.

## slices

1. service + library, vm instance, youtube-transcript +
   article-text kinds, envelope/routing/failure contract tests,
   casu stub debt live. no other machine touched.
2. media kind; /dl cut over as consumer, local path retired.
3. ec2 + cloud + lenovo installs; transitive delegation and
   wall routing proven live (youtube job submitted on vm,
   completed from residential egress).
4. self-update fleet convergence; doctor flags for skew and
   breakers; macbook joins when it joins.

## open calls

- hop cap and attempt cap numbers (4 and 3 proposed).
- per-kind preference orders in the delegate list.
- result artifact retention window per kind.
- article extractor choice for article-text.
- release channel mechanics (where artifacts publish, how
  instances learn of them) within the guardrails above.

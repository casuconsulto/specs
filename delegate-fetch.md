# delegate fetch

provenance: `spec-provenance/delegate-fetch-provenance.md`.

status: ratified 2026-12-28. built and released v0.1.0
(`casuconsulto/delegate-fetch`); vm instance live on loopback
with youtube-transcript, article-text, and media kinds.
flyusa-32, cloud, and ec2 instances are owed installs, named
in the registry entry. amends `delegate-system.md` (scoped fetch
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

## delivery modes: store and stream

a job declares `delivery: store|stream` (default store).
both modes store always: the fetching instance writes the
artifact to its result store as it completes, hashed, before
any forwarding. the modes differ only in the store's
destination. store-and-forward: the artifact waits in the
store for the consumer/delegator to pull it. stream: the
store destination is an uplink — the delegator/consumer pulls
the bytes as a chunked stream (http range requests against
the stored artifact) into its own sink as soon as the job is
done, e.g. casu transcribe streaming media into a transient
temp file for whisper.

streaming is resumable: the artifact endpoint honours
`Range: bytes=<offset>-` (206 + content-range), so a dropped
connection resumes from the byte offset already received,
never from zero. the receiver verifies sha256 over the
assembled bytes before acknowledging.

removal is uniform: an artifact is removed from the fetching
instance's store after successful forward, in both modes.
successful forward = receiver holds the full bytes, sha256
verified, and acks (`POST /jobs/<id>/artifacts/<name>/ack`
with the verified sha256 + byte count). ack with a mismatched
hash refuses and keeps the artifact. after ack the artifact
endpoint answers 410; the job record keeps the metadata
(name, bytes, sha256, delivered_at) as the provenance trace.
an artifact never acked stays until the retention sweep —
removal is earned by verified receipt, never assumed from a
completed http response, because a response can die after
the sender thinks it landed.

transitive delegation composes: a delegator pulling from a
peer streams with resume, stores at its own instance (store
always, every hop), then acks the peer, whose copy is
removed; its own consumer acks it in turn. at any moment the
bytes live in exactly the stores that have not yet been
acked, and nowhere after the final ack.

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
deploy-budget registry (always-on reason recorded there,
installed instances recorded there as they land), casu verb
`fetch` (`list|doctor`, growing the trigger subcommands in
§ surfaces), `casu delegate list` for fleet enumeration,
doctor debt by name for instances not yet installed and
reporting. doctor flags, once
instances exist: instance offline past threshold, version skew
across the fleet, breaker open per instance/source, result
store over quota. casu maintains the delegate list; instances
and consumers read it.

## surfaces

delegate-fetch is the reference implementation of the house
pattern for artifact-output services: a service that produces
an artifact gets three trigger surfaces over one api core,
never a second implementation per surface. paste and the
go/minifier service follow the same pattern; any future
artifact service is born with all three or names why not.

1. **service api core** — the implementation. operations,
   schemas, caps, and result shapes live here; every other
   surface is an adapter over it. for delegate-fetch the api
   is the instance api (submit, status, result, cancel,
   capabilities); it binds tailnet/loopback only (§ auth),
   so its api surface is private where paste's and go's are
   public — the pattern is the layering, not the exposure.
2. **casu verb** — the operator trigger. `casu fetch` grows
   past its `list|doctor` stub: submit a fetch by kind with
   the kind's payload fields, poll status, fetch the result
   artifact to a file, cancel. the verb talks to an instance
   api; it holds no fetch logic of its own.
3. **casu-mcp module** — the conversation trigger. a `fetch`
   module in casu-mcp with tools carrying real descriptions
   and input schemas (`fetch_submit`, `fetch_status`,
   `fetch_result`, `fetch_capabilities`), so a fetch can be
   triggered programmatically from inside a conversation.
   results return as artifact reference + hash + result
   data; small text inlines under the declared cap (§
   envelope), large or binary artifacts never dump into the
   conversation.

origin is stamped by the surface, never supplied by the
caller: casu-verb and casu-mcp fetches are `oz` origin.
`public-consumer` is stamped only by a public consumer
(/dl) on its own submissions (§ auth); no surface accepts an
origin field from its caller.

### tri-surface library

the three surfaces are generated from one declaration where
possible. the library is schema-first: a service declares
its operations once, in code — name, description, input
schema, result shape, scope — and a shared tri-surface
library generates the api route, the casu cli subcommand,
and the casu-mcp tool from that declaration. the manifest
casu and casu-mcp read is generated from the declaration,
never hand-maintained beside it. one declaration is the
contract; the generated surfaces cannot drift from it or
from each other. doctor/list enumeration is generated from
the same declaration, free.

the declaration carries the sensitivity shape, not just the
io shape: a tier per operation (read, create, publish,
send, destructive, oz-session-only), dry-run/apply as a
declared property where mutation needs a gate, draft-forced
writes where publishing is a separate decision, token-scope
notes where a surface credential is narrower than the
service, and async job + subscribe/poll where the result is
not immediate. a surface that cannot honour an operation's
tier does not expose the operation; tiers never widen per
surface.

language: go and javascript are primary. nothing new is
built in python unless explicitly directed or python
specifically benefits, with the justification stated in the
brief; build briefs name the language. the tri-surface
libraries are js/bun and go, first-class. python gets a
retrofit shim only, for existing python services adopting
the declaration — it is not a first-class target and no new
service starts there to use it. delegate-fetch itself is
python and stands as built; no rewrite rides on this rule,
and its surfaces adopt through the shim or the generated
manifest like any other existing python service.

generation covers the declaration-shaped parts. what it
cannot express — streaming, binary artifact transfer, async
subscribe/poll lifecycles, an auth dialect, a public web
face — is a vendored extension: the specialized service
ships an adapter/extension module beside its declaration,
and casu reads it. casu modules and submodules carry these
extensions; casu core holds the library and the loader, not
per-service code. an extension that fails to load, or whose
declared version the library does not understand, fails loud
by name — the surface reports itself unavailable, it never
silently falls back to a partial generated version.

retrofit is conformance, not rewrites: services already
tri-surface (elicit, vault) conform their declarations;
api+mcp services missing a verb and api-only services gain
generated surfaces where operations are uniform; stateful
or other-people surfaces (player, discord, bouncer,
local-agent) stay hand adapters over their cores. the
inventory that grounds this ordering is
`~/workspace/response-queue/tri-surface-inventory.md`
(2026-12-28); dismissed services there stay dismissed.

delegate-fetch's extension points are its async job
lifecycle and artifact transfer; its operation declarations
(submit/status/result/cancel/capabilities, kind payload
schemas) are the generated part. kind adapters stay the
scope (§ kind adapters): a new kind appears on all three
surfaces by declaration, and widening scope remains the
decision it already is.

### delegate enumeration

`casu delegate list` enumerates the delegates and their
capabilities: every delegate in the delegate list casu
maintains, with identity, version, advertised capabilities
(for fetch instances: kinds + adapter versions), wall /
breaker state per source, accepted origins, preference
order, and last-seen health. fetch instances are delegates
carrying the fetch capability; other delegate capabilities
list in the same shape, so one verb answers "who can do
what, from where" for the whole fleet. the same enumeration
is reachable from the casu-mcp surface (`fetch_capabilities`
covers the fetch slice) under the tri-surface rule.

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
5. surfaces: tri-surface declaration for the fetch
   operations, `casu fetch` trigger subcommands, casu-mcp
   `fetch` module, `casu delegate list` enumeration. the
   library generalizes to paste and go as they adopt it;
   delegate-fetch is the reference, not a fork.

## open calls

- hop cap and attempt cap numbers (4 and 3 proposed).
- per-kind preference orders in the delegate list.
- result artifact retention window per kind.
- article extractor choice for article-text.
- release channel mechanics (where artifacts publish, how
  instances learn of them) within the guardrails above.

# tri-surface library

provenance: `spec-provenance/tri-surface-provenance.md`.

status: ratified 2026-12-28. the library is not built yet.
two hand-built declaration prototypes have landed in casu
(`src/fetch-operations.js` for delegate-fetch,
`src/go-operations.js` for go) following this shape by hand;
they are prior art and the first conformance candidates, not
the library. generalizes the surfaces section of
`delegate-fetch.md`, which remains the reference service.

provenance: [provenance/tri-surface.provenance.md](provenance/tri-surface.provenance.md)

## idea in one paragraph

an artifact-producing service gets three trigger surfaces
over one api core: the service api, a casu cli verb, and a
casu-mcp module. hand-building three surfaces per service
drifts — descriptions, schemas, and gates diverge until one
surface exposes what another refused. so operations are
declared once, in code, beside their handlers, and the
surfaces are generated from the declaration: api routes, the
cli verb namespace, and mcp tools. the manifest casu reads
is generated from the same declaration. one declaration is
the contract; generated surfaces cannot drift from it or
from each other.

## the three surfaces

1. **api core** — the implementation. operations, schemas,
   caps, gates, and result shapes live here; every other
   surface is an adapter over it. exposure is the service's
   own call (public, tailnet, loopback); the pattern is the
   layering, not the exposure.
2. **casu cli verb** — the operator trigger. a verb
   namespace per service, generated subcommands per
   operation. the verb talks to the api core; it holds no
   service logic of its own.
3. **casu-mcp module** — the conversation trigger. one mcp
   tool per exposed operation, carrying the declared
   description and input schema, so the operation can be
   triggered programmatically from inside a conversation.
   results return as artifact reference + hash + result
   data; large or binary artifacts never dump into the
   conversation.

any future artifact-producing service is born with all
three or names why not. a surface that cannot honour an
operation's declared tier does not expose the operation;
tiers never widen per surface.

## declaration

schema-first. the declaration lives in code beside the
handlers — not in a config file maintained separately, not
in the manifest. handlers stay with the owning module,
keyed by operation name in a dispatch table; the
declaration carries shape, never behavior.

an extension is the unit a service declares:

```
{ service, declaration_version, operations: [op, ...] }
```

an operation is:

```
{ name,            // dotted, unique fleet-wide: "fetch.submit"
  description,     // one description, all surfaces
  cli: { verb },   // ["fetch", "submit"]
  api,             // { method, path } | null
  surfaces,        // subset of ["cli", "api", "mcp"] generated
  input_schema,    // json-schema object
  result_schema,   // json-schema object
  tier,            // § sensitivity tiers
  async,           // optional, § async operations
  modifiers }      // optional, § declared modifiers
```

- `name` is dotted lowercase and unique across the fleet.
  duplicate operation names fail loud at load; nothing
  silently shadows another service's operation.
- `api: null` marks a casu-side operation with no service
  route (doctor, enumeration); it generates cli and mcp
  surfaces only.
- `surfaces` is the subset actually generated. an operation
  may legitimately exist on fewer than three surfaces; the
  subset is declared, never inferred from what happens to
  be wired.
- `input_schema` is a json-schema object. a property may
  carry `x-cli` hints — positional position, flag name,
  boolean flag, negated flag — which drive argv parsing and
  generated usage lines. `x-cli` is stripped before mcp
  generation; the mcp tool's input schema is the declared
  schema minus cli hints, verbatim otherwise.
- unknown params refuse, missing required params refuse,
  refusals are named result data. dispatch is a table
  populated by declaration; an unknown operation, verb, or
  tool name fails loud with a named refusal, never a
  best-effort fall-through.

## generation and the manifest

the library generates, from the declaration alone:

- api routes bound to the declared method/path, with
  declared-schema validation at the boundary;
- the cli verb namespace: subcommands, argv parsing from
  `x-cli`, one generated usage line per operation;
- mcp tools: name derived from the operation name
  (`fetch.submit` → `fetch_submit`), declared description,
  input schema with `x-cli` stripped;
- doctor and list enumeration (§ doctor and list);
- the manifest.

the manifest is a generated artifact, committed beside the
service, never hand-edited. generation is deterministic —
no timestamps, no environment data — so a test pins
manifest == declaration exactly, and drift fails the suite
instead of shipping. casu reads the manifest to learn how
to interact with the service; casu knows nothing about a
service up front. a stale manifest is a failing test, not
a documentation bug.

## vendored extensions

generation covers the declaration-shaped parts. what it
cannot express — streaming, binary artifact transfer, an
auth dialect, a public web face, a specialized sensitivity
tier (§ tiers) — is a vendored extension: the specialized
service ships its own adapter/extension module beside its
declaration, and casu reads it. casu modules and
submodules carry these extensions; casu core holds the
library and the loader, not per-service code.

an extension that fails to load, or whose
`declaration_version` the library does not understand,
fails loud by name: the surface reports itself unavailable,
it never silently falls back to a partial generated
version. absence findings are named debt, never dropped
quietly.

## sensitivity tiers

every operation declares a tier. the basic tiers are
inherited and enforced by the library on every generated
surface:

- **read** — no side effects. generated everywhere the
  operation declares.
- **create** — makes a new artifact or record, reversible
  or inert. audit entry on every surface.
- **publish** — makes something public or visible to
  others. confirmation required: an explicit confirmation
  argument on mcp, a confirmation flag on cli; no surface
  publishes on a bare call. audit entry.
- **send** — delivers a message to a person or channel.
  confirmation as publish, audit entry naming the
  destination.
- **destructive** — deletes, disables, or irreversibly
  mutates. confirmation as publish, audit entry, and the
  confirmation names the target being destroyed.
- **oz-session-only** — the operation exists only in an
  oz-authenticated session. the library generates no mcp
  tool for it, and no cli path that bypasses the session;
  it appears in the manifest so its existence and tier are
  visible, marked unexposed.

enforcement is the library's, not each surface author's:
confirmation argument/flag, audit entry, and mcp
non-generation for oz-session-only come from the tier, so
a new surface cannot forget them.

specialized tiers are per-handler, declared through the
vendored extension: a service whose sensitivity shape the
basic tiers cannot express (a redacted-list scope, a
create-only token, an origin class) declares the tier by
name in its extension. specialized tiers are declared and
visible in the manifest like basic ones; their enforcement
is handler code, and the manifest entry names where that
enforcement lives. an undeclared gate is a defect: if a
handler refuses on sensitivity grounds, the refusal's tier
is in the declaration.

domain gates stay in handlers, additional to tiers, never
instead of them. an ai provenance rider, serve-time
redaction, a scope check on stored content — these are
handler responsibilities that ride every surface because
every surface reaches the same handler. a tier does not
discharge a domain gate, and a domain gate does not
discharge a tier.

a tier change between declaration versions is a scope
widening or narrowing, never a refactor: doctor flags any
operation whose tier changed since the last manifest it
saw, in either direction, by name. widening (toward
publish/send/destructive exposure, or out of
oz-session-only) is a decision, recorded as one.

## async operations

an operation whose result is not immediate declares
`async`. the library generates the job shape around the
handler:

- **submit** returns a job id immediately;
- **status** reports the job view: state, attempts, and
  the named failure when terminal-failed;
- **result** returns the result envelope: artifact
  reference + sha256 + result data, or the named failure.
  small text may inline under a declared byte cap, hash
  still carried; large or binary artifacts transfer as
  artifacts, hash-verified;
- **cancel** is a control operation naming the job id;
  disposition replies named, never silent;
- **subscribe** pushes completion to subscribers.
  subscribe, not poll: polling is a fallback for surfaces
  that cannot hold a subscription, never the designed
  path. result delivery is at-least-once; subscribers
  dedupe by job id + hash.

the handler implements the work and its failure
classification; the lifecycle verbs, envelope, and
subscription plumbing are generated. delegate-fetch's job
lifecycle (`delegate-fetch.md` § envelope and job
lifecycle) is the reference shape.

## declared modifiers

recurring gate shapes are declared modifiers on the
operation, enforced by the generated surfaces like tiers:

- **dry-run/apply** — mutation defaults to dry-run on
  every surface; apply is an explicit declared argument/
  flag, and the dry-run result names what apply would do.
  the dns verb's dry-run default is the existing instance.
- **draft-forced** — writes land as drafts; publishing is
  a separate operation with its own tier, never a flag on
  the write. blog-api's draft-only write is the existing
  instance.
- **token-scope** — a surface credential narrower than the
  service (go's create-only agent token) is declared on
  the operations it can reach, so the manifest states the
  scope a surface actually holds, not the scope the
  service could grant.

a modifier the library does not understand fails loud at
load, same as an unknown tier or operation.

## doctor and list

doctor and list enumeration are generated from the
declaration, free: every service gets a doctor operation
(registration, declared operations and tiers, manifest
freshness, extension load state, tier changes since last
seen) and a list operation (the operations themselves,
their surfaces, and their tiers) without hand-writing
either. service-specific health checks join doctor through
the vendored extension; the generated shell names their
flags alongside its own. a service whose extension fails
to load still answers doctor — unavailable by name is a
doctor finding, not a crash.

## languages

the libraries are js/bun and go, first-class. go and
javascript are the primary languages; nothing new is built
in python unless explicitly directed or python
specifically benefits, with the justification stated in
the brief, and build briefs name the language. python
gets a retrofit shim at most — enough for an existing
python service to adopt the declaration and generate its
manifest and surfaces — and is not a first-class target;
no new service starts in python to use it.

## prior art

two hand-built declarations already follow this shape and
are the conformance candidates the library generalizes:

- `~/workspace/casu/src/fetch-operations.js` —
  delegate-fetch's extension: six operations
  (submit/status/result/list/doctor, delegate.list),
  `x-cli` hints, extension validation, merge with
  duplicate-name refusal, cli parsing and usage generation,
  mcp tool generation with `x-cli` stripped, deterministic
  manifest generation. the fullest prototype; its shape is
  this spec's declaration shape.
- `~/workspace/casu/src/go-operations.js` — go's
  extension: create/list/doctor, same shape, plus the
  trust shape expressed by absence (no inspect/disable
  operation exists to generate) and a vendored manifest
  copy pinning the casu-mcp module's tools to the
  declaration.

neither is the library: each hand-rolls its generation.
conformance means replacing the hand-rolled parts with the
library while the declarations, manifests, and surfaces
stay byte-stable where they already agree with this spec.

## retrofit guidance

retrofit is conformance, not rewrites. the inventory that
grounds this ordering is
`~/workspace/response-queue/tri-surface-inventory.md`
(2026-12-28): 15 services already have api + mcp and are
missing only the casu verb — the cheapest generated
surface, since the mcp module already proves the operation
shapes. services already tri-surface (elicit, vault)
conform their declarations. api-only services gain
generated surfaces where operations are uniform.

top candidates, in inventory order: go (mcp module only
missing; smallest complete win) and diglet (stateless
upload→report; verb and mcp both missing, api exists) lead,
then pond, kinesys, gigglebitch, up-service, ransom,
blog-api, discourse-api, and delegate enumeration.

dismissed services stay dismissed and are not re-proposed
for tri-surface wiring: journal-reader, sigsegv,
essays-reader, music, and ozmos-343 never; daily and
projects-hub dismissed as thin/duplicative. a dismissal
binds until its evidence changes.

stateful or other-people surfaces stay hand adapters over
their cores: player (playback state), discord and bouncer
(other people's servers and messages), local-agent
(approval-carded by design), substack (publishing with
full-account cookie custody). hand adapters still declare
their tiers and modifiers in a manifest where one exists;
what stays hand is the surface behavior generation cannot
express, not the declaration.

## slices

1. js/bun library: declaration validation, merge with
   duplicate refusal, cli generation, mcp generation,
   manifest generation + pin test, basic-tier enforcement,
   generated doctor/list. fetch and go declarations conform
   onto it; surfaces byte-stable.
2. async job shape generation; delegate-fetch adopts it as
   the reference async service.
3. retrofit wave one: go mcp module and diglet verb + mcp
   from declarations; then verb generation for the
   api+mcp services in inventory order.
4. go library at parity for the declaration shape; go
   services adopt as they are touched. python retrofit
   shim only when an existing python service adopts.

## open calls

- go library slice timing: parity slice up front, or when
  the first go service adopts.
- manifest distribution to casu-mcp: vendored copy pinned
  by test (go's current shape) vs casu-mcp reading the
  service's committed manifest directly; skew behaviour
  when the two disagree.
- tier confirmation mechanics per surface, in detail:
  exact argument/flag names, whether cli confirmation is
  interactive or a flag, audit entry destination and
  retention.
- async subscribe transport per surface: sse, websocket,
  or bidipoqo wake, and what the mcp surface does with a
  subscription it cannot hold.

# 343-harness slice 3 — representation layer: views as clients

status: spec v0, 2026-12-20, amended 2026-12-20 16:27 CST
(oz: chat-only shipped base, input/output layers, a2ui/openui
concepts). spec only; no build authorized by this document alone.
baseline: `~/workspace/343-harness-slice1`, branch
`slice-1-dev-run-kernel`, commit `c942e24`, deployed live on
cloudzy, 327 workspace tests green (linux). pool: 7 entries
(local-ollama, gemini, gemini-2, openrouter, groq, cloudflare,
cohere).
prior: slice 0+1 spec
(`slice-0-1-concurrent-router-durable-dev-run-kernel-spec-2026-12-19.md`),
slice 2 child-agent spec
(`slice-2-child-agent-spec-2026-12-20.md`, written in parallel;
this spec assumes its tree model and tree events — where slice 2
has not landed, §4.6 names the degraded single-task shape),
gap audit (`dev-orchestration-gap-audit-2026-12-19.md`),
representation research note
(`orchestration-representation-research-2026-12-19.md`),
`docs/kernel.md` in the baseline checkout (named defaults 1–15).

## 0. decision summary

correction (oz, 2026-12-20 16:25 CST): representation is the
important part, and preexisting representations are not enough.
terminal / cubicles / chat must be instances of a more general
pattern that was used to build them; the primary goal is that
process being doable in real time — patching the ui as you go,
mid-run, without losing the work underneath.

amendment (oz, 2026-12-20 16:27 CST): the only built-in
component to ship is probably a **base conversational
interface**, like most ai offer. everything else gets built out
from an **input layer** and an **output layer**. the base
component itself is modifiable and extensible through the same
pattern. terminal and cubicles are therefore **not shipped
built-ins**: they are generated proof instances, built live on
description, exactly like an editor view or anything else.
a2ui and openui are inspiration / concepts to steal (§6.9),
neither adopted wholesale.

so the product of slice 3 is the **representation-building
pattern**: a substrate in which a representation is described,
generated, patched live, diffed, rolled back per patch, and
promoted — all while the kernel state, the event subscription,
and any pending approval context continue uninterrupted. seed
views are proof instances built through the identical pattern,
with no privileged built-in path: if the base chat cannot be
reshaped by the same loop that reshapes a generated view, the
pattern has failed and the base is a bug.

slice 3 makes orchestration state renderable however oz wants,
by whoever builds the rendering, without any rendering owning
the work. the kernel already tells the truth durably (slice 1)
and will grow trees (slice 2). this slice adds the contract a
view consumes, the live patching loop (§6), a registry of
views, and exactly one shipped component — the base conversational
interface — plus whatever gets described next. terminal and
2d overhead workers in cubicles are canonical generated proof
instances, not shipped views.

- **a view is a client.** it reads a snapshot plus an event
  stream and issues commands through the same authenticated
  api every other surface uses. no view owns task state, holds
  a store handle, or invents a private command path (slice 0+1
  invariant 10, now load-bearing).
- **the view contract is the product.** snapshot + sequenced
  events + command api + approval answering, versioned. seed
  views and agent-authored views consume the identical
  contract; nothing a built-in view can do is unavailable to a
  generated one, and vice versa.
- **agent-authored views are artifacts, not code the daemon
  runs.** a view is a static bundle (html/css/js) stored
  content-addressed in the kernel artifact store, served under
  a strict csp in a sandboxed frame, talking only to the view
  contract. generation happens in an ordinary kernel task with
  a worktree; promotion is an explicit operator act; rollback
  is repointing a pin.
- **the patch loop is the primary surface.** describing a
  change — "add a panel showing budget burn per tree", "make
  the office two floors, children downstairs", "terminal but
  grouped by provider" — produces a patch to a running view,
  applied hot: no reload of kernel state, no dropped event
  subscription, no lost approval card, no reset camera. every
  patch is a versioned, provenance-carrying, individually
  reversible step (§6). a representation you cannot reshape
  mid-run is a screenshot with extra steps.
- **no privileged built-in path.** the shipped base chat is a
  bundle in the registry with `builtin` provenance and nothing
  else special: same contract, same sandbox, same patch loop,
  same pin/rollback. the binary embedding it is distribution,
  not privilege. generated views get every capability it has.
- **presence is derived, and derivation is honest.** every
  visual state a view shows maps to named kernel events or
  snapshot fields. a worker at a desk means a run is executing;
  a raised hand means a pending approval exists; an empty
  cubicle means no run. no decorative activity, no fake typing,
  no circle wider than the true area.
- **approvals are answerable from any view, exactly once.**
  approval cards render from the same approval rows the cli
  decides, bind the exact `approval_id`, and a decision from
  cubicles, terminal, or chat is the same recorded event.
- **replay is free because events are the state.** any view can
  render any past moment by folding events to a seq. time
  travel is read-only and labeled as such; commands always act
  on the present.

## 1. purpose

oz's remembered system (2026-12-19, sharpened from 2026-12-14):
multi-agent orchestration first; the offer is "visualize the
orchestration in whichever way you want"; the agent builds the
representation as it goes rather than locking you into one;
examples terminal, codex-style, vscode-style,
antigravity/conversational, and workers in cubicles as a 2d
overhead thing "someone else would come up with" — explicitly
not a predefined gallery. research found no product matching
all of it; the field splits into self-building interfaces with
no cubicle gallery and cubicle visualizations with a fixed
representation. slice 3 is our version of the join: durable
orchestration state as data, views as disposable renderings of
that data, oz pins and reshapes the ones that work.

slices 0–2 exist so this slice is honest. a cubicle view over a
system whose approvals vanish on restart is a screensaver. over
the kernel, it is an operator surface: the raised hand survives
the restart because the approval row does.

## 2. scope

### in scope

- view contract v1: snapshot endpoint, event stream semantics,
  command surface, auth, versioning, capability declaration.
- view registry: register/list/pin/promote/rollback/retire
  views; view identity, versioning, provenance.
- agent-authored view generation: prompt → kernel task →
  static bundle artifact → preview → promote. sandboxing, csp,
  no-secrets rules, static fallback.
- shipped: shell + base conversational component only (§9.3),
  a registry entry consuming the public contract.
- generated proof instances: terminal/log and 2d overhead
  office built live through the pattern (§9.1–9.2), never
  shipped in the binary.
- presence/activity derivation rules and their honesty bounds.
- approval cards in views; diff/artifact viewing.
- replay/time-travel rendering from the event log.
- accessibility floor: protanomaly-safe non-color encoding,
  phone-width layout, keyboard operation.
- acceptance demo, test plan, migration, deploy deltas.

### out of scope

- a general app platform. views render orchestration state and
  issue kernel commands; they are not arbitrary web apps with
  their own backends, databases, or outbound network.
- view-to-view communication, shared view state servers, or
  multi-user presence. one operator (oz), many surfaces.
- editing code inside a view (vscode-style means layout and
  affordances — file tree, diff panes, terminal pane — not a
  full editor; edits go through tasks like everything else).
- 3d. the overhead office is 2d. a generated view may do what
  it wants inside its sandbox, but no base/generated view or contract
  feature exists for 3d.
- push notifications, mobile apps, public sharing of views.
  views are served to the operator's authenticated surfaces.
- changing kernel semantics for a view's convenience. if a view
  needs state the events don't carry, that is a kernel event
  change reviewed as such, not a view-side invention.

## 3. baseline facts (verified against c942e24)

- kernel api (`docs/kernel.md`): `/api/tasks`,
  `/api/tasks/{id}/runs`, `/api/runs` (+events/cancel/resume/
  message/cleanup/session export), `/api/events` (+`/stream`
  sse replay with `after_seq`), `/api/approvals`
  (+`/{id}/decision`), `/api/grants` (+revoke), `/api/artifacts`,
  `/api/processes`, `/api/kernel/health`, waive. bearer auth on
  every kernel/compat handler; query token only on sse
  endpoints; loopback may run tokenless; non-loopback without
  token refuses start. unauthenticated `/health` status-only.
- events: append-only, state change + event append one sqlite
  transaction, payloads carry `schema_version`, command
  responses carry `event_seq`, sse streams batch reads, bound
  db errors, cap lifetime, close first on shutdown, reconnect
  with `after_seq`. idempotency keys on mutating commands,
  replay checked before guards.
- approvals: exact `approval_id` binding end to end, decided
  scope subset-checked and enforced on the live pending call,
  grants scoped/expiring/revocable, checkout grant 24h,
  destructive/external/secret/unknown never grant-covered.
  approvals survive restart; waiting runs park without permits.
- artifacts: content-addressed under the state home, diffs
  captured as artifacts (committed ∪ uncommitted, secret-like
  and hardlink-alias content withheld and named), process
  output head+tail bounded with true byte totals.
- redaction: secrets redacted from events/artifacts/api
  responses; key aliases only, never values. process env
  allowlisted.
- web ui today: turns create kernel task+runs, one active run
  per session (409 `session_turn_active`), approval cards bind
  `approval_id`, prompt preserved on 409. it is a compat
  surface, not yet a registry view.
- slice 2 (parallel spec) adds: parent/child task tree (tree
  id, parent pointer, depth), spawn/wait/message/cancel/list
  tools, budget subdivision, grant attenuation, tree events,
  tree query api + cli. this spec consumes that shape.
- gaps this spec must close, honestly: no snapshot endpoint
  shaped for views (list endpoints exist; a consistent
  snapshot-at-seq does not), no view registry or serving path,
  no csp/sandbox story for generated bundles, no presence
  derivation vocabulary, no replay rendering contract, event
  payloads were designed for audit first and rendering second
  (some render-relevant facts may need payload additions,
  §4.5).

## 4. architecture

### 4.1 where things live

no new daemon. the harness binary grows:

- `crates/kernel`: view registry rows + events, snapshot query
  (consistent read at a seq), view artifact linkage. the kernel
  stores and serves view bundles; it never executes view code.
- `crates/harness-cli`: view serving routes, contract endpoints
  (§5), shell + base chat bundle embedded as static assets, cli
  `harness views …`.
- base chat and generated views are the same kind of object:
  a bundle + manifest in the registry. the base is simply
  pre-registered, first-party provenance, updated with the
  binary. no terminal, office, or editor bundle ships.

### 4.2 invariants

1. **views are clients.** snapshot + events in, commands out,
   through the authenticated api. no store handle, no direct
   db read, no side channel. a view that cannot express an
   action through the contract does not get a private path; the
   contract grows or the action stays cli-only, named.
2. **one truth, many renderings.** two views attached to the
   same seq render the same facts. visual metaphor may differ;
   state may not. a view may omit, aggregate, or emphasize; it
   may not invent, predict, or smooth over.
3. **commands act on the present.** replay/time-travel is
   read-only. a command issued from a replayed rendering is
   refused by the view itself (controls disabled, labeled) and
   would be meaningless to the api anyway, since approvals and
   runs are decided in their current state.
4. **approval answering is surface-blind.** the decision event
   records surface provenance (`decided_by` derived from the
   authenticated surface, per slice 1) and nothing else differs:
   same subset checks, same grant minting, same exact-id
   binding, whether clicked in cubicles or typed in the cli.
5. **generated view code is untrusted.** it runs only in the
   operator's browser, in a sandboxed frame, under csp, with
   no secrets, no outbound network, and exactly the contract
   api. the daemon serves bytes; it never evals them.
6. **view state is not kernel state.** layout, camera, filters,
   pinned panels, collapsed trees — per-view, per-operator,
   stored outside the event log (§7). losing view state loses
   nothing about the work. conversely, nothing about the work
   may live only in view state.
7. **honest presence.** every animated or spatial claim maps to
   events (§8). idle looks idle. unknown looks unknown, not
   busy. the circle is the true area.

### 4.3 view identity

a view is:

- `view_id` — stable slug chosen at registration
  (`terminal`, `office`, `chat`, `oz-mission-control`).
- `version` — monotonically increasing integer per view_id;
  every bundle change is a new version, content-addressed.
- `manifest` — name, description, author provenance
  (`builtin` | `agent:<task_id>` | `operator`), contract
  version required, capabilities requested (§5.4), entry path,
  bundle artifact hash, created seq.
- `pin` — at most one version per view_id is pinned (the one
  served by default); promotion moves the pin; rollback moves
  it back. unpinned versions remain addressable by explicit
  version for comparison and replay.
- `retired` — soft state; retired views stop being listed by
  default, bundles and history remain.

registry changes are kernel events (`view.registered`,
`view.pinned`, `view.retired`) so the view set itself is
auditable and replayable: a replay to before a view existed
does not offer it.

### 4.4 serving

- `GET /views` — registry list (authenticated).
- `GET /views/{view_id}` — pinned bundle shell; 
  `GET /views/{view_id}/v/{version}/…` — explicit version
  assets, immutable, cacheable by hash.
- bundles are static files from the artifact store; the shell
  injects exactly two things: the contract base path and a
  short-lived, view-scoped session token (§5.3). no other
  server-side templating. a bundle must work from its files
  plus the contract; that is what makes the static fallback
  (§6.5) possible.
- only shell + base chat ship embedded and register on first
  start (idempotent, versioned with the binary; an operator
  pin to an older base version, including operator-patched
  versions, survives a binary upgrade until explicitly moved —
  upgrade registers the new version, it does not steal the pin).
  fresh install therefore opens as plain conversation; every
  other surface is one description away.

### 4.5 event payload sufficiency

rendering needs facts audit didn't: run display name/role,
tree position (slice 2), current activity kind (inference /
tool / process / waiting-approval / waiting-children /
verifying), provider/model alias serving the current step,
budget consumption fraction, worktree branch, pending approval
summary. rule: these are added as event payload fields or
snapshot fields in the kernel, redacted like everything else,
never reconstructed view-side from raw prompts. each addition
is a named schema_version bump with a payload test. a view
must render older events (pre-field) as unknown, not guess.

### 4.6 degraded shape before slice 2

if slice 3 builds before slice 2 lands, the tree is a forest of
roots: every task is its own tree, depth 0, no children. seed
views must render that correctly (office with solo workers,
terminal with flat list) and gain tree rendering when slice 2
events appear, without a contract version bump — tree fields
are present-but-null in v1 from the start. building slice 3
first is acceptable; the acceptance demo (§12) then runs its
tree assertions against whatever fan-out exists and names the
rest unproven. default: build after slice 2 (§14).

## 5. the view contract v1

### 5.1 snapshot

`GET /api/views/snapshot` returns a consistent read at a seq:

```json
{
  "contract_version": 1,
  "seq": 12345,
  "taken_at_ms": 0,
  "trees": [ { "tree_id": "…", "root_task_id": "…" } ],
  "tasks": [ { "task_id": "…", "parent_task_id": null,
               "tree_id": "…", "depth": 0, "title": "…",
               "status": "…", "mode": "worktree|existing|read_only",
               "repo": "…", "budget": { } } ],
  "runs": [ { "run_id": "…", "task_id": "…", "status": "…",
              "activity": "inference|tool|process|waiting_approval|waiting_children|verifying|idle",
              "provider_alias": "…", "model_alias": "…",
              "branch": "…", "started_at_ms": 0 } ],
  "approvals": [ { "approval_id": "…", "task_id": "…",
                   "run_id": "…", "summary": "…", "risk": "…",
                   "scope": { }, "expires_at_ms": 0 } ],
  "grants": [ { "grant_id": "…", "scope": { },
                "expires_at_ms": 0 } ],
  "processes": [ { "process_id": "…", "run_id": "…",
                   "status": "…", "required": false } ],
  "views": [ { "view_id": "…", "pinned_version": 3 } ]
}
```

rules: one sqlite read transaction; `seq` is the last event
included; every field redacted as elsewhere; titles/summaries
are the stored redacted forms. optional filters
(`?tree_id=`, `?status=`) narrow rows but never change seq
semantics. snapshot size is bounded by live + recent-terminal
work (default: non-terminal plus terminal within 24h;
`?all=1` for everything, paginated) so a phone on lte can
attach.

### 5.2 event stream

`GET /api/events/stream?after_seq=N` (existing sse) is the
contract stream. a view attaches by snapshot-then-stream:
snapshot at seq S, stream from S, fold events in order. gap or
disconnect → reconnect with last applied seq; server replays.
events are the existing kernel vocabulary plus slice 2 tree
events plus `view.*` registry/patch events (§6.4). payloads
carry `schema_version`; a view must ignore unknown event kinds
and unknown fields (forward compatibility), and render missing
render-fields as unknown (§4.5). stream lifetime caps and
shutdown-close behavior are slice 1's, unchanged; a view
treats stream close as reconnect, never as state loss.

the fold must be deterministic: snapshot(S) + events(S+1..T)
≡ snapshot(T) for every field the contract exposes. this is a
tested property (§13), because replay, patching, and
multi-view agreement all rest on it.

### 5.3 commands and auth

commands are the existing api, no view-specific mutations:
create task, message run, cancel/resume run, decide approval,
revoke grant, waive process, cleanup, plus registry/patch
commands (§6). every mutation carries an idempotency key
(view-generated uuid per user gesture; a double-tap replays,
never double-decides).

auth: the operator's bearer token never enters view code.
serving a view shell mints a **view session token**:
short-lived (default 1h, renewable while the shell is open),
scoped to that view_id + version, carrying only the
capabilities the manifest declared (§5.4), revocable, and
recorded as provenance on every command it issues
(`decided_by: view:<view_id>@<version>` plus operator identity
from the shell request). on loopback tokenless deployments the
same minting happens with operator identity `local`. a leaked
view token can do only what that view declared, for an hour,
and its commands are attributable. sse query-token acceptance
stays sse-only, now accepting view session tokens there.

### 5.4 capabilities

manifest declares, shell grants, api enforces:

- `read` — snapshot + stream + artifacts read. every view.
- `command` — create/message/cancel/resume tasks and runs.
- `approve` — decide approvals, revoke grants, waive.
- `registry` — register/patch/pin/retire views (§6). seed
  views do not get this by default; the patch surface (§6.2)
  is its own shell, not a capability sprinkled into every view.

a view requesting beyond its manifest gets 403 naming the
capability. capability widening is a new version + explicit
operator confirmation at pin time, never silent.

## 6. the representation-building pattern and live patch loop

this is the primary goal (§0). everything else in the slice
exists to make this loop safe and continuous.

### 6.1 what a representation is, in the pattern

a representation is three layers, separately patchable:

1. **binding** — which contract data it consumes: snapshot
   sections, event kinds, filters (tree, status, provider).
   declarative json in the manifest.
2. **structure** — the component tree: panels, lists, office
   floor, terminal panes, cards; each component bound to a
   data slice. declarative where possible (component vocabulary
   §6.3), escape hatch to code components.
3. **skin** — layout, theme, metaphor dressing: colors,
   shapes, sprites, typography. pure presentation.

a patch names its layer. skin patches are instant and safe.
structure patches re-render components against the live fold.
binding patches resubscribe data slices without dropping the
event stream. code-component patches replace a component's
implementation inside the sandbox. granularity is the
component, not the file and not the whole bundle: "add a budget
panel" is one new component + one structure insert, diffable
as such (§6.6).

### 6.2 the loop

1. **describe.** operator (or an agent, via a task) states the
   change in words, from any surface: the patch shell in the
   current view, chat, cli `harness views patch <view_id>
   "<description>"`, or a parent agent spawning a view task.
   the description, target view+version, and author provenance
   are recorded before any work starts.
2. **generate.** an ordinary kernel task (worktree, budget,
   routing tier by role `view-author`) receives a stand-alone
   brief: current bundle source, manifest, contract v1 docs,
   the description, and the component vocabulary. it produces
   a patch: changed components + manifest delta. it runs
   concurrently with the work being visualized; patching the
   office does not pause the workers.
3. **validate.** mechanical gate before anything renders:
   bundle parses, manifest schema valid, capabilities not
   widened without flagging, csp compliance (no external urls,
   no eval-shaped constructs the sandbox forbids), contract
   version supported, component vocabulary respected or code
   components sandboxed, size bound (default ≤ 2mb bundle).
   failure returns to the generating task as a repair loop
   (same shape as verification repair), never to the operator
   as a broken view.
4. **preview.** the patch renders in a preview frame beside /
   over the live view, fed by the same live fold — real data,
   real pending approvals visible (but approval controls in
   preview are inert and labeled preview; deciding happens in
   the live view or after apply). operator sees the diff
   summary (§6.6) and the rendered result before committing.
5. **apply hot.** on operator confirm (or pre-authorized
   auto-apply for skin-layer patches, §14), the shell swaps
   components in place: event subscription uninterrupted, fold
   state retained, view state (camera, filters, scroll,
   selection) carried across by component identity, pending
   approval cards re-rendered from the same approval rows —
   an approval that was on screen before the patch is on
   screen after it, same `approval_id`, still decidable.
   apply is a pin move to the new version + `view.patched`
   event; other attached surfaces of the same view receive the
   patch event on the stream and hot-swap identically, or
   prompt if they hold unsaved local edits (§6.7).
6. **rollback per patch.** every patch is a version; rollback
   is pinning the previous version, hot, same continuity
   guarantees. patch history is a list with descriptions,
   authors, diffs; any prior version is one pin away. there is
   no "undo" that rewrites history — rollback is a new pin
   event naming its target.

latency budget: describe→preview is model-bound (seconds to a
minute, progress visible as an ordinary task in the very view
being patched — the patch task is itself a worker in the
office). validate+apply is mechanical: target < 500ms from
confirm to swapped components on the live fold. a patch that
cannot apply within budget (oversized bundle, slow component
init) applies progressively per component and says so; it
never blocks the event fold.

### 6.3 component vocabulary

the pattern ships a vocabulary of contract-aware components
base + generated proof views are built from, and generated views compose first
before writing code:

- `task-tree`, `run-list`, `run-card`, `event-log`,
  `approval-card`, `approval-queue`, `diff-viewer`,
  `artifact-viewer`, `process-list`, `budget-meter`,
  `provider-strip`, `message-box` (send to run), `office-floor`
  (2d overhead, §9), `terminal-pane` (log-shaped rendering of
  a run's events), `chat-thread`.
- each component: declared data binding, honest-state mapping
  (§8), non-color encoding built in (§10), phone-width
  behavior, keyboard operability. a generated view that
  composes vocabulary components inherits those properties; a
  code component must re-earn them and the validator checks
  what it can (labels present, focusable controls, no
  color-only status hooks).
- vocabulary itself is versioned with the contract; adding a
  component is a contract minor bump, views declare the
  vocabulary version they were built against.

### 6.4 patch provenance and events

`view.patch_proposed` (description, author, base version, task
id), `view.patched` (new version, layer, diff summary hash),
`view.patch_rolled_back`, `view.registered`, `view.pinned`,
`view.retired`. the generating task is an ordinary task in the
tree of record — its cost, provider, and diff are auditable
like any dev work. a patch authored by an agent names the task;
a patch authored by the operator editing bundle source directly
names the operator. no anonymous patches.

### 6.5 sandbox, csp, static fallback

- generated/seed bundles run in an iframe with
  `sandbox="allow-scripts"` (no same-origin), csp:
  `default-src 'none'; script-src 'self' 'unsafe-inline'` —
  refined at build to the strictest set the vocabulary needs —
  `connect-src` only the contract origin, no external fonts,
  images, or fetches, ever. google-fonts-shaped breakage and
  exfiltration share a root cause; both are designed out.
- view code receives no secrets: snapshot/events are already
  redacted; the view session token is capability-scoped (§5.3)
  and held by the shell, injected per-request by a shell-side
  bridge, not readable as a string by view code where the
  platform allows (postMessage bridge; token never in bundle,
  url, or local storage).
- **static fallback:** every view bundle, exported with a
  snapshot json, renders read-only standalone (file://, no
  daemon): same components, same fold code, commands disabled
  and labeled. this is the meaningful-static-fallback rule
  applied to views, and the share/debug artifact: "here is
  exactly what the office looked like at seq N" is a file.
- a view that crashes, wedges, or throws on an event must not
  take the shell or other views down: frame isolation, shell
  watchdog (heartbeat from frame; silent frame → labeled
  frozen state + reload-to-pin offer), fold continues in the
  shell so recovery re-renders current state, not stale.

### 6.6 view diff

every patch produces a human diff before apply: components
added/removed/changed by name and layer, binding changes,
capability changes (flagged loud), skin token changes, bundle
size delta, and a rendered before/after at the same seq where
feasible. diff is stored as an artifact linked from the patch
event. "what did that description actually do to my ui" is
always answerable without reading generated code.

### 6.7 conflicts with user edits

- operator local edits (layout drags, filter sets, pinned
  panels) are view state (§7), not bundle patches; a hot patch
  preserves them by component identity. a component removed by
  a patch takes its local state into a named orphan list,
  restorable if the component returns via rollback.
- two patches in flight against the same base version: second
  to validate rebases onto first's version or reports conflict
  naming overlapping components; never silent last-writer-wins
  on structure/binding layers. skin-layer conflicts merge by
  token, last-writer-wins per token, recorded.
- operator hand-editing bundle source while a patch task runs:
  the patch base hash mismatch surfaces at preview as
  "base moved", with rebase-or-discard choice. the generating
  task never overwrites operator edits unseen.

### 6.8 input layer and output layer

everything beyond the base is built out from two layers; the
base chat is their first composition, not an exception.

**input layer** — how operator intent enters, each channel a
patchable component emitting typed intents, never raw api calls:

- `text` — message / description / command entry; routing
  (talk to run, describe patch, create task) is explicit mode
  or unambiguous prefix, never guessed silently.
- `voice` — dictation/transcription into the same text intent
  (transcription provider is a routing decision; audio itself
  never enters events, transcript does, labeled).
- `attachments` — files/images/@file mentions, secret-like
  paths carded per kernel rules before attach.
- `approval actions` — decide intents bound to exact
  `approval_id` (§11), from cards inline or full-screen.
- `commands` — structured intents (cancel, resume, message,
  pin, rollback, describe-patch) with idempotency keys.
- generated input components (sliders, pickers, forms, office
  click targets) emit the same intent vocabulary; a new intent
  kind is a contract bump, not a view-side invention.

**output layer** — how kernel truth renders, as **surfaces**:
bounded render regions composed into the conversation or
broken out full-screen.

- message stream is the default surface: agent messages, tool
  entries, approval cards, and generated surfaces inline in
  the thread, in event order.
- a generated surface (budget panel, office floor, diff,
  terminal pane) mounts inline at the point of description,
  live-bound to the fold; it can expand to full-screen,
  collapse back inline, pin to a rail, or be promoted to a
  standalone registry view — same component identity and view
  state across every move.
- surfaces nest: a full-screen office can host an inline chat
  surface; chat can host the office. composition is structure
  layer (§6.1), patchable live.
- every surface declares binding + capabilities; inline does
  not mean weaker sandbox (§6.5 applies per surface frame).

### 6.9 a2ui and openui: steal, don't adopt

**a2ui** (google, apache-2.0): declarative json ui, catalog as
trust boundary, surfaces, flat component list with ids, data
model separate from components, `updateComponents` /
`updateDataModel` incremental updates, actions back to the
agent. steal: surface concept (§6.8), catalog-as-trust-boundary
(§6.3 vocabulary is our catalog), flat id-addressed component
list as the patch/diff unit, data-model separation (binding
layer holds data shape; components reference it), incremental
component/data updates as the hot-patch wire shape, typed
actions back (input intents).

**openui** (thesys, mit): openui lang, a compact
line-assignment language models emit reliably, streaming parser
with progressive rendering, prompt generated from component
library schemas, edit merging. steal: a compact inference
format for generation (declarative component lines, not raw
html, as the default generation target), streaming progressive
render during generation (preview fills in as components
arrive, labeled generating), prompt-from-schema (the view-author
brief's vocabulary section is generated from component schemas,
never hand-maintained prose), edit merging for patch conflicts
(§6.7).

**not adopted wholesale, either:** a2ui's fixed catalog is
lock-in if the catalog cannot grow, and openui's language is a
renderer commitment. resolution: our catalog is extensible via
accretion — new components proposed as patches, operator
promoted, contract minor bump (§16.8) — and a sandboxed
code-component escape hatch exists for what the catalog cannot
express, re-earning honesty/accessibility (§6.3). generation
targets the catalog first, escape hatch second, raw bundle
never by default.

## 7. view state vs kernel state

- kernel state: tasks, runs, approvals, grants, artifacts,
  events, registry, pins. durable, replayable, the truth.
- view state: camera, layout, filters, selection, collapsed
  nodes, theme choices, per-surface preferences. stored
  client-side keyed by view_id (local storage / indexeddb in
  the shell origin — never inside the sandboxed frame's
  storage), optionally synced through a small operator-state
  endpoint so phone and desktop share layout; sync is
  last-writer-wins per key and explicitly not event-sourced.
- boundary test: delete all view state → work unaffected, view
  re-renders from snapshot. delete the view → work unaffected.
  delete kernel state → nothing renders, correctly. any design
  where a fact lives only in view state is rejected in review.

## 8. presence and honest derivation

the office metaphor, and every metaphor, derives from events:

| visual claim | kernel truth required |
|---|---|
| worker at desk, active | run executing; activity kind names the work (inference/tool/process/verifying) |
| worker at desk, waiting | run parked: waiting_approval, waiting_children, or admission-queued — each visually distinct, labeled |
| raised hand | pending approval row exists for that run; hand lowers on decision/expiry event |
| worker walking to another desk | spawn/message/handoff event between those tasks, shown transiently, never ambient |
| empty cubicle | no live run assigned; terminal runs leave a nameplate with outcome, not a ghost worker |
| parent office / floor | tree structure from slice 2; children physically grouped under parent |
| blocked door / queue | admission or bucket wait, with reason from event payload |
| red/amber/green anything | status field, always paired with shape+label (§10) |

rules: no idle animation implying work (a subtle breathing
idle is allowed only if labeled idle and distinguishable from
activity at a glance); no progress bars without a real
numerator/denominator (budget fraction yes, "thinking…"
percentage no); elapsed time is real elapsed; provider/model
shown is the alias actually serving the current step, updating
on failover events; unknown activity renders as unknown.
derivation mapping is part of the component vocabulary, so
generated views inherit honesty instead of re-inventing it —
a code component that fabricates presence fails review, and
the vocabulary makes the honest path the easy path.

## 9. shipped base and generated proof instances

only §9.3 ships. §9.1 and §9.2 are generated live through the
pattern (§6) in the acceptance demo, registered like any view,
patchable like any view. they exist to prove the pattern across
metaphor distance, not to be the product. shipping them would
prove nothing about the pattern.

### 9.1 terminal / log (generated proof instance, not shipped)

full-screen event log + run list + approval queue, keyboard
first: j/k navigate, enter inspect, a approve, d deny, m
message, c cancel, / filter, t tree toggle. renders the fold
as lines with seq, time, task, kind, summary. this is the
reference view: if a fact is renderable anywhere, it is a line
here. phone-width: single column, queue first.

### 9.2 2d overhead office (generated proof instance, not shipped)

top-down floor: cubicles per live run, grouped into
neighborhoods per tree (parent office, children around),
provider as desk nameplate, activity as posture + label,
raised hand for pending approval (click → approval card,
decidable in place), diff/artifact drawer per worker, budget
meter as a wall clock/bar with real fraction. pan/zoom camera
is view state. workers are simple shapes/sprites — glitch-cat
adjacent is welcome, clarity is required. no fake walking
loops; movement only on spawn/handoff/message events (§8).

### 9.3 base conversational interface (the only shipped component)

conversational rendering: one thread per tree, agent messages,
tool calls as collapsible entries, approval cards inline,
generated surfaces inline (§6.8), input layer (text, voice,
attachments, approval actions, commands) at the bottom. this
is the antigravity/conversational example from oz's list, the
successor shape to today's web ui compat surface — which
migrates onto the registry as this component's first version
rather than being rewritten beside it — and itself a patchable
component: reshape its layout, add a rail, replace its input
components, all through §6, rollback included. fresh install
is this and nothing else.

editor-shaped (vscode/codex-style) and midnight-commander-style
likewise generated on description. the pattern, not the
gallery, is the deliverable — there is no gallery.

## 10. accessibility floor

- **protanomaly-safe:** no status, activity, or outcome encoded
  by color alone — always shape/icon/pattern/label alongside.
  palette defaults checked against protanopia simulation;
  red/green distinctions additionally separated by luminance
  and icon. vocabulary components enforce this; validator
  flags color-only status hooks in code components.
- **phone-width:** every base/generated view and vocabulary component
  works at ~390px without horizontal scroll; panels stack,
  office floor pans, approval cards are full-width tap targets.
  page never sideways-scrolls; contained scroll only where a
  component truly cannot reflow (diff lines), labeled.
- **keyboard:** every command reachable without a pointer;
  focus visible; approval decision requires deliberate key
  sequence, never a single stray keypress on a focused card.
- **motion:** respect prefers-reduced-motion; office animation
  reduces to state changes with labels.
- text scaling to 200% without loss of function.

## 11. approvals, diffs, artifacts in views

- approval card renders: summary, risk class, exact scope
  (tool/path/capability/command hash where bound), requesting
  task/run/tree position, expiry countdown (real), and the
  decision options with exact-scope labels per kernel default 2
  (once / always-for-this-run / always-for-this-task / checkout
  24h where applicable). deny is always present. no card
  pre-selects an approve option.
- deciding binds `approval_id`; stale card (decided elsewhere,
  expired, run cancelled) errors honestly and re-renders from
  the fold — the race between cubicles and terminal is a
  feature demo, not a bug: first decision wins, second surface
  sees the decision event and folds the card away.
- diff viewer: patch artifact rendering with per-file
  expand/collapse, secret-withheld files named as withheld
  (never blank), binary files named with content_included
  false, committed vs uncommitted sections labeled. artifact
  viewer: text/json/image by content type, size caps with
  truncation labeled, download via authenticated artifact api.
- merge/review queue (slice 2) renders in every base/generated view:
  child diffs awaiting integration, parent integration state,
  no auto-merge affordance anywhere.

## 12. replay and time travel

- any view accepts `?seq=N` (or a timeline scrubber component):
  shell folds snapshot-at-or-before N + events to N, renders
  read-only, banner-labeled with seq and wall time, commands
  disabled. scrubbing forward re-folds incrementally; jumping
  re-snapshots.
- replay uses the same components and derivation; a worker's
  raised hand at seq N means the approval was pending at N.
- static export (§6.5) is replay frozen into a file.
- registry replay: views offered at seq N are those registered
  by N; rendering an old moment in a newer view is allowed and
  labeled (view version ≠ moment), since metaphor is not state.

## 13. acceptance demo

against live cloudzy kernel, real providers, one continuous
session:

0. **fresh install is chat only.** registry contains shell +
   base chat and nothing else. in chat, describe "build me
   cubicles: 2d overhead office for the tree" → surface
   generates inline, expands full-screen, live-bound. then
   describe a reshape of the chat itself (rail + compact input)
   → base patches hot, conversation continuous, rollback hot.
1. start a tree: parent task spawns ≥3 children (slice 2) in
   separate worktrees on different providers; one child parks
   on an approval.
2. describe a terminal view; open it and the generated office simultaneously; same
   tree, same seq, same facts; raised hand in office ≡ queue
   entry in terminal.
3. **answer the approval from the office view.** child resumes;
   terminal folds the decision; grant minted/revoked per scope
   chosen, visible in both.
4. **live patch, new element:** mid-run, describe "add a panel
   showing budget burn per tree and provider strip" → patch
   task runs (visible as a worker), preview renders on live
   data, apply hot: panel appears, event subscription never
   dropped (seq continuity asserted), camera/filters/selection
   preserved, no approval card lost or duplicated.
5. **live patch, reshape:** describe "office: children
   downstairs, parents upstairs, waiting workers in a lounge"
   → structure patch previews, applies hot during continued
   execution; state continuous; then rollback that patch, hot,
   office returns, work uninterrupted throughout.
6. **generate a whole representation:** describe an
   editor-shaped view (file tree, diff pane, terminal pane,
   approval queue) → generated, validated, previewed, pinned
   as a new registry view; answer a second approval from it.
7. kill/restart daemon mid-demo: views reconnect, fold from
   last seq, pending approval still raised-hand in every view,
   patch history intact, pins intact.
8. replay: scrub office to the seq before the first approval;
   hand is down; scrub forward; hand rises; commands disabled
   throughout replay; export static snapshot file and open it
   with daemon stopped.
9. phone-width pass: office + approval decision at 390px;
   protanopia simulation pass on all base + generated proof views.

demo fails if any step requires a view reload that loses fold
state, a second command path, or a fact one view shows that
another contradicts.

## 14. test plan

- contract: snapshot/stream fold equivalence property test
  (random event sequences, snapshot(T) ≡ fold), seq gap
  reconnect, unknown event/field tolerance, capability 403s,
  view token scope/expiry/revocation, decided_by provenance.
- registry: register/pin/rollback/retire events, pin survival
  across binary upgrade registration, version immutability,
  retired view serving refusal.
- patch loop: describe→generate (fake adapter)→validate
  rejection shapes (external url, capability widening,
  oversized, bad manifest)→preview inert approvals→hot apply
  continuity (subscription seq continuity, view-state carry,
  approval card identity)→per-patch rollback→conflict shapes
  (two patches same base, base-moved)→skin auto-apply gate.
- sandbox: csp headers asserted, frame sandbox attributes,
  no-token-in-bundle scan, external fetch attempts blocked in
  headless browser, crashed frame watchdog + recovery render.
- derivation honesty: event-fixture → office state mapping
  table tests (each §8 row), unknown activity rendering,
  no-progress-without-fraction lint on vocabulary.
- accessibility: protanopia simulation screenshot diff on seed
  views, color-only hook validator tests, keyboard-only
  approval flow, 390px layout assertions, reduced-motion.
- base + generated proof views: each renders fixture trees (solo, tree, parked,
  failed, interrupted_unknown) identically in facts across
  views (cross-view fact extraction test).
- replay: fold-to-seq correctness, read-only enforcement,
  static export renders with no daemon.
- acceptance demo (§13) scripted where possible, hand-run
  where visual, proof level labeled per step.

## 15. migration and deploy deltas

- additive: registry tables + view events in kernel db
  (migration per kernel default 7), snapshot endpoint, view
  serving routes, embedded seed bundles. no change to existing
  api shapes; web ui compat surface migrates to chat view
  (§9.3) behind the same urls first, registry second.
- config: `[views]` in providers.toml — `enabled`,
  `max_bundle_bytes`, `patch_auto_apply_skin` (default false),
  `view_token_ttl_secs`. unknown keys named startup errors,
  same discipline as `[kernel]`.
- deploy: binary as one unit, seed registration idempotent on
  first start, pins preserved, rollback = previous binary +
  db backup; view bundles in artifact store are inert under an
  old binary. csp/sandbox headers verified on box; phone check
  by oz is the decisive visual proof, named owed until done.
- state home growth: bundles content-addressed, deduped;
  retired versions prunable by explicit operator command only,
  never automatically while pinned or within patch history of
  a pinned version.

## 16. open questions — oz decisions, with defaults

1. **build order vs slice 2.** default: slice 2 first (trees
   give the office something true to draw), slice 3 contract
   work may overlap. overturn: contract + terminal first on
   solo tasks.
2. **skin auto-apply.** default: off; every patch previews.
   overturn: skin-layer patches from operator descriptions
   auto-apply with rollback one tap away.
3. **patch author tier.** default: view-author role routes
   standard tier minimum, strong for whole-view generation.
   overturn per description.
4. **office metaphor dressing.** default: flat 2d overhead,
   simple shapes, glitch-cat workers optional skin. pixel-art
   vs flat illustrated is a skin patch away — deliberately not
   decided here, that is the point of the pattern.
5. **operator-state sync.** default: client-side only v1;
   phone/desktop layouts independent. overturn: sync endpoint
   (§7) in v1.
6. **generated view sharing.** default: none; bundles are
   operator-local artifacts. export file is the sharing shape.
7. **chat view replaces web ui when.** default: chat view
   reaches parity (turns, approvals, cancel, session list)
   then compat urls redirect; old ui retired as a view version,
   not deleted.
8. **vocabulary growth.** default: new components land via
   contract minor bumps with honesty/accessibility review;
   generated views may propose components as patches to the
   vocabulary itself, operator-promoted like any patch.
9. **shipped surface.** default: shell + base chat only;
   terminal/cubicles/editor never ship. overturn only by
   naming what generated proof failed to cover.
10. **generation format.** default: catalog component lines
    (openui-style compact format) streaming into preview;
    code components escape hatch only. overturn: raw bundle
    generation for whole views.

## 17. what this slice refuses

- a fixed gallery dressed as flexibility, including shipping
  terminal/cubicles as built-ins. if reshaping the base chat
  requires a code change to the binary, slice 3 failed its
  primary goal regardless of how good the base looks.
- catalog lock-in: a vocabulary that cannot grow by accretion,
  or generation that must drop to raw code for ordinary panels.
- presence theater: animated workers implying work the kernel
  cannot name.
- view-owned state, view-private commands, approval shortcuts
  that exist in one metaphor only.
- generated code with network, secrets, or daemon-side
  execution.
- color-only meaning, phone-hostile layouts, pointer-only
  approvals.

the kernel does not need to know what a cubicle is. slice 3's
job is the pattern by which cubicles — or a terminal, or an
editor, or something oz describes at 2am mid-run — get built,
patched live, and thrown away, over state that never blinks.

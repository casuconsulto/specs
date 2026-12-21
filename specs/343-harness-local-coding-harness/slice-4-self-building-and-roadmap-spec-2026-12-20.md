# 343-harness slice 4 — self-building accretion and remaining roadmap

status: spec v0, 2026-12-20. spec only; no build authorized by
this document alone.
baseline: `~/workspace/343-harness-slice1`, branch
`slice-1-dev-run-kernel`, commit `c942e24`, deployed live on
cloudzy, 327 workspace tests green (linux). pool: 7 entries
(local-ollama, gemini, gemini-2, openrouter, groq, cloudflare,
cohere), 508 negotiated models at deploy verification.
prior: gap audit (`dev-orchestration-gap-audit-2026-12-19.md`),
slice 0+1 spec
(`slice-0-1-concurrent-router-durable-dev-run-kernel-spec-2026-12-19.md`),
`docs/kernel.md` named defaults 1–15, slice 2 child-agent spec
(`slice-2-child-agent-spec-2026-12-20.md`), slice 3
representation spec (`slice-3-representation-spec-2026-12-20.md`,
views as clients over snapshot/event/command api), orchestration
research note
(`~/workspace/your_files/orchestration-representation-research-2026-12-19.md`).

numbering note: the gap audit called self-building "slice 5"
with representation as slice 4. oz's 2026-12-20 sequencing made
child agents slice 2 and representation slice 3, so
self-building is slice 4 here. the audit's slice 2 ("one
excellent dev agent": mcp, skills, context packs, benchmarks)
never got its own number in the new sequence; its contents are
distributed across slices 4–7 in §12 rather than dropped.

## 0. decision summary

slice 4 makes 343-harness able to grow itself without rewriting
itself in place: every accretion — a code change to the harness,
an agent-authored tool, a skill, a view, a provider entry — is a
versioned artifact built in an isolated worktree, gated by tests
and policy checks, exercised in a preview channel that cannot
touch production state, and promoted only by oz or by a
previously approved, recorded policy. rollback is one command to
a named prior version, including its database backup when a
migration rode along.

- the running harness never edits its own checkout, binary,
  unit, config, or env. self-modification is an ordinary kernel
  task against the harness repo in a worktree, with the live
  deployment treated as a protected path.
- promotion channels are dev → preview → prod. dev is a
  worktree build. preview is a shadow instance with its own
  `HARNESS_HOME`, port, and token, replaying or mirroring real
  state read-only. prod is the canonical deployment, and
  flipping it is oz's call, always — no policy, grant, or
  agent decision promotes to prod.
- tools, skills, views, and provider adapters enter through one
  registry with manifests: identity, version, content hash,
  declared capabilities, risk class, provenance (task/run that
  built it), and the harness versions it supports. nothing runs
  unregistered; nothing registered runs beyond its declared
  capabilities without a card.
- provider accretion is a probe pipeline, not a config edit: a
  candidate entry starts disabled, proves models/tool-calling/
  vision/context with recorded probes, gets a capability tier
  from evidence, and only then joins rotation. keys arrive by
  env-var name from the operator; an agent never handles a key
  value.
- capability is not availability. routing already refuses to
  drop below a task's tier floor; slice 4 adds the degradation
  policy for when only weak supply remains: reshape the task,
  tighten verification, escalate, or park honestly — never
  silently pretend a weak model did strong work.
- the roadmap (§12) sequences slices 2–8 with dependencies and
  an acceptance test per slice, so "spec all things" becomes a
  queue oz can reorder rather than a pile.

## 1. purpose

oz's shape (2026-12-19): a dev harness he can always use, multi-
agent orchestration on dev tasks routed through 343 so provider/
key rotation keeps something usable available, a harness that
builds itself up over time as he wants it to, and representations
as agent-authored views rather than a locked-in ui. the research
note's takeaway stands: orchestration state as data, views as
disposable renderings, oz pins what works.

slice 0 made inference a concurrent supply. slice 1 made one
agent's work durable. slice 2 fans out. slice 3 renders. slice 4
is the accretion loop that lets the system improve its own
tools, skills, views, providers, and code — under the same
approval, budget, verification, and audit machinery as any other
task, because a self-modifying system with a side door around
its own policy is just a vulnerability with good branding.

## 2. scope

### in scope

- self-modification loop: harness-repo tasks, protected paths,
  test/review gates, promotion channels, rollback, deploy
  checklist automation.
- accretion registry: manifest schema, kinds (tool, skill, view,
  provider adapter, prompt/context pack), versioning, risk
  classification, approval to promote, revocation, per-task
  pinning.
- provider accretion: candidate entries, probe suite, tier
  assignment from evidence, quota discovery, key handling by
  env name only.
- degradation policy: weak-model task shaping, escalation
  ladder, honest completion labels.
- security boundaries for self-editing: what an agent may never
  change without oz, supply-chain checks, secret handling.
- roadmap: slices 5–8 specified at decision level (context/
  memory/session import, mcp grant-named spawn, hardening —
  watchdog/setsid/windows, observability) with dependencies and
  acceptance tests; each gets its own full spec before build.

### out of scope

- building any of it. this document authorizes nothing.
- autonomous prod promotion under any policy. named again in §4
  because it will be tempting later.
- a general plugin marketplace, third-party artifact sharing, or
  signing infrastructure beyond content hashes and provenance.
- replacing oz's memory/onboarding system. slice 5 consumes it.
- sandboxing claims. process isolation stays tripwire +
  confinement (kernel default 8) until a sandbox slice exists;
  registry manifests declare capabilities, they do not enforce
  them beyond existing policy machinery.
- multi-machine federation. preview shadow is same-box.

## 3. baseline facts (verified against c942e24 + live deploy)

- kernel: durable tasks/runs/events/artifacts/approvals/grants,
  worktree per writing run, no auto-commit/merge, verification
  gates, restart recovery with `interrupted_unknown`, redaction,
  single-instance flock, bounded SIGTERM stop (defaults 1–15).
- router: cloneable `RouterService`, capability tiers
  (weak/standard/strong), per-entry/per-key concurrency, quota
  reservations, health/cooldown in sqlite, negotiator with
  singleflight + stale-if-error, structured attempt/skip
  reasons. config-exact models supported (cloudflare entry is
  one: upstream has no `GET /v1/models`, entry pins
  `@cf/meta/llama-3.3-70b-instruct-fp8-fast`).
- live pool after dormant-key wiring: local-ollama, gemini,
  gemini-2, openrouter, groq, cloudflare, cohere. gemini-3 key
  is 401-dead (env var left for oz to replace). mistral probed
  402 `billing_no_api_budget_configured`, not in pool. no
  nvidia/cerebras/sambanova keys exist on the box.
- the deploy demo found a real provider-quirk bug: gemini
  `thought_signature` dropped in the tool roundtrip → 400 on
  the next inference. fixed in `c942e24` (signature captured,
  echoed, persisted in checkpoint), redeployed, failed run
  resumed to `succeeded_verified`. lesson carried into §6.4:
  opaque provider fields are load-bearing until proven
  otherwise.
- skills: discovered from workspace `.gemini/skills` /
  `skills/` and global `~/.gemini/antigravity/builtin/skills`
  (`crates/agy-session/src/rules.rs`), stored on the session,
  not injected into prompts, not selectable. inventory, not
  capability (gap audit §5, still true).
- mcp: kernel runs load none, ever; legacy cli/tui loads
  trusted global-config servers only, spawn cwd outside the
  workspace, env allowlisted (default 12). original tool name
  is now sent on `tools/call`. no grant enables mcp in kernel.
- session export exists (`harness runs export-session`);
  import is deferred (M13) pending a local-only operator
  channel; http create rejects `seed_session_json` (default:
  import never rides http).
- residuals named in kernel default 15: no watchdog (hung
  executor heartbeats forever, holds its lease), `setsid`
  grandchild escapes process-tree kill and can hold pipes past
  finalize (post-finalize output suppressed).
- windows: `.cargo/config.toml` targets
  `x86_64-pc-windows-gnu` with a hardcoded linker path under
  `C:\Users\oz\...` (llvm-mingw). linux builds override
  `--target x86_64-unknown-linux-gnu`. windows build/run is
  unproven in every slice so far; the box is the only serve
  host (2026-12-10 decision), windows is a client + ollama
  host.
- observability today: `/usage`, `/quota`, ledger rows with
  provider/model/key alias/caller/duration/task/run ids,
  kernel events + sse replay, `/api/health` detail behind
  auth, unauthenticated `/health` status-only. no cost
  dashboard, no burn forecast, no per-tree rollup (slice 2
  adds tree ids).
- deploy shape proven twice: binary swap with hash match,
  timestamped backups (binary/ledger/state/unit/providers.toml),
  `TimeoutStopSec=30`, explicit `HARNESS_HOME`, fresh kernel db
  preferred, rollback = prior binary + backups + kernel home
  moved aside, never old binary against migrated db (schema
  downgrade refuses, default 7).

gaps this spec must close, honestly: no registry, no promotion
pipeline, no preview channel, no provider probe, tier assignment
is config assertion not evidence, skills inert, context packs
absent, session import absent, mcp absent from kernel, watchdog/
setsid/windows/observability as above.

## 4. invariants

carried from slices 0–2, unchanged: no global lock across
waits; every externally visible transition is an event; state
change + event append one transaction; idempotency keys with
replay before guards; secrets never enter events, artifacts,
prompts, briefs, manifests, or api responses (aliases only); no
two writing runs share a worktree; unprovable outcomes are
`interrupted_unknown`; representations are clients; grants
attenuate only; the parent agent is never an approver.

new invariants:

- **prod promotion is oz's, unconditionally.** no grant, policy,
  budget, or agent decision flips the canonical deployment, the
  canonical pool, or a registry artifact's prod channel. a
  policy may promote dev → preview. prod waits for oz, every
  time, including hotfixes (he can say "ship it" in one word;
  the word is still his).
- **the live deployment is a protected path.** the running
  binary, its checkout, unit file, `providers.toml`, env files,
  state home, and ledger are never writable by a kernel task,
  including — especially — a task whose repo is the harness
  itself. self-modification happens in a worktree or not at all.
- **accretion is versioned or it does not run.** every tool,
  skill, view, adapter, and harness build that executes has a
  registry row: name, version, content hash, provenance. an
  unregistered artifact is an unknown tool and cards like one.
- **evidence before capability.** a provider, model, tool, or
  skill claims a capability tier only with a recorded probe or
  benchmark artifact behind it. config may lower a tier freely;
  raising one requires evidence or oz's explicit override,
  recorded as such.
- **rollback is a first-class state, not a hope.** every
  promotion records its rollback target (prior version, prior
  binary hash, db backup id) before it executes. a promotion
  without a recorded rollback target refuses to start.
- **the harness cannot approve its own homework.** a
  self-modification task's verification, review, and promotion
  request are evaluated by machinery and people outside the
  task: task-declared verification, an independent review
  (child agent with no stake, or oz), and oz for prod. the
  authoring run's own `succeeded_verified` is necessary, never
  sufficient.

## 5. self-modification loop

### 5.1 a self-task is an ordinary task, with sharper edges

a task whose repo is the harness repo runs under slice 1/2
machinery unchanged: worktree off a pinned base sha, branch
`harness/<task>-<run>`, budgets, approvals, diff artifacts, no
auto-commit/merge. additions:

- `source_kind` records `self_modification` when the repo
  resolves to the harness repo identity (canonical remote or
  registered repo key, §5.2), derived by the kernel, never
  asserted by the client — same provenance rule as http create.
- existing-checkout mode is refused for self-tasks. worktree
  only, no checkout grant can cover the live checkout (§4).
- the task brief must name the slice/spec it implements or the
  defect it fixes, with the spec artifact attached. a self-task
  with no spec or defect reference cards at creation for oz to
  confirm scope. (discussion-first, mechanized: riffing does
  not become a self-edit by accident.)
- children of a self-task inherit all of the above; grant
  attenuation (slice 2) applies, and no child grant can name a
  protected path.

### 5.2 protected paths and repo identity

the kernel holds a protected-path registry, seeded at deploy:
live binary path, live checkout, unit file(s), `providers.toml`,
env files, `HARNESS_HOME`, ledger db, kernel db, deploy scripts.
policy classification treats writes under protected paths as
denied outright (like protected-path writes today), not carded —
there is no approval that makes a task write the running binary.
promotion machinery (§5.4) is the only writer, and it runs as
the operator surface, not as a task.

repo identity: the harness repo is registered by canonical
remote url + repo key in kernel config, so a clone under a
different path is still recognized as self. a fork or copy
without the registered remote is an ordinary repo.

### 5.3 gates before promotion request

a self-task produces a **promotion request artifact** only when
all gates pass; each gate writes evidence into the artifact:

1. **build**: release build for the deploy target succeeds;
   binary hash recorded.
2. **tests**: full workspace suite green, with the test count
   read from the run log, not the exit code alone (the
   casu-deck build-65 lesson: a green conclusion with failing
   tests inside is a failed gate). count must be ≥ baseline
   count unless the diff removes tests with named justification
   in the request.
3. **lint/format**: `cargo fmt --check` and clippy at the
   repo's configured level; new warnings are named, not hidden.
4. **diff review**: an independent reviewer — a child agent
   with read-only workspace and no shared budget stake, or oz —
   records a verdict artifact against the spec/defect named in
   the brief. reviewer findings that are verified defects loop
   back as fix tasks under oz's standing fix rule; they do not
   get waived by the authoring run.
5. **migration check**: if the diff touches schema, config
   shape, or event vocabulary, the request names the migration,
   its downgrade behavior (default 7: older binary refuses),
   and the backup the rollback will restore.
6. **provider-quirk check**: if the diff touches adapters,
   negotiation, or message roundtripping, the quirk contract
   tests (§6.4) must pass, including recorded-fixture replays.

### 5.4 promotion channels

- **dev**: the worktree build. runs only as task verification
  and probe processes. no daemon, no port, no state home.
- **preview**: a shadow instance of the candidate build:
  separate `HARNESS_HOME` (fresh or restored-from-backup copy),
  separate loopback port, its own token, its own ledger copy.
  preview may read prod state only through exported snapshots;
  it never opens the prod kernel db or ledger (single-instance
  flock would refuse anyway — preview must not be configured to
  try). preview verification: health, models, a stateless
  completion, one kernel task end-to-end against a scratch
  repo, sse attach + SIGTERM bounded stop, and — for registry
  artifacts — the artifact exercised against preview state.
  dev → preview promotion may be policy-approved (recorded
  policy, revocable) or oz-approved per request.
- **prod**: the canonical deployment on cloudzy. promotion =
  the proven deploy checklist, automated as far as honesty
  allows: pre-flight config names-only check, before-state
  capture, timestamped backups, hash-matched binary swap,
  single first start, health/models/usage/quota verification,
  one real task demo when kernel behavior changed, journal
  secret-pattern scan. every step's evidence lands in the
  promotion event. oz approves the request; the machinery
  executes; a failed verification step triggers rollback
  automatically and reports, it does not retry creatively.

channel state is registry state (§7): each artifact/build has a
current channel and a promotion history. views (slice 3) render
it; they do not own it.

### 5.5 rollback

one command per surface, all recorded as events:

- `harness promote rollback <artifact>` — registry artifact
  returns to its prior version/channel.
- `harness deploy rollback` — prod returns to the recorded
  prior binary + backups; kernel home moved aside named, never
  deleted; never old binary against a migrated db without
  restoring its backup (default 7 makes the db refuse anyway;
  rollback restores rather than argues).
- rollback of a provider entry: disable entry, keep health/
  ledger history; keys stay in env until oz removes them.

rollback targets are recorded at promotion time (§4). a
rollback with no recorded target is an operator incident, not a
command.

### 5.6 what self-building may not do, ever

- edit policy, grant, redaction, or approval code and promote
  it in the same request as the feature that needs the loosened
  rule. policy-surface diffs (§10) are their own request, with
  oz review named in the artifact.
- modify tests to pass instead of code to pass. test changes in
  a self-task diff are flagged in the promotion request with
  per-test justification; a weakened assertion without one
  fails gate 4.
- add a provider key, read an env file, or name a secret value
  in any artifact. env names only, operator-placed.
- schedule its own promotion, retry a failed prod promotion
  without a new oz approval, or treat silence as consent.
  approval expiry means no.

## 6. provider accretion

### 6.1 candidate lifecycle

`candidate → probing → probed → preview → prod`, or
`→ rejected` with reasons recorded. a candidate is a pool entry
definition (name, protocol, base url, env-var name for the key,
account-id env name if needed) in `disabled` state: present in
config, absent from rotation, invisible to tasks. the operator
(oz, or tacitus on oz's instruction) places the key in the env
file; an agent may propose the entry definition and run probes,
never handle the value.

### 6.2 probe suite

recorded as artifacts with timestamps; each probe is a bounded,
budgeted call set:

1. **models**: `GET /models` negotiation, or config-exact
   declaration when upstream has none (cloudflare precedent).
   model list, context windows, pricing if reported.
2. **completion**: minimal stateless completion, latency,
   finish-reason shape, usage reporting present/absent.
3. **tool calling**: one forced tool call + result roundtrip;
   opaque-field preservation checked (§6.4).
4. **vision**: only if claimed; one small image, capability
   recorded as proven/unproven, never assumed from marketing.
5. **streaming**: sse shape, `[DONE]` behavior, mid-stream
   error shape.
6. **error shapes**: bad model, oversized context, auth failure
   (with a deliberately wrong key alias in preview only) —
   status codes and bodies recorded redacted, so failover
   classification is evidence-based.
7. **quota discovery**: provider-reported limits where an
   endpoint exists (openrouter key endpoint precedent),
   rate-limit headers captured, published limits recorded with
   source + date. harness quota rails are then set at or below
   discovered limits, labeled by source (provider-reported vs
   harness-configured), per the 2026-12-10 quota audit rule.

### 6.3 tier assignment from evidence

capability tier (weak/standard/strong) is assigned by a small
benchmark pack run through the candidate: fixed dev-task
prompts (code edit, tool use, long-context recall, instruction
following) scored against recorded rubrics, plus context window
and tool reliability from probes. the pack is versioned in the
registry; re-running it on existing entries recalibrates the
whole pool on the same ruler. tier changes are registry events
with the benchmark artifact attached. config may pin a lower
tier; raising above evidence requires oz override, recorded.

multi-account note, recorded plainly: limits are per
organization/project/account at groq/openrouter/gemini
respectively, and groq's acceptable-use policy names multiple
accounts to exceed limits. provider accretion adds providers
and legitimately separate projects oz already holds (the
gemini/gemini-2 shape); it does not farm accounts to evade a
provider's stated limits. a candidate whose only capacity story
is evasion is rejected at proposal.

### 6.4 provider-quirk registry

the `thought_signature` lesson, generalized: adapters preserve
opaque provider fields through tool roundtrips, checkpoints,
and resume, unless a recorded quirk entry proves a field safe
to drop. quirks are registry artifacts: provider, field/shape,
observed failure, fixture (redacted recorded exchange), fix
commit. contract tests replay fixtures per adapter in ci; a
new quirk found in production becomes a fixture before it
becomes a fix, so the failure stays reproducible after the fix
lands.

## 7. accretion registry (tools, skills, views, adapters, packs)

### 7.1 manifest

every artifact registers a manifest before it runs:

```toml
name = "grep-ast"            # unique per kind
kind = "tool"                # tool|skill|view|adapter|pack
version = "0.3.1"            # semver; content hash is identity
content_hash = "sha256:…"    # over the artifact payload
provenance = { task = "…", run = "…", author = "agent|oz|import" }
harness_versions = ">=0.2"   # kernel/api compatibility range
capabilities = ["fs.read.workspace", "process.spawn.argv"]
risk = "read"                # read|write|process|network|external|unknown
entrypoint = "…"             # kind-specific
tests = "…"                  # verification command/artifact
```

manifests are stored in the kernel db (new tables, §11) and
mirrored as files in the artifact's repo/worktree. the db row is
authority; the file is the authoring surface. unknown capability
strings reject at registration — the capability vocabulary is
closed and versioned like event vocabulary.

### 7.2 kinds

- **tool**: a callable the executor can offer a run. declared
  risk class feeds policy exactly like builtins; `unknown` risk
  cards per call until reclassified with evidence. registry
  name collisions with builtins or reserved names reject at
  registration (the slice-1 mcp collision lesson, applied to
  ourselves). tool execution is a managed process (env
  allowlist, cwd confinement, output bounds) unless it is a
  kernel-mediated builtin — agent-authored code never runs
  in-process in the daemon.
- **skill**: instructions + optional tool allowlist, selectable
  per task (§8.3). a skill grants nothing; it shapes context
  and narrows tools. skill text is context, and context is
  untrusted input to policy: a skill cannot widen grants, lower
  tier floors, or name protected paths as allowed.
- **view**: a representation artifact (slice 3 contract):
  snapshot + event stream in, commands out through the same
  api as every client. views hold no state authority; a view
  that needs a capability beyond the command api is a spec
  change, not a view feature.
- **adapter**: provider protocol implementation, gated by the
  quirk contract tests (§6.4) before preview.
- **pack**: context/benchmark pack (§8): versioned bundle of
  documents/prompts with provenance and freshness rules.

### 7.3 lifecycle

`proposed → dev → preview → prod`, `→ rejected`, `→ revoked`
from any channel. promotion dev → preview by policy or oz;
preview → prod by oz (§4). revocation is immediate and
recorded: runs pinning a revoked version finish their current
step, then card or fail honestly at next use — never silently
swap versions mid-run. per-task pinning: a task records exact
artifact versions at creation; upgrades apply to new tasks.
registry queries (list/show/history) join the api/cli; views
render registry state like everything else.

### 7.4 authorship paths

oz-authored, agent-authored (self-task or ordinary task whose
deliverable is an artifact), and imported (existing skills/tools
from disk, registered with `author = "import"` and probed like
candidates). import is how today's inert skills (§3) become
capability: register, classify, select, measure.

## 8. context, retrieval, memory (slice 5 decision level)

specified here at decision level; full spec before build.

- **context packs**: a task's context is assembled from named,
  versioned packs — repo rules (`AGENTS.md` and kin), spec
  artifacts, prior run evidence, decisions — each item carrying
  provenance (source, date, hash) and freshness. pack assembly
  is recorded as an artifact per run, so "what did the agent
  know" is auditable after the fact.
- **retrieval**: over project docs, prior runs/events, and oz's
  memory/onboarding system as a consumed source, not a second
  memory. embeddings optional and provider-agnostic; lexical
  retrieval is the floor. retrieved text is context, never
  instruction authority over policy.
- **compaction**: preserves task state, verification evidence,
  open approvals, and budget position, not only conversational
  gist. compaction records what was dropped.
- **skill selection**: task-declared or router-proposed from the
  registry by task shape; selected skills recorded in the run
  artifact; selection is measurable (did tasks with skill X
  verify more often) before it is automatic.
- **handoff packets**: slice 2's child handoff format is the
  seed; slice 5 generalizes it for resume, representation, and
  cross-session continuation: facts, claims, diffs, tests, open
  questions in separate fields (the mirror-test rule, as a
  schema).
- **session import/export completion**: export exists. import
  lands on a local-only operator channel — unix socket (named
  pipe on windows) in the state home, operator-authenticated by
  filesystem ownership, never http. import validates schema,
  redacts, records provenance, and seeds a checkpoint through
  the same single-instance coherence as every other writer.
  imported sessions are context, not authority: grants,
  approvals, and budgets never import.

acceptance: a task on a real repo assembles a context pack from
rules + spec + prior run, the pack artifact shows provenance per
item, a selected skill measurably loads, compaction mid-run
preserves verification state, and an exported session imports
through the local channel into a fresh home and resumes.

## 9. degradation policy (capability, not availability)

routing already enforces tier floors and structured skip
reasons. slice 4 defines what happens at the floor:

- **escalation ladder**: retry same tier → reroute across
  entries → wait for cooldown/quota reset within wall budget →
  reshape task (split, narrow scope, add context pack, tighten
  tool subset) → park `needs_attention` naming the missing
  capability. dropping below the task's tier floor is not a
  rung. oz may lower a floor per task, recorded.
- **weak-model shaping**: when only weak supply is available
  and the task floor permits it, the harness narrows: smaller
  steps, explicit checklists, restricted tool set, stricter
  verification (required, not proposed), shorter context with
  pack provenance. weak models get more harness, not more
  trust.
- **honest labels**: completion states already distinguish
  verified/unverified/failed-verification. a run completed
  under degradation records `degraded: {tier_used, floor,
  reshaped}` in its handoff; `succeeded_verified` under a
  lowered floor says so. no silent quality cliff.
- **capability accounting**: per-entry/per-model verification
  pass rates from real tasks feed tier evidence (§6.3).
  a model that keeps failing verification drifts down on
  evidence, with the drift recorded and reversible.

## 10. security boundaries for self-editing

- **policy surface**: `crates/kernel/src/policy.rs`, grant
  scope/matching, redaction, approval machinery, protected-path
  registry, deploy/promotion code, and this spec's invariants
  are the policy surface. diffs touching it require: separate
  promotion request, oz review recorded, and the full review
  cycle (independent re-review) that slices 0–1 went through.
  verified-defect fixes under oz's standing rule still apply —
  and still get reported with rollback points.
- **supply chain**: new dependencies in a self-task diff are
  named in the promotion request with source and license;
  `Cargo.lock` changes are reviewed, not skimmed. registry
  artifacts declare dependencies in the manifest; preview runs
  them with env allowlist and no provider keys.
- **secrets**: unchanged and absolute. manifests, briefs,
  promotion requests, and probe artifacts carry env names and
  aliases only. probe error bodies are redacted before storage.
  a self-task that needs a secret is misspecified; redesign it.
- **prompt injection through accretion**: skill/pack/view text
  authored by agents or imported from disk is untrusted context.
  it cannot mint grants, approve itself, lower floors, or name
  protected paths as writable, and policy checks run on tool
  calls regardless of what context claims. registry review
  includes reading the text, not only running the tests.
- **audit**: every registration, promotion, revocation, probe,
  tier change, and rollback is an event with actor provenance.
  the registry history answers "when did this capability enter,
  who approved it, what evidence backed it" without archaeology.

## 11. schema, api, cli additions (slice 4 build level)

new kernel tables (migration after slice 2's tree migration;
version assigned at build):

- `registry_artifacts` (id, kind, name, version, content_hash,
  manifest_json, channel, provenance task/run, created_at,
  revoked_at) + unique (kind, name, version).
- `registry_promotions` (artifact_id, from_channel, to_channel,
  actor, evidence_artifact_id, rollback_target_json, created_at).
- `provider_candidates` (entry_name, definition_json, state,
  probe_artifact_ids, tier, tier_evidence_artifact_id).
- `quirk_fixtures` (provider, name, fixture_artifact_id,
  fix_commit, created_at).
- `promotion_requests` (task_id, kind: deploy|artifact|provider,
  gates_json, state, decided_by, decided_at).

events: `registry.registered`, `registry.promoted`,
`registry.revoked`, `provider.candidate_probed`,
`provider.tier_changed`, `promotion.requested`,
`promotion.decided`, `promotion.rolled_back`,
`deploy.promoted`, `deploy.rolled_back`. payloads carry
schema_version; actors carry provenance like approvals.

api: `GET /api/registry`, `GET /api/registry/{kind}/{name}`,
`POST /api/registry/{id}/promote` (oz surface only; agent
surfaces get 403 with named reason), `POST
/api/registry/{id}/revoke`, `GET /api/providers/candidates`,
`POST /api/providers/candidates/{name}/probe`,
`GET /api/promotions`. mutating calls take idempotency keys,
replay before guards, privileged fields rejected by name —
same http trust rules as slice 1.

cli: `harness registry list|show|promote|revoke`,
`harness provider candidate add|probe|list`,
`harness promote request|list|decide`, `harness deploy
rollback`. mutations through the daemon; `--direct` read-only
inspection covers registry tables.

config: `[accretion]` in providers.toml, closed key set like
`[kernel]`: `preview_port`, `preview_home`, `auto_preview`
(policy switch, default off), `benchmark_pack` (registry ref).
unknown keys are named startup errors.

## 12. roadmap — slices 2–8

sequencing rule: each slice ships only when its acceptance test
passes on the live deployment or preview channel, and the next
slice's spec is written against the shipped reality, not this
document's hopes. oz reorders freely; dependencies are the only
hard edges.

| slice | name | depends on | acceptance test |
|---|---|---|---|
| 2 | child agents | 1 (live) | three children parallel in separate worktrees on different providers; one approval bubbles to oz; one child fails and resumes; parent integrates diffs; kill/restart mid-tree recovers honestly |
| 3 | representation | 1, 2 events | terminal view and 2d overhead view both approve/cancel/message/inspect the same live tree; swapping views mid-run changes nothing underneath |
| 4 | self-building accretion (this spec) | 2, 3 | a self-task fixes a real defect, passes gates, runs in preview, oz promotes to prod, rollback rehearsed; one agent-authored tool and one imported skill reach prod channel through the registry; one new provider candidate probed, tiered, and either admitted or rejected on evidence |
| 5 | context/memory/session | 4 registry (packs/skills) | §8 acceptance: provenance pack, skill loads, compaction preserves evidence, session export→local import→resume |
| 6 | mcp grant-named spawn | 4 registry, 5 context | a registered mcp server spawns in a kernel run under a grant naming server+tools+risk; workspace-config servers still never spawn; timeout/notification/transport handling proven against a misbehaving server |
| 7 | hardening: watchdog, setsid, windows | 1 (independent; can jump queue) | hung executor detected and reclaimed without losing task state; setsid grandchild killed or honestly reported with pipes drained; windows build+run of cli/client proven on the lenovo, serve stays cloudzy |
| 8 | observability + cost | 2 tree ids, 4 registry | per-task/tree/provider/model cost and verification pass rates queryable; quota burn forecast with named source per number; dashboard data api feeds a slice-3 view; alert thresholds recorded, not vibes |

### 12.1 slice 6 decision level — mcp grant-named spawn

kernel runs load no mcp today, fail-closed. slice 6 admits mcp
through the registry: a server is a registered artifact
(command, args, env allowlist, declared tools with risk
classes, content hash of its config). spawning in a kernel run
requires a grant naming the server and tool set; the approval
card shows server identity, command, and tools — never a bare
"allow mcp". spawn cwd outside the workspace, env allowlisted,
workspace-configured servers never spawn (default 12 stands).
client hardening: request ids, notification interleaving,
timeouts, cancellation, http transport, child lifecycle with
shutdown reaping. tool name collisions reject at registration.
a server whose tools change shape between registration and
spawn re-cards; the manifest is the contract.

### 12.2 slice 7 decision level — watchdog, setsid, windows

- **watchdog**: heartbeat carries progress counters (steps,
  tool calls, last event seq), not only liveness. a run whose
  progress stalls past a configured bound while holding a lease
  is marked wedged, its executor aborted, task parked
  `needs_attention` with evidence — never silently killed into
  a false terminal state. watchdog actions are events.
- **setsid**: process runtime enumerates descendants
  (`/proc` on linux) before kill, uses pidfd where available,
  bounds pipe-drain after finalize, and reports any survivor it
  cannot reap by pid + start-time, honestly, in the process
  artifact. cgroup/systemd-scope containment is evaluated as
  the strong form; if adopted, it is named as containment, not
  sandbox.
- **windows**: fix `.cargo/config.toml`'s hardcoded user linker
  path (env-driven or documented local override), ci matrix
  linux+windows, path/process/flock equivalents audited
  (named pipes for the local channel, job objects for process
  trees), cli/client proven on the lenovo. serve remains
  cloudzy-only per the 2026-12-10 decision unless oz reopens it.

### 12.3 slice 8 decision level — observability and cost

data first, dashboard as a slice-3 view over it: joins across
ledger (provider/model/key/cost/duration), kernel (task/tree/
run/verification), and registry (artifact versions in play).
every number labeled by source (provider-reported,
harness-measured, estimated) — the quota-audit rule generalized.
burn forecast per entry against discovered limits (§6.2).
verification pass rate per model/entry/skill feeds tier
evidence (§9). alerts are recorded thresholds with events, and
an alert nobody sees is a defect (visibility is correctness).

## 13. tests and acceptance (slice 4)

- registry: manifest validation (unknown capability rejects,
  name collision rejects, hash mismatch refuses), channel
  transitions, revocation mid-run behavior, per-task pinning.
- promotion: gate failures block request creation (test count
  read from log, weakened test flagged, policy-surface diff
  separated), preview isolation (preview cannot open prod db,
  preview token ≠ prod token), prod promotion without oz
  approval is unreachable from every surface, rollback restores
  recorded target including db backup.
- provider: probe suite against fake adapters + one real
  candidate, tier assignment reproducibility, disabled candidate
  absent from rotation, quota rails labeled by source.
- quirk fixtures: recorded gemini `thought_signature` exchange
  replays green; dropping an opaque field fails the contract
  test.
- degradation: tier floor never silently crossed, reshaping
  recorded, degraded completion labeled.
- security: protected-path writes denied for self-tasks and
  children, skill text cannot widen grants (adversarial skill
  fixture), manifest secret-shaped values rejected/redacted.
- acceptance demo (live, oz present for prod step): §12 slice 4
  row, end to end, with rollback rehearsed on preview before
  prod promotion is requested.

## 14. defaults and open calls

defaults chosen by this spec, oz can overturn each:

1. **prod promotion always oz.** no policy exception, including
   hotfix. (invariant, §4 — overturning this rewrites the spec,
   not a config value.)
2. **dev → preview may be policy-approved**, policy recorded
   and revocable, default off until oz enables `auto_preview`.
3. **preview is same-box shadow**: separate home/port/token,
   snapshot-fed, never prod-db-attached.
4. **agent-authored tools run as managed processes**, never
   in-process. kernel-mediated builtins are code, reviewed as
   code.
5. **tier evidence**: benchmark pack + real-task pass rates;
   config lowers freely, raises need evidence or recorded oz
   override.
6. **provider candidates start disabled**; admission is a
   promotion, rejection records reasons.
7. **skills narrow, never widen**: context + tool allowlist
   only.
8. **session import is local-channel only**, forever; http
   seeding stays rejected.
9. **registry db row is authority**, manifest file is authoring
   surface; mismatch refuses to run the artifact.
10. **rollback rehearsal required** before first prod promotion
    of each artifact kind.

open calls for oz, none blocking slice 2/3 builds:

- benchmark pack contents: which dev tasks define
  weak/standard/strong for his work. default: pack v0 from
  slice 1/2 acceptance tasks, recalibrated on real usage.
- whether preview mirrors live traffic read-only or only runs
  staged demos. default: staged demos + snapshot replay; live
  mirroring is a privacy/cost decision, his call.
- artifact retention: registry versions kept until manual
  cleanup (slice 1 artifact default), revoked versions kept for
  audit. default stands unless disk pressure says otherwise.
- openrouter $10 unlock and cerebras card trial remain spend
  decisions, not spec decisions; provider accretion handles
  either answer.
- gemini-3 dead key: replace, retire the env var, or leave as
  a standing probe fixture. default: leave until oz replaces
  it; candidate pipeline will keep reporting it 401.

## 15. what later slices inherit

slice 5 inherits registry packs/skills and provenance rules.
slice 6 inherits registry + grant machinery for mcp servers.
slice 7 inherits promotion/rollback for hardening changes that
touch process runtime. slice 8 inherits registry history,
provider evidence, and tree ids to join against. every later
slice inherits the rule that made slices 0–1 trustworthy:
verify first, then work on it if so — and when the harness
builds itself, it verifies itself the same way, in the open,
with oz holding the prod key.

## 16. implementation notes (build 2026-12-20, branch slice-4-self-building)

built from live head `3cb57e7` (slices 2+3 deployed), schema v4
sequential after v3. deviations from §11 shapes, all additive:
registry tables carry author/risk/updated_at, promotions carry
id/actor_surface, candidates carry rejection_reason/timestamps,
quirk fixtures carry detail_json, promotion requests carry
artifact/provider/target/rollback/requested_by, plus
`task_artifact_pins`. extra events: `registry.pinned`,
`registry.pin_violation`, `provider.candidate_registered`,
`provider.candidate_state_changed`,
`provider.quirk_fixture_recorded`. deploy checklist records are
file-backed (`accretion-deploys.json`) pending a kernel deploys
table. brief-reference carding is a helper, not yet wired at
creation. degraded wiring is label + ladder policy; executor
reshaping not yet driven by it. probe streaming/oversized/auth
shapes trait-level (adapter trait non-streaming), recorded
unproven never assumed. clippy unavailable on build toolchain.
no deploy, no prod flip: acceptance demo (§12) remains oz-present.

## 17. amendment (2026-12-20, slice-4 review fix batch, lane C)

the slice-4 review (`slice-4-review-2026-12-20.md`, verdict
fix-first) probed claims this spec made too strongly. this
amendment corrects the record; it does not retroactively
make the stronger claims true.

- **§4/§13 "prod promotion without oz approval is
  unreachable from every surface" is false as written and
  is withdrawn.** the actor-surface machinery (gate policy,
  api `OperatorOnly` classification, store check) refuses
  agent/view/policy actors the daemon can distinguish. it
  does not separate a same-uid task shell from the operator
  surface: tokenless loopback is an operator principal, a
  configured token is readable from the daemon environ by a
  same-uid shell, and the kernel db is directly writable by
  that shell (all probed Allow). corrected claim: *prod
  promotion is oz-only for every distinguishable actor
  surface; against same-uid shell processes it is a
  tripwire until process isolation exists.*
- **shell protected-path scanning is a tripwire, named as
  such.** the shell check is exact-substring matching;
  relative paths, variable expansion, concatenation,
  symlinks, and stdin-script shapes evade it (probed).
  §5.2's "never writable by a kernel task" holds for the
  structured tools that classify paths (write_file, process
  cwd) when the protected registry is configured, and is a
  named tripwire for shell. docs and deploy decisions must
  use the tripwire wording, not the confinement wording.
- **full process isolation is its own future slice: slice
  9, process isolation / operator-surface separation.**
  decision level only here; it gets a full spec before
  build, like slices 5–8. scope sketch: operator surface
  unreachable from task processes (separate uid, or unix
  socket with peer-cred checks task processes cannot
  satisfy); task shells under a uid that cannot read the
  daemon environ, token file, state home, ledger, or kernel
  db; protected paths enforced by filesystem ownership/
  permissions rather than string scanning; preview shadow
  under the same separation. acceptance sketch: the review's
  B1 probes (loopback operator call, `/proc` environ read,
  direct db update, relative/symlink/concat shell writes to
  live paths) all fail from a task shell, with the failures
  recorded as events. until slice 9 lands, accretion must
  not start executing registry artifacts on the strength of
  the withdrawn claim; the fix batch's mitigations (token
  unreachable from task shells, `/proc` environ deny,
  legacy-gate protected registry, verification classified
  through protected paths) are explicitly interim.
- **gate evidence honesty (B2/H8):** §5.3 gates as built
  evaluate caller-supplied evidence; nothing yet binds it
  to task/commit/artifact. the fix batch makes evidence
  server-derived or hash-bound; until then a passing gate
  report is shape-checked self-assertion, and
  `auto_preview` must stay off. detector evasions are pinned
  as ignored desired-behavior tests
  (`crates/harness-cli/tests/accretion_detectors_slice4.rs`)
  for the fixing lane to un-ignore.

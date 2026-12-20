# 343-harness slice 2 — child agents on the durable kernel

status: spec v0, 2026-12-20. spec only; no build authorized by
this document alone.
baseline: `~/workspace/343-harness-slice1`, branch
`slice-1-dev-run-kernel`, commit `c942e24`, deployed live on
cloudzy, 327 workspace tests green (linux). pool: 7 entries
(local-ollama, gemini, gemini-2, openrouter, groq, cloudflare,
cohere).
prior: slice 0+1 spec
(`slice-0-1-concurrent-router-durable-dev-run-kernel-spec-2026-12-19.md`),
gap audit (`dev-orchestration-gap-audit-2026-12-19.md`),
`docs/kernel.md` in the baseline checkout (named defaults 1–15),
slice-1 spot re-review (`slice-1-spot-rereview-2026-12-20.md`).

## 0. decision summary

slice 2 makes a kernel task able to spawn child tasks: a parent
agent decomposes dev work, children run concurrently in isolated
worktrees through whichever providers the router can supply,
results return as durable handoff artifacts, and the parent
integrates diffs itself. no auto-merge, no parent-approves-child,
no budget or grant a child can widen.

- a child is an ordinary kernel task with a parent pointer, a
  depth, and a tree id. same store, same scheduler, same
  executor, same approval machinery. there is no second agent
  runtime.
- the agent-facing surface is five tools: `spawn_child`,
  `wait_children`, `message_child`, `cancel_child`,
  `list_children`. all kernel-mediated; a child never holds a
  store handle.
- context is a stand-alone brief by default, never inherited
  transcript. inheritance is explicit, bounded, and recorded.
- budgets subdivide durably: the tree has one ledger of
  reservations and consumption; a child allocation cannot exceed
  the parent's unreserved remainder at spawn, and unused
  allocation returns to the parent on child termination.
- grants attenuate only: a child's effective grants are a subset
  of what the parent could itself use, checked with the existing
  `GrantScope::is_subset_of`. approvals bubble to the user,
  never to the parent agent.
- cancellation cascades down, failure does not cascade up
  automatically: a failed child is a result the parent must
  handle, not a parent failure.
- representations stay clients. slice 2 adds tree events and a
  tree query sufficient for terminal and 2d-overhead views; it
  builds neither view.

## 1. purpose

oz's stated shape (2026-12-19): multi-agent orchestration on dev
tasks routed through 343-harness, provider/key rotation so
something usable is always available, a harness that builds
itself up over time, representations as agent-authored views over
orchestration state rather than a locked-in ui.

slice 0 made inference a concurrent supply. slice 1 made one
agent's dev work durable state. slice 2 is the orchestration
layer between them: fan-out, isolation, budgets, approvals, and
integration, all as kernel state a view can render and an
operator can audit after a restart.

## 2. scope

### in scope

- parent/child task model: tree id, parent task/run, depth,
  fanout caps, spawn provenance.
- agent tool surface: spawn / wait / message / cancel / list.
- brief construction: stand-alone default, explicit context
  attachments, recorded brief artifact.
- worktree isolation per writing child; read-only children
  without worktrees; existing-checkout children restricted.
- merge/review queue: child diff artifacts presented to parent
  and user; parent integrates in its own worktree; no
  auto-merge, no auto-commit (unchanged from slice 1).
- durable budget subdivision across the tree.
- per-child routing constraints: capability tier by role,
  entry allow/deny inheritance.
- grant attenuation, checkout-grant interaction, approval
  bubbling to user.
- scheduler fairness: global cap, per-repo writing bucket,
  per-tree concurrency share.
- cancellation cascade, failure/retry/resume semantics,
  `interrupted_unknown` children.
- event vocabulary, tree query api + cli.
- result handoff artifact format.
- store type-split hardening prerequisite.
- verification per child and parent completion gate.
- acceptance demo, test plan, migration, deploy deltas.

### out of scope

- representations themselves (terminal/cubicles/editor views).
  slice 2 only guarantees the event/query substrate.
- MCP in kernel runs. still none; grant-named MCP spawn is a
  later slice (§13).
- session import. still deferred (§13).
- cross-machine children, federation, remote executors.
- automatic merge, automatic commit, automatic conflict
  resolution.
- a planning/decomposition model or prompt library. roles are
  routing/budget labels, not personas shipped by the kernel.
- sandboxing. shell gating remains tripwire + confinement
  (kernel default 8).

## 3. baseline facts (verified against c942e24)

- `crates/kernel/src/model.rs`: `CreateTaskRequest` (title,
  prompt, source_kind/ref, repo_path, workspace_mode, base_ref,
  routing, budget, verification, priority, grants +
  grant_expires_at_ms, seed_session_json, session_id, typed
  routing: minimum_tier, allowed/denied_entries,
  requires_vision, minimum_context_tokens, max_attempts,
  requested_model), `Budget` (steps 100, tool calls 300, wall
  7200s, cost $5 default, optional token caps),
  `VerificationSpec`, row types for task/run/event/tool-call/
  approval/grant/artifact/process/verification, `KernelConfig`
  (max_concurrent_runs, max_concurrent_writing_runs_per_repo,
  lease/heartbeat, approval timeout, verification repair loops).
  no parent/depth/tree fields exist.
- budgets are durable per task across runs (kernel default 4):
  consumption persisted at checkpoints, seeded on resume. there
  is no cross-task budget accounting.
- `crates/kernel/src/store.rs`: hybrid current-state tables +
  append-only events, state change + event append in one
  transaction, idempotent commands, transactional claim
  (`claim_next_run`) with global cap and per-repo writing bucket
  checked inside the claim transaction, approval re-entry
  admission (`try_admit_run`) with bucket-aware priority.
  mutators recheck closed/generation under the conn lock;
  `lock_writable` is the gate.
- `crates/kernel/src/kernel.rs`: `Kernel::store()` /
  `owner_store()` return a full-authority `KernelStore` clone
  (documented owner surface, "never hand a child this clone");
  `read_only_store()` is the children-safe view;
  `open_read_only_store` for `--direct` inspection. the split is
  by convention and access-level flags, not by type.
- grants: `GrantScope::matches` / `is_subset_of` in
  `crates/tools/src/definition.rs`; subset enforced in every
  dimension at store, executor, and http. checkout grants are
  capability + absolute non-root path, task/run NULL, 24h
  default, revocable, rechecked per covered call; revoke bites
  mid-run including on grant reuse (persisted `grant_id`).
- approvals park without scheduler permits, survive restart,
  bind exact `approval_id`, expire; narrower decided scope is
  enforced on the live pending call.
- worktrees: one per writing run, branch
  `harness/<task-short>-<run-short>`, base sha pinned at task
  creation, diff artifact captured with hardlink-secret
  exclusion, cleanup explicit and guarded, no auto-commit/merge.
- recovery: previous-boot active runs → `interrupted`,
  unresolved tool calls/processes → `interrupted_unknown`, never
  auto-replayed; resume is a new linked run; terminal-verified
  resume requires force.
- required processes gate `succeeded_*` task-wide; user waive or
  same-work supersede only; agent cannot waive (default 9).
- kernel runs load no MCP, ever; MCP-shaped calls are unknown
  tools requiring approval. legacy cli/tui MCP is global-config
  only (default 12).
- http create rejects privileged fields (`grants`,
  `seed_session_json`, `source_kind`, `session_id`, unknown
  keys) with named 400s; provenance derived from surface.
  idempotency keys on mutating commands, replay before guards.
- spot re-review child blockers, since fixed: bun/deno publish
  classification, hardlink diff scan-skipped dirs, grant_id
  backfill. still named: `Kernel::store()` hardening,
  parked-executor bound, session import.
- live proof (2026-12-20 deploy): real-provider task to
  `succeeded_verified`, approval surviving SIGTERM+SSE restart,
  revoke biting, second-instance refusal, resume of a real
  failed run. waive hand-check, browser ui, windows unproven.

gaps this spec must close, honestly: no tree model, no spawn
surface, no cross-task budget ledger, no per-tree scheduler
share, no handoff format, store split not type-enforced, no
parked-executor bound (a parent waiting on children must not
hold an executor permit — §9).

## 4. architecture

no new crate. children are tasks; the kernel grows tree columns,
a spawn path in the executor, budget reservation rows, and tree
queries. `crates/tools` gains the five child tool definitions;
their execution is kernel-mediated like approvals — the tool
handler calls back into the kernel through `ToolContext`, it does
not touch the store directly.

invariants carried from slice 0+1, unchanged:

- no global lock across network/tool/process/approval waits.
- every externally visible transition is an event; state change
  + event append one transaction; payloads carry schema_version.
- mutating commands accept idempotency keys; replay before
  guards.
- secrets never enter events, artifacts, prompts, briefs, or api
  responses; key aliases only.
- no two writing runs share a worktree.
- unprovable post-crash outcomes are `interrupted_unknown`.
- representations are clients; no view owns task state.

new invariants:

- a child can never hold more budget, broader grants, weaker
  routing floors, or a wider workspace than its parent had at
  spawn. attenuation is checked at spawn and rechecked at use.
- the parent agent is never an approver. every approval in the
  tree is decided by the user surface or an existing grant.
- a waiting parent holds no scheduler permit and no writing
  bucket slot.
- tree state is derivable from the event log alone: spawn,
  allocation, handoff, cancel, and integration are events with
  enough payload to rebuild the tree view.

## 5. parent/child task model

### 5.1 schema additions (migration v2)

`tasks` gains:

- `parent_task_id` (nullable, fk tasks), `parent_run_id`
  (nullable, fk runs): the run that spawned this task. null for
  roots. immutable after create.
- `root_task_id`: tree identity; equals own id for roots,
  inherited at spawn. indexed.
- `depth`: root 0, child = parent depth + 1. stored, checked
  against cap at spawn in the create transaction.
- `spawn_seq`: per-parent monotonic sequence, assigned in the
  spawn transaction; gives children stable ordering and
  idempotent-spawn identity (§6.3).
- `role`: free-form label (`implement`, `review`, `research`,
  `test`, …) recorded for routing defaults and views. the
  kernel does not interpret role beyond §10 defaults.
- `brief_artifact_id`: the recorded brief (§7).
- `budget_allocation_json`: the child's allocated sub-budget
  (§8); null for roots, whose budget is the task budget.

new table `budget_reservations` (§8.2) and
`child_handoffs` (§12) — or handoff as artifact + event only;
§12 decides artifact + event, no table.

`runs` unchanged. a child task has runs like any task; resume
creates a new run of the same child task, parent pointers
unchanged.

### 5.2 caps (defaults, oz-overturnable §16)

- `max_depth` default 3 (root + 3 levels). config
  `[kernel] max_child_depth`, validated like other kernel keys.
- `max_fanout_per_run` default 8 concurrent non-terminal
  children per parent run; `max_children_per_task` default 32
  total spawned per parent task across runs. config keys
  `max_fanout_per_run`, `max_children_per_task`.
- `max_tree_tasks` default 64. spawn beyond any cap fails the
  tool call with a named error the parent can react to; it never
  queues silently and never kills siblings.
- caps are enforced in the spawn transaction (count + insert
  atomic), not by executor-side checks. concurrent spawns from
  parallel tool calls cannot race past a cap.

### 5.3 provenance

child `source_kind = "child"`, `source_ref = <parent_run_id>`,
derived by the kernel at spawn. http create still rejects
client-asserted `source_kind`; there is no http shape that
creates a child directly. an operator creates roots; only a
running agent creates children, only through `spawn_child`.

## 6. agent tool surface

five tools, registered as builtins with declared risk classes.
unknown/MCP rules unchanged; these are kernel tools, present in
every kernel run unless the task's tool policy disables spawning
(§6.4).

### 6.1 spawn_child

arguments (deny_unknown_fields, named errors):

- `title`, `brief` (required, §7), `role` (optional).
- `workspace_mode`: `worktree` (default for writing),
  `read_only`, or `existing` (restricted, §7.3).
- `base_ref`: default parent's base sha; must resolve in the
  repo; recorded pinned like slice 1.
- `budget`: optional sub-budget request (§8); defaults to a
  kernel-computed share.
- `routing`: optional minimum_tier / allowed / denied entries,
  subject to attenuation (§10).
- `verification`: optional declared specs for the child (§11).
- `context`: optional explicit attachments (§7.2).
- `grants`: optional requested grant scopes, subject to
  attenuation (§9); never minted by spawn itself.

result: `{child_task_id, child_run_id, depth, spawn_seq,
allocated_budget, workspace}`. spawn is synchronous through
task+run creation and queueing; it does not wait for execution.

risk class: `spawn` — not approval-gated by default (spawning is
the point), but bounded by caps, budget, and attenuation. a
task policy may require approval per spawn (§6.4); the card
names title, role, workspace mode, requested budget, and brief
hash. destructive/external/secret actions inside the child still
card on their own.

### 6.2 wait_children / message_child / cancel_child / list_children

- `wait_children {child_task_ids?, timeout_secs?}`: parks the
  parent run in `waiting_children` (§9.3) until all named
  children (default: all non-terminal children of this run) are
  terminal, or timeout. returns handoff summaries (§12) for
  terminal children and status for the rest. timeout is not an
  error; partial results are first-class. wall budget accounting
  while parked follows approval-park rules: parked time does
  not consume the parent's wall budget, but the tree wall cap
  (§8.3) still applies.
- `message_child {child_task_id, message}`: queues a message to
  the child's active run, same mechanism as
  `POST /api/runs/{id}/message`, delivered at the child's next
  step boundary, recorded as event with parent provenance.
  messaging a terminal child is a named error, not a resume.
- `cancel_child {child_task_id, reason?}`: cancels the child's
  active run and cascades to its subtree (§9.4). idempotent.
- `list_children {}`: children of this run/task with status,
  role, depth, budget allocated/consumed, workspace, handoff
  presence. read-only, no approval.

a parent can only address its own descendants. addressing a
sibling, ancestor, or unrelated task is a named error; the
kernel checks `root_task_id` + ancestry in the store, not by
trusting ids from the model.

### 6.3 idempotent spawn

spawn carries an idempotency key derived from
(parent_run_id, tool_call_id). a retried tool call after crash
or replay returns the original child instead of spawning a
twin. `spawn_seq` + the commands table make this transactional,
same pattern as create/resume replay.

### 6.4 spawn policy per task

task creation gains `child_policy`: `allow` (default for
operator-created roots), `approve_each`, `deny`. children
inherit the stricter of parent policy and their own: a `deny`
subtree cannot spawn; `approve_each` cannot be relaxed by a
child. read-only children default `deny` (a research child
fanning out further is opt-in by the parent brief + policy).
web-turn tasks default `deny` until the web ui can render a
tree; the operator can flip per task.

## 7. context: brief, not transcript

### 7.1 stand-alone brief rule

the brief is the child's whole instruction set. it must stand
alone: goal, repo/worktree facts, file paths, constraints,
expected output, what to do if blocked. the kernel does not
inject parent transcript, parent system prompt beyond the
standard kernel prompt, or sibling state. this is the same rule
as briefs for another agent generally: no references only the
parent knows.

the brief is stored as a redacted artifact
(`brief_artifact_id`), hashed, and referenced in the spawn
event. the child's first user message is composed by the kernel
from brief + workspace facts (worktree path, branch, base sha,
budget, verification specs) — composition recorded so a view can
show exactly what the child was told.

### 7.2 explicit context attachments

`context` may attach: artifact ids from the tree (diffs,
handoffs, logs), file paths in the repo (read at spawn, content
snapshotted as artifact, secret-like paths card like `@file`
default 11), and a bounded `parent_summary` string the parent
writes deliberately. caps: total attachment bytes default
256KiB, each attachment named in the spawn event. no silent
transcript inheritance; if the parent wants the child to know
something, it writes it down and it is recorded.

### 7.3 workspace modes for children

- `worktree` (writing default): own worktree + branch
  `harness/<task-short>-<run-short>` off the pinned base sha,
  exactly slice 1. sibling worktrees are independent; conflicts
  surface at integration, not during execution.
- `read_only`: no worktree; reads confined to repo at base ref
  (or parent's worktree read-only if parent explicitly grants
  that path — recorded). write/process tools denied by policy,
  verification write-risk cards (default 5).
- `existing`: child writes in the parent's checkout/worktree.
  allowed only when the parent itself is existing-mode and a
  checkout grant covers it, or the user approves a card naming
  the shared-write risk. two writing runs in one checkout break
  the slice-1 isolation invariant, so `existing` children are
  serialized by the scheduler: at most one active existing-mode
  writer per checkout in the tree, parent included. default
  answer is worktree; existing is the named exception.

## 8. budget subdivision

### 8.1 model

the root task budget is the tree budget. every spawn allocates
a sub-budget from the parent's remainder; consumption anywhere
in the tree charges the tree. dimensions as slice 1: model
steps, tool calls, wall secs, estimated cost usd, input/output
tokens where capped.

- allocation at spawn: requested budget validated against
  parent remainder = parent allocation − parent consumed −
  sum(active sibling allocations) − parent reserve. default
  reserve: parent keeps 25% of its remainder unallocated unless
  the spawn explicitly requests `use_reserve: true` (recorded).
- a child allocation is a hard cap for that subtree: the child's
  own spawns subdivide from it by the same rule.
- unused allocation returns to the parent when the child task
  reaches a terminal state; consumed amounts stay charged.
  return is an event (`budget.released`) with amounts.
- resume of a child does not mint fresh budget (default 4,
  tree-wide): allocation persists, consumption persists. a
  parent may top up a non-terminal child from its remainder
  (`message_child` does not do this; a `budget_topup` field on
  wait/message or a sixth tool — §16 open question, default:
  field on `wait_children` result handling is too implicit;
  default is a separate `topup_child` tool, same attenuation
  checks).

### 8.2 durability

`budget_reservations` rows: id, root_task_id, task_id,
parent_task_id, allocated_json, consumed_json, status
(active/released), created/updated. consumption updates ride
the existing checkpoint persistence; allocation/release are
transactions with events. a crash between child consumption and
parent accounting cannot double-spend: consumption is charged
in the child's own checkpoint transaction, and tree totals are
computed from reservation rows, not cached counters.

exhaustion behavior: child hitting its allocation →
`needs_attention` with reason `budget_exhausted`, resumable
after topup. tree root exhaustion → all active runs in the tree
park `needs_attention` at next step boundary; nothing is
killed mid-tool-call. unknown-cost routing still requires
explicit `allow_unknown_cost` per task, inherited stricter.

### 8.3 wall clock

tree wall cap = root `max_wall_secs` from root creation,
excluding approval-park and waiting-children park time at every
level (park accounting already exists per run; slice 2 sums it
per tree). a child cannot outlive the tree wall cap even if its
own allocation has wall left.

## 9. grants, approvals, scheduler, cancellation

### 9.1 grant attenuation

- a child's effective grants = grants minted for the child by
  user approval + attenuated inheritance: at spawn the parent
  may pass grant scopes it currently holds; each must satisfy
  `is_subset_of` against a live parent grant or the parent's
  own covered scope, expiry no later than the parent grant's.
  checked at spawn, recorded as child grants with provenance
  `inherited_from_grant_id`, revocable independently, and
  automatically void when the source grant is revoked/expires
  (recheck per covered call, same as checkout grants).
- checkout grants: a worktree child does not inherit the
  parent's existing-checkout grant — its worktree is its own
  workspace and benign in-worktree calls follow normal worktree
  policy. an `existing`-mode child may be covered by the same
  checkout grant only if the grant's path is that checkout and
  spawn records the reliance; revoke then cards the child
  mid-run exactly like the parent.
- destructive/external/secret/unknown/keep-alive/process-kill
  are never grant-covered for children either. no inheritance
  shape widens that.
- the parent agent cannot mint, widen, or approve grants. spawn
  `grants` requests that fail attenuation fail the spawn with a
  named error; they do not silently drop.

### 9.2 approvals bubble to the user

every approval in the tree parks its run and surfaces on the
same user surfaces as slice 1 (api, cli, web card), labeled with
tree path (root title → … → child title, depth, role). the
parent is notified via event and `wait_children` partial status
(`waiting_approval`), but has no decide path: no tool, no api
shape, and store-level `decided_by` provenance refuses
agent-surface decisions for descendant approvals. approval
timeout/expiry behavior unchanged. a tree with many children
can card many approvals; §9.3 fairness does not suppress cards,
but the tree query groups pending approvals by root so a view
can batch-present them.

### 9.3 scheduler fairness

existing caps stay: global `max_concurrent_runs`, per-repo
writing bucket, approval re-entry admission with bucket-aware
priority. slice 2 adds:

- `waiting_children` park: parent releases global + bucket
  slots while waiting, re-enters through `try_admit_run` like
  approval re-entry. this is the parked-executor bound the spot
  review named: parked parents are rows, not held permits or
  blocked executor tasks. executor implementation must park by
  state transition + checkpoint, not by awaiting in-process.
- per-tree share: `max_concurrent_runs_per_tree` default =
  global cap (no extra limit) but configurable; when set, claim
  skips tree-capped candidates without head-of-line blocking
  unrelated trees (same bucket-aware claim pattern).
- priority: child priority defaults to parent priority;
  spawn may lower, never raise above root priority. aging
  unchanged.
- existing-mode writer serialization (§7.3) is a claim-time
  bucket keyed by canonical checkout path.

deadlock rule: a parent waiting on children while holding the
last global slot is impossible by construction (park releases
the slot). a tree whose children all wait on approvals holds
zero slots. claim order guarantees admissible approved/waiting
re-entries reserve ahead of fresh claims, as slice 1.

### 9.4 cancellation cascade

- cancelling a task cancels its active run and every
  non-terminal descendant, depth-first, each with reason
  `ancestor_cancelled` + cancelling task id. pending approvals
  in the subtree are voided atomically with cancel (slice-1
  atomic cancel, extended per task in one tree transaction
  where feasible, else ordered transactions with events; a
  crash mid-cascade leaves resumable cancel state, recovery
  completes it — §10.3).
- cancelling a child does not cancel the parent or siblings.
- operator cancel of root = whole tree. web-turn cancel maps to
  root cancel.
- cancelled children's worktrees/diffs are preserved for
  inspection; cleanup stays explicit and guarded.

## 10. routing, failure, resume

### 10.1 capability tier by role

role defaults (overridable per spawn, attenuation-bound):

- `implement`: minimum_tier standard.
- `review` / `research`: standard; `research` may go weak only
  if parent explicitly sets it.
- `test` / `mechanical`: weak allowed.
- no role: inherit parent's minimum_tier.

attenuation: child minimum_tier ≥ parent minimum_tier unless
role default is lower and parent explicitly approves the lower
tier in the spawn call (recorded). allowed_entries intersect
with parent's; denied_entries union. requested_model pin is
per-child and does not inherit. provider diversity is not
forced: the router's concurrency/health/quota machinery spreads
load; a spawn may request `prefer_distinct_entry: true`, which
adds a soft ranking penalty for entries already running
siblings — best-effort, never a hard constraint that starves
the child.

### 10.2 failure semantics

- child `failed` / `failed_verification` / `needs_attention` is
  a handoff result, not a parent failure. parent decides:
  retry (spawn again or resume), integrate partial diff, or
  abandon. the kernel does not auto-retry children.
- parent terminal states gain a gate (§11.2): a parent cannot
  reach `succeeded_*` with non-terminal descendants unless it
  explicitly abandons them (cancel cascade with reason
  `parent_completed_abandon`, recorded) — no orphaned running
  children under a finished root.
- required-process gating is per task as slice 1, plus tree
  rule: a child's unwaived failed required process blocks the
  child's `succeeded_*`, and blocks parent integration of that
  child's diff as verified; waive remains user-only.

### 10.3 interrupted_unknown children

boot recovery extends per task: previous-boot active runs in
the whole tree → `interrupted`, unresolved tool calls/processes
→ `interrupted_unknown`, never auto-replayed, at every depth.
a parent that was `waiting_children` at crash recovers to
`waiting_children` with children states reconciled; its next
wait returns current truth. resume is per task (operator or
parent via a `resume_child` tool — default: parent may resume
its own interrupted/needs_attention children, recorded; terminal
-verified force-resume stays operator-only). a resumed child is
a new run of the same child task; budget allocation and grants
persist; worktree reuse verified as slice 1.

## 11. merge/review queue and verification

### 11.1 integration, not merge

- each writing child finishes with diff artifacts (patch +
  file list + secret-exclusion record) exactly as slice 1,
  referenced from its handoff.
- the review queue is a query, not a new state machine: children
  of a task in terminal states with unintegrated diffs.
  `integration_status` per child: `pending`, `integrated`,
  `rejected`, `superseded`, set by parent tool
  `mark_integrated {child_task_id, status, note?}` or operator
  api/cli. setting it is an event; it does not move code.
- integration itself is parent work: parent reads child diff
  artifact, applies changes in its own worktree with normal
  tools (patch/write), runs its own verification. the kernel
  provides `apply_child_diff` as a convenience tool only if it
  can do so as a recorded, approval-consistent patch operation
  in the parent worktree with conflict reporting — default:
  not in slice 2; parent applies manually so conflicts are
  agent-visible, not kernel-swallowed (§16).
- no auto-merge, no auto-commit, branches preserved until
  explicit cleanup. child branch cleanup refuses while
  integration_status is `pending` unless forced by operator.

### 11.2 verification gates

- child verification: declared at spawn or task creation,
  executed in child worktree, repair loops per global config,
  outcomes as slice 1 (`succeeded_verified` /
  `succeeded_unverified` / `failed_verification`).
- parent gate: parent `succeeded_verified` requires its own
  declared verification to pass after integration, and every
  integrated child to have been `succeeded_verified` or
  explicitly accepted-unverified by parent with recorded note.
  a parent integrating a `failed_verification` diff must record
  `accept_unverified: true` with reason; the event is visible
  to the user and views.
- agent-proposed verification remains recorded-not-replacing
  at every depth (default 6).

## 12. handoff artifact, events, api/cli

### 12.1 result handoff

on child terminal state the kernel writes a handoff artifact
(json, redacted, content-addressed) and a `child.handoff`
event. parent receives it via `wait_children` (summary inline,
full artifact by id). format:

```json
{
  "schema_version": 1,
  "child_task_id": "…", "child_run_id": "…",
  "parent_task_id": "…", "root_task_id": "…",
  "depth": 1, "role": "implement", "title": "…",
  "status": "succeeded_verified",
  "summary": "agent-written, bounded, redacted",
  "diff_artifacts": ["artifact_id…"],
  "files_changed": ["path…"],
  "verification": [{"name": "…", "status": "passed"}],
  "budget": {"allocated": {}, "consumed": {}, "released": {}},
  "routing": {"entries_used": ["gemini-2"], "models": ["…"]},
  "approvals": {"requested": 1, "granted": 1, "denied": 0},
  "integration_status": "pending",
  "errors": ["named, redacted"],
  "next_suggested": "optional agent text, not instructions to kernel"
}
```

summary is agent-written via a `finish` tool argument or final
message extraction; kernel bounds and redacts it, never trusts
it for state. status/budget/verification fields are
kernel-computed.

### 12.2 event vocabulary

new events, all with root/parent/depth in payload:
`child.spawned`, `child.spawn_rejected` (cap/attenuation/budget,
named reason), `child.message_queued`, `child.wait_started`,
`child.wait_finished`, `child.handoff`, `child.cancelled`
(cascade reason), `child.integration_marked`,
`budget.allocated`, `budget.released`, `budget.topped_up`,
`budget.exhausted`, `grant.inherited`, `grant.inheritance_void`.
existing task/run/approval/process events gain
`root_task_id`/`depth` in payload (additive, schema_version
bump where payload shape changes).

### 12.3 api + cli

- `GET /api/tasks/{id}/tree`: nested tree with per-node status,
  role, depth, budget allocated/consumed, pending approvals,
  integration status, handoff ids. paginated/flattenable
  (`?flat=true&after_seq=`), auth as existing kernel api.
- `GET /api/tasks/{id}/children`, `GET /api/roots` (roots with
  tree aggregates: node counts by status, pending approvals,
  budget totals).
- operator mutations stay root/task-scoped existing shapes:
  cancel (cascades), resume (per task), decide approval, waive,
  cleanup, mark integration
  (`POST /api/tasks/{id}/integration`).
- cli: `harness task tree <id> [--flat] [--watch]`,
  `harness task children <id>`, `harness roots list`,
  `harness task integrate <child_id> --status …`.
  `--direct` read-only tree inspection works lock-free.
- sse: existing `/api/events/stream` carries tree events;
  `?root_task_id=` filter added. reconnect with `after_seq`
  unchanged.

### 12.4 representation substrate guarantee

a view needs, and slice 2 guarantees: stable node identity
(task id), parent pointer, depth, role, status transitions as
events, pending approval linkage to node, budget
allocated/consumed, workspace/branch, provider/model per run,
handoff + integration state, and a snapshot query (`tree`)
consistent with the event stream at a named seq. terminal view
= indented tree + status; cubicles = one desk per non-terminal
node, room per root, approval = raised hand. both are renderings
of the same rows; neither is built here.

## 13. prerequisites and deferred blockers

- **store type split (prerequisite, first step).** replace
  convention with types: `OwnerStore` (full mutators, daemon
  only), `ReadOnlyStore` (queries only, the only handle any
  child-adjacent code may hold), executor/tool code compiles
  against the narrowest handle it needs. `Kernel::store()`
  full-authority clone is removed or renamed behind owner type.
  tests: child tool handlers cannot name a mutator.
- **parked-executor bound (prerequisite).** waiting parents and
  approval-parked runs hold no executor task beyond a bounded
  pool of waiters; park is state + checkpoint. load test: 64
  parked nodes, executor threads/tasks bounded, claim latency
  for fresh work unaffected.
- **session import: still deferred.** children seed from briefs,
  not imported sessions; import remains a local-only operator
  channel problem (kernel.md M13), unchanged by slice 2. a
  child brief may reference an exported session artifact as
  context attachment, content-snapshotted and redacted.
- **MCP: still none in kernel.** children inherit that. grant-
  named MCP spawn (user-approved server, allowlisted env,
  outside-workspace cwd, per-tree grant) is a later slice;
  slice 2 must not add a spawn path that bypasses it.
- **recursion/self-spawn guard.** depth + fanout + tree caps
  (§5.2), budget subdivision (§8), and child_policy (§6.4) are
  the guard. additionally: a task whose brief/prompt is
  byte-identical to an ancestor's brief is rejected at spawn
  (`spawn_rejected: recursive_brief`) unless parent sets
  `allow_recursive_brief: true` recorded — cheap tripwire
  against copy-paste infinite regress, not a semantic check.

## 14. migration and deploy deltas

- schema v2 migration: additive columns + `budget_reservations`
  table + indexes; existing tasks become roots
  (`root_task_id = id`, depth 0). forward-only, checksum policy
  as default 7; older binary refuses newer db. backfill in one
  transaction; migration event recorded.
- config: new optional `[kernel]` keys `max_child_depth`,
  `max_fanout_per_run`, `max_children_per_task`,
  `max_tree_tasks`, `max_concurrent_runs_per_tree`; unknown/
  out-of-range = named startup error, same as existing keys.
  live providers.toml currently has no `[kernel]` section;
  defaults apply.
- deploy checklist deltas over slice 1: backup kernel db +
  ledger + unit + providers.toml; fresh-db not required
  (additive migration, backfill tested on a copy of live db
  shape); `TimeoutStopSec=30` unchanged; first start single
  instance; verify roots query shows pre-existing tasks as
  roots; run acceptance demo (§15) on box with scratch repo;
  rollback = slice-1 binary `c942e24` + db backup (never old
  binary on migrated db).
- web ui: turns remain roots with child_policy deny; ui must
  not break on tree events in sse (unknown event kinds ignored
  by ui, verified).

## 15. acceptance demo and test plan

### 15.1 acceptance demo (on box, real providers)

scratch git repo, root task: "add three modules with tests."
parent spawns three writing children in parallel, separate
worktrees, routing spread across at least two pool entries
(prefer_distinct_entry), each with declared verification.
one child triggers an approval card; user approves; grant
scope recorded. one child is made to fail verification;
parent resumes or respawns it to green. parent integrates
diffs, marks integration, runs root verification,
`succeeded_verified`. mid-tree, service is SIGTERMed with sse
attached and restarted: tree state, pending approval, budgets,
and handoffs survive; no child replays a tool call. evidence:
tree query before/after restart, event log ordered, ledger
rows per entry with task/run attribution, source checkout
untouched except parent integration worktree, final usage
delta equals demo calls.

### 15.2 test plan (deterministic, fake adapters)

- model/store: spawn transaction caps race (parallel spawns at
  cap), depth/fanout/tree limits, spawn idempotency replay,
  ancestry checks for message/cancel, recursive-brief tripwire.
- budget: allocation vs remainder/reserve, sibling contention,
  release on terminal, topup attenuation, exhaustion parks,
  crash between consumption and release, tree wall cap with
  parks excluded.
- grants: inheritance subset matrix (widen in each dimension
  rejected), source revoke voids inherited, checkout grant
  non-inheritance to worktree child, existing-mode reliance +
  revoke cards child, parent decide attempt refused at store.
- scheduler: waiting parent releases slots (children claim
  under global cap 1), per-tree share without head-of-line
  block, existing-writer serialization, approval-parked tree
  holds zero slots.
- lifecycle: cancel cascade incl. pending approvals voided,
  crash mid-cascade recovery completes it, interrupted_unknown
  child + parent wait truth, resume child budget/grants persist,
  parent completion gate with live descendants, abandon path.
- handoff/events: handoff schema + redaction, tree query
  snapshot vs event replay equivalence, sse root filter.
- policy: read-only child write denied, child_policy deny/
  approve_each inheritance stricter-only, web root deny default.
- migration: v1 db copy → v2 backfill roots, old binary refusal.
- store split: compile-level — child tool code has no mutator
  handle; read-only store rejects writes at type level.

## 16. open questions for oz (defaults chosen)

1. depth/fanout/tree caps 3 / 8 / 32 / 64 — default as §5.2.
2. parent budget reserve 25% — default yes; spawn may spend it
   explicitly.
3. `topup_child` as sixth tool vs field on message — default
   sixth tool, explicit and recorded.
4. `apply_child_diff` convenience tool — default no; parent
   integrates manually in slice 2.
5. parent may resume own interrupted children — default yes;
   force-resume terminal-verified stays operator-only.
6. web-turn roots child_policy deny until ui renders trees —
   default deny.
7. role tier defaults (§10.1), incl. research weak only on
   explicit parent say — default as written.
8. existing-mode children allowed at all — default yes but
   serialized + carded/granted; could be deny outright.
9. approval batching for large trees (one card per root with
   per-child decisions) — default per-approval cards grouped in
   tree query; batch card is representation-slice work.
10. child summary authorship (finish tool vs final message) —
    default finish-tool argument, bounded, kernel fields win.

## 17. implementation sequence

1. store type split + parked-executor bound (§13).
2. schema v2 + tree columns + migration + tree query read path.
3. budget reservations + allocation/release/topup.
4. spawn/wait/message/cancel/list tools + brief artifacts +
   child_policy.
5. grant inheritance + approval bubbling labels + decide
   refusal for agent surface.
6. scheduler: waiting_children park, per-tree share,
   existing-writer bucket.
7. handoff artifact + integration marking + parent gate.
8. api/cli tree surface + sse root filter.
9. acceptance demo on box + deploy checklist (§14).

each step lands with tests; review gates as slice 1: independent
review before deploy, fix verified defects under oz's standing
rule, spot re-review on residuals, deploy only on oz's go.

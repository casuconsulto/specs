# 343-harness slice 0 + slice 1 — concurrent inference supply and durable dev-run kernel

status: spec v0, 2026-12-19  
baseline checked: `~/workspace/343-harness`, branch `harness-accounting-finish`, commit `30be5be`  
source audit: `dev-orchestration-gap-audit-2026-12-19.md`

## 0. decision summary

build two slices, in this order:

1. **slice 0 — concurrent inference supply.** turn `PoolRouter` from a mutable object guarded by one global mutex into a cloneable `RouterService` that can run many provider calls at once, distribute work across entries and keys, reserve quota, fail over, cancel, and explain every attempt.
2. **slice 1 — durable dev-run kernel.** add a sqlite-backed task/run/event/approval/artifact/process store, isolated git worktrees for writing runs, a portable streaming process runtime, restart recovery, and verification evidence.

these slices do not yet build child-agent spawning or generated representations. they build the state and command substrate those later slices require.

the target is not “343-harness, but with more keys.” the target is:

> several independent dev runs can work at the same time through whichever legitimately available providers, accounts, keys, quotas, or local models are usable; if the harness restarts, the work, evidence, approvals, and next action are still there.

## 1. purpose

343-harness should become an always-usable development harness that can grow over time. multi-agent orchestration, agent-authored tools and skills, and agent-authored representations all depend on two lower layers being true:

- inference is a concurrent supply service, not a single-file queue.
- dev work is durable state, not a chat transcript plus whatever files happen to be in a checkout.

slice 0 makes model access parallel and quota-aware. slice 1 makes dev execution durable, isolated, observable, and resumable.

## 2. scope

### in scope

- concurrent provider calls through the existing provider adapters.
- per-request routing constraints and per-run provider/model pins.
- per-entry and per-key concurrency limits.
- quota reservations and settlement.
- deterministic candidate ranking with attempt-level explanations.
- cancellation and deadlines for inference calls.
- durable tasks, runs, events, approvals, grants, tool calls, artifacts, processes, and verification results.
- multiple independent runs executing concurrently under a scheduler.
- one git worktree and branch per writing run by default.
- portable shell/process execution on linux and Windows.
- streaming process output, background processes, polling, stdin, timeout, and process-tree kill.
- restart reconciliation for runs, approvals, tool calls, and processes.
- http api and cli surfaces for creating, inspecting, cancelling, resuming, and approving runs.
- compatibility for existing `/v1/chat/completions`, `/v1/models`, usage, quota, session, cli, tui, and web entry points.

### out of scope

- child-agent spawning, task dependency graphs, and parent/child handoff policy. the schema reserves `parent_run_id`, but slice 1 does not expose a spawn tool.
- generated representations, including the 2d overhead office view. slice 1 exposes the snapshot/event/command contract a representation will consume.
- agent-authored tool, skill, or view promotion.
- automatic merge. slice 1 produces diffs and verification evidence; merge remains a later explicit action.
- automatic commit by default. a run may leave a dirty worktree and a patch artifact.
- browser automation, connectors, memory retrieval, scheduling, and notifications.
- token-by-token provider streaming. existing chat-completion streaming compatibility may remain synthetic after a complete response.
- distributed execution across machines. one harness process owns one kernel store in slice 1.
- evading provider limits. rotation is across providers, accounts, keys, and local models oz is entitled to use, within their terms and configured caps.

## 3. baseline facts

at the checked baseline:

- `crates/router` contains provider adapters, model negotiation, capability routing, local-first routing, failover, cooldowns, quota checks, and sqlite usage accounting.
- `crates/harness-cli/src/server.rs` stores `Arc<Mutex<PoolRouter>>`.
- a web agent turn holds the router lock for the whole turn. a stateless chat completion holds it for the whole provider call. concurrent work therefore serializes.
- `PoolRouter::complete` and `chat_completion` take `&mut self`, mutate the canonical session, and may compact it in place.
- `ModelNegotiator` caches are behind `&mut self`, so model discovery and liveness checks also serialize.
- router health state is a json file rewritten on success and failure. concurrent writers would race.
- the usage ledger is already sqlite-backed and internally mutex-guarded, but it is not cloneable and does not link records to tasks or runs.
- sessions persist as json under `<workspace>/.harness/sessions`. live turn events, pending approvals, and process state are memory-only.
- the agent loop has nine built-in tools and stdio mcp discovery, but tool calls execute sequentially and the loop has a fixed 25-iteration ceiling.
- `run_shell` is Windows-shaped, reads output after process exit, and has no background-process model.
- skills are discovered but not loaded into context or exposed for selection. fixing that belongs to slice 2, not this spec, except that slice 1 must not make the situation worse.

## 4. architecture

```text
cli / tui / web / future representations
                  |
                  v
          harness http api + cli client
                  |
        +---------+----------+
        |                    |
        v                    v
  kernel scheduler      RouterService
  task/run executor     concurrent inference
        |                    |
        +---------+----------+
                  |
     +------------+-------------+
     |            |             |
     v            v             v
 tool runtime  worktrees    provider adapters
 processes     artifacts    entries / keys / local models
     |            |
     +------+-----+
            |
            v
   kernel.sqlite3 + artifact files
   ledger.sqlite3 + provider health
```

### crate layout

- `crates/router`
  - owns `RouterService`, routing constraints, attempt records, provider adapters, model negotiation, health, quota reservations, and usage accounting.
  - must not depend on the kernel crate.
- `crates/kernel` (new)
  - owns the durable store, task/run model, scheduler, executor, approvals, artifacts, worktrees, process manager, verification, and recovery.
  - depends on `router`, `tools`, and `agy-session`.
- `crates/tools`
  - owns tool definitions and built-in tool implementations.
  - tool execution receives an explicit `ToolContext` instead of only a workspace path.
- `crates/harness-cli`
  - owns process startup, http routes, cli commands, tui/web compatibility, and wiring.
  - contains no second copy of kernel state.
- `crates/agy-session`
  - remains the canonical message/session format and import layer.
  - session json becomes a checkpoint artifact, not the source of truth for a run.

### state home

resolve the harness state home in this order:

1. `HARNESS_HOME` environment variable.
2. platform data directory plus `harness`:
   - linux: `$XDG_DATA_HOME/harness` or `~/.local/share/harness`.
   - Windows: `%LOCALAPPDATA%\harness`.
   - macOS: `~/Library/Application Support/harness`.
3. `./.harness` only when no home/data directory can be resolved.

layout:

```text
$HARNESS_HOME/
  kernel.sqlite3
  ledger.sqlite3
  artifacts/
    sha256/<first-two>/<full-hash>
  worktrees/
    <repo-key>/<run-id>/
  logs/
  state.json.migrated-<timestamp>   # only after one-time health import
```

existing config remains where it is. existing ledger and health locations are migrated or read compatibly as described in section 11; slice 0 must not silently abandon accounting history.

## 5. shared invariants

1. **no global lock across network, tool, process, or approval waits.** locks protect short state transitions only.
2. **every externally visible transition is an event.** task, run, inference attempt, tool call, approval, process, artifact, verification, and recovery transitions append events.
3. **state change and event append are one sqlite transaction.** a representation must never see state without its event, or an event describing state that did not commit.
4. **events are append-only.** corrections are new events. payloads carry `schema_version`.
5. **commands are idempotent where retry is plausible.** create, cancel, resume, approval decision, and process kill accept idempotency keys.
6. **secrets never enter events, artifacts, prompts, or api responses.** key aliases are visible; key values are not.
7. **a writing run has one workspace owner.** no two writing runs share a worktree.
8. **unknown is a real state.** after a crash, a tool call or process whose outcome cannot be proven is `interrupted_unknown`, not success, failure, or silently retried.
9. **completion is evidence-bearing.** `succeeded_verified`, `succeeded_unverified`, `failed`, `failed_verification`, `cancelled`, and `needs_attention` are distinct.
10. **representations are clients.** no view owns task state or invents a private command path.

## 6. slice 0 — concurrent inference supply

### 6.1 public router types

replace the mutable-router call shape with a cloneable service:

```rust
#[derive(Clone)]
pub struct RouterService { /* Arc<RouterInner> */ }

pub struct InferenceRequest {
    pub request_id: String,
    pub task_id: Option<String>,
    pub run_id: Option<String>,
    pub client_name: String,
    pub user_name: String,
    pub system_prompt: String,
    pub messages: Vec<CanonicalMessage>,
    pub tools: Vec<ToolDefinition>,
    pub constraints: RoutingConstraints,
    pub deadline: Option<DateTime<Utc>>,
    pub cancel: CancelToken,
}

pub struct RoutingConstraints {
    pub requested_model: Option<String>,
    pub pinned_entry: Option<String>,
    pub pinned_model: Option<String>,
    pub allowed_entries: Vec<String>,
    pub denied_entries: Vec<String>,
    pub minimum_tier: CapabilityTier,
    pub requires_tools: bool,
    pub requires_vision: bool,
    pub minimum_context_tokens: Option<usize>,
    pub reserved_output_tokens: usize,
    pub max_estimated_cost_usd: Option<f64>,
    pub allow_unknown_cost: bool,
    pub local_first: Option<bool>,
    pub priority: InferencePriority,
    pub max_attempts: usize,
}

pub enum CapabilityTier {
    Weak,
    Standard,
    Strong,
}

pub enum InferencePriority {
    Interactive,
    Dev,
    Background,
}
```

`InferenceRequest` owns its messages. routing never mutates a caller’s canonical session. compaction, when needed, produces a derived message list for that attempt and returns a compaction record the caller may persist as an event.

the result is:

```rust
pub struct RoutedCompletion {
    pub request_id: String,
    pub response: CompletionResponse,
    pub provider_entry: String,
    pub model: String,
    pub served_model: Option<String>,
    pub key_alias: String,
    pub prompt_tokens: u64,
    pub completion_tokens: u64,
    pub estimated_cost_usd: Option<f64>,
    pub attempts: Vec<InferenceAttempt>,
    pub compaction: Option<CompactionRecord>,
}

pub struct InferenceAttempt {
    pub attempt_index: usize,
    pub provider_entry: String,
    pub model: Option<String>,
    pub key_alias: Option<String>,
    pub started_at: DateTime<Utc>,
    pub finished_at: Option<DateTime<Utc>>,
    pub outcome: AttemptOutcome,
    pub detail: Option<String>,
    pub prompt_tokens: Option<u64>,
    pub completion_tokens: Option<u64>,
    pub estimated_cost_usd: Option<f64>,
}
```

attempt outcomes include at least:

- `selected`
- `succeeded`
- `rate_limited`
- `quota_exhausted`
- `provider_unavailable`
- `timeout`
- `cancelled`
- `client_error`
- `capability_mismatch`
- `cost_rejected`
- `concurrency_busy`
- `model_negotiation_failed`

### 6.2 interior state and locking

`RouterInner` contains:

- immutable `RouterConfig` snapshot.
- shared `reqwest::Client`.
- adapter registry keyed by protocol.
- `ModelNegotiator` with interior locks and per-entry singleflight.
- provider/key health store.
- cloneable usage `Ledger`.
- reservation manager.
- global, per-entry, and per-key semaphores.
- in-flight counters and last-selected timestamps for load balancing.
- optional openrouter quota cache with its own short lock.

rules:

- config reload, if added later, swaps an `Arc<RouterConfig>`; in-flight attempts keep the snapshot they started with.
- health reads use a read lock or sqlite query; health writes are short transactions.
- model-cache reads do not block provider calls.
- ledger writes remain short sqlite transactions.
- no lock is held while awaiting a provider, model list, liveness probe, compaction model, semaphore, or cancellation.
- `PoolRouter` may remain as a deprecated compatibility wrapper during migration, but server, cli, tui, and engine must use `RouterService` directly before slice 0 is done.

### 6.3 adapter injection

provider adapters are registered by protocol:

```rust
pub trait ProviderAdapter: Send + Sync {
    fn protocol(&self) -> &str;
    async fn complete(
        &self,
        client: &Client,
        entry: &PoolEntry,
        api_key: Option<&str>,
        request: &ProviderRequest<'_>,
    ) -> Result<CompletionResponse, ProviderError>;
}
```

production registers the existing OpenAI-compatible, Anthropic, Gemini, and Ollama adapters. tests register fake adapters with deterministic delay, barriers, rate-limit responses, malformed responses, and cancellation observation.

unknown protocols are a config error at startup or first use with a named entry and protocol. they do not silently fall through to the OpenAI adapter unless config explicitly says `protocol = "openai"`.

### 6.4 capability tiers and model metadata

add optional config:

```toml
[[pool]]
name = "example"
protocol = "openai"
base_url = "https://example.invalid/v1"
capability_tier = "standard"
max_concurrent = 4
max_concurrent_per_key = 2

[[pool.model_tiers]]
prefix = "example-strong-"
tier = "strong"
```

defaults:

- ollama entries: `weak`, unless configured otherwise.
- cloud entries: `standard`, unless configured otherwise.
- model-tier prefix rules override the entry tier.
- an explicitly requested or pinned model bypasses the minimum-tier filter, but the attempt record says `tier_bypassed = true`.
- unknown pricing is not treated as free. when `max_estimated_cost_usd` is set and pricing is unknown, the candidate is ineligible unless `allow_unknown_cost = true` or the entry is local/free.

candidate eligibility checks, in order:

1. entry is configured and not denied; allowed-list and pin constraints pass.
2. entry is not paused, exhausted, or in cooldown.
3. a model can be resolved.
4. model tier meets `minimum_tier`, unless explicitly bypassed.
5. tool and vision requirements pass.
6. context window fits estimated input plus reserved output, or derived compaction can make it fit without dropping the latest user instruction, system rules, or unresolved tool results.
7. estimated cost fits the request cap.
8. quota reservation can be made.
9. entry and key concurrency permits can be acquired, or the request can wait within its deadline.

ranking among eligible candidates is deterministic:

1. explicit pin first.
2. local-first or cloud-first tier according to resolved routing policy.
3. lowest sufficient capability tier.
4. configured entry priority.
5. lower estimated cost.
6. fewer in-flight calls on the entry.
7. fewer in-flight calls on the key.
8. least recently selected key.
9. entry name, then key alias, as stable tie-breakers.

the router returns the attempts it made and the reason each earlier candidate was skipped when that information is available. “all providers exhausted” without a per-entry reason is not an acceptable final error for dev runs.

### 6.5 concurrency and fairness

default limits, all configurable:

```toml
[routing.concurrency]
global = 16
per_entry = 4
per_key = 2
queue_timeout_secs = 120
```

semantics:

- a request first enters a priority queue: `interactive`, then `dev`, then `background`.
- waiting requests age upward so background work cannot starve forever; after 60 seconds a background request is treated as dev for queue order, and after 180 seconds as interactive, unless its deadline expires first.
- candidate selection tries entry/key permits without blocking on the first busy candidate. if another eligible entry or key is free, use it.
- if every eligible candidate is busy, wait for a permit release, cooldown expiry, cancellation, or deadline, whichever comes first.
- local ollama entries default to `max_concurrent = 1` unless configured otherwise, because one local gpu/cpu queue is usually the real bottleneck.
- concurrency limits are safety rails, not a claim about provider limits. provider rate-limit responses still cool down the key/entry.

### 6.6 quota reservations

before a provider call, reserve:

- one request.
- estimated input tokens.
- reserved output tokens.
- estimated cost when pricing is known.

reservation accounting includes:

- ledger usage for the current day/month.
- configured daily/monthly caps.
- pause and cooldown state.
- other active reservations for the same provider.
- the run/task budget supplied by the kernel, when present.

on success, settle with provider-reported tokens when available; otherwise settle with the estimate and mark pricing/accounting as estimated. on a definite pre-send failure, release the reservation. on timeout or cancellation after send, record an `unknown_consumption` ledger attempt with the estimate, because the provider may have consumed quota even though no response arrived.

reservations are in-memory. if the harness dies, reservations die with it; ledger rows for completed and unknown-consumption attempts remain.

### 6.7 health and cooldown persistence

move provider/key health from rewritten json into sqlite tables in the ledger database:

```sql
provider_health(
  provider_entry text primary key,
  cooldown_until_unix integer,
  consecutive_failures integer not null default 0,
  last_error text,
  last_status integer,
  updated_at_ms integer not null
)

key_health(
  provider_entry text not null,
  key_alias text not null,
  cooldown_until_unix integer,
  consecutive_failures integer not null default 0,
  last_error text,
  last_status integer,
  updated_at_ms integer not null,
  primary key (provider_entry, key_alias)
)
```

on first slice-0 startup, import existing `state.json` health if present, then rename it to `state.json.migrated-<timestamp>`. do not delete it. if import fails, log the path and error, start with empty health, and leave the file untouched.

usage ledger rows gain nullable `request_id`, `task_id`, and `run_id` columns through an idempotent migration. existing rows keep nulls.

### 6.8 model negotiation

`ModelNegotiator` becomes `&self` with interior state:

- cache reads use `RwLock`.
- refresh for one entry is singleflight: concurrent callers share one fetch.
- different entries refresh in parallel.
- fresh cache is used without network.
- stale cache may be used when refresh fails, up to one hour, with the attempt detail naming stale model metadata.
- empty or failed fetches are not cached as authoritative emptiness.
- ollama liveness is cached per normalized base url with the existing up/down ttls.
- `/v1/models` does not block inference calls, and inference calls do not block `/v1/models`, except for the short cache lock.

### 6.9 cancellation, deadlines, and failover

- every inference request has a cancellation token and optional deadline.
- cancelling a run cancels its in-flight inference request.
- provider http calls race against cancellation and deadline. dropping the future must abort the request rather than merely stop waiting in the caller.
- failover happens for rate limit, quota, provider unavailable, timeout before response, model negotiation failure, and capability rejection that another candidate may satisfy.
- fatal client errors do not fail over blindly. the existing image-rejection exception remains: if an image-bearing request is rejected as incapable, try another vision-capable candidate.
- `max_attempts` bounds total provider attempts. default: 12. a pinned entry/model request defaults to 3 attempts across its keys unless the caller sets otherwise.
- backoff between attempts is short and bounded; cooldown state, not sleep, is the main mechanism.
- when all candidates fail, return a structured error containing every attempt and skip reason.

### 6.10 slice 0 compatibility

- `POST /v1/chat/completions` keeps its response shape, including served-model echo.
- request headers for caller identity and local-first override keep working.
- `/v1/models`, `/usage`, `/quota`, and `/quota/action` keep working while inference calls are in flight.
- provider pinning becomes per-request/per-run. the old global pin endpoint may remain for compatibility, but it must not change routing for unrelated in-flight or future dev runs. if retained, it sets a default for stateless chat only and says so in its response.
- cli/tui provider selection becomes a routing constraint on that session/run, not mutation of shared router state.

## 7. slice 1 — durable dev-run kernel

### 7.1 concepts

- **task:** the requested unit of work. it has a prompt, workspace target, routing constraints, budgets, verification requirements, and desired outcome.
- **run:** one execution attempt of a task. a task may have several runs through retry or resume.
- **session checkpoint:** the canonical messages and plan state needed to continue a run.
- **event:** an append-only fact about a task, run, tool call, approval, process, artifact, or verification.
- **artifact:** immutable content addressed by sha256, stored as a file, described by a database row.
- **approval:** a durable request for a human decision, with scope and expiry.
- **grant:** a scoped permission created by policy or approval.
- **process:** a managed operating-system process owned by a run.
- **verification:** a required or optional check whose command, output, and result are evidence.

slice 1 allows several independent tasks and runs. it does not allow an agent to spawn child runs. `parent_run_id` exists so slice 3 does not need a schema break.

### 7.2 store

`kernel.sqlite3` uses:

- wal journal mode.
- foreign keys on.
- busy timeout at least 5000 ms.
- synchronous full for kernel state.
- a `schema_migrations` table with version, applied timestamp, and checksum.
- short transactions. long file hashing, git commands, provider calls, and process waits happen outside transactions.

all ids are prefixed uuids:

- `task_<uuid>`
- `run_<uuid>`
- `evt_<uuid>` plus a global integer `seq`
- `tool_<uuid>`
- `approval_<uuid>`
- `grant_<uuid>`
- `artifact_<uuid>`
- `process_<uuid>`
- `verify_<uuid>`

timestamps are stored as unix milliseconds in utc. api responses use rfc3339 utc.

### 7.3 schema

the implementation may add columns, but it must preserve these entities and meanings.

```sql
tasks(
  id text primary key,
  idempotency_key text unique,
  title text,
  prompt text not null,
  status text not null,
  source_kind text not null,          -- cli | http | tui | web | import
  source_ref text,
  repo_path text,
  workspace_mode text not null,       -- worktree | read_only_shared | existing_checkout
  base_ref text,
  base_commit text,
  routing_json text not null,
  budget_json text not null,
  verification_json text not null,
  created_at_ms integer not null,
  updated_at_ms integer not null,
  completed_at_ms integer
)

runs(
  id text primary key,
  task_id text not null references tasks(id),
  parent_run_id text references runs(id),
  resumed_from_run_id text references runs(id),
  attempt_index integer not null,
  status text not null,
  priority integer not null default 0,
  worker_id text,
  boot_id text,
  lease_expires_at_ms integer,
  heartbeat_at_ms integer,
  session_id text,
  worktree_path text,
  branch_name text,
  base_commit text,
  head_commit text,
  routing_json text not null,
  budget_json text not null,
  usage_json text not null default '{}',
  result_summary text,
  failure_kind text,
  failure_detail text,
  created_at_ms integer not null,
  started_at_ms integer,
  finished_at_ms integer,
  unique(task_id, attempt_index)
)

events(
  seq integer primary key autoincrement,
  id text not null unique,
  task_id text references tasks(id),
  run_id text references runs(id),
  kind text not null,
  schema_version integer not null,
  actor_kind text not null,           -- human | agent | kernel | router | tool | process
  actor_id text,
  payload_json text not null,
  idempotency_key text unique,
  created_at_ms integer not null
)

run_checkpoints(
  run_id text primary key references runs(id),
  session_json text not null,
  session_sha256 text not null,
  last_event_seq integer not null,
  updated_at_ms integer not null
)

tool_calls(
  id text primary key,
  run_id text not null references runs(id),
  provider_tool_call_id text,
  tool_name text not null,
  arguments_json text not null,
  risk_class text not null,
  status text not null,
  idempotency_key text unique,
  approval_id text references approvals(id),
  result_json text,
  started_at_ms integer,
  finished_at_ms integer,
  created_at_ms integer not null
)

approvals(
  id text primary key,
  task_id text references tasks(id),
  run_id text references runs(id),
  tool_call_id text references tool_calls(id),
  kind text not null,
  summary text not null,
  detail_json text not null,
  requested_scope_json text not null,
  status text not null,               -- pending | approved | denied | expired | cancelled
  decided_by text,
  decided_scope_json text,
  decision_note text,
  expires_at_ms integer,
  created_at_ms integer not null,
  decided_at_ms integer
)

grants(
  id text primary key,
  task_id text references tasks(id),
  run_id text references runs(id),
  scope_json text not null,
  source text not null,               -- policy | approval | cli
  approval_id text references approvals(id),
  expires_at_ms integer,
  revoked_at_ms integer,
  created_at_ms integer not null
)

artifacts(
  id text primary key,
  task_id text references tasks(id),
  run_id text references runs(id),
  kind text not null,
  media_type text not null,
  sha256 text not null,
  byte_len integer not null,
  storage_path text not null,
  summary text,
  metadata_json text not null default '{}',
  created_at_ms integer not null
)

processes(
  id text primary key,
  run_id text not null references runs(id),
  tool_call_id text references tool_calls(id),
  purpose text not null,              -- tool | verification | background
  argv_json text,
  shell_kind text,
  command_text text,
  cwd text not null,
  pid integer,
  process_start_fingerprint text,
  boot_id text,
  status text not null,
  exit_code integer,
  stdout_artifact_id text references artifacts(id),
  stderr_artifact_id text references artifacts(id),
  required_for_completion integer not null default 0,
  keep_alive_after_run integer not null default 0,
  started_at_ms integer,
  finished_at_ms integer,
  created_at_ms integer not null
)

verifications(
  id text primary key,
  task_id text not null references tasks(id),
  run_id text not null references runs(id),
  name text not null,
  required integer not null default 1,
  status text not null,
  process_id text references processes(id),
  artifact_id text references artifacts(id),
  summary text,
  created_at_ms integer not null,
  finished_at_ms integer
)

commands(
  idempotency_key text primary key,
  command_kind text not null,
  target_id text,
  request_sha256 text not null,
  response_json text not null,
  created_at_ms integer not null
)
```

required indexes:

- `runs(status, priority desc, created_at_ms)`
- `runs(task_id, attempt_index)`
- `events(run_id, seq)`
- `events(task_id, seq)`
- `tool_calls(run_id, created_at_ms)`
- `approvals(status, expires_at_ms)`
- `artifacts(run_id, kind, created_at_ms)`
- `processes(run_id, status)`
- `verifications(run_id, status)`

artifact files are content-addressed. identical content may share one file, but each run gets its own artifact row and provenance.

### 7.4 task and run state machines

task statuses:

- `queued`
- `running`
- `waiting_approval`
- `needs_attention`
- `succeeded_verified`
- `succeeded_unverified`
- `failed`
- `failed_verification`
- `cancelled`

run statuses:

- `queued`
- `preparing`
- `running`
- `waiting_approval`
- `verifying`
- `succeeded_verified`
- `succeeded_unverified`
- `failed`
- `failed_verification`
- `cancelled`
- `interrupted`
- `needs_attention`

rules:

- a task status is derived from its latest non-superseded run, except that a queued retry makes the task `queued` again.
- terminal run statuses never transition back. resume creates a new run.
- `waiting_approval` is not failure and does not consume an inference permit.
- `interrupted` means the harness stopped while the run was active. it is resumable, not terminal success or failure.
- `needs_attention` means the kernel cannot safely decide the next step: unknown tool outcome, dirty worktree conflict, missing workspace, ambiguous process identity, or verification infrastructure failure.
- every transition appends an event with previous status, new status, actor, and reason.

### 7.5 scheduler and leases

config:

```toml
[kernel]
max_concurrent_runs = 4
max_concurrent_writing_runs_per_repo = 4
lease_secs = 30
heartbeat_secs = 5
approval_timeout_secs = 86400
```

scheduler behavior:

- claim queued runs in priority order, then creation order.
- claiming is a transaction that sets `worker_id`, `boot_id`, lease, heartbeat, status, and event.
- a run executor heartbeats while running, waiting on inference, waiting on a process, or waiting for approval.
- if a lease expires while the owning boot is still alive, mark the run `needs_attention` rather than starting a second executor for the same run.
- on boot, runs owned by a previous boot in `preparing`, `running`, or `verifying` become `interrupted`. runs in `waiting_approval` remain waiting if their approval is still pending and unexpired.
- queued runs remain queued.
- cancelling a queued run prevents claim. cancelling an active run signals its cancellation token, cancels in-flight inference, and kills owned processes unless a process has an explicit keep-alive grant.

### 7.6 worktrees

default writing mode is `worktree`.

preparation steps:

1. resolve the requested repo path to a canonical path.
2. verify it is inside a git work tree.
3. record the git common directory and derive `repo_key` from its canonical path hash.
4. resolve `base_ref` to a commit sha. default base ref is `HEAD` at task creation.
5. create branch `harness/<task-short>-<run-short>`.
6. create worktree at `$HARNESS_HOME/worktrees/<repo-key>/<run-id>`.
7. record branch, base commit, and worktree path before the agent starts.
8. load rules from the worktree, not from the source checkout, after preparation.

rules:

- never stash, reset, clean, or otherwise mutate the source checkout to make preparation succeed.
- a dirty source checkout does not block a worktree from a committed base. the event log records that uncommitted source changes were not included.
- if the task explicitly needs uncommitted source changes, use `existing_checkout` with approval, or fail preparation with a clear reason.
- `read_only_shared` runs may use the source checkout, but write tools and shell commands with write risk are denied by policy.
- `existing_checkout` writing runs require explicit approval or a cli flag. they are the exception, not the default.
- retry/resume reuses the same worktree and branch by default. a fresh attempt may request a new worktree from the same base or from the previous run’s head.
- cleanup never deletes a dirty worktree automatically. clean worktrees may be removed after retention expiry; branch deletion requires a separate explicit action.
- submodules and git lfs are detected and recorded. slice 1 does not promise to initialize them; if required files are missing, preparation fails honestly or the run is marked `needs_attention` with the missing piece named.

at run finish, capture:

- `git status --porcelain=v2` summary.
- changed, added, deleted, and untracked file lists.
- binary-safe patch artifact for tracked changes when size permits.
- head commit if the agent committed.
- diff stat.

untracked file contents are included in a patch artifact only when they are under the artifact size cap and do not match secret-like path rules. otherwise the artifact lists paths and sizes without content.

### 7.7 run executor

the executor owns one run at a time and performs this loop:

1. prepare workspace.
2. load or create session checkpoint.
3. append the user/task message if this is a fresh run.
4. assemble system prompt, rules, task statement, budget, workspace facts, and tool definitions.
5. call `RouterService` with run routing constraints and cancellation.
6. append assistant message and inference-attempt events.
7. if there are no tool calls, move to verification or finish.
8. for each tool call:
   - persist the proposed tool call before execution.
   - classify risk and evaluate policy/grants.
   - request approval when required.
   - execute with `ToolContext`.
   - persist structured result and artifacts.
   - append tool result to the session checkpoint.
9. repeat until the agent finishes, budget is exhausted, cancellation arrives, or a terminal error occurs.
10. run verification.
11. capture diff and final summary.
12. transition to a terminal or attention state.

budgets replace the fixed 25-iteration ceiling:

```json
{
  "max_model_steps": 100,
  "max_tool_calls": 300,
  "max_wall_secs": 7200,
  "max_estimated_cost_usd": 5.0,
  "max_input_tokens": null,
  "max_output_tokens": null
}
```

defaults may be lower for interactive cli runs. budget exhaustion is `needs_attention` with a resumable checkpoint, not a fake success and not an unrecoverable failure.

checkpoint after:

- task/user message append.
- assistant message append.
- tool proposal.
- approval request and decision.
- tool result.
- process spawn and exit.
- verification result.
- compaction.

independent read-only tool calls from one assistant message may execute in parallel up to a configured limit. writing tool calls execute in provider order. a tool call that depends on a previous result is never speculatively parallelized.

### 7.8 tool context and structured results

tools receive:

```rust
pub struct ToolContext {
    pub task_id: String,
    pub run_id: String,
    pub workspace_root: PathBuf,
    pub workspace_mode: WorkspaceMode,
    pub grants: Vec<GrantScope>,
    pub cancel: CancelToken,
    pub artifact_sink: ArtifactSink,
    pub process_manager: ProcessManager,
    pub event_sink: EventSink,
}
```

tool results are structured:

```rust
pub struct ToolExecutionResult {
    pub success: bool,
    pub summary: String,
    pub output: String,
    pub error_kind: Option<String>,
    pub exit_code: Option<i32>,
    pub changed_files: Vec<PathBuf>,
    pub artifacts: Vec<String>,
    pub truncated: bool,
    pub started_at: DateTime<Utc>,
    pub finished_at: DateTime<Utc>,
}
```

the model-visible output is bounded. full stdout/stderr, diffs, and large file contents go to artifacts, with the model receiving a summary, relevant excerpt, artifact id, and byte count.

path rules:

- relative paths resolve inside the run workspace.
- absolute paths outside the workspace require a grant for that path or parent.
- canonicalization must account for symlinks. a symlink inside the worktree pointing outside is outside.
- `.git` internals are not writable through file tools. git operations go through process execution with approval policy, or through kernel worktree operations.
- secret-like files are not read into model context by default. policy may allow named exceptions.

### 7.9 process runtime

add two model-visible tools:

- `run_process`: argv-first process execution.
- `process_control`: poll, read output, send stdin, wait, or kill a managed process.

keep `run_shell` as a compatibility tool, implemented through the same process manager.

`run_process` arguments:

```json
{
  "argv": ["cargo", "test"],
  "cwd": ".",
  "env": {"RUST_BACKTRACE": "1"},
  "timeout_secs": 600,
  "background": false,
  "required_for_completion": true
}
```

`run_shell` arguments:

```json
{
  "command": "cargo test",
  "shell": "auto",
  "cwd": ".",
  "timeout_secs": 600,
  "background": false
}
```

shell selection:

- `auto` on linux: `bash -lc`, falling back to `sh -lc`.
- `auto` on Windows: `pwsh -NoProfile -NonInteractive -Command`, then `powershell`, then `cmd /C`.
- explicit `bash`, `sh`, `pwsh`, `powershell`, or `cmd` must exist or the tool fails before spawn with the missing shell named.

process semantics:

- stdout and stderr are drained concurrently from spawn. output size cannot deadlock the child.
- output streams to artifact files. events carry bounded chunks or periodic byte-count updates, not unbounded text.
- foreground execution waits until exit, timeout, or cancellation.
- background execution returns a process id immediately.
- timeout and cancellation kill the process tree:
  - unix: process group kill, then force kill after a grace period.
  - Windows: job object when available; otherwise `taskkill /T /F` fallback with the limitation recorded.
- environment is allowlisted. by default the child receives path, home, temp, locale, and explicitly supplied variables. provider keys and harness tokens are not inherited.
- cwd must be inside the workspace unless a grant allows another directory.
- stdin is closed for foreground commands unless the tool call supplies input. background processes may receive input through `process_control`.
- exit code, signal, duration, stdout/stderr artifact ids, and truncation state are persisted.

restart reconciliation:

- record pid, boot id, command fingerprint, cwd, and process start fingerprint where the platform exposes it.
- on boot, a process from a previous boot is `interrupted_unknown` unless the kernel can prove identity and current state.
- never kill a pid after restart unless identity is proven. pid reuse must not turn recovery into killing an unrelated process.
- required background processes that become unknown move the run to `needs_attention` on resume until the agent or human inspects the workspace and decides how to proceed.

### 7.10 approvals and grants

risk classes:

- `read`: read files, list directories, search.
- `workspace_write`: write or patch inside the run worktree.
- `process`: run a process or shell command.
- `outside_workspace`: read/write/execute outside the run workspace.
- `network`: explicit network access through a tool that declares it. shell commands are treated as potentially network-capable.
- `external_side_effect`: send, publish, deploy, merge, delete, spend, or mutate an external system.
- `destructive`: delete data, rewrite history, kill unrelated processes, or remove worktrees/branches.

default policy:

- `read` inside workspace: allowed.
- `workspace_write` inside a worktree: allowed.
- `process` inside a worktree: allowed for ordinary dev commands, but the command, cwd, and output are recorded. commands matching destructive patterns require approval.
- `outside_workspace`, `external_side_effect`, and `destructive`: approval required.
- unknown tools, including mcp tools without declared risk: approval required. slice 1 does not fix mcp transport, but it must stop default-allowing unknown tools.
- `existing_checkout` writes: approval required unless the task was created with an explicit cli grant.

approval requests contain:

- plain-language summary.
- exact tool name and arguments, with secrets redacted.
- diff preview for file writes when available.
- requested scope.
- expiry.
- run/task identity.

decisions:

- approve once.
- approve with narrower scope.
- approve for this run.
- approve for this task.
- deny.
- deny with note.

“approve always for the session” is removed as a kernel concept. broad grants require explicit scope and expiry.

when approval is required:

1. persist tool call as `awaiting_approval`.
2. persist approval as `pending`.
3. transition run to `waiting_approval`.
4. append events.
5. park the executor without holding router, process, or database locks.
6. on decision, persist grant/denial, transition run back to `running`, and continue or return a denial tool result.
7. on expiry, return an approval-expired tool result and let the agent choose another path or finish as `needs_attention`.

approval decisions are idempotent. deciding an already-decided approval returns the existing decision.

### 7.11 verification

a task may declare verification commands at creation:

```json
[
  {
    "name": "tests",
    "argv": ["cargo", "test"],
    "cwd": ".",
    "timeout_secs": 1200,
    "required": true
  }
]
```

verification behavior:

- required verification runs after the agent claims completion and before `succeeded_verified`.
- verification processes use the process manager and produce artifacts.
- if no verification is declared, the run may finish `succeeded_unverified`. the summary must say verification was not declared.
- if required verification fails, the run becomes `failed_verification`, unless the task policy allows one repair loop. default repair loops: 1. the failure output is appended to the session and the agent gets another chance within budget.
- if verification cannot run because the command is missing or the workspace is invalid, the run becomes `needs_attention` with the missing piece named.
- agent-proposed verification commands are recorded as proposals. they become required only when task policy or a human approves them.

### 7.12 events

event kinds include at least:

- `task.created`
- `task.status_changed`
- `run.queued`
- `run.claimed`
- `run.preparing`
- `run.workspace_prepared`
- `run.started`
- `run.status_changed`
- `run.checkpointed`
- `run.cancel_requested`
- `run.cancelled`
- `run.interrupted`
- `run.resumed`
- `run.finished`
- `message.user`
- `message.assistant`
- `inference.started`
- `inference.attempt`
- `inference.finished`
- `inference.failed`
- `context.compacted`
- `tool.proposed`
- `tool.approval_requested`
- `tool.approved`
- `tool.denied`
- `tool.started`
- `tool.finished`
- `tool.interrupted_unknown`
- `process.spawned`
- `process.output`
- `process.exited`
- `process.killed`
- `process.interrupted_unknown`
- `artifact.created`
- `verification.started`
- `verification.finished`
- `diff.captured`
- `recovery.started`
- `recovery.finished`

event payloads must be sufficient for a later representation to render:

- which agents/runs exist.
- what each run is doing now.
- what it is waiting on.
- which approvals need a human.
- which processes are running.
- what changed.
- what evidence supports completion.
- what failed and what the next action is.

payloads must not contain provider keys, harness tokens, full secret files, or unbounded process output.

## 8. api and cli

### 8.1 http api

all kernel endpoints require the existing bearer token when one is configured. if the server binds a non-loopback host and no token is configured, startup fails with a clear error unless an explicit insecure-local-network flag is supplied. kernel endpoints are never unauthenticated on a non-loopback bind.

create a task and queue its first run:

```http
POST /api/tasks
Content-Type: application/json
Idempotency-Key: <client-generated-key>
```

```json
{
  "title": "fix router locking",
  "prompt": "make provider calls concurrent and prove it with tests",
  "repo_path": "/path/to/repo",
  "workspace_mode": "worktree",
  "base_ref": "HEAD",
  "routing": {
    "minimum_tier": "standard",
    "requires_tools": true,
    "local_first": false,
    "max_estimated_cost_usd": 2.0
  },
  "budget": {
    "max_model_steps": 100,
    "max_tool_calls": 300,
    "max_wall_secs": 7200,
    "max_estimated_cost_usd": 5.0
  },
  "verification": [
    {"name": "tests", "argv": ["cargo", "test"], "required": true}
  ]
}
```

response: `201` with task, first run, and initial event sequence. repeating the same idempotency key with the same request returns the original response. repeating it with a different request returns `409`.

read endpoints:

- `GET /api/tasks?status=&limit=&cursor=`
- `GET /api/tasks/{task_id}`
- `GET /api/runs?status=&task_id=&limit=&cursor=`
- `GET /api/runs/{run_id}`
- `GET /api/runs/{run_id}/events?after_seq=&limit=`
- `GET /api/events?after_seq=&limit=`
- `GET /api/approvals?status=pending`
- `GET /api/artifacts/{artifact_id}`
- `GET /api/artifacts/{artifact_id}/content`
- `GET /api/processes/{process_id}`
- `GET /api/kernel/health`

event streaming:

- `GET /api/events/stream?after_seq=` returns server-sent events.
- each event includes global `seq`, id, kind, task/run ids, timestamp, and payload.
- reconnecting with the last seen `seq` replays missed events before live events.
- slow consumers are disconnected with a resumable sequence rather than blocking the kernel.

command endpoints:

- `POST /api/tasks/{task_id}/runs` — queue a retry/resume run.
- `POST /api/runs/{run_id}/cancel`
- `POST /api/runs/{run_id}/resume`
- `POST /api/runs/{run_id}/message` — append a human message to a waiting or interrupted run; if the run is active, queue it for the next model step.
- `POST /api/approvals/{approval_id}/decision`
- `POST /api/processes/{process_id}/input`
- `POST /api/processes/{process_id}/kill`

command responses include the resulting state and event sequence. invalid transitions return `409` with current status and allowed transitions.

### 8.2 cli

add kernel commands without breaking existing commands:

```text
harness task create --repo <path> --prompt <text> [--verify <command>] [--tier weak|standard|strong]
harness task list [--status <status>]
harness task show <task-id>
harness run list [--status <status>]
harness run show <run-id>
harness run events <run-id> [--follow]
harness run cancel <run-id>
harness run resume <run-id>
harness approval list
harness approval decide <approval-id> --approve|--deny [--scope run|task] [--note <text>]
harness kernel health
harness kernel recover --dry-run
```

cli commands talk to the local daemon by default. read-only inspection may open the store directly with `--direct`, but commands that mutate state go through the daemon so scheduler, cancellation, and approval wakeups stay coherent. if no daemon is reachable, the error names the expected url and the command to start it.

### 8.3 compatibility endpoints

- existing `POST /api/agent/turn` may be reimplemented as “create or continue a task/run” for the current web ui, or kept as a deprecated adapter over the kernel.
- existing `GET /api/agent/events?turn_id=` may map `turn_id` to `run_id` during transition.
- existing approve/cancel endpoints may map to kernel approval/cancel commands.
- compatibility adapters must not create a second in-memory turn state.

## 9. security and policy

- provider keys stay in router config/env resolution. agents see entry names, model names, and key aliases only.
- process environments do not inherit provider keys, harness tokens, or unrelated secrets.
- artifact capture redacts known secret values and secret-like assignments before storage when they appear in process output. redaction is best-effort and recorded in artifact metadata; it is not a reason to print secrets in the first place.
- api artifact content downloads require auth and use safe content disposition. artifact paths are never accepted from clients.
- worktree paths, artifact paths, and process cwd values are validated against their allowed roots after canonicalization.
- shell commands are recorded exactly, except secret values are redacted from events and summaries.
- approval scope is structured data, not a boolean. a grant for one path, tool, run, or expiry does not silently become a grant for another.
- network access from shell/process tools is possible and therefore risk-bearing. slice 1 records it as process risk; a real egress policy belongs to a later sandbox slice.
- the kernel store and artifact directory are created with owner-only permissions where the platform supports it.

## 10. observability

structured logs include, when relevant:

- `task_id`
- `run_id`
- `request_id`
- `provider_entry`
- `model`
- `key_alias`
- `tool_name`
- `process_id`
- `event_seq`
- duration and outcome

`GET /api/kernel/health` returns:

- kernel schema version.
- store path and writability.
- scheduler capacity and active/queued/waiting counts.
- router entry readiness summary.
- active inference count by entry.
- pending approval count.
- last recovery result.
- version/build identifier.

health must remain responsive while provider calls, tool calls, and processes are running. a green health endpoint must not be used as proof that workers are alive; it reports worker heartbeat ages explicitly.

## 11. migration and compatibility

### router migration

1. introduce `RouterService` beside `PoolRouter`.
2. move server stateless chat to `RouterService`.
3. move engine/cli/tui to `RouterService`.
4. remove global router mutex and global provider pin mutation.
5. delete or deprecate `PoolRouter` only after all callers move.

existing provider config remains valid. new concurrency and tier fields are optional with defaults.

### ledger and health migration

- ledger sqlite schema migrates in place with nullable request/task/run columns.
- provider/key health imports from `state.json` into sqlite once.
- accounting history is preserved.
- quota caps and runtime quota actions keep their current meanings.

### session migration

- existing session json files remain readable.
- importing a session creates a task/run checkpoint or attaches the session to a new run, according to the command used.
- new kernel runs checkpoint in sqlite. exporting a session json artifact remains possible for compatibility.
- workspace `.harness/sessions` is no longer required for kernel run recovery.

### web ui migration

the existing web ui may keep its current shape during slice 1 if it is rewired to kernel tasks/runs/events/approvals. a new representation is slice 4. the important migration is state ownership, not visual design.

## 12. implementation sequence

each step should land with tests and leave the harness usable.

### step 0.1 — router service shell

- add `RouterService`, `InferenceRequest`, `RoutingConstraints`, `CancelToken`, attempt records, and adapter registry.
- wrap existing routing behavior without changing candidate order.
- add fake adapter test harness.
- move stateless chat completion to the service.

done when: two fake provider calls overlap, proven by a barrier rather than wall-clock timing.

### step 0.2 — negotiator and health interior state

- make `ModelNegotiator` `&self` with singleflight refresh.
- move health/cooldown to sqlite tables.
- import `state.json` once.
- make ledger cloneable and add request/task/run columns.

done when: `/v1/models`, quota reads, and inference calls proceed concurrently without data races or lost health updates.

### step 0.3 — concurrency, reservations, and load balancing

- add global/entry/key semaphores.
- add priority queue with aging.
- add quota reservations and settlement.
- distribute across keys by in-flight count and recency.
- add per-request pins and constraints.

done when: concurrent requests distribute across entries/keys, busy candidates do not head-of-line block free candidates, and quota caps are not oversubscribed by active reservations.

### step 0.4 — cancellation, deadlines, and structured failure

- race provider calls against cancellation/deadline.
- return attempt-level structured errors.
- record unknown-consumption attempts.
- remove global pin mutation from dev paths.

done when: cancelling one run aborts its provider call and does not disturb another run.

### step 1.1 — kernel store and event log

- add `crates/kernel`.
- implement migrations, tasks, runs, events, checkpoints, commands, and idempotency.
- implement state transitions with transactional event append.
- add read api and health.

done when: creating a task, queueing a run, killing the process, and restarting preserves task/run/event state exactly.

### step 1.2 — scheduler and executor skeleton

- claim queued runs with leases and heartbeats.
- execute one model/tool loop through `RouterService`.
- checkpoint after every message and tool result.
- enforce budgets and cancellation.

done when: four independent fake-model runs execute concurrently and one cancellation does not affect the others.

### step 1.3 — worktrees and diff artifacts

- prepare worktree/branch per writing run.
- capture status, changed files, diff stat, and patch artifact.
- implement read-only shared and existing-checkout modes with policy checks.

done when: two writing runs modify the same file in separate worktrees without touching the source checkout or each other.

### step 1.4 — process manager

- implement argv and shell execution through one manager.
- stream stdout/stderr to artifacts.
- background process, poll, stdin, wait, kill, timeout, and process-tree termination.
- replace `run_shell` internals and add `run_process` / `process_control`.

done when: a command emitting more than a pipe buffer of output completes, a background process can be polled and killed, and timeout kills child processes.

### step 1.5 — approvals and grants

- persist approvals and grants.
- park and resume executors on decisions.
- scope decisions by run/task/path/tool/expiry.
- default unknown tools to approval-required.

done when: an approval requested before a harness restart can be decided after restart and the run continues.

### step 1.6 — verification and recovery

- run declared verification commands.
- implement repair loop limit and verification statuses.
- boot reconciliation for runs, tool calls, approvals, and processes.
- resume interrupted runs into new run records reusing worktree/checkpoint.

done when: kill -9 during inference, during a tool call, during verification, and while waiting for approval each recover to an honest resumable state.

### step 1.7 — cli/web compatibility and acceptance demo

- add cli task/run/approval commands.
- rewire existing web agent turn/events/approve/cancel to kernel state.
- run the acceptance demo in section 13 against a real repo and at least two real provider entries or one real entry plus one fake entry.

done when: the demo evidence is stored as artifacts and the event log tells the whole story without reading process logs.

## 13. tests and acceptance criteria

### slice 0 tests

- **S0-01 overlap:** two fake provider calls with a barrier both start before either finishes.
- **S0-02 no head-of-line block:** entry A is saturated and slow; a request eligible for entry B proceeds on B.
- **S0-03 key distribution:** four concurrent requests on one entry with two keys distribute across keys subject to per-key limits.
- **S0-04 local bottleneck:** ollama entry with `max_concurrent = 1` serializes local calls while cloud calls proceed.
- **S0-05 quota reservation:** active reservations prevent oversubscribing a configured request/token cap.
- **S0-06 failover:** first key rate-limits, second key succeeds; health, ledger, and attempts record both.
- **S0-07 entry failover:** all keys on one entry fail; another eligible entry succeeds.
- **S0-08 capability routing:** tool, vision, context, tier, and cost constraints exclude ineligible candidates with reasons.
- **S0-09 explicit pin:** pinned entry/model is honored per request and does not affect a concurrent unpinned request.
- **S0-10 cancellation:** cancelling one in-flight fake provider call aborts it and releases permits/reservations.
- **S0-11 deadline:** a request waiting for concurrency expires honestly instead of hanging.
- **S0-12 negotiator singleflight:** concurrent model-list refreshes for one entry produce one fetch; different entries fetch in parallel.
- **S0-13 stale model cache:** refresh failure uses stale cache within ttl and records that fact.
- **S0-14 health persistence:** cooldowns survive restart and concurrent health updates are not lost.
- **S0-15 compatibility:** existing chat completion, models, usage, and quota responses keep their shapes.

### slice 1 tests

- **S1-01 durable create:** task/run/events survive process restart.
- **S1-02 idempotent create:** repeated create with the same idempotency key returns the same task/run; different payload with same key conflicts.
- **S1-03 concurrent runs:** four runs execute concurrently under scheduler limits.
- **S1-04 worktree isolation:** two writing runs edit the same file independently; source checkout remains untouched.
- **S1-05 dirty source:** dirty source checkout does not block a committed-base worktree and is not mutated.
- **S1-06 checkpointing:** kill during model/tool loop; checkpoint contains the last completed message/tool result.
- **S1-07 unknown tool outcome:** kill during a non-idempotent tool call; recovery marks it `interrupted_unknown` and does not replay it.
- **S1-08 approval durability:** approval pending across restart can be approved or denied and the run continues accordingly.
- **S1-09 scoped grant:** a grant for one path/tool/run does not authorize another.
- **S1-10 shell portability:** shell tool works on linux and Windows test environments with explicit shell selection.
- **S1-11 large output:** process output larger than pipe buffers streams to artifacts without deadlock.
- **S1-12 background process:** background process returns an id, can be polled, receives stdin, and can be killed.
- **S1-13 process tree kill:** timeout/cancel kills child processes, not only the direct child.
- **S1-14 process recovery honesty:** previous-boot process identity is not assumed; reused pid is not killed.
- **S1-15 verification pass:** required verification success yields `succeeded_verified` with artifacts.
- **S1-16 verification fail:** required verification failure yields repair attempt or `failed_verification`, never verified success.
- **S1-17 unverified honesty:** no declared verification yields `succeeded_unverified`.
- **S1-18 budget exhaustion:** model/tool/cost/wall budget exhaustion parks as resumable `needs_attention`.
- **S1-19 event replay:** a client disconnects, reconnects with last sequence, and receives missed events in order.
- **S1-20 secret hygiene:** provider keys and harness tokens do not appear in events, artifacts, api responses, or process environments.
- **S1-21 path confinement:** symlink escape and absolute outside-workspace writes require grant or fail.
- **S1-22 health under load:** kernel health responds while inference, tools, and processes are active and reports heartbeat ages.

### acceptance demo

against a real git repo:

1. create three dev tasks that edit different files.
2. run them concurrently in separate worktrees through at least two provider entries, or one real entry plus a fake entry if only one real entry is available.
3. force one entry or key to rate-limit and show rerouting in attempt events.
4. trigger one approval and decide it through the api or cli.
5. start one background process and poll it while other runs continue.
6. kill the harness process during the demo and restart it.
7. resume interrupted work without losing checkpoints, approvals, artifacts, or worktrees.
8. run declared verification for each task.
9. show final diffs, verification artifacts, usage by run, and the complete event sequence.

slice 0 + slice 1 are done only when that demo passes and the evidence is inspectable from kernel state.

## 14. defaults and open calls

defaults chosen by this spec:

- state home: `HARNESS_HOME` or platform data directory.
- kernel store: separate `kernel.sqlite3`; ledger remains `ledger.sqlite3`.
- max concurrent runs: 4.
- max concurrent inference calls: 16 global, 4 per entry, 2 per key, 1 per ollama entry.
- writing workspace: git worktree.
- auto-commit: off.
- auto-merge: off.
- verification repair loops: 1.
- approval expiry: 24 hours.
- unknown tools: approval required.
- process environment: allowlisted, no provider keys.
- representation: none in these slices; event/command contract only.

open calls for oz, none blocking slice 0:

- whether interactive cli runs should default to worktree mode or existing checkout. spec default: worktree for kernel tasks, existing checkout only when explicitly requested.
- whether strong-tier routing should prefer a named provider family once real usage data exists. spec default: config tiers and deterministic ranking, no hardcoded provider preference.
- artifact retention period. spec default: keep until manual cleanup; dirty worktrees are never auto-deleted.
- whether verification commands may be proposed by the agent and auto-required for low-risk repos. spec default: proposal only, human/task policy decides.

## 15. what later slices inherit

slice 2, one excellent dev agent, inherits:

- durable runs and evidence.
- structured tools and processes.
- routing constraints and usage by run.
- a place to attach skill selection, context packs, mcp fixes, and benchmarks.

slice 3, multi-agent orchestration, inherits:

- task/run/event model with `parent_run_id` reserved.
- worktree isolation.
- budgets, approvals, grants, artifacts, and verification.
- concurrent inference supply.

slice 4, representation layer, inherits:

- global event sequence and replay.
- snapshot/read api.
- command api for cancel, resume, message, approval, and process control.
- enough state to render terminal, editor, chat, table, or 2d overhead cubicles as interchangeable clients.

slice 5, self-building accretion, inherits:

- versionable artifacts and evidence.
- isolated worktrees for building tools, skills, and views.
- approval/grant machinery for promotion.
- rollback targets in the form of prior artifact versions.

the kernel does not need to know what a cubicle is. it needs to tell the truth about work, quickly enough and durably enough that a cubicle view, a terminal view, or something nobody has thought of yet can all operate the same system.

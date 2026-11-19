# plan object — spec v0.1 (draft, spec only, no code)

status: draft for oz review, not approved, not built.
decided: 2026-11-18, oz — define the plan object first, spec only, before building the planning service.
context: separate listing service AND separate planning service, both decided by oz Nov 18 evening. planner speed is not important, intelligent planning is. local models are preferred where they avoid spending credits, so the system can hopefully always run. planner is pure: plan in, plan out, no disk access, no spawning.

## 1. what a plan is

a plan is a proposal, not an order and not a permission. it says: here is a goal, here is how i would break it down, here is what each step costs and how you will know it worked, here is what i pruned and why, here is how sure i am.

the executor decides whether to run it, run part of it, reject it, or ask for a re-plan. the planner never grants access. hermes (disk allowlist) and janus (read-only vs write routing) still enforce permissions at execution time. a plan that asks for something outside the requester's permissions is a bad plan, not an override.

a plan is serializable JSON, versioned, and validatable by a deterministic checker, the same way q validates queue tickets. no free text that silently becomes a queue item. no secrets in a plan, ever.

## 2. who uses a plan

known consumers, in no priority order — the plan object must serve all of them, not be shaped to one:

- diogenes pass planning: given a listing snapshot, plan one hourly pass — which directories to look at, in what order, what to skip and why.
- eitri implementation planning: given a pool ticket, plan the implementation — steps, who does each one, what to try first, what the fallback is if a step fails.
- pool triage: given a new item, plan the routing — which worker, which model tier, or hold for oz.
- bulk jobs: Suno mirror, lyric matching, audio description — plan a batch, with per-item cost and a stop condition.
- listing planning: given a listing request, plan the listing itself — full walk vs cached snapshot, which directories to prune.

future consumers are expected. if a new consumer needs a field the plan object does not have, add a field with a schema version bump, do not fork the format.

## 3. the object

### 3.1 top level

| field | type | required | notes |
|---|---|---|---|
| schema_version | string | yes | semver, e.g. `0.1.0`. additive changes only within a minor version. |
| plan_id | string | yes | unique. proposal, not decision: `P-<number>-<slug>`, mirroring `Q-<number>-<slug>` for tickets, numbers issued by the planning service only, nobody hand-numbers. open: does the planning service own the counter, or does q? |
| goal | object | yes | see 3.2. |
| requester | string | yes | who asked for the plan: `oz`, `diogenes`, `eitri`, `seneca`, `tacitus`, etc. |
| planner | object | yes | which service/model made the plan, and what it knew when it made it. see 3.3. |
| inputs | object | yes | what the plan was built from. see 3.4. |
| constraints | object | yes | hard limits the plan must respect. see 3.5. |
| steps | array | yes | the work, in order. see 3.6. may be empty only if the plan is a deliberate no-op with a reason. |
| pruned | array | yes | what was considered and dropped, and why. may be empty, but the field must be present so "i considered nothing" is visible, not hidden. |
| estimates | object | yes | whole-plan cost, time, and confidence. see 3.7. |
| risks | array | no | what could go wrong that the steps do not already cover. |
| open_questions | array | no | questions the planner could not answer from its inputs. an open question is not a failure, it is a labelled gap. |
| status | string | yes | `draft`, `proposed`, `accepted`, `rejected`, `executing`, `done`, `failed`, `superseded`. only the executor / requester moves status past `proposed`. |
| parent_plan_id | string | no | for re-plans: the plan this replaces. a re-plan keeps the parent's id in its history, it does not edit the parent in place. |
| created_at | string | yes | ISO 8601 UTC. |
| history | array | yes | outcome records appended by the executor, one per step attempt. see 3.8. starts empty. |

### 3.2 goal

```
goal: {
  text: string,          // plain-language goal, e.g. "plan diogenes hourly pass for agent-projects/"
  type: enum,            // diogenes_pass | eitri_implementation | pool_triage | bulk_job | listing_plan | other
  success: string,       // testable statement of done for the whole plan, e.g. "every directory in scope either visited or explicitly pruned with a reason"
  source_ref: string?,   // queue item id, diogenes finding file, Suno batch id, etc. — the thing this plan is about
}
```

the goal's `success` field is the plan-level done condition. if you cannot write it as a checkable sentence, the goal is not ready to plan.

### 3.3 planner

```
planner: {
  service: string,              // e.g. "planner" (the planning service), once it exists
  model: string,                // e.g. "lfm2.5-1.2b-instruct", "gemini-3.5-flash-lite", "gemini-decision-1", "local-tbd"
  model_version: string?,
  stats_snapshot: string?,      // id/version of the history/stats store the planner read, so a plan can be reproduced and its weights audited
  weights_used: object?,        // the weights or heuristics that shaped this plan, by name, e.g. {"recency": 0.4, "change_frequency": 0.3, "finding_history": 0.3}
  temperature: number?,         // planner runs deterministic by default; if sampling was used, record it
}
```

the planner must record what it knew. a plan made from a stale stats snapshot is still a valid plan, but the executor needs to know it was stale.

### 3.4 inputs

```
inputs: {
  listing_snapshot_id: string?,  // reference to a listing service snapshot, not the listing itself — the plan points at evidence, it does not embed a whole directory tree
  queue_item_ids: string[],
  context_refs: string[],        // hermes paths, Drive ids, log files — references only, no file content in the plan
  prior_plan_ids: string[],      // earlier plans for the same goal, so the planner can say "this differs from last time because…"
  stats_snapshot_id: string?,
}
```

rule: a plan references evidence, it does not contain it. if the input is too large to reference (a 2,881-song database), the reference is a query + snapshot id, not a dump.

### 3.5 constraints

hard limits. a step that violates a constraint is invalid, not merely expensive.

```
constraints: {
  max_cost_usd: number?,        // 0 means "spend no credits", which is a real constraint for local-first work
  max_api_calls: number?,
  max_duration_minutes: number?,
  read_only: boolean,           // true for diogenes passes; a write step in a read-only plan is invalid
  allowed_workers: string[],    // e.g. ["eitri"], ["diogenes"], ["markus"] — empty means "any worker the executor would normally allow"
  allowed_models: string[],     // e.g. ["lfm2.5-1.2b-instruct", "gemini-3.5-flash-lite"] — the planner may not route to a model outside this list
  forbidden_targets: string[],  // paths, services, or actions the plan must not touch
  deadline: string?,            // ISO 8601, if any
}
```

### 3.6 steps

each step is one discrete piece of work, mirroring the queue rule: one discrete piece per item, related things share a step only if they are the same component/concern.

```
step: {
  step_id: string,              // stable within the plan, e.g. "s1", "s2" — executor feedback references these
  op: string,                   // verb from a controlled vocabulary, see below
  target: string,               // what the op acts on: a path, a queue item id, a URL, a model name
  actor: string,                // who should do it: a worker ("eitri"), a service ("hermes", "lister"), a model ("gemini-3.5-flash-lite"), or "executor-choice"
  inputs: object,               // the data the step needs, by reference where possible
  preconditions: string[],      // checkable conditions that must hold before this step runs, e.g. "s1 succeeded", "file X exists in listing snapshot"
  depends_on: string[],         // step_ids that must complete first; empty means "can run in parallel with other dependency-free steps"
  expected_cost_usd: number?,   // or "unknown" with a reason — an unknown cost must be labelled, not silently zero
  expected_duration_minutes: number?,
  expected_api_calls: number?,
  confidence: number,           // 0.0–1.0, calibrated: 0.8 means "i expect this step to succeed about 80% of the time"
  done_condition: string,       // REQUIRED. a testable sentence, e.g. "finding written to innovator/<project>.md via hermes" — no step without one
  fallback: object?,            // REQUIRED unless explicitly waived with a reason. see below
  on_failure: enum,             // "stop_plan" | "skip_step" | "replan" | "escalate_to_oz"
}
```

fallback:

```
fallback: {
  action: string,               // what to do instead, e.g. "use flash-lite for this decision", "skip directory and record as pruned", "ask oz"
  fallback_step_id: string?,    // optional: a step in this plan that is the fallback
  waived_reason: string?,       // only if there is no fallback: why none is needed, e.g. "read-only listing, failure costs nothing"
}
```

op vocabulary, initial proposal, not fixed — the planning service owns the list, and it grows only by adding entries with a schema bump:

`list`, `read`, `write`, `append`, `spawn`, `decide`, `call_api`, `classify`, `rank`, `summarize`, `verify`, `notify`, `wait`.

`decide` is the decision-model hook: a step whose op is `decide` names the question type (`noul` / `choice` / `score`), the options, and the threshold in `inputs`. the decision model answers it, the executor branches on the answer. a `decide` step never does the work itself, it only chooses.

conditional steps: a step may carry an `if` field — a reference to a `decide` step's answer, e.g. `if: {step: "s3", answer: "yes", probability_above: 0.7}`. conditions are evaluated by the executor from recorded answers, not by the planner re-reading the world. this is how the transactional-listing idea ("list A; if file present, list B; if unchanged, skip C") is expressed as a plan, without turning the planner into a programming language. no loops. no arbitrary code in a plan.

### 3.7 estimates

```
estimates: {
  total_cost_usd: number?,      // sum of step costs, or "unknown"
  total_duration_minutes: number?,
  total_api_calls: number?,
  overall_confidence: number,   // 0.0–1.0, the planner's confidence the whole plan achieves goal.success
  confidence_note: string?,     // what would raise or lower it, in one sentence
}
```

estimates are predictions, recorded before execution, so they can be scored against actuals later. a planner that always says 0.99 and is wrong half the time is worse than one that says 0.6 and is right 60% of the time. calibration is the metric, not optimism.

### 3.8 history / outcomes

appended by the executor, never by the planner, one record per step attempt:

```
history_entry: {
  step_id: string,
  attempted_at: string,
  actor: string,                // who actually did it — may differ from the planned actor, and that difference is worth recording
  outcome: enum,                // succeeded | failed | skipped | rejected
  actual_cost_usd: number?,
  actual_duration_minutes: number?,
  actual_api_calls: number?,
  reason: string?,              // plain english, especially for failed / skipped / rejected
  result_ref: string?,          // where the output landed: a hermes path, a queue item id, a log line
}
```

plus a plan-level outcome record when the plan finishes: `achieved_goal_success: boolean`, `actual_total_cost_usd`, `actual_total_duration_minutes`, `executor_note`.

history is what makes the planner improve. the stats/history store (see section 5) is built from these records. without them, weights never improve and every plan is a first guess forever.

## 4. validation rules (deterministic checker)

a plan is valid only if all of these hold. the checker is a script, not an LLM, and it runs before the executor accepts a plan.

1. schema_version is known.
2. plan_id matches `P-<number>-<slug>` and the number was issued by the planning service.
3. goal.text and goal.success are non-empty.
4. every step has a unique step_id, a known op, a non-empty target, a done_condition, and either a fallback or a waived_reason.
5. every step's depends_on refers to an existing step_id, and the dependency graph has no cycles.
6. every conditional `if` refers to an existing `decide` step.
7. every step's actor and model (if named) is inside constraints.allowed_workers / allowed_models, when those lists are non-empty.
8. if constraints.read_only is true, no step has op `write` / `append` / `spawn` with write privileges.
9. confidence values are in [0, 1]. noul-style probabilities in decide steps are in [0.01, 0.99].
10. estimates.overall_confidence is present.
11. no field contains a secret, a credential, or a raw API key. the checker rejects on a key-shaped string, same as the queue's provenance rules reject untagged free text as an item.

a plan that fails validation is returned to the planner with the failures listed, not silently fixed by the executor.

## 5. the stats / history store (separate from the plan object)

the plan object references the stats store, it is not the stats store. the store is a separate service concern, owned by the planning service, and it holds:

- per-plan outcomes: predicted vs actual cost, duration, API calls, success/failure per step.
- per-weight outcomes: which weights produced plans that succeeded, so weights can be adjusted.
- per-model outcomes: which planner model / router model was right how often, at which thresholds — this is the calibration data for the decision-model thresholds.
- per-consumer outcomes: diogenes passes vs eitri implementations vs bulk jobs, so a weight that helps one consumer does not silently hurt another.

the planner reads the store before planning and records the snapshot id in `planner.stats_snapshot`. the executor writes outcomes to the store after execution. the store is append-only. no deletion, mirroring the queue rule: never delete, archive only when fully done with a final outcome entry.

open: where does this store live? a SQLite file beside the queue, a table in an existing database, or a directory of JSON files? not decided here. the plan object does not care, as long as the snapshot id is stable and auditable.

## 6. planner purity and the executor boundary

- the planner reads: the goal, the inputs (by reference), the constraints, the stats store.
- the planner writes: one plan object. nothing else. no disk writes, no queue filings, no spawns, no messages to oz.
- the executor reads: the plan, the current world (listings, queue state), and decides.
- the executor writes: outcomes, history, and whatever the steps themselves do.
- the executor may reject a plan, run a subset of steps, or ask for a re-plan with a reason. rejection is a normal outcome, not an error, and it is recorded in history so the planner learns from it.
- the planner never talks to oz directly. if a plan has open_questions that only oz can answer, the executor (or tacitus) surfaces them, the planner does not text oz.

## 7. worked example (illustrative, not a real plan)

goal: plan a diogenes hourly pass for `agent-projects/`.

steps:
- s1, op `list`, target `agent-projects/`, actor `lister`, done "listing snapshot S-123 returned, 14 directories".
- s2, op `decide`, target "rank directories by worth visiting", actor `decision-1`, inputs: noul questions per directory ("has this directory changed since last pass?"), choice question ("pick the 5 most promising directories"), done "ranked list returned with probabilities and confidence".
- s3, op `read`, target "top 5 directories' recently changed files", actor `hermes`, depends_on s2, done "file contents returned via hermes".
- s4, op `decide`, target "is each finding worth filing?", actor `decision-1`, depends_on s3, done "per-finding noul probabilities returned".
- s5, op `write`, target "innovator findings", actor `hermes`, depends_on s4, if s4 answer yes above 0.7, done "findings written, or explicitly skipped with reason".

pruned: `agent-projects/brain/` — unchanged since last pass, no findings in last 3 passes; `agent-projects/udp/` — oz is actively working there, diogenes pass would duplicate his own notes, revisit next pass.

estimates: total cost $0 (local planner + Decision 1 free tier), overall confidence 0.75, note "confidence limited by ranker calibration, only 12 labelled examples so far".

this example is to show the shape, not to commit to these exact steps. the real diogenes pass plan will be built by the planning service once it exists, from real listing data.

## 8. open questions (for oz, not decided in this spec)

1. plan id counter: does the planning service own `P-` numbers, or does q own all numbering? proposal in 3.1 is planner-owned, mirroring q, but not decided.
2. stats store location: SQLite, JSON directory, or a table in an existing database?
3. op vocabulary: is the initial list in 3.6 complete enough to start, or is an op missing that a first consumer needs?
4. does a plan need an explicit approval step before execution, or is executor acceptance enough? (queue rule says: never block on approval, log it and move on — does that apply to plans, or do plans need oz approval when they propose writes?)
5. should the planner be allowed to propose multiple candidate plans for the same goal, or exactly one plan with fallbacks per step? this spec assumes one plan, fallbacks per step.
6. where does weighting live: planner owns weights, listing service owns raw metadata, decision model owns per-question scoring — is that split right, or should the planner own the decision-model thresholds too?

## 9. what this spec is not

- not code. no implementation, no file layout, no function signatures.
- not a build order. the next step after oz approves this spec (or corrects it) is a separate decision: which consumer to plan for first.
- not a decision-model spec. the decision model (Jev / Decision 1 / local / flash-lite) is a component the planner calls via `decide` steps. its own spec — question wording, thresholds, calibration — is separate.
- not a listing-service spec. the listing service is a separate service with its own spec. the plan object references listing snapshots, it does not define how listings are produced.

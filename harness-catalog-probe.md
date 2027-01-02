# harness catalog probe — tiered profiling, stored profiles, model tags

status: formalized 2027-01-02 from seq in 343-harness chat (oz ratified
item by item, tx tx-8484758defeb). origin: nim probe 2027-01-02 — catalog
presence (790 ids) does not imply answerability; only
nvidia/nemotron-3.5-lightning-30b-a3b reliably answered structured json,
super answered once then cooldown 502, qwen/llama/deepseek/mistral 502.
oz proposal: probe whole catalog incl other keys, multiple tries profiled,
sla-adjacent timing/features, a/b prompts, paced not parallel.

## ratified decisions

1. tiered: one cheap liveness prompt across whole catalog; deep a/b only
   on models that answer. (oz 2027-01-02)
2. storage is the point: profiling stored in 343 harness, used for routing
   reasoning (timing + measurables). all answers recorded — full response
   text per attempt, not only scores. (oz)
3. model tag taxonomy with provenance: probe-derived tags (threshold +
   evidence run id) vs impression tags (oz/tacitus), both queryable,
   never masquerading as each other. custom taxonomy entries recorded by
   hand by oz or worked through with tacitus. seed axes: capability
   (structured-json, tool-calls, code, vision, long-context), behavior
   (terse, verbose, refusal-prone, format-drifts), latency class
   (snappy, slow-burn), temperament/impression freeform. deep a/b
   substantiates or refutes impression tags; refuted = superseded, not
   deleted. (oz)
4. prompt set machine-scored, temp 0, capped tokens, identical across
   models: liveness (all); deep 5 — structured-json operator action
   (schema-scored), tool-call (validity + arguments), reasoning
   (checkable exact answer), code (extracted, run against tests),
   instruction/format (mechanical). plus vision and long-context prompts
   for models claiming those capabilities; claim vs answer are separate
   profile facts/tags. deep = 2 tries per prompt. (oz)
5. pacing per pool entry (token bucket per entry/key), serial overall,
   cooldown-aware revisit queue: 502/429 records error class and
   schedules one backoff revisit; dead = liveness fail + revisit fail,
   separated in time. daily per-entry probe quota guard, hard stop,
   checkpoint/resume. probe yields to real traffic, caller-tagged in
   ledger. (oz)
6. recurring: liveness weekly, deep weekly. (oz)
7. unanswered in seq, spec default flagged for oz eyeball: profiles feed
   autopick/lane ranking as tiebreak input with staleness decay, not
   full authority, until flip-rate data exists.

## store shape (harness-side sqlite beside ledger)

- probe_runs: id, started/finished, catalog snapshot hash, prompt-set
  version, pacing/quota config, status, checkpoint cursor.
- probe_results: run id, requested model, served model, substitution
  flag (served != requested never counts as requested model's answer),
  pool entry name + provider family (never secret material), prompt id,
  try #, latency ms, ttft ms where streamable, prompt/completion tokens,
  cost, error class (timeout|cooldown-502|rate-429|not-found-404|
  refusal|malformed|substituted|ok), machine score, full answer text.
- model_profiles (derived, recomputed): per model reliability by error
  class, p50/p95 latency per prompt class, capability scores,
  last-answering timestamp, staleness decay weight.
- model_tags: model, tag, axis, source (probe|oz|tacitus|catalog),
  evidence (run id / score / note), confidence, created, superseded_by.
  probe-derived tag lands only at threshold across tries (e.g.
  structured-json-reliable = valid schema 4/4 deep tries counting
  revisit); thresholds in prompt-set version, labeled tacitus inference
  until oz ratifies numbers.

## surfaces

- casu verb: casu harness probe status|run|report|tags (generic cli rule).
- report: reliability x latency x score per model, empty vs unavailable
  vs substituted distinct, drill-down to answer text.
- routing: autopick reads model_profiles tiebreak + decay (decision 7).

## acceptance (objective)

- liveness sweep over full catalog completes paced, checkpoint/resume
  proven by kill+resume mid-run, quota guard hard-stops at budget.
- substitution pin test: request non-catalog id, row marked substituted,
  excluded from requested model's profile.
- cooldown revisit: injected 502 then success records both, model not
  marked dead.
- deep prompts machine-scored with fixture answers (valid/invalid per
  prompt) in tests; code prompt executes extracted code in sandbox.
- derived tag threshold test; impression tag queryable beside derived,
  source distinct in every surface.
- answers retrievable per attempt; no secret material in store/report
  (grep proof).
- weekly schedule registered; first sweep report delivered with counts:
  catalog / answered / deep-profiled / dead-after-revisit.

## visible status page (oz addition 2027-01-02 02:22 cst)

harness.casuconsulto.click/probe — live report as sweep goes, behind
existing harness unified-auth gate (harness:shell:use), no new public
surface. shows as much as currently available: run status/checkpoint/
quota remaining, counts catalog/answered/deep/dead-after-revisit,
per-model profiles (reliability, p50/p95, capability scores, tags with
provenance source labeled), drill-down to prompt attempts + full answer
text. empty vs unavailable vs substituted distinct. mobile-first,
collapsible+pagination, protanomaly-safe (no color-alone), no mockup
wording. acceptance: unauth redirects to auth; page shows real sweep
data once running; answer drill-down works.

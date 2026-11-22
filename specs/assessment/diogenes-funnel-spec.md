# diogenes funnel — decision-model spec, draft v0.1 (spec only, no code)

status: draft for oz correction, not approved, not built.
agreed: 2026-11-21, in chat — "we'll try out the decision one thing." oz's words, kept verbatim where quoted.
context: this is the decision-model layer the plan-object spec (§9) carves out as separate. it does not change the plan object. it specifies one consumer: the diogenes pass.

## 1. the shape: a funnel, not one ranker

oz, 2026-11-21: "you can have a decision model for deciding which files to look at or like deciding you know a list of files to look at flashlight or something like that to decide which of those files to actually look into."

and: "if you feed every file a list of every one of these files to anti-gravity it may very well want to look through all of them but if you get a list and then you have a model between the list and anti-gravity decide which one of those files is worth even looking into then you can you know give a smaller list to anti-gravity and make it be the case that it might not look through as much type shit."

so: cheap and dumb up front, expensive and smart at the end, each stage narrower than the last. classification in, generation out. the intermediary doesn't make agy smarter, it just makes the list shorter before agy ever sees it.

the finding itself stays agy. oz, 2026-11-21: "the finding can still be anti-gravity."

## 2. the stages

### stage 0 — listing (script, deterministic, $0)

the script lists directories. no model involved. this stage already exists in the filed diogenes loop (script lists dirs, something picks, script reads via janus).

### stage 1 — shallow rank (decision model, cheap)

sees the whole list shallow: names, metadata, mtimes, change history. one call, many questions.

- candidate: gemini decision 1 — $0.10/1M in, $0 out, 262k context, up to 1,000 questions per request, three types (noul / choice / score), 150–250ms. oz agreed to try this one.
- candidate, undecided: jev — "dirt cheap" per the hunch blog post, $5/month free credit, author spent under fifty cents in days. no verified per-token price; 64k context, no multimodality. oz to say whether jev joins the head-to-head or it's decision 1 vs flash-lite vs local tiny.
- candidate, cheapest: local tiny (ollama) — $0 marginal, already on the lenovo, slowest and dumbest.

output: a shortlist, with a probability per file and a confidence. ambiguous input → low confidence, fall back — never a confident guess.

### stage 2 — deep rank (flash-lite)

sees the shortlist deeper: headers, first chunks, summaries. the only stage-1/2 model that can actually read — 1m context, generative. $0.30/1M in, $2.50 out. oz's original instinct ("flashlight") and the fallback in the head-to-head protocol.

output: one or two files for agy, with reasons.

### stage 3 — the finding (agy)

reads the one or two files and writes the finding. ~27k input tokens just to wake up, which is the cost the funnel exists to stop paying on files that were never worth reading.

## 3. the invariant

a funnel is only as good as its dumbest filter. stage 1 must not drop the good file. if it can't tell files apart from names alone, it either passes everything through (funnel collapses, flash-lite reads the whole dir anyway) or drops the good file and agy never sees it.

that is exactly what the diogenes ranker examples in the router test set measure: run the funnel in shadow mode next to the current pick for a while, check whether the right files survive each stage before it gates anything.

second win, not just tokens: the ~300s timeout stalls (rc=124) were the long reads dying. a two-file read doesn't stall the way a twenty-file read does. the funnel caps how much context agy has to hold at once, which is the part that was actually breaking.

## 4. cost ordering (cheapest first, as established 2026-11-21)

| stage | model | cost | context |
|---|---|---|---|
| 0 | script listing | $0 | — |
| 1 | local tiny | $0 marginal | small |
| 1 | gemini decision 1 | $0.10/1M in, $0 out | 262k, 1,000 Qs/request |
| 1 | jev | unverified, "dirt cheap" | 64k |
| 2 | flash-lite | $0.30/1M in, $2.50 out | 1M, generative |
| 3 | agy | ~27k input tokens to wake up | — |

at decision 1 money, stage 1 is basically free next to one agy call.

## 5. how this maps onto the plan object

a diogenes pass plan (plan-object-spec.md §7) expresses the funnel as steps:

- s1 `list` — stage 0, actor `lister`.
- s2 `decide` — stage 1, actor `decision-1` (or `jev` / `local-tiny`), inputs: noul per file + choice top-k. done: ranked shortlist with probabilities.
- s3 `decide` — stage 2, actor `flash-lite`, depends_on s2, inputs: shortlist contents (headers/chunks). done: 1–2 files named with reasons.
- s4 `read` + finding — stage 3, actor agy via janus, depends_on s3. done: finding written or explicitly skipped with reason.

each `decide` step records the answer, the probability, the confidence, and the source in its outcome (plan-object-spec.md §9 / router-head-to-head-test.md §9). the plan does not care which model answered, as long as that record exists.

## 6. thresholds and fallback (provisional, from the head-to-head protocol)

- provisional confidence threshold 0.7 — not final, set per task from calibration in shadow mode.
- below threshold, unparseable output, or latency over 5s → fall back to flash-lite. fallback answers are recorded as fallback answers, not local answers.
- if flash-lite also fails → escalate to current behaviour (spawn full model / hold for oz). no infinite retry.
- fallback rate reported per task. a stage that falls back more than 1 time in 5 has not earned the job.

## 7. what the test set already covers, and what blocks the test

- router test set: 92 examples, diogenes ranker 22 of them (`~/workspace/assessment/decision-models/router-test-set.md`). they measure whether the right files survive each stage.
- blocker: the labels need oz's correction before any head-to-head means anything. shakiest first: diogenes-11, then eitri-12, seneca-07.
- open, unresolved from today: what does the ranker actually see? names and metadata only (stage 1's picks barely better than script heuristics) vs full contents (flash-lite can do it in one call with 1m context, jev can't — but then you're reading everything twice). the funnel's answer is "both, at different stages" — but the exact cut between stage 1 and stage 2 inputs is still oz's call.

## 8. open questions (for oz)

1. jev in or out of the head-to-head? decision 1 vs flash-lite vs local tiny, or jev as a fourth contender?
2. what does stage 1 see — names + metadata + mtimes only, or also one-line summaries? what does stage 2 see — headers, first chunks, or full shortlist contents?
3. how many files does stage 1 pass to stage 2, and how many does stage 2 pass to agy — fixed k, or a confidence cutoff?
4. diogenes-11 (and eitri-12, seneca-07) — corrections to the test-set labels, so the shadow-mode scoring has ground truth oz actually stands behind.

## 9. parallel thread, not part of this spec

why agy context is ~26.7k per run. already ruled out: not oz's files (a/b test: card ~47 tokens, wiki ~11). **measured nov 21, macbook, same machine, same command** (`agy -p "say hi" --output-format json`): clean home (`HOME=/tmp/emptyhome`) 6,780 input tokens; normal home 25,157. config load **18,377 (~73%)**, re-run from /tmp 25,149 — cwd is not a confound. lenovo baseline 26,727 is only ~1,570 higher, so the two machines carry basically the same load. of the 18,377, measured: skills 682 (`agy -c` /context breakdown), GEMINI.md ~1,600 est. **~16k still has no name on it.** correction (oz, nov 21): he never set up the suno mcp in agy — suno mcp is tacitus-side only — so the suno-60-tools estimate (~15k) is dead. next step to name the remainder: the inventory — what's in `~/.gemini/settings.json` (mcpServers section) and `~/.gemini/config/plugins/`, or bisect by disabling mcp and re-running "say hi". oz's read: the cost is all the skills it has loaded, mostly unnecessary even in normal markus mode — lazy/on-demand skill loading is the fix direction, not just a lean headless config. (measured in chat 2026-11-21, not re-derived here.)

## 10. what this spec is not

- not code. no implementation, no runner, no api calls.
- not a build order. next step after oz corrects this spec is his call: correct the test-set labels first, or run the clean-home experiment first — both are cheap, neither gates the other.
- not a verdict on jev vs decision 1. that comes from the head-to-head, run against labels oz stands behind.

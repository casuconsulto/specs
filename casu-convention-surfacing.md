# casu convention surfacing

provenance: `spec-provenance/casu-convention-surfacing-provenance.md`.

status: spec, 2026-12-22. oz approved 2026-12-22 01:13 cst ("why not?" to both aggressive AGENTS.md trim and this spec). provenance: oz 2026-12-22 ~01:12 cst — provenance recorded in casu, working files lean, surfacing system brings conventions where relevant; 92kb AGENTS.md likely falls out of agent context over time.

## problem

AGENTS.md reached 92,419 bytes / 152 lines (~143 conventions, avg ~600b each: rule + oz quote + date + incident). injected every turn, compaction eats mid-file first — the encyclopedia defeats itself. most conventions are situational (deploy, ssh, ui, git), few bind every turn.

## model: three layers

1. **lean core (AGENTS.md, target 3–5kb eventually; ~25kb after 2026-12-22 trim)** — only rules binding every turn: verify first, consult casu, lowercase/pushback register pointers, discussion-vs-spec, approval means go, deploys/dns tacitus's job, provenance for rules, fix verified issues, briefing not conclusion, pasted lines not send instruction, token goblin, gibberish handling, pinned chats, readme front-door + maintain-as-you-go.
2. **situational conventions (casu kb)** — full text with provenance (oz exact words + date, or tacitus inference labeled), incident, exceptions. current homes: `kb/conventions-process.md`, `kb/conventions-deploy.md`, `kb/conventions-git-ssh.md`, `kb/conventions-ui.md` (moved verbatim 2026-12-22). each convention gets a provenance twin per living-wiki/rag rule (rationale ranks, provenance labels; unratified inferred flagged).
3. **tooling enforcement** — where a rule can be a check, it stops being text: casu doctor readme lint, embed/og deploy gate, deploy driver token, casu ssh ensure/doctor. doctor flags are the convention, surfaced at action time.

## surfacing mechanism (options, ranked)

- **a. `casu conventions <task-type>` verb (recommended first slice):** deterministic map task-type → kb sections (deploy, git, ssh, ui, readme, spec, cron, audio, passkey, pet). agent runs it at task start; output capped ~2kb, rule short-forms + kb pointers. testable, no retrieval variance.
- **b. rag query on task start:** embed task description, retrieve convention chunks (rag already indexes kb; twins excluded from ranking, provenance label surfaced). catches unlisted task types; risk: noisy/irrelevant hits, silent misses. use as supplement to (a), top-k with score floor, counts only in logs.
- **c. hooks:** pre-action hooks on known triggers (deploy command, git push, readme edit, cron create) inject matching conventions. strongest guarantee, most machinery; adopt per-trigger after (a) proves which conventions actually get missed.
- **d. doctor/workpath:** existing pattern — convention violations surface as doctor flags with fix workpaths (readme lint precedent). for checkable rules only.

## retrieval keying

task types are verbs, not projects: deploy, ship, git, ssh, ui/build, readme/docs, spec, cron/loop, audio, auth/passkey, pet/deck, briefing/research, send/message. a task may match several; union, dedupe, cap total, order by binding strength (hard gate > rule > preference). every surfaced convention carries: short rule, provenance label (oz/date or inference), kb pointer.

## writing new conventions

lesson same day, where it binds: every-turn → AGENTS.md core (rare, oz-visible); situational → kb topic file with provenance + incident; checkable → doctor/driver check + one-line AGENTS pointer. sharpen existing entry instead of duplicating. superseded entries marked historical in kb, removed from AGENTS.

## evaluation

- rule-loss checklist on every trim: old rule names vs new core + kb pointers, zero unexplained losses (2026-12-22 trim is instance one).
- miss log: when a convention is violated or oz corrects a repeat, record whether it was surfaced; surfacing that doesn't prevent repeats gets mechanism upgrade (text → verb → hook → doctor check).
- size budget: AGENTS.md doctor flag over 30kb, hard look over 40kb; core-only target 3–5kb once verb (a) is live and trusted for two weeks.
- a/b blind judging applies to retrieval changes (rag embedding spec protocol) before switching surfacing defaults.

## slices

1. trim + kb move (done 2026-12-22, this spec).
2. `casu conventions` verb + task-type map + tests.
3. rag supplement with score floor + miss log.
4. hooks for deploy/git/readme triggers; doctor size flag.
5. core-only AGENTS.md flip. oz direction 2026-12-28: consolidate AGENTS.md contents into casu-revealed conventions; agents check casu to figure out what to do; AGENTS.md keeps only extraordinarily important binding requirements, terse minimal form, free of provenance. trust-window gate superseded by oz call same day; core membership criteria + migration checklist before flip, zero unexplained rule loss.


## minimal forms (oz, 2026-12-28, discussion)

kb entries gain a minimal form beside the full version: rule + mechanism + exception, no provenance/incident/gloss, for context-scarce surfacing. pain is thinness, not omission count (oz): one-liner short-forms surface the letter without mechanism, agent follows it wrong. hypothesis: minimal tier for gate-strength entries first, authored not generated, doctor checks presence + length, full kb form stays source of truth, minimal carries pointer. surfacing modes: brief = short-form, session/tx start = minimal, deep = kb full.

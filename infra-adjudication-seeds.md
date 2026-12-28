# infra adjudication seeds

status: seed, 2026-12-28. discussion/spec-seed stage; no builds until a seed formalizes into a spec and oz gives go. provenance: `spec-provenance/infra-adjudication-seeds-provenance.md`; full ruling record in code-standards playbook adjudications (2026-12-28).

six related seeds from one adjudication batch, kept together because sequencing between them is the open question. each seed: rule, current state (verified 2026-12-28), shape sketch, open questions, cost guess. cost guesses are tacitus framing, unratified.

## 1. infra side menu via dispatch table

rule: dispatch tables bind everywhere, all languages. infra's side menu populated from a dispatch table; a new surface implements the interface and drops into the codebase, no menu edit. legacy chains are violations, converted on touch/feature-set (casu.js verb dispatch named).

current state: panel tabs are a static `PANEL_TABS` list in casu `src/panel.js` (tab layout oz 2026-12-21); sections render through per-section functions wired by hand. casu.js verb dispatch is a ~350-line if-else chain; the conventions verb (2026-12-28) added one branch into a dispatch-table module rather than converting the chain.

shape sketch: section registry entries declare id, label, order/group, auth visibility, render(data), actions; menu + routing + search derive from the registry; unknown section id fails loud. same pattern for casu.js verbs: verb table entries declare handler, audit shape, format; usage string generated from the table (today hand-maintained, drifts).

open: does the registry live in panel.js or per-module files self-registering (drop-in means the latter; bun static imports make true drop-in a manifest list — one line per section is the floor). auth visibility per section vs per payload. conversion order: panel first (oz named it) or casu.js verbs first (smaller, test-covered).

cost guess: panel registry conversion one feature set; verb table conversion one feature set, mechanical, tests pin usage output.

## 2. progress viewer in infra

rule: progress-counter observability is default for queue/loop/schedule things. infra gets a progress viewer component individual sections reuse, plus one overarching progress section enumerating all active progress reports across infra.

current state: progress counters exist per system (health-green-is-not-alive convention; watchdog counters), no shared report shape, no infra enumeration. la.logia is the structured-producer precedent on desktop.

shape sketch: progress report record — id, owner surface, label, done/total or state, started, updated, eta optional, terminal state with receipt. producers write to one store (per-service sqlite default; a shared progress db is a broker-shaped exception to name). viewer component renders one report; overarching section lists active + recently terminal, stale = updated-age flag (silence holds last state, labeled stale). pubsub/snapshot-delta for live updates, no idle polling.

open: producer contract (push to api vs write db vs file drop), retention, which existing loops report first (deploy driver, rag index, delegate ingest, cron runs), auth (progress labels can leak project names; login-gated like panel payloads).

cost guess: record shape + store + viewer + section = two feature sets; producer wiring per system is small once contract exists. depends on seed 1 for clean section registration, not blocked by it.

## 3. limits interface

rule: all limits documented with rationale (obviousness no exemption), browsable and configurable in infra. queue bounds (bounded queues, named overflow, tenant isolation) are the first instance. circuit breaker adopted narrow: per-lane breaker state visible in doctor/infra, thresholds in the same interface, open = fail loud named reason.

current state: limits live scattered — code constants, manifest fields, kb prose (laziness caps, deploy budgets retired-unlimited, conventions output cap, AGENTS size budget). arbitrary-limits kb exists. no registry of limits, no rationale field anywhere systematic.

shape sketch: limits registry entries declare id, owner, value, unit, rationale, source (code constant / manifest / env), configurable-or-readonly, change route. infra section browses all, edits the configurable subset through the owning system's own write path (registry is index, not a second config store — drift guard: doctor flags registry value != live value). breaker state joins doctor output per lane.

open: which limits are actually configurable vs documented-readonly (code constants need a config seam before they can move); change audit + approval for prod-affecting limits; does the registry generate code constants or mirror them.

cost guess: registry + browse section one feature set; each configurable limit is its own small seam. sequencing: browse-first proves the inventory before edit paths.

## 4. central error apparatus

rule: central error reporting apparatus at casuconsulto.click that all surfaces report to; la.logia is the local/desktop aspect and prototype, casuconsulto.click needs its own log apparatus. error shape settled tactic awaiting write-up (playbook).

current state: la.logia slices 1-4 built desktop-side (sink/cursor, library routing, viewer, structured producers, sqlite). web side: per-service logs, casu audit jsonl, doctor flags; no cross-surface error intake or viewer.

shape sketch: intake endpoint (authenticated per surface, rate-bounded — limits interface, seed 3), structured record (surface, severity, kind, message, context, first/last seen, count, fingerprint dedupe by id not title), sqlite store, infra section viewer (grouped by fingerprint, silence holds last state), doctor flag on new/unacknowledged error kinds. la.logia forwards or mirrors shape; one record vocabulary both sides.

open: auth model per surface (shared token vs per-surface), privacy (error context can carry user data; redaction at producer), retention, alerting vs browse-only, relationship to audit log (actions taken) vs error log (things that broke) — separate stores, cross-linked by id where both exist.

cost guess: intake + store + viewer two feature sets; producer wiring incremental per surface. biggest unknown is auth/redaction, not storage.

## 5. playbook repo + conventions verb sync

rule: playbook home is a standalone repo; git history is the versioning. entry format ratified: house heading, common-pattern line + fit grade, divergence mandatory for partial/stretch, exact fit may lead with common name; partial common names surface in verb short form with grade, stretch never. conventions mandatory in subagent briefs, default in main.

current state: conventions verb (slice 2, 2026-12-28) surfaces 95 ratified entries authored in casu `src/conventions.js`, doctor-verified against kb anchors. playbook candidates live in the playbook workspace, unadjudicated entries do not surface.

shape sketch: playbook repo holds entries in ratified format; verb source becomes generated/synced from playbook repo (build step or vendored snapshot with commit stamp, stale labeled); doctor checks across repo boundary (entry exists, grade present, divergence present for partial/stretch, short-form budget); drift guard three ways — playbook vs kb conventions vs AGENTS.md core (same rule, three surfaces, one canonical per layer). subagent briefs carry `casu conventions <types>` output; brief template change, not code.

open: sync mechanism (submodule, vendored copy + doctor freshness, or verb reads repo checkout directly — laziness/availability on vm), which entries migrate from kb conventions to playbook vs stay kb (process/deploy/ui conventions are not code tactics), repo name/org placement (casuconsulto org default), discord feed evaluation at creation.

cost guess: repo + entry migration is adjudication-paced, not engineering-paced; sync + doctor one feature set once format settles in practice.

## 6. enforcement teeth + doctor AST checks

rule: readme/docs lint failures block uniformly (documentation first-class). empty-catch and switch-over-kind block in new code, legacy named debt convert-on-touch. doctor checks walk syntax trees where possible; regex lint is not maintainable. discussion owed post-adjudication.

current state: readme lint/freshness are doctor summaries, nag-shaped; empty catches exist in casu src (casu.js, vault.js — legacy instances); conventions doctor is structural (map/anchor checks), no code-shape lint yet.

shape sketch: per-language AST options evaluated before building (js/ts: bun parser / typescript compiler api / tree-sitter; go: go/ast; c#: roslyn analyzers in deck; python: ast module). block-new needs a baseline: doctor records legacy instances by file+hash, new instance = block, legacy = named debt count. readme/docs uniform block needs the gate surface defined (doctor exit, deploy gate, or both; prod vs preview deadlines like embed gate).

open: which repos/languages first, baseline storage, false-positive budget (empty catch with comment = intentional?), who adjudicates lint exceptions.

cost guess: evaluation doc first (discussion oz asked for), then one language pilot (js, casu itself) before generalizing.

## sequencing evaluation (tacitus framing)

dependencies: seed 1 (dispatch registry) makes 2/3/4 sections drop-in instead of hand-wired; building sections before the registry repeats the violation oz named. seed 5 is independent of infra work and paced by adjudication. seed 6 evaluation is discussion-first by oz's own scheduling.

suggested order when oz directs build: 1 panel registry -> 3 browse-only limits (inventory proves value, no edit risk) -> 2 progress viewer -> 4 error apparatus (auth/redaction design longest) -> 3 edit paths + breaker thresholds. 5 and 6 run parallel tracks (playbook repo creation is small; AST evaluation is a doc).

nothing here is authorized build work yet; seeds formalize individually.

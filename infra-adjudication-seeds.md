# infra adjudication seeds

status: seed, 2026-12-28. discussion/spec-seed stage; no builds until a seed formalizes into a spec and oz gives go. provenance: `spec-provenance/infra-adjudication-seeds-provenance.md`; full ruling record in code-standards playbook adjudications (2026-12-28).

ten related seeds (batch 1: seeds 1-6; batch 2, post-adjudication discussions same day: seeds 7-10) from one adjudication batch, kept together because sequencing between them is the open question. each seed: rule, current state (verified 2026-12-28), shape sketch, open questions, cost guess. cost guesses are tacitus framing, unratified.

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

current state: conventions verb surfaces 98 ratified entries authored in casu `src/conventions.js` (short + minimal forms), doctor-verified against kb anchors. AGENTS.md core-only since 2026-12-28 (1.5kb, casu reveals the rest). playbook repo slice 1 live (84 entries, 67 ratified). sync slice built 2026-12-28: `casu conventions sync-report` compares registry vs kb files/anchors vs AGENTS core (core-only, casu pointer, no provenance in core) vs playbook entries (fit grade incl. none, divergence for partial/stretch), names drift, fixes nothing. playbook->registry generation not wired; that plus entry migration remain open.

shape sketch: playbook repo holds entries in ratified format; verb source becomes generated/synced from playbook repo (build step or vendored snapshot with commit stamp, stale labeled); doctor checks across repo boundary (entry exists, grade present, divergence present for partial/stretch, short-form budget); drift guard three ways — playbook vs kb conventions vs AGENTS.md core (same rule, three surfaces, one canonical per layer). subagent briefs carry `casu conventions <types>` output; brief template change, not code.

open: sync mechanism (submodule, vendored copy + doctor freshness, or verb reads repo checkout directly — laziness/availability on vm), which entries migrate from kb conventions to playbook vs stay kb (process/deploy/ui conventions are not code tactics), repo name/org placement (casuconsulto org default), discord feed evaluation at creation.

cost guess: repo + entry migration is adjudication-paced, not engineering-paced; sync + doctor one feature set once format settles in practice.

## 6. enforcement teeth + doctor AST checks

rule: readme/docs lint failures block uniformly (documentation first-class). empty-catch and switch-over-kind block in new code, legacy named debt convert-on-touch. doctor checks walk syntax trees where possible; regex lint is not maintainable. discussion owed post-adjudication.

current state: readme lint/freshness are doctor summaries, nag-shaped; empty catches exist in casu src (casu.js, vault.js — legacy instances); conventions doctor is structural (map/anchor checks), no code-shape lint yet.

shape sketch: per-language AST options evaluated before building (js/ts: bun parser / typescript compiler api / tree-sitter; go: go/ast; c#: roslyn analyzers in deck; python: ast module). block-new needs a baseline: doctor records legacy instances by file+hash, new instance = block, legacy = named debt count. readme/docs uniform block needs the gate surface defined (doctor exit, deploy gate, or both; prod vs preview deadlines like embed gate).

open: which repos/languages first, baseline storage, false-positive budget (empty catch with comment = intentional?), who adjudicates lint exceptions.

cost guess: evaluation doc first (discussion oz asked for), then one language pilot (js, casu itself) before generalizing.

## 7. history/versioning as general casu practice

rule: one current ruling per topic; superseded rulings exist only in versioned history, never inline competing with the current body. history discovery via an adapter that greps history for older rulings. purpose: prevent conflicting-ruling retrieval — three superseded entries retrieved as if coequal. private github repo for recoverability, apparatus for agents primarily, not publication. architecture: overarching repo + subrepo per information source; text-only corpus discounts repo-of-repos costs. current = body, goal = twin, provenance = own twin, separate views, interleave opt-in only.

current state: provenance twins already enforce body-current/provenance-separate in casu kb (doctor-checked); memory and AGENTS.md still carry superseded-inline entries with dates; rag indexes kb bodies, twins excluded from default ranking. no history-grep adapter; git log/blame is the manual route.

shape sketch: history adapter verb (casu history <topic>) grepping git history across the overarching repo + subrepos, returning superseded rulings labeled historical with superseded-by pointer where known. migration: each information source (kb, specs, playbook, memory topics) becomes a subrepo or a directory with its own history boundary; doctor flags inline superseded/competing entries in bodies (kb-provenance detector is the precedent, widen scope).

open, design around: submodule pinning/bump friction (every subrepo commit needs a parent bump or the overarching repo lies about current state), cross-source history grep (adapter must search all subrepos, dedupe, order by date), multi-commit atomic changes (a ruling touching kb + playbook + AGENTS cannot be one commit across subrepos — needs a change-id convention linking commits), permissions (private repo, agent credentials, what is too private for github at all — recovery/health material never leaves the room, so source selection is a privacy gate, not just organization).

cost guess: adapter verb small; repo restructuring is the expensive part and mostly migration discipline, not code. sequencing: adapter first against existing repos proves value before any restructuring.

## 8. queue mechanism extraction (api + mcp)

rule: the adjudication queue becomes a mechanism provided by api.casuconsulto.click with an MCP control surface. rule feedback in the infra rules view enters as an adjudication candidate; lighter weights exist — thumbs/note approve-disapprove notation surfaced at next briefing/discussion without full adjudication. daily standup chat exists (646f3d66), format/schedule ratified there, crons live; the queue feeds it.

current state: queue mechanisms exist per system (agent queue ticketing, lane briefs, elicit sessions, conventions miss log); adjudication queue itself was a file in the playbook workspace. casu-mcp exists as shared MCP server with per-property endpoints.

shape sketch: queue service records — id, kind (adjudication candidate / thumbs-note / task), source surface, payload, state (queued / surfaced / ruled / parked / done), weight, history. api endpoints + MCP tools over the same store (per-service sqlite). infra rules view feedback writes candidates; standup reads surfaced-next items; thumbs/notes attach to rule ids and surface in briefings. mechanism-not-number presentation: full queue visible upfront, worked one at a time.

widened 2026-12-28 (first weekly meeting): the tracker is for infrastructure items generally, not only adjudication — the infra twin of the daily-todo tracking that already exists. any item that waits, blocks, or needs a decision/eyeball/flip/audit gets a record with a state; anything that happens on it appends an update event and can flip state; attachments ride on the item; the system handles the consequences — routing output to the relevant side chat, surfacing waiting items in the standup/weekly queue batch, aging repeats, closing on verified completion. motivating failure, same meeting: a queue item presented from stale chat/memory state (supervisor cutover already approved and stuck mid-adoption) because item state lived in conversation, not in a tracker anything could query.

open: relationship to existing agent queue (extract/generalize vs new service beside it — second-consumer trigger says generalize), auth for MCP writes, who can enqueue (oz, tacitus, surfaces), park/hold classification by blocker mutability as queue state.

cost guess: service + api + mcp two feature sets; rules-view and standup wiring incremental. depends on seed 1 registry for its infra section, not blocked.

## 9. infra dashboard clone

rule: dashboard-shaped tracking surface in infra, components geared to infra information, mirroring how the life dashboard tracks oz's day. ruled components: progress viewer + overarching section (seed 2), limits interface (seed 3), rules view (seed 8 feedback), central error viewer (seed 4), queue/thumbs (seed 8), dispatch sections (seed 1), standup feed (seed 8).

current state: infra panel exists (doctor, problems, hosts, dns, auth sections, tab layout); life dashboard is a separate space with its own refresh. no infra today/standup-shaped view.

shape sketch: not a new app — a dashboard tab/section composition inside infra built from the dispatch registry (seed 1), each component a registered section with summary + drill-down. standup feed renders the daily async-note state; current-vs-goal separate views per seed 7 rule.

open: summary contract per component (one-line state + count + names, per standup format), refresh model (snapshot-delta pubsub vs request-time), mobile shape (units get panes).

cost guess: composition is cheap once components exist; building it before seeds 1-4/8 means hand-wiring the exact thing seed 1 forbids. sequence last among infra seeds, as assembly.

## 10. ux/ui standardization + component registry

rule: five named anti-patterns — interface-scrolling, chrome crowding, delivered-below-promised, mobile-retrofit, affordance invisibility. a component design language followed first, distinct from hub visual language: which components, when to use each, how. component registry includable by SSR or client property; registry exposes a caps-like documentation service (name a need, registry matches component + usage). inventory: estate-wide census first, then harvest from infra.

current state: census complete 2026-12-28 (playbook workspace census/: holistic, infra-dashboard, properties, synthesis). registry exists for identity/chrome only (themes COMPONENTS.md slice 1, theme-selector + pet live); structural components hand-rolled per property and the five anti-patterns live in that structural layer. infra: catalogReader is the sole reusable component (~10 uses), COLLECTOR_VIEWERS the dispatch precedent, static PANEL_TABS (15 tabs) hand-wired, no theme selector; progress/limits/rules components nonexistent — build, not harvest. duplication: 3 list-detail mechanisms, 3+ filter mechanisms, autocomplete=off violations in sigsegv/toys/blog (enforcement hardchats only). no-js base accidental via native elements; dashboard is a blank shell without js. family presence across 74 dirs: search-filter 61, form 52, card 47, expandable 40, modal/sheet 40, theme-selector 32, tab/pane 15, kanban 3. dashboard clone (seed 9) = dashboard inventory on infra switching structure, not page-shape copy. registry candidates named in census synthesis. next per oz sequence: harvest from infra — catalogReader, dispatch precedent, status language first.

shape sketch: census first (what components exist across the estate, where, how divergent), then registry entries declare component, purpose, when/how, anti-patterns it prevents, render contract for SSR and client inclusion, theme/palette hooks. documentation service over the registry (query by need). doctor/lint checks anti-patterns where checkable (seed 6 AST discussion applies to ui shape checks too).

open: census method (code scan + screenshot inventory), component granularity, SSR/client dual-render contract (same renderer two outputs, static-fallback precedent), versioning of components across properties (module-update-not-release applies).

cost guess: census done; registry + docs service two feature sets; adoption per property incremental convert-on-touch. census can start any time, independent of infra seeds.

## sequencing (confirmed by oz 2026-12-28, first weekly meeting)

dependencies: seed 1 (dispatch registry) makes 2/3/4 sections drop-in instead of hand-wired; building sections before the registry repeats the violation oz named. seed 5 is independent of infra work and paced by adjudication. seed 6 evaluation is discussion-first by oz's own scheduling.

suggested order when oz directs build: 1 panel registry -> 3 browse-only limits (inventory proves value, no edit risk) -> 2 progress viewer -> 4 error apparatus (auth/redaction design longest) -> 3 edit paths + breaker thresholds -> 9 dashboard assembly last (composition of the above, hand-wiring it earlier repeats seed 1's violation). parallel tracks: 5 playbook repo (adjudication-paced), 6 AST evaluation doc, 7 history adapter against existing repos before any restructuring, 8 queue service (standup already live and hungry for it; its infra section waits on seed 1, api/mcp do not), 10 component census sweep any time.

nothing here is authorized build work yet; seeds formalize individually.

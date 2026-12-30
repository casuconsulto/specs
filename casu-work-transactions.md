# casu work transactions

status: slice 1 built 2026-12-28 (casu bc40c32): casu-shell repl, tx open/do/turn/close/abort/list/show, close modules git-commit/git-push/session-summary, lazy repo footprint, refusal modes, content-addressed outputs. tests 7/7, dogfood tx recorded+aborted (close-commit would sweep shared dirty tree). later slices built 2026-12-28: property modules, conventions at tx open (path inference), directory scope snapshot/diff, bypass doctor informational flag, session-summary wiki write kb/session-summaries.md. remaining: shared-scope parent reconciliation, scope kinds service/registry/queue/calendar. provenance: `spec-provenance/casu-work-transactions-provenance.md`.

## rule

any and all work in the system has a pathway through casu; first step of work is running casu. work happens inside transactions: open, record, commit. conventions surfacing, audit, provenance, and close behavior attach to the transaction instead of depending on discipline.

## capture streams

- chat turns: each turn (oz message + tacitus response) summarized into the open transaction; summary is the intent layer, raw turn stays in chat history linked by chat/message id.
- actions: executed through casu, `casu do --provenance "string" --command "command line"` (or `--provenance-file file.md`). casu runs it, records command + declared provenance + return value/exit + output summary, attached to transaction and spawning turn. provenance declared at execution time, exact, queryable ("every action under spec x" is a lookup).
- casu commands inside a transaction recorded with args + return value.

## nested transactions, close semantics per level

- chat session transaction (outermost): closes by summarizing the session into the agentic wiki.
- task transaction: spans chats when work relays; closes by committing changed files with a message provided at close.
- feature set subtransaction: closes by pushing uncommitted changes.
- abort at any level names its state without unwinding outer levels.

## close modules

close is a dispatch table of modules, not a fixed script. tasks may not involve a repo yet; casu detects what was done during the transaction (footprint: recorded actions, files changed, git state per touched repo, deploys, turn summaries) and autoruns modules whose scope + conditions match, in declared order, results recorded in the seal.

module declaration: scope (repo / paths / chat session / estate / property / service), conditions (predicates over footprint + action record + turn fields; working with a repo is one condition kind that can trigger an action type, alongside deployed -> verify-live, wrote-spec -> provenance check, new-repo -> discord-feed evaluation, decisions -> wiki summary), close action, flag class on failure (error/warning/informational). action types can declare prerequisites: commit/push actions require repo presence/modification; prerequisite unmet = action inapplicable, not failed.

standing rules become modules: commit-per-feature-set, push-at-settle, specs-same-turn, discord-feed-evaluation-on-new-repo, readme-maintain-as-you-go, verify-live-after-deploy.

## core vs property

core defines base actions transactions can perform via its modules (commit, push, summarize, verify, notify, record) and the declaration grammar (scope, condition, action kinds). core concerned only with core things.

per-property modules extend: custom actions (new operations in the property's ecosystem), custom conditions (trigger predicates core doesn't know), custom scopes (units core doesn't model), and translation of core operations into the property's ecosystem form (core "push" -> deck publish channel; core "summarize" -> wiki node format). contract fidelity, mechanism fluidity.

doctor validates declarations against core grammar; unknown scope/condition/action kinds fail loud at declaration time.

## already / partial / missing

already: casu front gate/librarian nominal; per-verb audit append; lane briefs, queue ticketing, miss log are transaction-shaped fragments.
partial: audit records verb + ok, not args/return/state-diff; no transaction id threading; work outside casu invisible except narration.
missing: transaction lifecycle, `casu do` exec wrapper, turn-summary contract, footprint snapshot/diff, close module dispatch, declaration grammar + doctor validation.

## casu-shell

capture mechanism: casu-shell, a casu module the shell drops into when entering a task, for tracking work. shell session is inside the transaction; every command captured automatically (command, cwd, exit, output summary, timestamp). capture boundary physical: inside = recorded, outside = bypass flagged. environment carries transaction id so casu commands/git hooks/driver attach themselves. subtransactions as shell nesting: exit feature set = push semantics, exit task = commit, exit session = summarize.

user is tacitus, not oz (oz 2026-12-28: muscle memory doesn't matter) — own repl designed for agent use, not a wrapped human shell: structured command input, structured returns, provenance native per action, conventions surfaced in-band at task entry, no interactive-program compatibility burden.

## open, sequenced

capture-boundary enforcement settled oz 2026-12-28: bypass refused where casu can refuse (casu-mediated surfaces require open transaction + provenance), flagged elsewhere (doctor compares estate state vs transaction records, unrecorded commits/deploys/changes flag by class). refusal modes settled oz 2026-12-28: no provenance = refuse; dangling provenance pointer = warning flag, runs; no open transaction = refuse naming the open command; out-of-scope = informational flag. turn-summary contract settled oz 2026-12-28: structured fields for queryability (ask / decision / action, tacitus fills per turn, oz decisions verbatim in decision field), footprint settled oz 2026-12-28: lazy snapshot on first action in a scope — scope kinds beyond repos (directory tree, service state, registry records, queue, calendar, wiki nodes), each scope kind declares snapshot/diff adapter; cost paid only for touched scopes, diff catches side effects action record missed. concurrency settled oz 2026-12-28: shared scope = subtransactions of a common parent (parallel transactions touching one scope nest under a scope parent; attribution by action record, parent close reconciles footprint), return storage settled oz 2026-12-28: hash + summary + tail inline, full output content-addressed side store (dedupe free, retention separate), commit gate settled oz 2026-12-28: error-class close failure refuses seal (transaction stays open, fix or abandon named), warning/informational seal with flags recorded. discussion sequence complete; next formalize spec on oz go.

## progress surface

tasks and delegates are trackable: current state is queryable, never inferred from process liveness. "update?" is answered from the tx record — phase, meter, failures, next step, last-event age.

- progress events: `casu tx progress <tx-id> --phase <name> [--done n --total n] [--note "..."] [--state running|blocked|failed|done] [--next "..."]` appends a structured record `{at, phase, done, total, note, state, next}` to the tx. unknown tx, unknown state, negative meter, total 0, done > total, and progress on a sealed/aborted tx all fail loud.
- status query: `casu tx status <tx-id>` renders phase, meter (done/total + percent), progress state, last-event age, blocked/failed notes, next step; `--json` is the machine shape. `casu tx status --open` lists every open tx with its latest progress summary — the standing "update?" apparatus. `--stale-after <minutes>` (default 30) sets the no-progress-event staleness flag; staleness is reported, never auto-aborted.
- delegate brief convention: briefs carry the tx id and the instruction to emit a progress event at every phase change (install resolved, model done, failure with exact error, render started/finished), with meters where the work has a countable total. cooperative workers update their own surface; no polling needed for them.
- witness poller (slice 2, built 2026-12-30): for work that cannot or will not report (remote installs, renders, third-party jobs), a tx declares surfaces and a witness diffs them against the snapshot persisted on the tx, emitting the same progress events only on change; on-demand query reads the tx either way. staleness means "no event in N minutes", and the dashboard reads the same record the chat query does, so the surfaces cannot drift.
  - declaration: `casu tx witness add <tx-id> --surface <kind>:<target>[?phase=P&total=N&pattern=R&field=a.b&label=L&next=N&state=S]...` with `--phase/--total/--pattern/--field/--label/--next/--state` flags as defaults across surfaces (query params are per-surface, flags override). kinds are small and composable: `dir` (file set + sizes; file count is the meter), `file` (exists/size/mtime), `log` (regex match count + last match; pattern required), `json` (field value; number or key-count is the meter), `proc` (cmdline substring presence), `cmd` (probe command exit + expected-pattern match). bad kind/target/pattern/total and unknown tx fail loud.
  - poll: `casu tx witness poll <tx-id>` snapshots now, emits an event per changed surface (phase/meter/note derived from the surface; meter reaching total is `done` unless `--no-complete`; probe errors are `blocked`; a watched process disappearing is `done`), and reports changed events or "no change" with last-event age. first poll emits a baseline event per surface. `list` shows declarations + snapshots; `remove <tx-id> <witness-id>|--surface <kind>:<target>` drops one.
  - run: `casu tx witness run <tx-id> [--interval seconds] [--max-polls N]` foreground loop, clean sigint; background use is the caller backgrounding it. no daemon framework, dumb supervisor: the poller holds no state beyond snapshots persisted with the tx, so kill/restart resumes with no duplicate events for unchanged surfaces. missed-deadline/stale stays report-only, nothing auto-aborts.

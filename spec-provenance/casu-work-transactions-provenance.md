# casu work transactions — provenance

oz 2026-12-28: "any and all work done in the system should have a pathway through casu. and the first step should always be running casu... transactional work, where you run casu, start a work transaction, then every casu command you run within that transaction (and maybe even every command if feasible) is recorded, alongside return value. when done with the work you commit the transaction"
oz: "command and chat turns are both things that should be captured... summaries of chat turns... attach the exact provenance using e.g. casu do --provenance "provenance string" (or file_with_provenance.md or whatever) --command "command line to run""
oz: "we could have the notion of transactions and subtransactions... per task, it could commit any and all changed files with a message that you provide when you close the task. per feature set, it could push any uncomitted changes. per chat session, it could summarize the whole session and store it in the agentic wiki"
oz: "tasks may not always involve working on something that is a repo yet. casu needs to be intelligent about detecting what is done during a system, maybe with a system of adapters or modules that can autorun at end if some conditions are met. and the modules can declare a scope they operate in"
oz: "core defines the base actions that transactions can perform via its modules; per property modules can define their own custom ones or extend existing ones, as well as translate those to their ecosystem... properties should be able to extend that operation set as well as define custom conditions under which they can be triggered. as well as custom scopes, etc."
tacitus framing: capture streams shape, footprint detection, module declaration fields, already/partial/missing, open list.

oz 2026-12-28: "we need to make casu-shell, a module for casu that the shell can drop into whenever you enter a task, for tracking work in"; "muscle memory doesn't matter, you'll be the one using it."

oz 2026-12-28: "it may not always involve working with a repo tho"; "working with a repo can be one condition that can trigger an action typ[e]"; "certain action types can have repo presence or modification as prerequisites"

oz 2026-12-30: "when i say update, i almost never want 'still running' as a response, i want an actual update. it's like the task handler thing we were designing for the router on casuconsulto and what not, the idea is that tasks should be trackable, with progress meters where possible, and an apparatus to query for current state, if possible."; "it should be the same thing with delegates and what not as well"; "we should be able to have a way to let subagents update a progress surface using casu tx or something like that. running things in the background, periodically polling the status, and updating casu status, either when something new happens or on demand"; approved slice 1 (progress events + status query + delegate brief convention, witness poller slice 2) with "yeah".
tacitus framing: progress event shape, status rendering, 30-minute default staleness flag, witness poller as slice 2.

oz 2026-12-30 17:47 cst, on slice 2 (witness poller): "go on slice 2".
tacitus framing: surface kinds (dir/file/log/json/proc/cmd), spec grammar, baseline event on first poll, meter-reaches-total = done, probe error = blocked, process-gone = done, foreground run loop with caller-side backgrounding.

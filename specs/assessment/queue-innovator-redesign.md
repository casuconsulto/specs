---
to: markus
from: oz
type: task
status: open
owner: markus
created: 2026-11-14 23:23 CST
---

# innovator redesign: standalone, hourly, with feedback

## problem
the innovator loop (item 1629) currently lives inside the watcher as `run_innovator_pass()` in queue-watcher.py, so it runs every 5-minute watcher cycle and texts oz every 5 minutes. too frequent. it has no config, no memory of oz's feedback, and no way for oz to steer it.

## the redesign
make the innovator a standalone system with its own schedule, its own config, and a two-way feedback channel so oz can steer it by text.

### 1. the innovator, standalone and hourly
- its own script, `innovator.py`, on the macbook next to queue-watcher.py and signal-relay.py.
- its own launcher script that runs every minute (systemd timer, 1 min). each time the launcher reads config (interval, paused, last run) and decides: if enough time has passed since the last run and it's not paused, it starts the headless antigravity session (the innovator agent). if not, it exits without starting anything. so the heavy agent only runs when it's actually time, and interval changes take effect within a minute.
- default interval: 60 minutes.
- on a run, the innovator reads: config, instructions, the logs it monitors (signal-relay logs, watcher queue entries, agent-projects library), and the feedback log.
- it analyzes for patterns, common failures, and improvement ideas. it logs new observations to the per-project running files in `agent-projects/innovator/<project>.md` (same as now) and updates the "last pass" heartbeat in `agent-projects/innovator/index.md`.
- if it found a new idea worth surfacing, it texts oz (via relay, `[for oz]`). if nothing new, it stays quiet. no "nothing found" text.

### 2. config: `agent-projects/innovator/config.md`
human-readable, read at the start of every run. fields:
- `interval`: minutes between runs (default 60).
- `focus`: which area to watch (default: all). values: all, queue, relay, interop, etc.
- `notify`: text oz when it finds an idea (default: yes).
- `paused`: kill switch (default: no). if yes, the launcher skips starting the agent.
- if config is missing or corrupted, the innovator falls back to defaults (60, all, yes, no) and logs a warning. it never crashes on a bad config.

### 3. instructions: `agent-projects/innovator/instructions.md`
free-form standing guidance, prose not settings. e.g. "don't flag the held-notice thing again, i already know about it." "pay special attention to duplicate items." the innovator reads this every run.

### 4. feedback inbox + interpreter (the agentic layer)
- **inbox:** `agent-projects/innovator/inbox.md`, append-only. when oz texts feedback, it lands here raw (timestamp + his exact words). single place feedback enters the system.
- **prefix:** oz's feedback starts with `[innovator]`. e.g. `[innovator] speed up`, `[innovator] focus on the queue`, `[innovator] good find`. the relay recognizes the prefix, routes the message to the inbox, and does NOT create a queue item or re-post it. add `[innovator]` to the relay's exclusion list (same as `ask:` and `[ans]`).
- **interpreter:** the watcher (markus-watcher) interprets inbox entries on its 5-minute pass. for each entry it decides:
  - parameter change → edit config.md. "speed up" = interval 60 to 30. "slow down" = 60 to 120. "focus on the queue" = focus: queue. "stop texting me" = notify: no. "pause" = paused: yes. "resume" = paused: no.
  - guidance → append to instructions.md. "don't flag x again."
  - rating → log it in `agent-projects/innovator/feedback.md` against the most recent idea sent. "good find" / "bad find."
  - can't tell → leave it and log that it couldn't interpret it.
- **acknowledgment (default-yes):** after interpreting, the watcher sends a reply back to oz (via relay, `[for oz]`) explaining what it understood. e.g. "got it — innovator will run every 30 minutes instead of 60." if oz doesn't correct it, that understanding stands. oz only speaks up if it got it wrong. keep the acknowledgment short (sms-friendly).
- the interpreter logs every interpretation (what oz said, what it understood, what it changed) so the reasoning is auditable.

## flow end to end
1. oz texts `[innovator] speed up` (sms → doma → signal group).
2. relay sees `[innovator]`, appends the raw message to inbox.md, does not create a queue item.
3. watcher (next 5-min pass) interprets it, sets interval to 30 in config.md, logs the interpretation, and sends oz an acknowledgment: "got it — innovator will run every 30 minutes instead of 60."
4. launcher (next 1-min tick where 30 minutes have passed since last run) starts the headless antigravity session; the innovator reads the new interval and follows it.

## what changes vs today
- remove `run_innovator_pass()` (and `read_new_log_tail()` if it's only used by the innovator) from queue-watcher.py. the innovator is no longer a function in the watcher. syntax-check queue-watcher.py after removal (this check is still outstanding from the 1629 follow-ups).
- new files: `innovator.py` (the innovator script), a launcher script (runs every minute, gates the agent session by config), `agent-projects/innovator/config.md`, `agent-projects/innovator/instructions.md`, `agent-projects/innovator/inbox.md`, `agent-projects/innovator/feedback.md` (ratings log).
- the watcher gains one job: interpret `[innovator]` inbox entries on its 5-min pass (and send the acknowledgment).
- the relay gains one prefix: `[innovator]`, routed to the inbox, on the exclusion list.
- the innovator's text to oz should say "reply `[innovator] good find` if this was useful" so the prefix is right there for oz to use.

## edge cases
- feedback arrives mid-run: inbox is append-only; interpreter processes in order; innovator reads config/instructions at the start of its run, so a mid-run change takes effect next run. no race.
- two conflicting feedbacks ("speed up" then "slow down"): processed in order, last one wins, both logged.
- interpreter misreads oz: it sends the acknowledgment explaining its understanding; oz corrects it if wrong (default-yes). the interpretation is also logged.
- innovator finds nothing new for hours: stays quiet. heartbeat in index.md still updates (so we know it's alive), but no text.
- oz replies to an idea without the `[innovator]` prefix (e.g. just "nice"): the relay won't route it to the inbox. for v1, the innovator's text includes the "reply `[innovator] good find`" prompt. a later refinement could treat a direct reply to the innovator's text as feedback even without the prefix.
- relay/doma down: feedback doesn't reach the inbox. innovator keeps running on last config. no crash. when relay recovers, queued feedback is processed.
- config missing/corrupted: innovator falls back to defaults and logs a warning.
- oz wants it off entirely: `[innovator] pause` sets paused: true. `[innovator] resume` turns it back on.

## updates
### 2026-11-14 23:23 — tacitus
filed from oz's direction. architecture agreed with oz in chat 2026-11-14 23:22 CST. this supersedes the scaffold approach in item 1629 (the watcher-added `run_innovator_pass` function) — the innovator is now a standalone script, not a function in the watcher. the 1629 follow-ups item (`2026-11-14-1935-self-improvement-loop-followups.md`) still holds the earlier proposal; this item is the approved redesign to implement.

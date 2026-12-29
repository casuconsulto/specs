# infra queue tracker (seed 8 slice 1)

status: slices 1-2 built 2026-12-28. api GET /casu/queue.json + aging.json, POST add/event/state, bearer CASU_QUEUE_TOKEN closed unset; mcp tri-surface declaration QUEUE_EXTENSION/queueMcpTools/handlers; aging verb stale idle >=14d. provenance: `spec-provenance/infra-queue-tracker-provenance.md`.

general infra item tracker, twin to daily-todo tracking: every waiting/blocking/decision item is a record with state; updates append as events.

## record

`{id, title, state, owner, events[], created, updated}` — state `open|parked|held|done`. parked = explicitly not now (oz choice); held = blocked by uncontrollable; distinct, never merged. events append-only `{at, kind, note, state?}`; state change is an event.

## surface slice 1

- store `snapshots/queue.json` in casu (env `CASU_QUEUE_STORE` override).
- verb `casu queue add|list|event|state` — add `--title --owner --state`, list `--state` filter, event `<id> --note`, state `<id> <state> [--note]`. unknown state/id fails loud.
- panel section `queue` via dispatch registry: counts by state, items grouped, parked/held labeled distinctly.

## later slices

api + mcp control surface, standup/weekly surfacing, routing output to side chats, aging, thumbs/note adjudication candidates, attachments.

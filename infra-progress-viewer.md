# infra progress viewer

status: slice 1 built 2026-12-28. seed 2 formalized.

provenance: `spec-provenance/infra-progress-viewer-provenance.md`.

## rule

progress-counter observability default for queue/loop/schedule things. infra gets a reusable progress viewer component plus one overarching progress section enumerating all active reports.

## record

`{id, owner, label, done, total, updated, terminal}` — terminal null while active, else receipt string (done/failed/aborted + note). started recorded on first report. stale = updated age over threshold, labeled, last state held.

## store

one store, `snapshots/progress.json` in casu (broker-shaped exception named: shared progress db; file store slice 1, sqlite when producers multiply). producers report via `casu progress report --id --owner --label --done --total [--terminal]`, enumerate via `casu progress list`. unknown/malformed fields fail loud.

## viewer + section

`progress-viewer` component in casu component registry, builders ssr/client/enhance, same props contract. glyph+text+whole percent, never color alone. panel `progress` section registered in section dispatch registry, authed, lists active + recently terminal, stale labeled.

## later slices

producer wiring (deploy driver, rag index, delegate ingest, cron), pubsub deltas no idle polling, retention, api intake for remote producers.

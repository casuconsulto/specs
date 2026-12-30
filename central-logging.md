# central structured logging

status: ratified shape 2026-12-29, slices 1-2 built same day. design beyond the ratified calls is inference until ratified at point of use.

provenance: [provenance/central-logging.provenance.md](provenance/central-logging.provenance.md)

language: javascript on bun (server module + cli verb); sqlite store via bun:sqlite with node:sqlite fallback so the cli loads under node too. no new python.

## idea

every property reports structured log events to one central apparatus at casuconsulto.click; casu consults them by property, kind, and fingerprint, and aggregates them into problems/advisory. regular logging plus a regular log-consult practice: debugging briefs cite log lines, causes are marked PROVED or GUESS, and no fix ships on a guess dressed as a proof. la.logia is the local aspect (casu-deck daemon sink/viewer); the central apparatus is the estate aspect. the existing errors store (fingerprint-deduped counts) is the aggregate precursor; this apparatus keeps the raw lines the aggregate summarises.

## event schema

one event is one json object:

- `ts` — iso8601 instant the event happened at the producer (server stamps `received_at` separately; clock skew is visible, never silently corrected).
- `property` — registry slug of the reporting property. attribution comes from the bearer token, and the body's property must match it.
- `level` — `error` | `warning` | `info`. `debug` is rejected at ingest: debug stays local (la.logia / property-local), never central.
- `kind` — namespaced machine kind (`fetch-fail`, `unit-failed`, `deploy.verify-fail`), stable across messages; kinds are the aggregation key alongside fingerprint.
- `msg` — human line, redacted at ingest as a backstop (producer redaction is the real boundary), capped.
- `fields` — optional flat-ish json object of structured context; redacted and size-capped at ingest.
- `trace` — optional correlation id (tx id, request id, deploy token label) joining lines across properties.
- `fingerprint` — computed server-side from property+kind+normalised msg (digits collapsed), same normalisation as the errors store, so a log line and an error record for the same failure share a fingerprint.

unknown levels, missing property/kind/msg, oversized batches, and debug events fail loud at ingest with a named error; nothing is silently dropped or coerced.

## ingest

`POST /casu/logs/ingest` on api.casuconsulto.click (casu server module). body: one event or `{events: [...]}` (batch cap 100). auth: per-property bearer token — one token per property, no estate-wide wildcard; unconfigured property = ingest closed for that property, 401, never open. rate bound per property per minute, same shape as errors intake. response: accepted count + fingerprints, so a producer can cite its own lines later.

tokens live outside git: server var `CASU_LOGS_TOKENS` (json map) or token file `CASU_LOGS_TOKENS_FILE` / default `logs-tokens.json` beside the store. read access (consult endpoints) is a separate read token, never a producer token.

## store, retention, rotation

sqlite, one table `events` + indexes on (property, ts), (fingerprint), (kind, ts). store path var `CASU_LOGS_STORE`, default `snapshots/logs.db` beside the errors store.

retention by level, rotation as events age out:

- `error` / `warning`: 180 days.
- `info`: 30 days.
- `debug`: never stored centrally.

rotation is a named operation (`casu logs rotate [--apply]`, dry-run default) deleting aged rows per level and vacuuming on apply; aggregates (fingerprint counts in problems view) are computed from retained rows, so a problem older than retention ages out with its lines — the errors store remains the longer aggregate memory.

## consult surface

- `casu logs <property> [--since <iso|Nd>] [--level L] [--kind K] [--fingerprint F] [--limit n]` — raw lines, newest last for reading order, each line citable by id + fingerprint.
- `casu logs problems [--since Nd]` — aggregate: per property/kind/fingerprint count, first, last, levels; this is the feed problems/advisory consumes (aggregates, not raw).
- `casu logs rotate [--apply]` — retention rotation.
- `casu logs ingest` — local/manual event entry (same validation path as http ingest).

cli reads the local store by default; with `CASU_LOGS_URL` + `CASU_LOGS_READ_TOKEN` set it consults the central apparatus over the authed read endpoints (`GET /casu/logs/events.json`, `GET /casu/logs/problems.json`). same output shape either way.

## la.logia relation

la.logia (local, casu-deck) forwards `error` + `warning` events up to central ingest under its own property token; `info`/`debug` stay local. forwarding is store-and-forward with the local store as buffer: central unreachable never blocks local logging, and forwarded events carry the local event id in `fields` so a central line traces back to the local record. slice 1 defines this contract; the forwarder itself is a later slice in the deck lane.

## problems/advisory consumption

problems/advisory consumes `logs problems` aggregates: a fingerprint with rising count or a new kind is a problem candidate ranked by the existing band rules; advisory assignments cite fingerprint + first/last + count, and the fix brief opens the cited lines before proposing a cause.

## consult practice

kb: `kb/log-consult-practice.md` in casu. short form: open every cited line before citing it; mark each claimed cause PROVED (a log line or test shows it) or GUESS (inference); state fix economics (what the fix saves vs what it stops); prefer a same-day unchanged-version control before blaming a change; a debugging brief that cannot point at lines is a guess brief and says so.

## slices

1. event schema, sqlite store, ingest endpoint + per-property auth, consult verb + problems aggregate, rotation, spec + practice kb. (built 2026-12-29)
2. property producer helper (`src/log-producer.js`, dependency-free, debug local, buffered never-throw), top-property token enrollment (`casu logs enroll`), errors/queue/problems/advisory consuming the aggregate, panel logs section, doctor new-kind flags. (built 2026-12-29; la.logia forwarder remains deck lane)
3. producer wiring inside the bun estate (built 2026-12-29: vendored helper in host-router, ModuleHost forwards host failure events + ctx.log per tenant under enrolled property tokens, token map file on box mode 600); la.logia forwarder contract stub + deck relay note (kb/la-logia-forwarder-relay.md, build deck lane); expiry/retention surfacing remains.

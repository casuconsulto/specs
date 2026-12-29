# infra central error apparatus

status: slices 1-2 built 2026-12-28. http intake POST /casu/errors/report per-surface bearer (CASU_ERRORS_TOKENS json / CASU_ERRORS_TOKEN), closed unset, 60/min/surface; acknowledge verb writes known-kinds; retention prune 90d/1000 fingerprints dry-run default.

provenance: `spec-provenance/infra-central-errors-provenance.md`.

## rule

central error reporting apparatus all surfaces report to; la.logia is the local/desktop aspect and prototype, casuconsulto.click needs its own. one record vocabulary both sides. error log (things that broke) separate from audit log (actions taken), cross-linked by id where both exist.

## record

`{fingerprint, surface, kind, message, severity, first, last, count}` — fingerprint = sha256(surface|kind|normalized message) truncated, dedupe by fingerprint not title. repeat reports increment count, move last, keep first. message truncated, obvious secret-shaped tokens redacted at intake; context redaction stays producer duty.

## store + intake

one store, `snapshots/errors.json` in casu (file store slice 1, sqlite when producers multiply; env `CASU_ERRORS_STORE` override). intake slice 1 is local: `casu errors report --surface --kind --message [--severity]`, enumerate `casu errors list [--surface] [--kind]`. unknown/malformed fields fail loud. no external deploy in slice 1; authenticated per-surface http intake is slice 2 (auth/redaction longest pole, seed open).

## viewer + doctor

panel `errors` section registered in section dispatch registry, authed, grouped by fingerprint, count + first/last, silence holds last state. doctor flags new error kinds informational (kind absent from `snapshots/errors-known-kinds.json` when present; all kinds new until acknowledged list exists) — visible, never debt-blocking.

## later slices

http intake authenticated per surface + rate bounds (seed 3 limits), la.logia forwarding/mirroring, retention, alerting vs browse-only, acknowledge verb writing known-kinds, producer wiring per surface.

# doctor service

status: ratified shape 2026-12-30, slice 1 built same day.

provenance: [provenance/doctor-service.provenance.md](provenance/doctor-service.provenance.md)

language: javascript on bun. no new python.

## idea

doctor is a background service, not a terminal command that runs
tests inline. the full battery runs in the background (task/cron
cadence plus on-demand kickoff), each check is its own independent
promise, and results land in a system store with a last-good-at
timestamp per check. a terminal/shell invocation runs no tests: it
requests the service kick off the battery, reports what the store
already knows (with ages), and can subscribe/wait on individual
checks as their promises resolve.

## checks

dispatch table, one entry per check; unknown check names fail
loud. slice 1 checks:

- `core` — registry/debt inventory (sync doctor core).
- `dns` — registry host resolution, parallelised with bounded
  concurrency (8, proven; 16 throttles DoH egress to all-unchecked), per-host resolver timeout; background budget,
  no 15s terminal deadline. unchecked hosts are named, never
  claimed ok.
- `auth` — live auth surface probe.

each check declares whether it can block state-changing work
(`blocking`) and its freshness window. adding a check is a table
entry, not a new code path.

## store

json store, default `~/.cache/casu/doctor-store.json`
(`CASU_DOCTOR_STORE` overrides), written atomically as each check
resolves — never only at battery end. per check: state
(`pending|ok|error|never-run`), started_at, finished_at,
last_good_at (last completed result, kept across later failures),
last_error, and the result summary. a failed re-run never erases
the last good result; staleness is age of last_good_at, labeled,
never silently current. force approvals are recorded in the
store (`forces[]`).

## surfaces

- `casu doctor` / `casu doctor status` — store report + kickoff
  request; runs no tests in the terminal.
- `casu doctor kickoff` — request a background battery run
  (detached), return immediately with pending checks.
- `casu doctor run [check...]` — foreground battery; the
  cron/task entry and explicit operator path.
- `casu doctor wait <check> [--timeout-ms N]` — subscribe: resolve
  when that check's promise lands in the store.
- `casu doctor gate --class <class> [--force --approved "..."]` —
  gate evaluation (below).
- `casu doctor --full [project]` — legacy inline full report.
- shell-state carries pending/stale/last-good summary; shell
  kickoff is a store/service request, not test execution.

background cadence: task-directory job `casu-doctor` running
`casu doctor run` on an interval, overlap-skip.

## gate policy

reads never wait and never nag. state-changing work: if a
blocking check that could prevent it is still pending (or stale
past its freshness window), nag and refuse (exit 126, remedy
named); forcing requires explicit approval (`--force --approved
"<words>"`), recorded in the store with class, pending checks,
and timestamp. a completed check reporting red is reported, not a generic
gate block (standing debt would block everything); degraded
(all-unchecked) counts as pending-equivalent. specific gates
(deploy dns) remain specific.

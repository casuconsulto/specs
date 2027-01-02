# capture record — gloss tiers, scrubbing, streaming output

status: proposed, partial build 2027-01-02 (tx
`tx-6caa1b4a2ee9`). not done: bypass warning presentation
remains explicitly open (below), so full acceptance cannot
pass and this spec does not move to done.
dependencies: none. unblocked.
languages: go (cash capture), javascript (casu store/record).

expectations (ratified oz 2027-01-02): cash is the capture
surface, tx is the record, output mostly not stored.

- capture every command run in a tx-bound cash session,
  including delegate exec; retain detail by gloss tier, tier
  retention not capture.
  - casu commands: structured verb/args/outcome.
  - known tools: classified gloss + extract table below +
    dirty-tree delta.
  - unknown commands: scrubbed cmd+argv, cwd, exit, duration,
    generic gloss, dirty-tree delta. unknown is never assumed
    read-only for enforcement.
  - read-only noise: captured/counted, repeats collapsed
    within 10m per cmd+argv+cwd, latest retained in detail,
    count on the retained record.
- gloss taxonomy layered: core set now (table below), broad
  entries added as data when history frequency shows a tool
  is common, friction promotes the rest. taxonomy is
  inspectable/correctable data in both implementations
  (javascript `GLOSS_TAXONOMY`, go `glossTaxonomy`), not code
  constants scattered at call sites, because classification
  is load-bearing under refusal.
- gloss extract table, per core class:
  - git: subcommand class (read/write/publish), pathspec,
    commit hash parsed from commit output, dirty delta.
    git add/commit are git-write, never read class.
  - tests/builds: runner, target, pass/fail counts parsed
    from output, duration.
  - deploys: property, channel, outcome, url if emitted.
  - file-mutation/destructive: paths touched.
  - network: host + method class only; never headers/body.
  - casu: verb + args + outcome.
  - read-only: counted/collapsed as above.
  - unknown: generic gloss + scrubbed argv + dirty delta.
  - dirty delta: git porcelain path set before/after for
    non-free classes in a repo; contested attribution is
    spec 3, not claimed here.
- delegate exec capture channel, concrete: delegate job runs
  cash with `CASU_TX_ID=<tx>` and `CASU_DELEGATE_JOB=<job>`
  in env; cash binds actions to that tx (identity = tx owner
  delegate:<job>, checked by bound lookup), forwards each
  captured action synchronously via \`casu lifecycle exec-post
  --tx <id> --job <job> --capture <json>\` into the tx record.
  session-bound work binds by owner terminal:<session> via
  `casu tx bound --session`. failure mode: if forwarding
  fails, cash records a `capture-gap` history entry with the
  error; if a delegate/terminal/machine tx reports progress
  with zero captured actions, status raises a `capture-gap`
  anomaly — capture unknown, never silently `actions: 0` as
  if no work happened.
- scrubbing layered by gloss tier, fail closed: structured
  fields scrubbed by schema, declared safe args retained,
  others typed placeholders (e.g. `--token <secret:len=40>`);
  unknown commands pattern-scrubbed for token formats,
  credential-ish `key=value`, url userinfo/query secrets,
  auth headers; per-arg cap 256 chars with truncation named;
  env values never captured, names only; credential-shaped
  unmatched values become placeholders, never retained.
  history.jsonl stores scrubbed commands only.
- output streaming always: byte count and hash incremental,
  never whole-output buffering. retention pinned layered by
  trigger:
  - inline short output: 4kb / 50 lines, whichever first,
    scrubbed.
  - large output: metadata only (hash, bytes, exit, signal,
    duration), tail excerpt last 2kb scrubbed labeled with
    total bytes, worker summary if retention needed. the
    summary is the retention, not the output.
  - explicit-retain blob: cap 10mb, expiry 30d, renewable
    by re-retain/renew.
  - failure-evidence blob: cap 1mb, expiry 7d.
  - over cap: truncated blob, truncation labeled, full-stream
    hash retained; never silent partial pretending whole.
- blob store home/ownership: casu-owned, under the tx store
  (`<tx-store>/blobs/<sha256>` + `<sha256>.json` meta with
  trigger/caps/expiry), referenced from the action record.
  expiry mechanism: prune-on-write (recordCapturedAction)
  plus explicit `casu tx blobs prune`; expired blob + meta
  removed, pruned hashes reported.
- unbounded acceptance case: unbounded `yes` stream —
  capture streams, inline/tail/blob buffers cap flat, action
  shows running with heartbeat/elapsed/bytes-so-far, kill
  records signal + totals + honest summary. blob retention
  only on explicit request or failure trigger, still capped.
- tx-session binding: tx opened in a cash session binds to
  it; script/delegate owners bind to process/job (owner
  binding spec); captured actions accrue without worker
  reporting discipline.
- auto status authority layered by field: intent fields
  (phase, next, blocker) from worker progress notes; fact
  fields (last concrete thing done, files touched, freshness,
  exit outcomes) from captured actions; conflicts promote as
  anomalies; silence past threshold reads stale/idle, never
  still-running. status exposes lastConcrete/filesTouched/
  freshnessMs/lastExit directly.
- enforcement layered by command class: read-only free;
  ordinary writes with no tx allowed and bypass entry
  recorded + counted (`bypass.jsonl` in tx store,
  `casu tx bypasses`); destructive/deploy/git-publication
  refuse without tx with remedy; explicit override recorded
  with reason, never invisible.
- OPEN, excluded from partial build: bypass warning
  presentation. recording/counting above is built; how the
  warning is presented is not designed or implemented in
  this slice and stays an open question for oz. acceptance
  below that depends on presentation does not pass yet.

current-state delta (audit tx `tx-7e7097683078`): cash
recorded every command to local `history.jsonl` raw and
unscrubbed, tx state not id; tx `actions` only from
`casu do`; exec.post forwarded only git-push/file-event
commands; 121 of 132 open tx `actions: 0`; delegate exec
uncaptured; classify 7 coarse classes, unknown = read;
`doAction` stored raw command + full output, buffered whole
output, always wrote full output to side store; ordinary-
write bypass not recorded; overrides unrecorded env
dismissals.

partial-build evidence (2027-01-02, tx `tx-6caa1b4a2ee9`):
javascript `src/capture-record.js` + transactions wiring +
cli (`tx do --retain`, `tx bound`, `tx bypasses`,
`tx blobs prune`, exec-post capture/session/job/override);
go `capture.go` + classify/record/exec integration in cash.
commits: casu `05fcb61`, casu-shell `ed6dec6`, specs
`6dc9a3a`, all pushed pathspec-only; cash binary rebuilt to
`~/.local/bin/cash` and live-verified.
tests: javascript capture-record 14/14, transactions 43/43,
progress 25/25, tx-lifecycle 16/16 (separate runs); go
`go test ./...` pass (full suite, twice).
live proof, scripted cash session in scratch tx store:
session-bound tx recorded 8 actions across casu/read/write/
git-write/unknown/file-mutation tiers with extract fields
(git pathspec, cp paths, dirty delta `b.txt`), secret argv
stored only as `<secret:len=40>`, grep of scratch store +
history clean, status answered lastConcrete/filesTouched/
freshnessMs/lastExit from captured actions, no-tx write
recorded exactly 1 bypass entry. unbounded `yes` for 4s:
running heartbeat records at ~203mb/435mb/642mb bytes-so-far,
history file 617 bytes, output disk flat past caps.
spec stays proposed until warning presentation is ratified
and built, or oz splits it into its own spec.

acceptance (objective):

- scripted tx session running casu/known/unknown/read-only
  commands yields action records per tier with extract
  fields; `actions: 0` on a session that ran commands is
  impossible.
- delegate exec inside a tx-bound job appears as actions via
  the channel above; forwarding failure / progress-with-zero-
  actions surfaces capture-gap, never silent zero.
- secret-shaped argv fixtures (flags, url userinfo/query,
  auth headers, env-prefix assignments) appear in records
  only as typed placeholders; grep of store/history finds no
  fixture secret values.
- unbounded stream runs bounded: memory/disk flat past caps,
  running bytes-so-far, kill records signal + totals.
- large-output command stores metadata + tail + summary, no
  full output unless explicit retain or failure trigger;
  blob entries carry cap/expiry and expire (prune proven).
- no-tx ordinary write records a bypass entry;
  destructive/deploy/git-publication without tx refuses with
  remedy; override path records reason.
- status/report answers last-concrete-thing-done, files
  touched, freshness, exit outcomes from captured actions
  alone in a scripted session; missing fields fail acceptance.
- OPEN: bypass warning presentation — no acceptance claimed.

open questions (oz ratification needed):

- bypass warning presentation (excluded piece above).
- taxonomy promotion threshold: history frequency count that
  earns a known-tier entry.
- contested dirty attribution resolution (spec 3).

# la.logia — log aggregator + viewer

status: spec, 2026-12-26. not built.
la.logia is a casu-deck module that aggregates every deck
log source into one structured stream and renders it:
a viewer window, error surfacing, and the same stream
behind diagnostics. it exists because tonight's shell
crashes (2026-12-25 23:52 + 23:59 cst watchdog
relaunches, WER dumps, no managed exception line)
could not be diagnosed from what diagnostics returns:
the wpf tail is capped, download-progress spam evicts
the crash lines, module errors land in the log without
toasts, and external pollers re-read whole tails. the
mirror failure the same night: a la.logos asr error
toast on oz's screen that diagnostics could not return
at all — host errors were pullable, the module error he
was looking at was not. both directions are the same
defect: what oz sees and what tacitus can pull are two
different sets.

provenance: [provenance/la-logia.provenance.md](provenance/la-logia.provenance.md)

## sources (verified current state)

- shell: `casu-deck.log` beside the exe, queued writer
  (`wpf/Services/Hub/Log.cs`), `[yyyy-MM-dd HH:mm:ss]`
  local stamps, `error:` prefix + full exception chain.
  native-crash line appended synchronously by CrashHook.
- daemon: `laplaya-daemon.log` + `laplaya-daemon-stderr.log`
  in cache dir, UTC ISO stamps, lines duplicated across
  both files (diagnostics shows every daemon line twice).
- update: update log beside the exe.
- modules: host `Log`/`LogError` seam
  (`IModuleHostContext`), lines interleaved into the
  shell log with no structured module field; dependency
  sidecar stdout/stderr forwarded as shell-log lines.
- diagnostics (go daemon): tails 4 files, `recent_errors`
  regex-classified, 80KB budget trim, mandatory
  redaction. external polling = repeated full-tail
  reads; no cursor, no delta.

## shape

- la.logia is a module (own window = own module), plus a
  core stream type every producer writes through. the
  shell owns the sink; modules keep calling the host
  seam, which gains structure instead of string prefix.
- one entry: `{seq, ts_utc, source, module?, level,
  kind, message, exception?, fields?}`. seq is a
  monotonic per-boot counter; boot id rides the stream
  header so cursors survive restarts honestly (cursor
  from a dead boot = named resync, never silent gap).
- levels: debug/info/warn/error/fatal. kinds are
  open strings (`update-progress`, `module-swap`,
  `native-crash`, `watchdog`, `toast`, ...) so new
  producers need no contract bump; unknown kinds render
  as plain lines.
- ring buffer in shell memory (default 20k entries,
  ini `[logia] ring_entries`), persisted append-only
  jsonl beside the exe with size rotation
  (`[logia] max_mb`, default 16, keep 3). the plain-text
  logs stay during migration; la.logia reads them as
  legacy sources until producers move.
- legacy ingestion: tail the four existing files,
  parse stamps, dedupe daemon/daemon_stderr twins by
  (ts, message), collapse progress spam
  (`downloading … NN%`) into one updating entry per
  artifact. a crash line can never be evicted by
  progress again: progress entries are replaceable,
  error/fatal entries are pinned in the ring until
  acknowledged or rotated by count of errors alone.

## viewer

- `logia.open` palette command + bar/tray entry; slide-out
  pane like other modules, units get panes: sources as
  tabs (all / shell / daemon / update / per-module),
  not a scroll-through-chunks stack.
- filter: level floor, module, kind, substring/regex
  search, errors-only toggle. follow-tail toggle;
  scrolling up pauses follow, badge counts new errors
  while paused.
- entry row: time, level shape+label (never color
  alone), source/module, message; expand for exception
  chain + fields. copy entry / copy filtered set.
- crash banner: native-crash / watchdog-relaunch /
  unclean-boot entries surface at top with dump name
  and relaunch count until dismissed; dismissal is
  per-entry, persisted.
- settings rows declared by la.logia: ring size, rotation,
  error-toast floor (below), progress collapsing.

## error surfacing (toasts missing today)

- module `LogError` and shell `Log.Error` currently
  write log-only; only some call sites also toast.
  rule: every error/fatal entry raises an error toast
  unless its kind is in `[logia] toast_suppress_kinds`
  or it repeats inside the dedupe window
  (`[logia] toast_dedupe_secs`, default 300: same
  source+kind+message-hash aggregates into one toast
  with a count, la.toasts aggregate shape).
- every toast shown is itself an entry (kind `toast`,
  carrying title/body/route), whatever its level: if oz
  saw it, it is in the stream and pullable. no toast
  path bypasses the sink.
- toast click opens la.logia filtered to that entry.
- toast max lifetime cap applies as to all toasts.
- fatal/native-crash entries toast on next boot if the
  process died before surfacing (crash banner + toast,
  once).

## external polling / diagnostics

- diagnostics gains a cursor: `log_since={boot_id,seq}`
  returns only newer entries + `next_cursor`, still
  redacted, still budget-trimmed oldest-first with
  `truncated` named. no cursor = current tail shape
  (back-compat for existing pollers).
- errors-only polling is a filter on the same cursor,
  not a re-scan.
- the stream is local-only: no upload, no telemetry.
  redaction (token + secret-shaped values) applies at
  diagnostics egress exactly as today; the on-disk
  jsonl is the user's own file beside the exe, same
  trust as today's logs.

## slices

1. core entry type + ring + legacy tail ingestion with
   dedupe/progress-collapse + diagnostics cursor.
   acceptance: crash-line survival test (progress flood
   cannot evict error), daemon twin dedupe test,
   cursor delta + dead-boot resync test, and the
   founding test: a module error toast shown on screen
   is returned by a diagnostics cursor poll.
2. la.logia module viewer + error-toast rule + crash
   banner. acceptance: module LogError toasts once per
   dedupe window, click lands filtered; device check
   over a game (toast cap respected).
3. producers move to structured writes (shell Log,
   module seam fields, daemon jsonl), legacy tailing
   retired per source as each lands. daemon line
   duplication dies with its move.

## open questions

- daemon structured log: go-side jsonl file the shell
  tails, or protocol push to shell sink? tailing keeps
  daemon independent of shell liveness (crash evidence
  survives shell death); lean tail.
- ring persistence across shell restart: jsonl tail on
  boot replays last N; how far back does the viewer
  promise? lean: replay to ring capacity, name the
  horizon in the ui.
- per-module log files vs one stream: one stream,
  module field filters. separate files only if a
  module's volume demands it (named exception).

## deferred: structure snapshots + probing

not now, revisit after the base system is built (oz,
2026-12-26): in severe cases, log serialized data
structures as embedded objects rich enough that the
viewer can reconstruct them and let oz probe them —
inspect fields, query inside the snapshot, diff two
snapshots of the same structure. design constraints
noted for later: data-only reconstruction (no arbitrary
type instantiation from log content), type/schema
version carried with the snapshot, size caps and
redaction as for any embedded object.

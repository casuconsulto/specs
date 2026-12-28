# la.logia — log sink, object stream, viewer

provenance: `spec-provenance/la-logia-provenance.md`.

status: slice 1 built and device-verified 2026-12-26
(founding toast-to-cursor test, dispatch handled
entries, snapshot 475). slice 2 built 2026-12-26
(library go + shell seam, default-on routing,
error-toast rule; ci-proven, device cursor live,
click-filtered leg owed to slice 3). slice 3 built
2026-12-26 (viewer panes/filter/follow-tail/export,
crash banner, tray, settings rows; snapshot 497,
ci core 1086/1086 wpf 247/247; device check over a
game + toast cap owed). slice 4 built
2026-12-26 (casu-deck c5d6dc5; daemon structured
producer + stderr duplication dead, shell structured
spool, legacy tailing retired for daemon/daemon_stderr/
wpf, staged-updater log still legacy; ci core
1087/1087 wpf 247/247, build-go green; device pull +
toast-to-cursor re-verify owed).
supervisor spec remains evaluation-stage.

provenance: [provenance/la-logia.provenance.md](provenance/la-logia.provenance.md)

related: [casu-deck-supervisor.md](casu-deck-supervisor.md)
(supervisor, daemon modules, leases, tray dispatch).

la.logia exists because what oz sees and what tacitus
can pull are two different sets: a la.logos asr error
toast on screen that diagnostics could not return at
all, shell watchdog relaunches whose crash lines were
evicted from a capped tail by download-progress spam,
module errors that land in a log without toasts.
founding acceptance test: a module error toast shown
on screen is returned by a diagnostics cursor poll.

## shape

la.logia is one module identity with parts placed by
lifecycle (see supervisor spec):

- sink/store: a daemon module (in-process tier),
  daemon-scoped dependency. survives shell death,
  module unload, viewer swaps. the viewer module never
  owns the sink; unloading the viewer must not blind
  the log.
- viewer: shell module, own window, hotswappable.
- capture: the supervisor forwards stdout/stderr of
  everything it spawns, from birth, spooling capped
  while the sink is down.

producers publish to the sink; consumers subscribe
with a filter. broker with replay, not pairwise
reciprocal subscriptions: subscribe means
`since_seq + filter`, sink replays from the store then
tails live, no gap between replay and live. a closed
viewer loses nothing. diagnostics stays pull-with-
cursor for remote intermittent polling.

routing happens in the sink by rule, not by each
producer remembering: error/fatal entries raise a
toast (dedupe window, suppress kinds), fatal/crash
entries surface on next boot, everything goes to the
store, live entries go to subscribers. every toast
shown is itself an entry (kind `toast`, title/body/
route), whatever its level: if oz saw it, it is in the
stream and pullable. no toast path bypasses the sink.

## error trapping: no error escapes

no matter what happens, every error is trapped
immediately and redirected to the logging system.
unrecoverable errors are still trapped and logged
before the process dies. trapping is not swallowing:
after logging, policy decides recover, degrade by name,
restart the component, or die — but the entry exists
first, and no error path is silent.

trap points, every layer, installed by default, not
opt-in per module:

- shell: unhandled exception, dispatcher exception,
  unobserved task exception, native crash hook.
  module boundaries (load, activate, command dispatch,
  keybind dispatch, drain) trap per module: one
  module's exception degrades that module by name,
  never takes the shell or its neighbours with it.
- daemon: panic recovery per daemon module and per
  request/goroutine boundary the module declares;
  recovered panic is an error entry with stack, module
  degrades or restarts per manifest.
- sidecars/dependencies: exit code, signal, stderr
  capture, health-check failure — supervisor traps
  process death itself, so even a sidecar that dies
  before its logger initializes is logged with source,
  exit facts, and its last captured output.
- supervisor: child crash, crash-loop cap trip,
  handoff refusal, lease failure are entries, not
  just state.
- webview/js surfaces: window error and unhandled
  rejection forwarded as entries tagged with surface.

fatal path: trap handler writes synchronously to the
emergency append-only file (and flushes the spool)
before exit; sink ingests on next boot and the crash
banner surfaces it. native crash: crash hook appends
the line synchronously, dump referenced as a blob
object. if the logging path itself fails, fallback is
the emergency file, then stderr capture by the
supervisor — the trap never throws, never recurses,
and a logging failure is itself recorded by the next
layer out.

acceptance: kill -9 a sidecar, throw in a module
command, panic a daemon module, native-crash the
shell — four entries, correctly tagged, toast/banner
per rule, no silent death and no neighbour damage.

## dispatch resolution entries

open sets route through dispatch tables populated by
declaration, never hardcoded switches; unknown values
fail loud, never silent fall-through. dispatch tables
trade switch readability for open-set safety, and
la.logia pays the traceability back: every dispatch
resolution is a first-class entry, kind `dispatch`,
so "who handled X" is a query, not an excavation.

fields: `action`, `owner` (module/component that
declared it), `handler` (what actually ran),
`outcome` (handled / unresolved / refused / error),
`duration_ms`, plus correlation id tying the dispatch
to entries the handler emits. resolved dispatches log
at debug/info with short retention; unresolved or
refused dispatch is warn-or-up and never silently
dropped — a dispatch nobody handled is an error
surface, not a no-op. high-frequency resolved
dispatches may collapse/sample at ingest like progress
spam, with counts preserved; unresolved never
collapses away.

slice 1 includes the host action dispatch seam
(module actions/commands) emitting these entries as
it converts to a table. other dispatch surfaces
(keybinds, tray contributions, daemon commands,
tenants) emit the same kind as they convert; the
kind and fields are fixed now so queries span all
of them.

## store

sqlite, WAL, single writer (the sink), typed tables,
indexes on time/source/module/level/kind, FTS5 on
message. per-module files rejected: cross-module
causality becomes a merge across files with clock skew,
diagnostics re-implements a query engine with regexes.
one monolithic text log rejected for the same reason.

- raw entry json stored alongside indexed columns;
  unknown extension keys survive round-trip.
- blob store by content hash for embedded objects too
  large to inline; same blob referenced by many
  entries stored once.
- retention by level and type; error/fatal pinned
  longer; progress spam collapses at ingest into one
  updating entry per artifact, so a crash line can
  never be evicted by progress again.
- per-source rate limits; debug/info droppable under
  flood with a dropped-count entry; warn-and-up never
  silently dropped, spool to disk.
- nobody opens the db directly. viewer and diagnostics
  query through the sink; redaction and caps live at
  that egress. local-only: no upload, no telemetry.

## entry schema

rich object stream, not a text stream. message is the
caption, not the payload. plain text lines always
allowed: message is the only required payload, fields
and objects are evidence attached when available.
requiring an object manufactures dummy attachments and
friction at sanity-test time.

```json
{
  "v": 1,
  "seq": 104822,
  "ts": "2026-12-26T07:53:55.123Z",
  "ts_ingest": "2026-12-26T07:53:55.131Z",
  "source": {
    "component": "shell | daemon | supervisor | sidecar",
    "module": "la.logos",
    "generation": 15,
    "boot_id": "b-9f31",
    "pid": 41364,
    "version": "0.2.0+build.15"
  },
  "level": "debug | info | warn | error | fatal",
  "kind": "asr.take-failed",
  "message": "transcription failed, audio kept",
  "fields": { "take_id": "t-881", "decode_ms": 1040 },
  "objects": [
    {
      "type": "logos.take-record",
      "schema_version": 3,
      "summary": "take t-881, 5.2s, kept",
      "inline": { "...": "small json, or absent" },
      "blob": { "hash": "sha256:...", "size": 812340,
                "media_type": "audio/wav" }
    }
  ],
  "exception": { "type": "...", "message": "...",
                 "stack": "...", "inner": null },
  "correlation_id": "act-5521",
  "span_id": "sp-91",
  "parent_span_id": "sp-90"
}
```

three zones: envelope reserved and versioned (seq and
ts_ingest assigned by the sink, never the producer);
`fields` fully freeform typed json, size/depth capped,
no registration; unknown top-level keys preserved in
raw json, rendered, queryable. promotion path: field
everyone queries gets an index, universal field joins
the envelope at the next `v`.

level is how bad, kind is what sort of thing. sanity
emits are `level: info, kind: test` (`log.test(...)`
sugar): filterable, short retention, excluded from
error routing. plain stdout lines land message-only,
kind `stdout`/`stderr`; a line parsing as structured
json is ingested as an entry.

objects: small json inline; large things by blob hash.
typed + schema-versioned from day one. viewer renders
known types, unknown as json tree or download, never
as a crash. caps per entry/field/blob; redaction at
the library and again at diagnostics egress. objects
are evidence attached to an event, not state: routinely
queried data promotes to a typed table owned by its
module, log keeps the reference.

sink never rejects an entry for schema sins: oversize
truncates and flags, unknown level coerces with
original preserved, malformed object becomes a blob of
its raw bytes.

## library and api

logging is a first-class citizen in all of the things:
an api and a library modules include, present by
default, all output routed to the log tagged with
metadata about where it came from, time, level, and
anything else relevant.

- shell modules: logger injected by the host, module/
  generation bound. existing string `Log` calls keep
  working as kind `legacy` with metadata around them.
- daemon modules and sidecars: same library in go,
  sink endpoint handed over at spawn by the supervisor.
- everything else: supervisor capture. nothing a
  supervised process prints escapes the log.

api: `debug/info/warn/error/fatal(kind, message,
fields)`, `event(kind, message, object)`, `test(msg)`,
child loggers binding context, scoped spans with
duration. correlation id propagates shell -> daemon ->
sidecar: one user action, one traceable thread.

library contract: async bounded queue, never blocks
the producer, never throws into producer code. fatal
takes the synchronous emergency path. error trapping
(above) is installed by the library/host, not left to
each module to remember.

## viewer

- `logia.open` palette command + tray contribution.
  sources as tab panes (all / shell / daemon /
  supervisor / per-module), units get panes.
- filter: level floor, module, kind, substring/regex,
  errors-only. follow-tail; scrolling up pauses,
  badge counts new errors while paused.
- entry row: time, level shape+label (never color
  alone), source/module, message; expand for fields,
  objects, exception chain. copy entry / filtered set.
  export jsonl/text.
- crash banner: native-crash / watchdog-relaunch /
  unclean-boot entries at top, dump name, relaunch
  count, dismissed per-entry persisted.
- toast click opens viewer filtered to that entry.
- settings rows: retention, error-toast floor and
  suppress kinds, progress collapsing.

## external polling / diagnostics

- cursor `log_since={boot_id,seq}`: only newer
  entries plus `next_cursor`, redacted, budget-trimmed
  oldest-first with `truncated` named. dead-boot
  cursor is a named resync, never a silent gap. no
  cursor keeps current tail shape for back-compat.
- errors-only is a filter on the same cursor. query by
  module/level/kind/time/field through the sink.
- sink unreachable is unknown/stale, never health.

## slices

1. sink daemon module: entry type, sqlite + blob
   store, ingest from supervisor capture + legacy tails
   (daemon twin dedupe, progress collapse), diagnostics
   cursor, error-trapping trap points in shell/daemon/
   supervisor. acceptance: founding test, crash-line
   survival under progress flood, twin dedupe, cursor
   delta + dead-boot resync, four-way kill test above.
2. library (go + shell seam), default-on routing,
   error-toast rule. acceptance: LogError toasts once
   per dedupe window, click lands filtered; plain text
   and kind:test land tagged; library-less sidecar
   stdout lands tagged.
3. viewer module + crash banner; device check over a
   game, toast cap respected.
4. producers move to structured writes per source;
   legacy tailing retired per source; daemon line
   duplication dies with its move.

## deferred: structure snapshots + probing

not now, revisit after the base is built: serialized
data structures in severe cases, viewer reconstructs
and allows probing — inspect fields, query inside,
diff snapshots. data-only reconstruction, type/schema
version carried (already required), caps and redaction
as for any embedded object.

## open questions

- sink in-process in daemon vs daemon-supervised
  sidecar: lean in-process first.
- retention defaults per level/type, total store budget.
- slice 4 producer order.

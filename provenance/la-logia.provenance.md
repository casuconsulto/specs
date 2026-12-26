# la.logia provenance

- oz, 2026-12-26 ~00:04 cst, la.logos chat, verbatim:
  "the point i am getting at though is that error message
  should have been an error you coul dhave pulled, the
  fact that it wasn't is a problem. maybe we need la.log
  as the log aggregator and viewer that also exposes the
  external polling interface for you to query remotely"
  — then name corrected by oz same minute: "la.logia",
  "needs its own side chat too" (official chat
  da1a90b1-99c2-428a-9ec5-b9ea71989fbc). design beyond
  aggregator+viewer+polling is tacitus framing,
  unratified. an earlier deck-lane relay of the same ask
  arrived terse without exact wording; superseded by the
  verbatim above.
- grounding incident (verified diagnostics
  2026-12-26 ~00:03 cst): shell watchdog relaunched
  23:52:46 + 23:59:51 cst 2026-12-25, heartbeat stale,
  relaunch 2/3; WER dumps casu-deck.exe.41364.dmp +
  .38196.dmp; no native-crash log line in diagnostics
  tail; wpf tail capped at 100 lines and flooded by
  la.logos download progress; daemon lines duplicated
  daemon/daemon_stderr; la.logos module errors
  (dictation.hold prefix, brain crash-loop) log-only.
- toast max lifetime cap landed snapshot 460 same
  night; error-toast rule in spec assumes it.
- module boundary rule (oz 2026-12-19/25): own window
  = own hotswappable module, developed as module from
  day one.
- oz, 2026-12-26 ~01:51 cst, la.logia chat: serialized
  data structures in severe cases, viewer reconstructs
  and allows probing; explicitly a special case, not to
  implement now, to discuss after the base is built.
- oz, 2026-12-26 ~01:39-01:56 cst, la.logia chat:
  la.logia as log sink for all modules/services, sqlite
  queryable by service floated, pubsub shape; logging
  first-class, api + library, default-on, all output
  routed tagged with origin/time/level; rich object
  stream, embed actual objects; plain text lines must
  stay possible, object optional, TEST type floated;
  schema freeform with certain fields plus extension
  keys; all errors immediately trapped and redirected
  to logging, unrecoverable ones still logged.
  oz approved capturing the converged design in spec
  and relaying the batch to casu-deck ~01:55 cst.
  design details beyond oz's points are tacitus
  framing, unratified as build decisions.

## 2026-12-26 dispatch resolution entries

oz go ~02:58 cst in la.logos chat: "yeah throw that in
there" — dispatch resolution as first-class la.logia
entry. context: dispatch-table-first rule for open sets
(AGENTS.md, oz 2026-12-26) after DispatchActionAsync
hardcoded switch silently dropped logos-hold press edge;
la.logia logging pays traceability back. relayed from
la.logos chat to la.logia chat same night, slice 1
already authorized and building.

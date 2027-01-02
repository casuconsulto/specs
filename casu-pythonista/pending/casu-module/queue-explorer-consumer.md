# queue explorer — first consumer

status: pending. ratified by oz 2027-01-01 seq.
dependencies: typed-reads, versioning-update. blocked.

expectations: pythonista rich ui opened from ios queue widget tap
(url scheme), mobile-first tabs/panes, no card-stack default,
shape+label never color alone, no typing required: queue buckets
blocked/unblocked/fresh/stale/recent-done, tap item drill-down tx
phase/note/last event/blocked reason/next, spec lifecycle
proposed/pending/done + dependency graph view, as-of/stale banner,
error kinds rendered named. ui discussion stage with mockups
before presentation build. consumes only casu module public
surface — no direct http/auth/cache code in consumer.

acceptance: widget tap opens explorer (device-bound eyeball);
blocked items show reasons matching casu records; airplane mode
shows stale cache labeled; consumer source grep: no requests/
keychain/urllib imports; mockup approved before presentation
build (process evidence).

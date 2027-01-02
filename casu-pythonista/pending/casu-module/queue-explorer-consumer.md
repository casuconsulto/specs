# queue explorer — first consumer

status: pending. ratified by oz 2027-01-01 seq.
dependencies: typed-reads, versioning-update. blocked:
typed-reads pending pass 4 strict judgment (seeded snapshot,
publisher next slice, device residues — see typed-reads.md);
versioning-update device residue (pythonista launch sync
eyeball); mockup oz gate (mockups b53c2ba, below).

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

evidence / gate state 2027-01-02: ui discussion mockups
casuconsulto/casu-pythonista b53c2ba (mockups html, 7
phone frames, synthetic data labeled, shape+label+border
never color alone) — sketches for oz approval/steer, not
the build, not shipped presentation. presentation build
does not start until oz approves a direction at that gate
(acceptance process evidence owed). queue state: blocked
on typed-reads (pending, above), versioning-update device
launch-sync residue, and the mockup oz gate; no one of the
three clearing alone unblocks the build.

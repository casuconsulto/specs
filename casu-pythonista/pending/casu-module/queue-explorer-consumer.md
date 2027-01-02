# queue explorer — first consumer

status: pending. ratified by oz 2027-01-01 seq. built
2027-01-02 (below); stays pending on device residue only:
widget tap opens explorer, ui eyeball, airplane-mode stale
label. dependencies: typed-reads, versioning-update (both
still pending on their own residues — see their specs);
mockup oz gate cleared 2027-01-02 01:06 cst.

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
never color alone) approved by oz 01:06 cst — acceptance
process evidence (mockup approved before presentation
build) met. explorer built casu-pythonista a15e115, tests
142/142, consumer source grep clean (no requests/keychain/
urllib imports). dispatcher sober-counts 1.5.0, casu
46693a8, live prod + preview, pinned sha matches,
pythonista url, install shim in place. tx/specs tabs named
not_found — inference routes, rendered named not silent.
stays pending: device residue widget tap / ui eyeball /
airplane-mode stale label, none yet evidenced on device.

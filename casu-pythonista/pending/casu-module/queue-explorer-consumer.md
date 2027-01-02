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

v2 amendment (oz feedback + build call 2027-01-02 03:14 cst,
explorer v2): minimal view. small chips/rows only — giant
chips are dead; density over decoration, one row per item,
shape+label still never color alone. spec viewer browses the
actual spec markdown text (tap a spec, read its body), not
just lifecycle rows/counts. tx browse shows the tx history
events (phase/note/timestamp/actor, in order), not just the
current phase. no not-served rows: every row the explorer
shows is backed by actual served data, or the row is dropped
— a placeholder row naming its own absence is a defect, not
a state. server side of this amendment: auth-gated
(scriptable:read, same gate as facts) spec-content and
tx-history reads, tx/spec lists serving actual data with
freshness labeled (seeded snapshot caveat named, never posed
as live). acceptance additions: spec tap renders the served
markdown body matching the specs tree; tx tap renders its
history events matching the tx record; no giant chips on
device eyeball; zero not-served/placeholder rows in any tab
with a paired device.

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

evidence v2 2027-01-02: oz feedback minimal view 2, spec
browse actual markdown, tx history browse, no not-served
rows. server routes live prod+preview casu 7ab9f4c
(/tx.json, /tx/<id>/history.json, /specs.json,
/spec.json actual markdown, auth-gated, freshness
labeled). module contract adapted + built
casu-pythonista 4055b38 v0.6.0 tests 148/148 pushed;
unauth spec/tx/specs endpoints 401 verified. stays
pending device residue: oz re-run install_casu, tap
explorer eyeball minimal/spec markdown/tx history,
airplane stale label.

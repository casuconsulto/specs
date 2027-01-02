# versioning + auto-update sync

status: pending. ratified by oz 2027-01-01 seq, auto-update
amendment. dependencies: module-layout (done 2027-01-01
23:47 cst airplane import). unblocked. built loop pass 2;
stays pending on device residue only (pythonista launch sync
eyeball, below).

expectations: module lives in a github repo, no artifact build.
dumb loader in pythonista checks repo head at launch, syncs down
changed pieces casu-deck shape: per-file hash diff against local
manifest, fetch changed files raw, unchanged pieces untouched.
head moved = sync new head. activation all-or-none: every changed
piece lands and hash-verifies, or none activates; partial sync
never runs. swap at launch boundary only, never mid-session.
previous tree retained; import failure on new tree rolls back to
last-known-good head automatically and names the failure. offline
launch runs local tree, labeled stale by head age when known.
module semver `casu.__version__` plus synced head sha exposed.
minimum compatible api version declared; server refusing old
module names version error kind server with upgrade instruction.
consumer ui surfaces update state shape+label, never color alone.
bootstrap self-sync (oz 2027-01-02): `install_casu.py` lives in
the repo and updates itself like every other piece -- loader
syncs it from the synced github head after a successful import,
online states only, hash- and compile-verified before swap,
previous copy retained `.casu-loader/previous-install_casu.py`,
atomic replace at the launch boundary, takes effect next launch,
never clobbers the running script mid-execution; failure named
on the status label, previous bootstrap keeps running. caveat:
bootstrap open in the pythonista editor -- an editor save could
overwrite the synced copy; re-run re-syncs.

acceptance: head unchanged launch fetches zero module files;
one-file change syncs exactly that file (fetch log evidence);
corrupted/truncated fetched file fails hash, old tree still runs;
import-breaking head rolls back previous tree and names failure;
airplane-mode launch runs local tree; mid-session head move does
not swap until next launch; version refusal named. bootstrap:
changed `install_casu.py` at head self-syncs, previous retained;
unchanged bootstrap not fetched; corrupt or syntax-broken
bootstrap fetch keeps previous and names failure.

evidence loop pass 2 (recorded 2027-01-02):
casuconsulto/casu-pythonista 9901a03, tests 40/40 at that
commit (94/94 re-verified at pass 3 head 901ca28). github
head sync in `casu/loader.py`: per-file hash diff, changed
pieces fetched raw, all-or-none activation, rollback to
previous tree; raw loader fetch live 200. acceptance covered
in tests: unchanged head fetches zero module files, one-file
change syncs exactly that file, corrupted fetch fails hash
and old tree still runs, import-breaking head rolls back and
names failure, offline launch runs local tree labeled stale,
mid-session head move does not swap until next launch,
version refusal named. residue device-bound: real pythonista
launch sync eyeball not yet done — simulated launch in tests
plus live raw fetch is not the device proof. stays pending
on that named residue only; done on pythonista launch sync
evidence.

evidence bootstrap self-sync (2027-01-02): built in loader
`_sync_install`, version 0.5.2, tests 148/148 incl. four new:
self-sync + previous retained, unchanged not fetched, corrupt
fetch keeps previous named, syntax-broken keeps previous named.
residue device-bound: self-sync eyeball on phone, joins launch
sync residue above. stays pending.

# module layout + import surface

status: done 2027-01-01, ratified by oz 2027-01-01 seq.
dependencies: none. all acceptance met, evidence below.

expectations: single package `casu/` in pythonista icloud folder,
synced, imported as `import casu` by any script. layout:
`casu/__init__.py` re-exporting public surface, `casu/client.py`,
`casu/auth.py`, `casu/errors.py`, `casu/cache.py`, `casu/reads.py`.
no script copies module code; vendoring is one copy, updated in
place. import has no side effects: no network, no ui, no keychain
read at import time. public surface versioned `casu.__version__`.

acceptance: fresh pythonista script `import casu; casu.__version__`
prints version with network off; import time no network calls
(airplane mode proof, device-bound); second consumer script imports
same module unmodified.

evidence loop pass 1 (2027-01-01): casuconsulto/casu-pythonista
fb1a2ae, package layout as specced, import side-effect free
(fresh interpreter, no keychain module present), version 0.1.0,
second consumer import same module, tests 9/9. residue
device-bound: airplane-mode import in pythonista, icloud folder
placement eyeball. stays pending until device evidence.

device evidence 2027-01-01 23:45 cst: oz ran install_casu in
pythonista, `casu/` package placed in pythonista folder and
imported on device (pairing flow ran from it). icloud placement
+ import satisfied. residue: airplane-mode import proof still
owed. stays pending on that named residue only.

device evidence 2027-01-01 23:47 cst: oz airplane-mode import
works on device — `import casu` / version with network off
satisfied, airplane residue cleared. all acceptance met:
import + version network off on device (23:47), icloud
placement (23:45), second consumer imports same module
unmodified + tests 9/9 (loop pass 1, fb1a2ae). moved
pending -> done. versioning-update unblocked by this.

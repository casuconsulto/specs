# module layout + import surface

status: pending, ratified by oz 2027-01-01 seq. dependencies: none.
awaiting work; unblocked.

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

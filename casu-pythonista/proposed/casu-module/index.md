# casu module for pythonista — feature index

status: all eight discrete specs ratified by oz 2027-01-01 seq.
proposed empty. module-layout done 2027-01-01 (airplane-mode
import works 23:47 cst, oz device); error-taxonomy +
property-addressing done 2027-01-02 (loop pass 3, 901ca28
tests 94/94, live channel evidence); five pending in
`../../pending/casu-module/`, done in `../../done/casu-module/`.
auth-pairing stays pending: residue icloud listing grep named,
device pairing True 23:45 cst. http-cache + versioning-update
built loop pass 2 (9901a03 tests 40/40), stay pending on
device residues only (airplane get / pythonista launch sync
eyeballs) — those eyeballs do not block downstream specs
judged on test/server evidence. typed-reads built loop
pass 4 (1d9896d tests 118/118; server casu b9b010f,
deploy-budget 37fe316, tx/specs live prod + preview unauth
401 / paired 200 / revoke 401), judged pending strict
2027-01-02: seeded snapshot freshness labeled, publisher
next slice, same-minute cli match unevidenced, device
auth'd facts + airplane residues. queue-explorer mockups
b53c2ba at oz gate.

loop pass 2 proceeded on oz explicit loop call regardless of
formal queue block; formal blocked/unblocked below unchanged
by the loop call.

## dependency graph

```
module-layout (done) ──> versioning-update (pending, device residue) ──┐
                                                                      │
auth-pairing ──> http-cache ──┬─> error-taxonomy (done) ──┐           │
 (pending,       (pending,    │                           ├─> typed-reads ──> queue-explorer-consumer
  icloud grep)    device      └─> property-addressing ───┘    (pending pass4)  (blocked: typed,
                  residue)         (done)                                       versioning device,
                                                                                 mockup oz gate)
```

## queue

done: module-layout, error-taxonomy, property-addressing.
pending unblocked: auth-pairing (residue icloud listing grep),
typed-reads (built pass 4 1d9896d tests 118/118, tx/specs
live; pending strict on publisher slice + same-minute cli
match + device auth'd facts/airplane), versioning-update
(built, residue pythonista launch sync eyeball).
pending blocked: http-cache (auth-pairing formal; built loop
pass 2, residue device airplane get), queue-explorer-consumer
(typed-reads pending pass 4, versioning-update device
launch-sync residue, mockup oz gate b53c2ba).
proposed: none.

work order is dependency order. each discrete spec carries
expectations, dependencies, acceptance criteria objective where
checkable; device-bound residue named, never dressed objective.

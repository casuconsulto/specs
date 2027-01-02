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
judged on test/server evidence. typed-reads unblocked
2027-01-02.

loop pass 2 proceeded on oz explicit loop call regardless of
formal queue block; formal blocked/unblocked below unchanged
by the loop call.

## dependency graph

```
module-layout (done) ──> versioning-update (pending, device residue) ──┐
                                                                      │
auth-pairing ──> http-cache ──┬─> error-taxonomy (done) ──┐           │
 (pending,       (pending,    │                           ├─> typed-reads ──> queue-explorer-consumer
  icloud grep)    device      └─> property-addressing ───┘    (unblocked)      (blocked)
                  residue)         (done)
```

## queue

done: module-layout, error-taxonomy, property-addressing.
pending unblocked: auth-pairing (residue icloud listing grep),
typed-reads (error-taxonomy + property-addressing done;
inherited gaps queue/status endpoint paths, doctor preview
mount), versioning-update (built, residue pythonista launch
sync eyeball).
pending blocked: http-cache (auth-pairing formal; built loop
pass 2, residue device airplane get), queue-explorer-consumer
(typed-reads, versioning-update).
proposed: none.

work order is dependency order. each discrete spec carries
expectations, dependencies, acceptance criteria objective where
checkable; device-bound residue named, never dressed objective.

# casu module for pythonista — feature index

status: all eight discrete specs ratified by oz 2027-01-01 seq.
proposed empty. module-layout done 2027-01-01 (airplane-mode
import works 23:47 cst, oz device); seven pending in
`../../pending/casu-module/`, done in `../../done/casu-module/`.
auth-pairing stays pending: residue icloud listing grep named,
device pairing True 23:45 cst.

loop pass 2 proceeds on oz explicit loop call regardless of
formal queue block; formal blocked/unblocked below unchanged
by the loop call.

## dependency graph

```
module-layout (done) ──> versioning-update ──┐
                                             │
auth-pairing ──> http-cache ──┬─> error-taxonomy ──┐
                              │                    ├─> typed-reads ──> queue-explorer-consumer
                              └─> property-addressing ┘
```

## queue

done: module-layout.
pending unblocked: auth-pairing (residue icloud listing grep),
versioning-update (module-layout done).
pending blocked: http-cache (auth-pairing; loop pass 2 proceeds
on oz explicit loop call regardless), error-taxonomy
(http-cache), property-addressing (http-cache), typed-reads
(error-taxonomy, property-addressing), queue-explorer-consumer
(typed-reads, versioning-update).
proposed: none.

work order is dependency order. each discrete spec carries
expectations, dependencies, acceptance criteria objective where
checkable; device-bound residue named, never dressed objective.

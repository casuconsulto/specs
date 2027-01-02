# casu module for pythonista — feature index

status: all eight discrete specs ratified by oz 2027-01-01 seq,
pending. proposed empty.
module-layout, auth-pairing, http-cache (orm amendment),
error-taxonomy, property-addressing, typed-reads, versioning-update (auto-update
amendment), queue-explorer-consumer ratified by oz 2027-01-01 seq, moved to
`../../pending/casu-module/`.

## dependency graph

```
module-layout ──┬─> versioning-update ──┐
                │                       │
auth-pairing ──> http-cache ──┬─> error-taxonomy ──┐
                              │                    ├─> typed-reads ──> queue-explorer-consumer
                              └─> property-addressing ┘
```

## queue

pending unblocked: module-layout, auth-pairing.
pending blocked: http-cache (auth-pairing), error-taxonomy
(http-cache), property-addressing (http-cache), typed-reads
(error-taxonomy, property-addressing), versioning-update
(module-layout), queue-explorer-consumer (typed-reads,
versioning-update).
proposed: none. seq complete, all eight pending.

work order is dependency order. each discrete spec carries
expectations, dependencies, acceptance criteria objective where
checkable; device-bound residue named, never dressed objective.

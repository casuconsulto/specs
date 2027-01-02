# casu module for pythonista — feature index

status: proposed 2027-01-01, not build authorization.
module-layout, auth-pairing, http-cache (orm amendment),
error-taxonomy, property-addressing, typed-reads, versioning-update (auto-update
amendment) ratified by oz 2027-01-01 seq, moved to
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
(module-layout).
proposed blocked: queue-explorer-consumer (typed-reads,
versioning-update).

work order is dependency order. each discrete spec carries
expectations, dependencies, acceptance criteria objective where
checkable; device-bound residue named, never dressed objective.

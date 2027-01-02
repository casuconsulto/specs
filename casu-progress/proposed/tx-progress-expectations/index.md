# tx progress expectations — proposed feature index

status: proposed, 2027-01-02. not build authorization.
expectations seq-ratified by oz 2027-01-01/02; delta audit
tx `tx-7e7097683078`. specs move to `pending/` on ratification
of their open questions, to `done/` on acceptance evidence.

## dependency graph

```
1 owner-binding-stale-reconcile ──┬─> 4 git-close-push-exceptions
                                  └─> 5 report-assembly-anomaly-widget ─> 7 notifications
2 capture-record ─┬─> 3 dirty-attribution-owned-set ─> 4
                  ├─> 5
                  └─> 6 script-entry
```

unblocked now: 1, 2. blocked: 3 (on 2), 4 (on 1, 3),
5 (on 1, 2), 6 (on 2), 7 (on 5). slice 0 defects run in a
parallel lane, recorded in the main index, not a dependency
except where a spec's acceptance reads status output.

## queue

1. `owner-binding-stale-reconcile.md` — owner-type binding;
   orphan reconcile by evidence; idle-alive prompt/mark;
   suspended stale-exempt. open: stale thresholds per owner
   type, legacy ownerless classification.
2. `capture-record.md` — capture all, retain by gloss tier;
   scrub fail-closed; streaming output, blob policy. open:
   blob cap/expiry numbers, gloss taxonomy contents.
3. `dirty-attribution-owned-set.md` — declared scope + fs
   watch + git delta; contested attribution; tx-owned set.
   open: watch mechanism per platform.
4. `git-close-push-exceptions.md` — manual git refused except
   named classes; commit closing action over owned set, `-m`;
   staged foreign by overlap; push kind + explicit intent.
5. `report-assembly-anomaly-widget.md` — headline + shallow
   text, expandable component, anomaly promotion. ui
   discussion stage gate. open: promotion cap/severity order.
6. `script-entry.md` — wrapper/directive/explicit layered
   entry, precedence, exit semantics, ledger not atomicity.
7. `notifications-severity-digest.md` — immediate/surface/
   digest/never by severity. open: watched definition.

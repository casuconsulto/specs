# typed reads — queue/tx/progress/spec/status

status: pending, ratified by oz 2027-01-01 seq. dependencies:
error-taxonomy, property-addressing. blocked until both done.

expectations: typed read functions returning `casu/classes/`
objects (http-cache orm layer), never raw dicts,
status from queried records not agent liveness:
`casu.queue()` buckets fresh/stale/recent-done/blocked with blocked
reasons; `casu.tx(id)`, `casu.tx_list(state=None)` phase/note/last
event/landed/blocked/next; `casu.progress()` buckets;
`casu.specs(project)` proposed/pending/done with dependency graph
and blocked/unblocked; `casu.status()` properties up/down, failed
units, recent deploys, registry age honest. each returns result
object with as_of/stale/source. field additions server-side do not
break older module: unknown fields preserved in raw.

acceptance: each read against live api returns records matching
casu cli same-minute output; blocked queue items carry reasons;
spec read shows dependency-blocked state; stale labeling under
airplane mode per http-cache.

# typed reads — queue/tx/progress/spec/status

status: pending, ratified by oz 2027-01-01 seq. dependencies:
error-taxonomy, property-addressing — both done 2027-01-02
(loop pass 3 evidence, 901ca28 tests 94/94). unblocked.
inherited named gaps from property-addressing: queue/status
endpoint paths unproven live (resolution proven, paths are
this spec's first work); live registry-doctor payload carries
no api mount prefix (preview mount included), so mount is
part of the endpoint path until a live v2 registry serves it.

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

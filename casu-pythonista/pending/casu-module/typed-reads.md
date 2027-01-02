# typed reads — queue/tx/progress/spec/status

status: pending, ratified by oz 2027-01-01 seq. dependencies:
error-taxonomy, property-addressing — both done 2027-01-02
(loop pass 3 evidence, 901ca28 tests 94/94). unblocked.
built loop pass 4 (1d9896d tests 118/118) + server tx/specs
routes live; stays pending on strict acceptance below
(seeded snapshot, publisher next slice; device residues).
inherited named gaps from property-addressing, pass 4 state:
tx/specs endpoint paths now live-proven (below); queue/status
auth'd facts remain device residue; live registry-doctor
payload carries no api mount prefix (preview mount included),
so mount is part of the endpoint path until a live v2
registry serves it.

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

evidence loop pass 4 (recorded 2027-01-02):
casuconsulto/casu-pythonista 1d9896d, tests 118/118 typed
reads (queue/tx/tx_list/progress/specs/status class objects,
result as_of/stale/source, unknown fields raw). server casu
b9b010f, deploy-budget 37fe316: tx/specs routes live prod +
preview, unauth 401, paired 200, revoke 401 — the pass 4
inference endpoints are real routes now, auth gate proven
both channels. caveat, load-bearing: server stores are a
seeded snapshot, freshness labeled, publisher is next slice.
auth'd facts remain device residue.

judgment, strict against acceptance — pending, not done:
1. live api matching cli same-minute: not met. paired 200
   proves routes + auth, not record equality; a seeded
   snapshot diverges from casu cli after seed time, and no
   same-minute cli-vs-api match evidence covers each read
   (queue/tx/progress/spec/status). freshness labeling is
   honest — snapshot never passes as live — but honest
   staleness is not matching.
2. blocked queue items carry reasons: test-proven
   (118/118, held/blocked reason fixtures); live reason
   match against cli records not evidenced, seeded store.
3. spec read shows dependency-blocked state: graph
   blocked/unblocked test-proven and specs route paired 200
   live; state shown is seeded snapshot, not proven equal
   to current specs/cli dependency state same-minute.
4. stale labeling under airplane mode: offline stale
   same-class rehydrate test-proven per http-cache; device
   airplane eyeball still residue (inherited http-cache
   residue, auth'd facts device residue alongside).
done on: publisher slice lands (stores fed live, not
seeded), same-minute cli-vs-api record match per read incl.
blocked reasons + spec dependency state, device auth'd
facts + airplane stale eyeballs. until then pending;
queue-explorer-consumer stays blocked on this spec.

# http client + last-known-good cache + orm class layer

status: pending, ratified by oz 2027-01-01 seq with orm amendment.
dependencies: auth-pairing. blocked until auth-pairing done
(formal; auth residue icloud listing grep remains named).
loop pass 2 proceeded on oz explicit loop call regardless of
formal queue block. built loop pass 2; stays pending on
device residue only (airplane-mode get on pythonista device,
below). downstream error-taxonomy/property-addressing judged
done on their own test/server evidence — this device eyeball
does not block them.

expectations: transport is json, acceptable as wire format only.
`casu.get(path, params=None)`, `casu.post(path, json)` over
requests, timeout bounded (default 10s, labeled inference), json
in/out at the transport boundary. surfaces never bind raw json
dicts; they bind objects.

class layer: `casu/classes/` holds one module per api property
sensible to surface (`casu/classes/<property>.py`), orm-style.
each class knows its property's endpoints, fields, and relations
(tx has progress, spec has dependencies, queue entry points at
spec). first classes follow typed-reads surface: queue, tx,
progress, spec, status. a property gets a class when a surface is
built for it, not before; unclassed properties stay reachable via
generic call escape hatch (property-addressing spec).

objects are dataclasses. raw payload retained on every object for
drill-down; unknown fields preserved, never dropped, so server
additions do not break older module versions. relations resolve
to objects, not id strings, where the payload carries them;
unresolved relations stay explicit references, never silently
empty. refresh re-fetches and rehydrates in place; action methods
exist only where the property has actions, and every write action
is gated on write-scope token (auth-pairing spec) — read-scoped
token calling an action raises named unauthorized, never attempts
the request.

eventual direction, not slice 1: class registry generated from
casu property registry, tied directly into casu where that makes
sense. hand-written classes first; generation replaces handwriting
only where the registry carries enough shape, and generated
classes keep the same object contract.

cache: every successful get writes last-known-good cache entry:
payload, fetched_at, source url, etag if served. cache stores
payload, class rehydrates from it — cached and live reads return
the same object type. cache in pythonista local documents, not
icloud, size-capped, best-effort writes — write failure never
fails the read. reads return result object exposing data (class
object or list of them), as_of, stale boolean, source
(live/cache), never bare payload hiding freshness. offline get
serves cache labeled stale with age; no cache + offline is error,
not empty.

acceptance: live get as_of≈now stale=false, data is class object
not dict; airplane-mode get serves cache stale=true with age,
rehydrated to same class; unknown-field fixture round-trips
preserved on object and in raw payload; relation fixture resolves
to object; cache-write failure simulated still returns live data;
read-scoped action call raises named unauthorized with no request
sent (request log proof); post never cached, never replayed.

evidence loop pass 2 (recorded 2027-01-02):
casuconsulto/casu-pythonista 9901a03, tests 40/40 at that
commit (94/94 re-verified at pass 3 head 901ca28). orm class
layer `casu/classes/{queue,tx,progress,spec,status}.py`
dataclass objects, result data/as_of/stale/source. acceptance
covered in tests: live get returns class object not dict,
offline get serves cache stale=true with age rehydrated to
same class, unknown-field round-trip preserved, relations
resolve to objects, cache-write failure still returns live
data, read-scoped action raises named unauthorized with no
request sent, post never cached/never replayed. residue
device-bound: airplane-mode get on the pythonista device
itself not yet eyeballed — simulated offline in tests is not
the device proof. stays pending on that named residue only;
done on device airplane evidence.

# http client + last-known-good cache

status: proposed. dependencies: auth-pairing. blocked.

expectations: `casu.get(path, params=None)`, `casu.post(path, json)`
over requests, timeout bounded (default 10s, labeled inference),
json in/out. every successful get writes last-known-good cache
entry: payload, fetched_at, source url, etag if served. cache in
pythonista local documents, not icloud, size-capped, best-effort
writes — write failure never fails the read. reads return result
object exposing data, as_of, stale boolean, source
(live/cache), never bare payload hiding freshness. offline get
serves cache labeled stale with age; no cache + offline is error,
not empty.

acceptance: live get as_of≈now stale=false; airplane-mode get
serves cache stale=true with age; cache-write failure simulated
still returns live data; post never cached, never replayed.

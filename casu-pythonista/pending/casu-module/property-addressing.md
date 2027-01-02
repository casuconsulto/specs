# property addressing + generic call

status: pending, ratified by oz 2027-01-01 seq. dependencies:
http-cache. blocked until http-cache done.

expectations: address grammar `project/component@environment`,
environment dev/preview/prod default prod, component optional.
`casu.property(address)` returns handle with get/post relative to
property api base resolved from registry addressing, not hardcoded
hostnames per script. generic escape hatch
`casu.call(method, address, path, json=None)` for untyped
endpoints and properties without a `casu/classes/` class yet,
same auth/cache/error rules; raw payload there is explicit
escape hatch, surfaces bind class objects where a class exists. unknown project/component
is not_found named, never guessed url.

acceptance: queue/status property reads resolve without hostname
in consumer code; @dev vs @prod hit different channels (server
evidence); unknown address named not_found; escape hatch call
obeys cache/error taxonomy.

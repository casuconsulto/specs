# property addressing + generic call

status: proposed. dependencies: http-cache. blocked.

expectations: address grammar `project/component@environment`,
environment dev/preview/prod default prod, component optional.
`casu.property(address)` returns handle with get/post relative to
property api base resolved from registry addressing, not hardcoded
hostnames per script. generic escape hatch
`casu.call(method, address, path, json=None)` for untyped
endpoints, same auth/cache/error rules. unknown project/component
is not_found named, never guessed url.

acceptance: queue/status property reads resolve without hostname
in consumer code; @dev vs @prod hit different channels (server
evidence); unknown address named not_found; escape hatch call
obeys cache/error taxonomy.

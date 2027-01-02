# property addressing + generic call

status: done 2027-01-02, ratified by oz 2027-01-01 seq.
dependencies: http-cache (built loop pass 2, pending on
device airplane residue only; that eyeball does not block
this spec's test/server-provable acceptance). all acceptance
met, evidence below; named gaps carried to typed-reads.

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

evidence loop pass 3 (recorded 2027-01-02):
casuconsulto/casu-pythonista 901ca28, tests 94/94 (re-run
verified at evidence pass). live channel evidence: corebump
@dev vs @prod hit different channels, casu-api @preview vs
@prod health both served, unknown address named not_found
(never guessed url, no request sent). tests: queue/status
property reads resolve without hostname in consumer code,
dev vs prod different base + env param off-prod only,
escape-hatch `casu.call` obeys cache (offline stale same
class) and error taxonomy (server errors named same kinds),
write methods gated and uncached, path must stay relative
to base, registry fetched live then stale offline, registry
offline no-cache is named error. all acceptance met; moved
pending -> done. typed-reads dependency on this spec cleared.

named gaps carried to typed-reads, not acceptance failures
here: live registry-doctor payload carries no api mount
prefix (preview mount included) and no dev/per-component
host — doctor-shape base is the origin and any mount is part
of the consumer endpoint path; registry v2 shape infers
mount from verify_urls but no live endpoint serves v2 today.
queue/status endpoint paths themselves are unproven live —
resolution without hostname is proven, the actual typed-read
endpoint paths are typed-reads' first work.

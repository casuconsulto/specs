# error taxonomy — never silent empty

status: done 2027-01-02, ratified by oz 2027-01-01 seq.
dependencies: http-cache (built loop pass 2, pending on
device airplane residue only; that eyeball does not block
this spec's test-provable acceptance). all acceptance met,
evidence below.

expectations: closed error kinds: offline, unauthorized, server,
parse, not_found, rate_limited. every failure raises/returns named
kind with http status if any, url, retryable boolean. empty list
is data only when server returned empty list; failure never
masquerades as empty. ui consumers render kind + as_of of cache if
served. parse error preserves raw body excerpt bounded.

acceptance: each kind provoked in test (airplane, revoked token,
500 endpoint, malformed json fixture, 404, 429) and named
correctly; no path returns empty-on-failure (code audit + tests).

evidence loop pass 3 (recorded 2027-01-02):
casuconsulto/casu-pythonista 901ca28, tests 94/94 (re-run
verified at evidence pass). closed kinds exactly offline/
unauthorized/server/parse/not_found/rate_limited, refinements
are detail not new kinds. each kind provoked in test and
named correctly: airplane no-cache offline (not empty),
revoked/401 unauthorized, 500 server retryable, malformed
json parse with bounded raw excerpt, 404 not_found, 429
rate_limited with retry-after. no empty-on-failure: tests
cover no-failure-returns-empty with and without cache, server
empty list/items is data, cached empty served stale labeled,
plus code-audit test over client/errors for empty-on-failure
returns. all acceptance met; moved pending -> done.
typed-reads dependency on this spec cleared.

# error taxonomy — never silent empty

status: pending, ratified by oz 2027-01-01 seq. dependencies:
http-cache. blocked until http-cache done.

expectations: closed error kinds: offline, unauthorized, server,
parse, not_found, rate_limited. every failure raises/returns named
kind with http status if any, url, retryable boolean. empty list
is data only when server returned empty list; failure never
masquerades as empty. ui consumers render kind + as_of of cache if
served. parse error preserves raw body excerpt bounded.

acceptance: each kind provoked in test (airplane, revoked token,
500 endpoint, malformed json fixture, 404, 429) and named
correctly; no path returns empty-on-failure (code audit + tests).

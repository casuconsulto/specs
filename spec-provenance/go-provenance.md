# go — provenance

spec: `../go.md`.

oz, 2026-12-28 cst, in tcpdirect summaries:

> i want a casuconsulto.click minifier service!

> eah that is fine. custom slugs but also support short unique
> ids like la.playa etc and sending those as well instead of the
> custom slug. not llike it matters if i'm the only user
> currently.

the second quote is the id/slug ruling: every link carries a
generated short id and may carry a custom slug, and either form
is sendable. oz-only creation follows from "i'm the only user
currently" — public creation was never asked for.

everything else in the spec — the `go` label and rejected hosts,
preview opt-in against the prod-direct default, namespace
collision rules, auth shape, agent token custody, validation
set, byte-exact redirect semantics, backend choices, slices —
is tacitus framing recorded at spec time, unratified except
where estate convention already binds it. canonical flip and
the first real link were oz's call; preview proof was
`example.com` only until then.

oz, 2026-12-28 15:57 cst, minifier side chat, tapping the
flip option:

> flip go to prod, then create the muse link

slug `muse` for the first real link was oz's pick from
offered options the same afternoon. instance separation at
flip (own db/passkeys/token/secret/origins per channel) is
tacitus framing under the standing per-host rp rule.

oz, 2026-12-28 16:00 cst, same chat:

> there should also be an api.casuconsulto.click api surface
> for it etc

api prefix shape follows estate precedent (tasks/budget
caddy handles, no strip; player-preview for the preview
prefix). resolve staying off the api host is tacitus
framing under api-related-things-only on that host.

oz, 2026-12-28 16:47 cst, relayed from the response-queue
chat: artifact-producing services (fetch, paste, go/minifier)
get a casu verb to trigger them and a casu-mcp connector so
they can be triggered programmatically from inside a
conversation; delegate-fetch is the reference implementation.
the list-redacted agent scope, full-grant-only mcp tier, and
disable/delete staying oz-session are tacitus framing under
the relayed hard limit that no new surface exposes a link
target to agent/mcp callers.

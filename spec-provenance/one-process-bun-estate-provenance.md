# provenance — one-process bun estate

oz, 2026-12-28, paste chat. thread: paste backend bun not go
(simple text service) → why is tenant glue python → go dynamic
loading limits vs .net → python tenants to javascript/bun
gains → bun routing, everything a js module → caddy explained,
fine staying → costs/gains all-javascript → interested in
one-process approach → casu already javascript (core yes,
671-line python shim) → same language = include across
boundaries, sidebar/infra dispatch table by enumerating modules
under a namespace → "i kind of want to do this approach where
everything is moved into JavaScript especially because that's
like the language that I like using and it might incline me
more towards doing stuff myself it probably won't but maybe
it will" → scope confirmed: "yeah everything web facing".

measurements/counts verified live 2026-12-28 in chat: tenant
configs, host-router 611 lines, casu src ~17.7k js lines,
server/app.py 671, idle rss bun 13mb / python 10mb / node 61mb.
assessment notes also in deploy-budget tenant-hosts/README.md
(commits 5695f61, 3e5b7d6, b6022ea; push access failed from vm).

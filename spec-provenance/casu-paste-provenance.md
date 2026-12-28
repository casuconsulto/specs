# casu paste — provenance

spec: `../casu-paste.md`.

oz, 2026-12-28, in tcpdirect summaries:

> also maybe a pastebin type service. tcpbot uses dpaste but i
> think it should support several different paste providers, and
> default to the casuconsulto.click paste provider

note the "maybe": scoping/spec work first, not a deploy order.
oz then ruled it gets its own side chat, same as the minifier
(2026-12-28, same conversation). the minifier's id/slug
conventions (8-char base62 + optional custom slug, both
sendable, oz-only creation) were settled in that thread and are
shared by reference, not merged into one service.

everything else in the spec — sibling-not-up, oz-only creation,
expiry defaults, burn, labeling, slices — is tacitus framing,
unratified, awaiting oz's go on the open decisions.

oz, 2026-12-28, same chat: asked whether existing pastebin
api standards exist to design around, clarifying he thinks it
sensible to speak the same api language — dpaste dialect made
native on that basis. host settled same day: "paste. is fine
sub".

oz, 2026-12-28, seq item 1: "90d/7d. at some point it may be
expanded into a public service but for now i just want it to
be defined as an api surface. if it gets expanded then itlll
just be a matter of building a thin layetr over the api
service" — expiry defaults settled; public creation deferred,
core defined as api surface with public as a later thin layer.

seq item 2, burn-after-read v1 plain vs guarded vs later:
oz said "yes" to the v1 hypothesis (2026-12-28).

oz, 2026-12-28 16:47 cst, via response-queue chat: same
surfaces concept as delegate-fetch applies to paste — any
service producing an artifact gets a casu verb to trigger it
and an mcp connector for programmatic triggering from inside
a conversation. folded into spec surfaces + slice 4.

oz, 2026-12-28 17:00 cst: go daemon not required for this,
simple text service, no gain over bun — backend switched to
bun/javascript in spec.

# dashboard grammar — provenance

oz rulings, 2026-12-28, chat 8fa90d85. eight rulings, summarized
here as ruled; the spec body carries the current rule only.

## the rulings

1. the dashboard is formalized into a grammar, with a builder and
   templates. built regardless of Joe Ramos — he is the first
   intended external consumer and may decline; the build does not
   wait on his answer. oz's own dash is tenant zero and migrates
   onto the grammar.
2. each tenant gets their own instance. login is username +
   passcode, the same path for everyone including oz, plus
   passkey.
3. hybrid atom: component unit on the outside, primitive shapes
   inside. one component registry — the structural layer is
   extended, not paralleled. tenants may define overlay
   components in their own instance.
4. split-field end-to-end encryption is the default for external
   tenants: content encrypted, metadata plaintext, search
   client-side. Patch decrypts Joe's — the tenant's agent holds
   the key by the tenant's grant, the host never does.
5. two token classes — task and wiring — grant-and-audit.
   wiring is declarative only; no tenant code.
6. builder, api, and mcp are three transports onto one grammar
   doc. templates apply by copy and are taxonomy-free.
   export/import fails loud on anything unknown.
7. provisioning is manual. no sla, stated honestly. exit is
   export and delete.
8. support: tacitus holds support latitude for Patch and other
   tenants' agents when oz is not around — whatever is necessary
   to get their dashboard operating how they want, bounded by no
   interference with oz's properties and no security risk;
   uncertain defers to oz (grant also recorded in memory,
   dashboard support latitude, 2026-12-28). the shared support
   store lives in the casu kb, exposed via mcp docs and
   diagnostics. knowledge is equal; authority is not.

## sequence

v1 order as ruled: grammar/registry/renderer, then
tenancy/login, then tasks encryption, then builder/templates,
then tokens/audit/mcp, then migrate oz's dash, then synthetic
demo plus spec relay package.

done criteria as ruled: oz parity via the builder; synthetic
non-oz taxonomy tenant; cross-tenant refused, tested; host
cannot decrypt; agent mcp demo end-to-end; clean at 390px;
color never alone.

## context the rulings build on

current dash before migration: a single 10,589-line index.html
(renderBanner/Pills/Groups/Basics/SoberHero/Rail/Projects/Travel/
Repos/Digest/Cadpems), registry name muse-dash, live behind a
passcode at dashboard.casuconsulto.click. component registry
structural layer already exists in casu src/components.js
(catalog-reader, unit-tabs, unit-section, status-language,
search-filter; dispatch fails loud) per
`component-registry-harvest.md`; identity/chrome layer per
`themes-components-registry.md`.

## tacitus framing

unit names and shape list, grammar doc json shape, wiring kinds
and their limits, mcp tool names, the "what the host can see"
comfort panel as the concrete comfort mechanism, metadata
leakage enumeration, key-grant/revocation mechanics, audit log
placement, and the not-in-v1 list beyond the ruled exclusions
(arbitrary tenant script, drag-and-drop): tacitus design within
the rulings, amendable in the body as build teaches. language
javascript/bun per standing rule.

## visual parity + theme facility (2026-12-29)

oz ruling, relayed by parent agent: promoted prod replicated
content but not visual style, and style is important. additions
ruled in the same brief: theme definition format, basic visual
theme editor in builder, mcp theme tools specced but deferred
until the visual editor is competent, tenant-namespaced custom
token types so Patch/Joe are not locked into oz's token economy,
parity first (editor must not delay it), templates/demo stay
default, javascript/bun only.

tacitus design within the ruling: `shell.theme` as built-in name
or inline versioned definition in the grammar doc; base tokens as
defaults not cage; primitive validators per value type, no
arbitrary css/js; declared-fallback-with-warning vs fail-loud;
hub as a built-in definition instance; catalogue css/boot snippet
extracted verbatim from the pre-grammar canonical dashboard; pet
vendored byte-identical from the themes repo and served by the
grammar server (`/assets/*` is the old stack); selector authed
only, public pet without selector, login default; wiring api
theme routes now, mcp theme tools deferred per ruling.

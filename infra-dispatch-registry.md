# infra dispatch registry

status: formalized 2026-12-28 from infra seed 1. build on oz go. provenance: `spec-provenance/infra-dispatch-registry-provenance.md`.

## rule

dispatch tables bind everywhere, all languages; open sets route via registry populated by declaration, unknown value fails loud, never silent fall-through. infra's side menu is populated from a dispatch table: a new surface implements the interface and drops into the codebase, no menu edit. legacy chains are violations, converted on touch/feature-set.

## current state (verified 2026-12-28)

- panel tabs: static `PANEL_TABS` in casu `src/panel.js`, 15 tabs (overview, doctor, git-discord, projects, problems, dns, server-ec2, server-cloudzy, migration, host-audit, actions, settings, rag, audit, reference), labels carry status glyphs. sections render through per-section functions wired by hand; menu markup derives from the static list only.
- casu.js verb dispatch: legacy if-else chain, 42 verb branches; usage strings hand-maintained per branch, drift. conventions/tx verbs added as branches into dispatch-table modules rather than converting the chain.
- precedents in tree: `COLLECTOR_VIEWERS` dispatch in audit-viewers (with silent fallback — known weakness, ruling pending), component registry `COMPONENTS` + `buildComponent` fail-loud, conventions task-type map, close-modules table in transactions.

## section registry shape

each section declares one entry:

- `id` — stable, url/hash-safe
- `label` — display label including status glyph (glyph+text, never color alone)
- `order` / `group` — menu position; groups render as menu groups
- `auth` — visibility: public / authed / admin; menu, routing, and payload all honor it (auth per section, payload checks remain defense in depth)
- `render(data, ctx)` — ssr markup for the section pane, same contract as component builders
- `actions` — declared action ids the section exposes, each with handler + auth + audit shape; unknown action fails loud
- `search` — keywords/aliases for panel search; search index derives from registry
- `data` — loader declaration: what payload the section needs, lazy-loaded on first activation (laziness default; nothing loaded at once)

menu, routing (hash/tab activation), search, and badge wiring derive from the registry. unknown section id fails loud listing known ids. duplicate id at registration fails loud.

registration: per-module files export their entry; one manifest module imports and registers all (bun static imports floor: one line per section in the manifest, zero menu/routing/search edits). registry module owns validation: required fields, auth vocabulary, duplicate ids — doctor-checked.

## verb table shape

casu.js verbs convert to a dispatch table: each verb declares handler, args shape, audit shape, format (human/json), usage line. top-level usage generated from the table, never hand-maintained. unknown verb fails loud listing known verbs. subcommand sets (tx open|do|close..., conventions miss|misses) are nested tables, same pattern.

## conversion order

1. slice 1: verb table. smaller, test-covered, mechanical; tests pin generated usage + unknown-verb failure. proves registry validation shape.
2. slice 2: section registry + manifest; panel menu/routing/search derive; existing 15 sections migrate as declarations, render functions unchanged (extraction, source is baseline). markup shape preserved; panel tests pin tab ids/order/labels.
3. slice 3: actions dispatch per section; hand-wired action routes convert; unknown action fails loud.

each slice one feature set, tests green, prod-direct deploy as slices settle (panel is infra property; preview opt-in not assumed).

## acceptance

- new section = new module file + one manifest line; menu/routing/search/badge appear without further edits, proven by a test section registered in tests only.
- unknown section/verb/action fails loud with known list.
- generated usage matches verb table; test pins no drift.
- auth visibility: unauthed payload contains no admin section markup or data.
- existing panel behavior unchanged: same 15 tabs, order, labels, hash routing.

## open

- auth granularity: section-level declared, but some sections mix public summary + authed detail — split sections or per-payload redaction inside render?
- badge data source per section: declared loader vs central badge collector?
- COLLECTOR_VIEWERS silent fallback: convert to fail-loud in slice 2, or keep monitoring resilience? oz ruling pending from component harvest.
- verb table: aliases as entries or alias map beside table?

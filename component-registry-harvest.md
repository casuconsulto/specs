# component registry harvest

status: spec, 2026-12-28. sequence ratified: estate-wide census first (done, playbook census/), then harvest from infra (oz go 2026-12-28). provenance: `spec-provenance/component-registry-harvest-provenance.md`. parent seed: `infra-adjudication-seeds.md` seed 10.

## rule

one component registry, extending the existing themes registry (COMPONENTS.md slice 1, identity/chrome) rather than a parallel one. structural components harvested from infra register with caps-like documentation: purpose, when to use, how, shadow (the anti-pattern form), no-js form, data shape. dispatch-registered: render by id through a table, unknown id fails loud. includable by SSR (server render functions) and client properties (same markup contract, progressive enhancement). five anti-patterns (interface-scrolling, chrome crowding, delivered-below-promised, mobile-retrofit, affordance invisibility) are checks where checkable.

## census facts the harvest builds on

registry exists identity/chrome only; structural components hand-rolled per property, anti-patterns live in structural layer. infra: catalogReader sole reusable component (~10 uses), COLLECTOR_VIEWERS dispatch precedent, static PANEL_TABS, no theme selector. progress/limits/rules components nonexistent: build-not-harvest, separate slices after dispatch registry. duplication: 3 list-detail, 3+ filter mechanisms.

## slice 1: harvest infra structural components

extract from casu panel into a components module with registry entries:

- `catalog-reader` — compact rows, one entry open at a time, back to catalog, hash-addressable; data: entries[{id,title,summary,body,search}]. no-js form: rows + readers all in markup (reader hidden is enhancement state; content present).
- `unit-tabs` — tab bar + panes, units switch, counts in the open; data: units[{id,label,body}]. no-js: first pane visible, others in markup.
- `unit-section` — section shell, plain title, no narration chrome.
- `status-language` — glyph+text status (never color alone), whole percentages, counts in the open. helpers, not markup container.
- `search-filter` — searchable attrs contract global search matches on; consolidates infra's filter mechanisms at the contract level first.

panel imports from the module and re-exports names (compatibility; call sites unchanged). registry entries carry docs metadata; a docs query (by id or need keyword) returns purpose/when/how/shadow/no-js/data. themes COMPONENTS.md gains the structural entries as declared, pointing at the casu module as source — one registry, two layers (identity/chrome live in themes, structural harvested in casu until a shared hosted form exists).

checks slice 1: registry integrity test (every entry has docs fields, render dispatch covers entries, unknown id throws), markup contract tests per component, anti-pattern checks where mechanical (status never color-alone: glyph+text asserted; counts in open: label carries count).

## slice 2: builders per presentation layer (built 2026-12-28)

registry is not ideas/forms only: every component declares builders per presentation layer, same props contract across layers. `ssr` props -> markup string; `client` props -> live element (or attrs for search-filter) in a client property; `enhance` wires behavior onto markup already in the page, so no-js base + progressive enrichment is a component property, not per-surface hand-wiring. dispatch: `buildComponent(id, layer, arg)`, unknown component/layer fails loud. `clientRuntimeSource()` gives includable js (`window.CasuComponentsEnhance`) for properties without a module system. panel keeps its routing-specific catalog wiring (hash kinds, tab activation) via the enhance onOpen hook shape; generic open/back + tab switching live in the component.

## later slices

progress-viewer, limits-table, rules list/detail, queue-candidate: build-not-harvest, after dispatch registry (seed sequencing). hosted structural registry (themes v1 manifest extension) when a second property consumes. estate adoption convert-on-touch; autocomplete=off violations (sigsegv/toys/blog) are enforcement debt, separate fix.

## proof

tests in casu repo; panel preview built and checked; prod flip oz.

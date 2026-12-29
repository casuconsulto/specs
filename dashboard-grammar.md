# dashboard grammar

provenance: `spec-provenance/dashboard-grammar-provenance.md`.

status: ratified, 2026-12-28. v1 built; synthetic demo deployed
2026-12-28 as a preview (second-person surface, preview opt-in):
https://dashboard-grammar.preview.casuconsulto.click — demo tenant
only, credential relayed out of band, public view off. repo
casuconsulto/dashboard-grammar. canonical dashboard untouched;
promotion/flip is oz's call. honest gaps at the end of this file.
language: javascript/bun only.

## what it is

a dashboard is a document, not a page someone hand-writes. the
document — the grammar doc — declares units in order, what each
unit shows, and where its data comes from. one renderer turns any
valid grammar doc into a dashboard. a builder (visual editor), an
http api, and an mcp tool surface are three transports onto the
same grammar doc: same schema, same validation, same result. a
change made through one is visible through the others because
there is only one underlying document per dashboard.

every tenant gets their own instance: own subdomain, own data
store, own grammar doc, own login. there is no shared dashboard
with tenant views carved out of it. the host's own dashboard is
tenant zero and migrates onto the same grammar, same login path,
same renderer as everyone else — no privileged fork. if the
grammar cannot express the host dashboard, the grammar is wrong,
not the dashboard special.

the system is built whether or not any particular external tenant
wants one. the first intended external consumer may decline; that
changes who uses v1, not whether v1 gets built.

## the atom: hybrid units and shapes

the unit of composition is the component unit. outside, a unit is
a registry component: an id, typed props, and a data wiring.
inside, a unit is built from primitive shapes only:

- `text` — a line or short block of text.
- `metric` — a number with a label and optional unit.
- `status` — glyph + text label, never color alone.
- `row` — one entry: title, optional summary, optional status,
  optional timestamp, optional link.
- `check` — a row with a done/not-done state the tenant can flip.
- `link` — a labelled destination.
- `action` — a button that performs one declared operation
  (complete, snooze, refresh, open).
- `progress` — done/total as whole percentage plus counts.
- `timestamp` — a time, rendered relative with the absolute time
  available.
- `empty` — the declared empty state; a unit with no data says
  so in words, it does not vanish or show a spinner forever.

shapes are the ceiling of expressiveness inside a unit in v1.
there is no arbitrary tenant script, no tenant html, no tenant
css. a unit that needs something the shapes cannot say is a
registry change (below), not an escape hatch.

### v1 units

generic section shapes, named for what they do, not for any one
tenant's life:

- `banner` — one prominent line plus optional subline and status.
- `pill-row` — a row of small status/metric pills.
- `hero` — a large metric band: one headline number or status
  with supporting metrics.
- `group` — a titled section containing other units.
- `checklist` — `check` rows, grouped optionally, with progress.
- `work-list` — `row` entries with status, for ongoing things
  with states.
- `upcoming` — timestamped rows in time order.
- `rail` — a compact column of links and small statuses.
- `digest` — dated entries, newest first, one open at a time.
- `catalog` — searchable compact rows, one entry open at a time,
  back to catalog (the registry's `catalog-reader`).
- `tabs` — unit switcher with counts in the open (the registry's
  `unit-tabs`).
- `section` — plain titled shell (the registry's `unit-section`).

status rendering everywhere follows the registry's
`status-language`: glyph + text, whole percentages, counts in the
open. search follows the registry's `search-filter` contract.

### one registry, extended

units live in the one existing component registry, structural
layer — the same registry that already holds `catalog-reader`,
`unit-tabs`, `unit-section`, `status-language`, and
`search-filter`. dashboard units are new entries in that layer,
not a parallel dashboard-only registry. dispatch is by id through
a table; an unknown unit id fails loud, in the builder, the api,
mcp, and import alike. every unit entry carries the registry's
standard documentation: purpose, when to use, how, shadow (the
anti-pattern form), no-js form, data shape.

tenant overlay components: a tenant may define their own units in
their own namespace (`<tenant>/<name>`), composed declaratively
from the primitive shapes and existing units. overlay units exist
only inside that tenant's instance; they cannot shadow registry
ids, cannot run code, and export with the tenant's grammar doc.
promoting an overlay unit into the shared registry is a host
decision, done by hand, with the tenant's agreement.

## the grammar doc

one json document per dashboard, versioned:

```
{
  "grammar": 1,
  "tenant": "<tenant id>",
  "title": "...",
  "units": [
    { "id": "u1", "component": "checklist",
      "props": { "title": "..." },
      "wiring": { "from": "tasks", "filter": {"state": "open"},
                  "sort": "due", "limit": 20 } }
  ],
  "overlay": [ ... tenant-defined units ... ]
}
```

validation is total and shared: unknown component, unknown shape,
unknown prop, wrong type, dangling wiring reference, or a grammar
version newer than the renderer understands all fail loud with
the offending path named. nothing renders half-valid. a doc that
fails validation changes nothing — writes are all-or-nothing.

## wiring: declarative only

a unit's data comes from a declared wiring, never from code:

- `static` — literal rows/shapes in the doc itself.
- `tasks` — the tenant's task store (below).
- `manual` — entries the tenant (or their agent, under grant)
  writes through the builder/api/mcp.
- `feed` — a url the host fetches server-side on a schedule and
  maps into rows by declared field names. the mapping is data:
  which field is the title, which is the timestamp. no transforms
  beyond field selection, filter, sort, limit.

wiring supports exactly: source, filter (field equals / state),
sort (declared field, direction), limit. anything richer is a
new wiring kind in the registry, reviewed once, available to
everyone — not per-tenant code.

## builder and templates

the builder is a form-and-list editor over the grammar doc: add
unit (pick from registry, with its purpose/when/shadow docs in
the picker), edit props, set wiring, reorder, remove, preview at
phone width. no drag-and-drop in v1; reorder is explicit
move-up/move-down, which works with a keyboard and at 390px.
every builder action is a grammar-doc write through the same
validation as the api and mcp.

templates are starting grammar docs. applying a template copies
its units into the tenant's doc; after the copy there is no live
link — editing the template later does not change dashboards
built from it, and editing a dashboard does not change the
template. templates are taxonomy-free: a name, a one-line
description, and the doc. no category tree, no tags-as-law. any
tenant's doc can be saved as a template (their own, or shared if
they choose); shared templates carry no tenant content, only
structure and static placeholder text the author wrote for
sharing.

export is the grammar doc plus overlay units plus template
copies, as one json file. import validates the whole file first:
unknown component, unknown shape, or unknown grammar version
fails loud, names every offending id, and imports nothing. no
partial imports, no silent drops, no best-effort rendering.

## tasks and split-field encryption

the task store is the first data source with real tenant content,
and it sets the encryption pattern for content-bearing sources.

split-field: each record has content fields and metadata fields.

- content fields — title, body, notes, anything the tenant
  wrote — are encrypted on the client before they leave the
  device, and decrypted on the client after they return. the
  host stores ciphertext and cannot decrypt it. there is no host
  key, no recovery key held by the host, no server-side plaintext
  at any point.
- metadata fields — record id, timestamps, state (open/done),
  ordering, unit/component ids, approximate size — are plaintext,
  because the host needs them to store, sort, count, and sync.

search over content is client-side, after decryption, on the
tenant's device. the host cannot search what it cannot read, and
does not pretend to.

keys: the content key is derived from the tenant's passcode on
the client and never sent to the host; a passkey, when enrolled,
can unwrap the same key through the platform authenticator so
the tenant is not typing the passcode on every visit. a tenant
may explicitly enroll their own agent as an additional key
holder — the agent receives the key from the tenant, through the
tenant's client, as a deliberate grant — so the agent can read
and write task content on the tenant's behalf. that grant is the
tenant's to give and the tenant's to revoke by key rotation;
revocation re-encrypts going forward and cannot unshare what the
agent already read, and the ui says exactly that.

### the comfort mechanism, and what leaks

encryption a tenant cannot inspect is a promise, not a
mechanism. so the dashboard shows its work:

- a "what the host can see" panel, per tenant, listing the exact
  metadata fields stored in plaintext for their instance, with
  live values for a sample record next to its ciphertext.
- export includes the ciphertext as stored, so the tenant (or
  their agent) can verify the host's copy is not plaintext.
- the login and key screens state plainly: forget the passcode
  and lose the passkey, and content is unrecoverable — by the
  host too. that is the cost of the host not holding a key, and
  it is stated before the first task is written, not after.

metadata leakage, named: the host (and anyone who compromises
the host) can see how many tasks a tenant has, when each was
created and completed, how often they use the dashboard, the
shape of their dashboard (which units, in what order, wired to
what), and roughly how much they write. the host cannot see
what any of it says. tenants for whom the metadata alone is
sensitive should not put that part of their life in this system,
and the spec says so instead of implying otherwise.

encryption is the default for external tenants. tenant zero
migrates onto the same split-field store; the host reading their
own content happens client-side with their own key, same as
everyone.

## tenancy, login, passkey

provisioning is manual in v1: the host creates the instance,
sets the tenant id and subdomain, and hands over a one-time
enrollment link. there is no self-serve signup, no billing, no
public registration surface to abuse.

login is one path for everyone, tenant zero included: username +
passcode. the passcode does double duty — it authenticates, and
it derives the content key client-side. the host stores a
verifier for authentication, never the passcode and never the
content key. passkey enrollment is offered after first login
and is additive: passkey sign-in unwraps the content key;
passcode remains as fallback unless the tenant removes it,
knowing removal makes the passkey a single point of failure for
their content.

cross-tenant isolation is structural, not a filter someone
remembered to add: separate instance, separate store, separate
keys, and every api/mcp call is bound to one tenant by its
credential. a credential for one tenant presented against
another tenant's instance is refused, and that refusal is tested,
not assumed.

## tokens: two classes, grant-and-audit

agents act under tokens the tenant grants. two classes, because
"help me with my tasks" and "rearrange my dashboard" are
different kinds of trust:

- task token — read/write task and manual-entry content (with
  the key grant above, if the tenant gave one), complete and
  create tasks. cannot change layout, wiring, templates, or
  tokens.
- wiring token — change the grammar doc: units, props, wiring,
  templates, overlay units. cannot read task content unless also
  granted a task token and the key.

every grant is explicit, scoped to one tenant and one class,
time-bounded, and revocable by the tenant instantly. every use
is written to an audit log the tenant can read in their own
dashboard: which token, what operation, when, success or
refusal. there is no silent agent action and no unscoped
"admin" token for tenants to hand out by accident. the host's
own operations access is separate, does not include tenant
content keys, and its use on a tenant instance is also audited
in that tenant's log.

## mcp surface

one mcp endpoint per tenant instance, tools mirroring the api
and builder exactly — an agent and a human editing the same doc
see the same validation errors in the same words:

- `list_components`, `list_templates`, `list_units` — catalogue
  with purpose/when/how/shadow, templates, current units.
- `add_unit`, `remove_unit`, `reorder_unit`, `set_binding`,
  `set_settings` — declarative wiring only.
- `apply_template`, `save_template`.
- `export_dashboard`, `import_dashboard` — import fails loud on
  unknown ids.
- `task_create`, `task_list`, `task_update`, `task_filter` —
  content fields move as ciphertext unless the caller holds the
  tenant's key grant and decrypts on their side; the server
  never sees plaintext either way.
- `docs_search`, `docs_read`, `diagnostics`, `support_propose`
  — the shared support store (below): docs and runbooks any
  tenant's agent can read, a diagnostics summary of the caller's
  own instance (unit ids, token scopes, counts) containing no
  content fields, and proposal submission for curation.
  granting and revoking tokens happen in the tenant's own
  logged-in session, never by token.

## support, no sla, exit

support knowledge is shared; authority is not. a shared support
store — runbooks, error catalog, diagnostics guidance — lives in
the host's knowledge base and is exposed to every tenant's agent
through the mcp docs/diagnostics tools above, on equal terms.
reading the same runbook does not give any tenant, agent, or
support helper authority over another tenant's instance:
authority comes only from that tenant's grants.

when the host is unavailable, the host's agent may act as
support for a tenant's agent: doing what is necessary to get
that tenant's dashboard operating the way the tenant wants,
bounded by no interference with the host's own properties and
no security risk to anyone. anything uncertain waits for the
host. support actions on a tenant instance are audited in that
tenant's log like everything else.

no sla, honestly: this is a small system run by one person and
their agent. it will sometimes be down, fixes will sometimes
wait, and no uptime or response-time promise is made. what is
promised is the exit: at any time the tenant can export
everything (grammar doc, overlay units, templates, task
ciphertext plus — from their own client, decrypted — task
content, audit log) and can have the instance deleted, store
and all, with deletion confirmed in writing. export formats are
plain json and markdown, readable without this system.

## v1 scope and build order

1. grammar, registry units, renderer.
2. tenancy and login (username + passcode, passkey).
3. tasks with split-field encryption.
4. builder and templates.
5. tokens, audit, mcp surface.
6. migrate tenant zero onto the grammar.
7. synthetic demo tenant plus a spec relay package a prospective
   tenant's agent can summarize for them.

done means all of:

- tenant zero's dashboard reaches parity through the builder —
  built from grammar doc + registry units, no hand-written page.
- a synthetic tenant with a deliberately non-host taxonomy
  (different section names, different groupings, different
  habits) runs cleanly on the same renderer.
- cross-tenant access is refused, proven by tests: credentials,
  tokens, and mcp calls from one tenant against another's
  instance all fail.
- the host cannot decrypt tenant content, proven by test: given
  the full server-side store, no content field is recoverable.
- an agent completes a real task end-to-end over mcp: read
  grammar, change a unit under a wiring grant, create and
  complete a task under a task grant, and the audit log shows
  all of it.
- clean at 390px wide: no horizontal scroll of the interface,
  scrolling is for text.
- status is never conveyed by color alone, anywhere.

## not in v1

- arbitrary tenant script, html, or css; overlay units are
  declarative compositions of shapes and units only.
- drag-and-drop building; reorder is explicit moves.
- self-serve signup, billing, or public registration.
- live-linked templates; templates copy, then diverge.
- server-side search or analytics over encrypted content.
- shared/multi-user tenant instances; one tenant, one login,
  plus their granted agents.
- any uptime, response-time, or support sla.

## v1 state and honest gaps (2026-12-28)

built and proven by tests (85 pass): grammar core + registry units,
per-instance declarative overlay persisted and passed through
render/validate/builder/mcp, tenancy + username/passcode login,
real webauthn passkey enroll/verify (per-host rp), split-field
encryption, builder + templates, task/wiring tokens with expiry +
rotate + audit, mcp surface incl. overlay add/remove, oz parity
sections as grammar units rendering server-side on the seeded oz
tenant, rendered 390px audit (headless chrome, overflow 0).
agent-maintains-demo proven against the deployed preview over mcp
under a wiring token: add/reorder/remove unit, export/import
roundtrip, diagnostics own-instance, doc restored.

gaps, named plainly:

- live data producers landed 2026-12-29 as the minimal provider
  layer (below); parity bindings resolve live on canonical.
- oz's phone passkey enrollment is owed; synthetic-authenticator
  tests prove the ceremony, not that device.
- a passkey session does not unwrap the instance key (no prf yet):
  encrypted content stays `keyLocked` until passcode login.
- canonical flip done 2026-12-29; the public preview stays
  synthetic-demo-only, no oz tenant on it, Joe not provisioned.
  oz device login (existing passcode via bridge / bootstrap /
  passkey enroll on canonical rp) is the owed device check.
- feed wiring, client-side key derivation in the browser, and
  passcode reset are not in v1 as built; encryption as built is
  server-memory unwrap during a session (store alone cannot
  decrypt — see repo README honest limits).

## provider registry (minimal built 2026-12-29, general next slice)

a unit binds to a content type; a provider produces content types;
a tenant holds per-provider instance state. content types are
versioned schemas with a scope (public | authed | tenant-private).
provider entries: `{id, produces, paramsSchema, authClass, scope,
ttlMs, failure stale-marked|empty-words|fail-loud, provenance}`.
instance state: `{state unconfigured→needs-credentials→ready→
degraded|revoked, credentialRef {kind, ref} only, config
(non-secret), consentScope, health, cacheWatermark}`. never
usernames, passwords, or raw secrets in doc, registry, or state;
setup is session-only credential-ref ingestion (server-env ready
when the env ref is present; oauth/vault/passkey ceremonies stubbed
honestly as needs-credentials). binding validation fails loud
naming provider + state when not ready; degraded renders
stale-marked. resolution is async with per-binding ttl cache +
last-good, never silent empty. public rendering resolves
public-scope providers only — authed providers are not fetched —
with allowlist mapping + scrub as second layer.

built providers: local-tasks (tenant-private), dashboard-feed-
public and dashboard-feed-authed (scoped producer-feed on the
existing dashboard api, bearer credential ref). general registry —
more sources, real ceremonies, per-tenant consent flows — is the
next slice, designed against this shape.

## visual style: theme layer (built 2026-12-29)

style is part of the grammar contract, not a skin bolted on after
content parity. the promoted canonical dashboard first replicated
oz's content in a generic style; that was a defect, named by oz
2026-12-29 ("style is important"). a dashboard's look is declared
in its grammar doc at `shell.theme`, travels with export/import,
and is edited through the same transports as the rest of the doc.

`shell.theme` is either a built-in name (`default`, `hub`) or an
inline versioned theme definition:

```json
{
  "version": 1,
  "name": "joe-look",
  "title": "joe look",
  "structure": "default",
  "tokens": {
    "paper": { "type": "color", "value": "#101418" },
    "joe:accent": { "type": "color", "value": "#ff8800" },
    "joe:glow": { "type": "joe:soft-shadow", "value": "0 0 12px #ff8800" }
  },
  "tokenTypes": {
    "joe:soft-shadow": {
      "valueType": "shadow",
      "default": "none",
      "fallback": "none",
      "description": "glow under cards"
    }
  },
  "typography": {},
  "components": {},
  "layout": { "railUnits": [], "wideUnits": [] },
  "chrome": { "pet": false, "selector": false }
}
```

rules:

- base tokens (paper/card/ink/muted/ok/warn/blue/bad, radii,
  border width, shadow, fonts, spacing) are defaults, not a cage.
  a definition may override any of them and add its own.
- custom tokens and custom token types are tenant-namespaced
  (`joe:accent`, `joe:soft-shadow`). a bare unknown name fails
  loud and teaches the namespaced form. no tenant is locked into
  another tenant's token economy: Patch/Joe define their own
  tokens and types without touching oz's.
- a custom token type declares `valueType` (one of the primitive
  validators: color, length, font-stack, enum, number, shadow,
  string, duration), optional enum `values`, number/length
  `min`/`max`, `default`, `fallback`, `description`.
- token entries carry `value` or `ref` to another token, optional
  `fallback` and `description`. ref cycles fail loud.
- component bindings (`components.<slot>.<property>`) reference a
  token by name, `{token, fallback}`, or a literal `{value}`
  validated against the property's primitive. slots are a fixed
  whitelist (unit, unitTitle, banner, pill, searchInput, tab,
  row, heroValue, readoutCell, chip, dispatchCard, ...); each
  property has a declared primitive type.
- unknown token or type fails loud, unless the entry declares a
  fallback — then the fallback is used and a warning is returned
  (api response, preview, html comment in the fragment). fallback
  is never silent.
- no arbitrary css/js injection from tenant definitions: every
  value is validated per type; `url()`, braces, semicolons,
  markup, and script/style breakouts are rejected. tested.
- `structure` (`default` | `hub`) picks layout chrome; a custom
  derivative of hub keeps hub structure with its own tokens.
  `layout.railUnits` / `layout.wideUnits` place units in the rail
  and wide bands; overlap fails. `chrome.pet` / `chrome.selector`
  toggle the pet and the casu catalogue selector; `chrome.subtitle`
  and `chrome.timezone` are validated strings.
- hub is a built-in definition instance of this format, not a
  special case in code: hub tokens, gohu font stack, halftone
  ground, 1240 wrap with 270 rail, pet + selector chrome. the
  catalogue token blocks, font faces/stacks, material layer, and
  pre-paint boot snippet are extracted verbatim from the
  pre-grammar canonical dashboard into `src/theme-catalogue.css` /
  `src/theme-boot.html` (generated; regenerate with
  `bun scripts/extract-theme-catalogue.js`). the pet is vendored
  byte-identical from the themes repo (`src/pet.js`, served at
  `/pet.js`; `/assets/*` belongs to the old stack).
- when `chrome.selector` is on, catalogue picks reskin the page
  (css vars alias the catalogue vars, definition values as
  fallback) and the pet morphs with `data-theme`. consequence,
  stated in the editor: token edits do not govern colours while
  the selector is on; turn it off to make tokens govern. editor
  preview forces the selector off so edits are visible.
- selector mounts on the authed dashboard only. the public view
  carries the pet but no selector (no button, sheet, mount, or
  script) and stays on the tenant's declared theme. login stays
  default. templates and demo stay default; no tenant inherits
  oz's styling by default.
- status is never colour alone: glyph + text on banner pills,
  filter pills, readout labels, dispatch states (protanomaly).

the builder carries a visual theme editor: start from current /
default / hub, token controls generated from the definition
(including custom tokens, colour picker synced for hex colours),
add/remove custom tokens, declare/edit/remove custom token types,
typography controls, component bindings, chrome/layout fields,
live preview against the dashboard fragment (debounced, last good
preview stays on refusal), save/apply, export/import of the
definition json. wiring api: `GET /api/theme`,
`PUT /api/theme`, `POST /api/theme/preview` (wiring token class;
cross-tenant and unauthenticated refused by the existing guard).

mcp theme tools are specced here and deferred until the visual
editor is competent in use: `get_theme`, `set_theme`,
`list_theme_tokens`, `define_token_type`, `set_token`,
`set_component_binding`, `export_theme`, `import_theme`,
`preview_theme` — wiring class, same validation, same warnings.
until then Patch designs via export/import and the wiring api.

known visual deltas after the parity pass, named plainly:
dispatch is an inline card section, not the original modal sheet;
public view has no readonly selector (original had one);
catalogue themes other than hub get token/material/font/pet
reskin, not hand-ported per-theme identity extras; banner carries
the filter pills (original had a separate filter row); grouped
units nest subcards inside the unit card; multi-axis chart line
colours cycle tokens approximately (glyph/label/dash remain the
non-colour encoding); the builder is hub-styled with the editor
as a section, not the original customize sheet.

# component registry generalization

status: spec, 2027-01-01. language: javascript (bun). provenance: `spec-provenance/component-registry-generalization-provenance.md`. extends `component-registry-harvest.md`; the casu structural registry (`src/components.js`) is the registry being generalized, not a parallel one.

## rule

a registry component is one declared thing with multiple renderings, each rendering carrying its own logic: `ssr` (props -> html string), `client` (props -> dom element/attrs, progressive enhancement), `enhance` (behavior onto markup already in the page), `widget` (in-chat/widget descriptor: html face + text twin + declared actions), `deck` (casu-deck descriptor: title, lines, actions), and `text` (text/plain). text is mandatory for every component: a component that cannot say itself in plain text is not registered.

fallback negotiation is both surface capability and component preference. a surface declares the renderings it can host; a component declares its preference order. negotiation picks the component's most-preferred rendering the surface can host, unless the surface names an explicit preference it can host, in which case that wins and the override is named in the result. when nothing else intersects, text is the floor. unknown component, unknown rendering, and unknown surface capability fail loud, never silent fall-through. every negotiation result names what was chosen, what was available, and why (component preference, surface preference, or text floor), so a deficient rendering cannot hide behind a deficient presentation.

## role metadata

every component declares its role: what job it fills, when to reach for it, when not to, and which surfaces it is meant for. role metadata is queryable (docs query matches role text) so an agent presenting an interaction — chat, dashboard, deck, or the 343 harness — finds the component that functionally fills the role instead of building its own. purpose/when/how/shadow/no-js/data documentation from the harvest slice stays required.

## actions

a component may declare actions: id, label, permission, and the renderings the action is available in. actions are permission-checked at render time against the caller's granted permissions; an action the caller cannot run is not presented as runnable — it is omitted from the runnable set and named in the denied set with the missing permission. declaring an action does not implement its effect; the host surface owns execution and its own authorization check. the registry contract is presentation + permission shape only.

## first tenant: error-report

the error component is the first tenant of the generalized registry. shape:

- declared error kinds plus structured facts; an agent gloss is carried only for unknown kinds, labeled as gloss, never dressed as a declared kind.
- collapsed face: what broke, streak, who is on it, whether it needs oz. glyph + text, never color alone.
- expandable to the verbatim error behind it, plus facts (surface, kind, first/last seen, fingerprint where known).
- one component across chat (widget), dashboard/infra (ssr/client), deck (deck descriptor), and plain text (logs, cli, fallback).
- declared actions `ack`, `assign`, `silence`, each permission-checked (`error:ack`, `error:assign`, `error:silence`) and available per rendering as declared.

## scriptable rendering (2027-01-01, oz go)

`scriptable` is a rendering adapter for ios home/lock-screen widgets via the Scriptable app. the adapter owns scriptable styling and layout (ListWidget stacks, fonts, spacing per widget family); the component declares semantic intent only — no scriptable api calls and no raw style in component code. adapter capabilities: rich styled face, small/medium/large/accessory families, tap target, refresh hint. declared losses: no expand/collapse, no in-widget actions beyond tap-to-open, refresh cadence is ios-controlled (hint only), no live data push.

delivery is bootstrap + manifest, not paste-per-widget: one bootstrap script pasted once into scriptable fetches a manifest (component id, version, script url, sha256) from casu, downloads the versioned widget script, caches it in scriptable's icloud folder, and runs it; each refresh checks the manifest version first. version pinning is server-side; rollback is the manifest pointing back at a prior version. offline or fetch failure runs the cached script and shows the failure state in the widget — never a blank widget, never silent.

auth: private widgets stay private. the bootstrap generates a device secret on-phone into the scriptable keychain (never in chat, logs, or the bootstrap file), enrolls for a short-lived pairing code, and oz approves that code through the admin-gated approval path; the server then issues an hmac-signed token (device id + `scriptable:read` scope) which the bootstrap stores in keychain. manifest and script endpoints require that signed token and check the device is still approved; unauthenticated is 401, revoked is 401, unconfigured fails closed 503. enrollment is rate-capped and pending records expire.

first payload: `sober-counts` — sober + nicotine-free day counts computed on-device at render from start dates carried in the auth-served script (standing ruling 2026-12-18: never baked counts, never server-recomputed). start dates are server configuration, never in the repo or a public endpoint. the component registers with role metadata and the mandatory text rendering like every other component; scriptable joins its preference order, text remains the floor.

## trial set

a live widget-rendering trial set renders several different registry components (error-report, progress-viewer, status-language, catalog-reader, unit-tabs) through the widget adapter with their text twins and negotiation results beside them, so oz can evaluate the rendering shape before surfaces adopt it. trial actions are inert demonstrations of the permission shape, labeled as such; they execute nothing.

## acceptance criteria

1. registry integrity: every component has docs fields, role metadata, a text rendering, and a preference order naming only declared renderings; validation fails loud on a component missing text or role.
2. negotiation: surface capability ∩ component preference picks the component-preferred rendering; explicit surface preference overrides and is named; empty intersection falls to text; unknown component/rendering/capability throws.
3. error-report renders in ssr, widget, deck, and text from the same props; collapsed face carries what broke/streak/owner/needs-oz; verbatim error is present expanded; unknown kind carries labeled gloss, declared kind does not need one.
4. actions: ack/assign/silence appear runnable only with their permissions granted and only in declared renderings; denied actions are named with missing permission.
5. existing components gain role + text + widget/deck adapters without breaking ssr/client/enhance dispatch or panel call sites.
6. trial set renders live (deployed surface, token/version observed) with widget face, text twin, and negotiation result per component; oz eyeball is the subjective residue, named as owed, not dressed as objective.
7. scriptable: manifest + script endpoints live auth-gated (signed token returns component id/version/script url; unauthenticated 401); version pin + rollback-by-manifest demonstrated; bootstrap contains no secret; counts computed from start dates at fixture dates including the nicotine definition note; oz phone render after paste is the device-bound residue, named owed.

## non-goals

no freeform agent-authored component code in this slice (the registry approaches that shape; it does not open it). no action execution backend. no deck-native rendering implementation beyond the descriptor contract. dashboard-grammar catalogue alignment is a later slice; this spec generalizes the casu structural registry it was harvested from.

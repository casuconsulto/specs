# casu audit module

status: spec, 2026-12-22. formalized at oz's request; not yet built, no build authorization implied by this document alone.

provenance: oz, 2026-12-22 16:05 cst, verbatim: "I wanted to formalize the idea of the casu audit module. let individual . services habe their own audit providers that handle translating wherever data they need tk report on to a format that the casu audit module speaks. maybe also allow them to ship presentation logic for things that don't follow a generic presentation strategy"

typos read as: habe = have, tk = to, wherever = whatever (tacitus reading, uncontested). everything below beyond that quote — entity shapes, vocabulary, seams, migration order — is tacitus inference, unratified, until oz or a build slice ratifies it at point of use.

## idea in one paragraph

every service knows things about itself that casu currently learns through one-off shapes: doctor flags, delegate divergence reports, host-audit collectors, the harness ledger, pond queue state. the casu audit module is one canonical format and one generic presentation surface in infra. each service ships an **audit provider**: a translator from its native data into the format casu audit speaks. casu core never learns provider shapes; a second service reporting a new kind of thing is a new provider, not a core change. when a service's data genuinely doesn't fit the generic presentation, it may also ship presentation logic through a defined, sandboxed seam — generic first, custom as the exception with a fallback.

## verified starting state (2026-12-22)

- **doctor / publish-doctor**: casu doctor inventories ~69 registry projects, emits flags + a debt ledger, appends a record to `audit/audit.jsonl` (append-only truth, public, secrets excluded at write, corrections are new records). publish-doctor ships registry/doctor state to both hosts hourly; the infra panel renders it. flags are strings with implicit severity; there is no shared finding shape.
- **delegate reports**: cloudzy + ec2 delegates emit typed, ed25519-signed, timestamped, evidence-hashed, redacted report v1 (disk/services/applied-registry). vm ingest doctors desired-vs-applied and flags no-report / stale / desired-stale / divergence / extra / disk-low / spot-mismatch / bad-signature. `delegate-extra` is informational, never a failure. this is the closest existing thing to an audit provider: signed, versioned, redacted at source, judged centrally.
- **host audit**: server-casu collectors (specs, memory, cpu, load, uptime, storage, storage-audit, historical) behind `/audit.json`, cached latest + history series, trend deltas, partial runs preferred, heavy collectors daily-cached. name collision to resolve in migration: this becomes one provider ("host audit") inside the module, not a rival meaning of "audit".
- **harness ledger explorer** (spec `harness-model-selector-infra-ledger.md`, same day, building): 343 extension serves versioned `GET /api/infra/report` + row-level `GET /api/infra/ledger` authenticated server-side; infra panel tab fetches server-side, session-gated, token never reaches the browser, unreachable = named failure, never fabricated rows. this is the concrete provider/consumer pair the module generalizes; it must keep working unchanged through migration.
- **infra panel**: casu admin panel, tab layout, search spans tabs, per-section filters, mobile drawer nav, session-gated payloads absent logged out. generic audit presentation lands here as a tab, not a new property.
- **registry manifests**: deploy-budget `registry.json`, manifest_version 1, declarative only, no per-project scripts. provider registration extends the manifest; it does not add a second registry.
- **stores precedent**: per-service sqlite, wal, fts5 where search is needed; kv migrates to typed tables, no shim beyond a migration bridge.

## core model

three record kinds. a provider emits any subset; most emit findings + events.

### check

a named question a service can answer about itself, declared once, observed repeatedly.

- `check_id`: stable, namespaced by service (`delegate.cloudzy.divergence`, `pond.youtube-wall`, `doctor.readme-lint`). renaming is a new check; the old one is retired, not edited.
- `service`: registry slug. identity comes from the registry, never self-asserted in payloads alone (see auth).
- `title`: short lowercase label. `description`: one line, what a failure means and what to do — numbers a choice needs, no mechanism narration (over-explanation rule).
- `kind`: `state` (current verdict), `ledger` (append-only rows), or `series` (numeric samples over time).
- `cadence`: expected observation interval; drives staleness. `stale_after` defaults to 2× cadence.
- `severity_default`: see vocabulary below; an observation may raise, never silently lower, it.

### observation (finding instance)

one answer to one check at one time. state checks keep the latest observation as current truth; history is retained.

- `check_id`, `service`, `observed_at` (provider clock), `ingested_at` (casu clock). both, always; skew is data, not an error to hide.
- `verdict`: `pass` | `fail` | `unknown` | `informational`. unknown is a first-class answer — a check that could not run says so; it never borrows the last verdict and re-stamps it fresh.
- `severity`: `ok` | `info` | `nag` | `warn` | `blocker`. verdict says what is true, severity says how much it matters. `informational` verdict pairs with `info` severity (delegate-extra precedent). blocker = prod gate or oz action required; nag = doctor-style debt that waits.
- `summary`: one lowercase line, the headline a list row shows.
- `detail`: structured fields (typed scalars + short strings), provider-defined keys, rendered generically as labeled rows. free-form blobs are evidence, not detail.
- `evidence`: list of `{label, url?, hash?, excerpt?}` — links to the native surface, content hashes for signed reports, short redacted excerpts. evidence is how a finding stays checkable without casu storing the native data.
- `subject`: optional sub-identity the finding is about (a project slug, a host, a provider entry, a queue). lets one check emit many findings without minting check ids per subject.
- `dedupe_key`: provider-supplied stable key per (check, subject, episode). re-observation of the same episode updates `last_seen_at` and count instead of minting rows; a verdict change closes the episode and opens a new one. this is what keeps hourly ingest from becoming hourly noise.

### event

append-only row for ledger-kind checks: something happened, at a time, with typed fields. harness ledger rows, deploy records, audit.jsonl verbs all fit. events are never updated; corrections are new events referencing the corrected id (audit.jsonl precedent).

- `event_id` (provider-stable, idempotency key), `check_id`, `service`, `occurred_at`, `ingested_at`, `summary`, `fields` (typed), `evidence`.
- optional `verdict`/`severity` when the event itself is a failure (a failed download, a 502 from the harness).

### series sample

`check_id`, `service`, `sampled_at`, `value` (number), `unit`. host-audit trend keys, disk-free percentages, queue depths. percentages are whole numbers in presentation (standing rule); storage may keep precision, display may not invent it.

### provenance twin

every record carries its twin, per the rationale-ranks rule:

- `origin`: `{provider, provider_version, native_id?, native_url?}` — where this came from in the service's own terms.
- `translation`: `{format_version, translator}` — which provider code mapped native → canonical, so a mistranslation is attributable and re-runnable.
- `ratification`: `observed` (machine-read from live state) | `declared` (service asserts it) | `inferred` (tacitus/provider guess, flagged, ranked below observed). inferred findings render with their flag; they are never silently promoted.
- `redaction`: what was stripped at source (key material, secrets, other people's business). redaction happens in the provider, before transport; casu audit stores only what it may show in infra. a record that arrives containing obvious secret material is rejected and the rejection itself becomes a finding against the provider.

## ingestion contract

one envelope, two transports, same validation:

```json
{ "v": 1, "service": "retention-pond", "generated_at": "…",
  "provider": {"name": "pond-audit", "version": "1.2.0"},
  "checks": [ …declarations, only when changed… ],
  "observations": [ … ], "events": [ … ], "samples": [ … ],
  "cursor": "opaque, for ledger paging" }
```

- **pull (primary for state/series)**: casu fetches the provider endpoint server-side on cadence, exactly like the panel fetching the harness report today. provider declares the endpoint in its registry manifest. pull keeps one scheduler (casu hourly maintenance + per-check cadence) and makes staleness casu-observed rather than provider-claimed.
- **push (primary for events)**: provider posts envelopes to casu audit ingest as events happen, or casu pulls ledger pages by cursor (harness ledger shape). either way `event_id` idempotency makes replays free; partial progress persists per slice, a failed batch costs the batch, never the run.
- **validation**: schema-checked at ingest; malformed records are quarantined with the named reason and counted in a provider-health finding — never silently dropped, never allowed to poison the store. unknown fields pass through into `detail`/`fields`; unknown verdict/severity values reject the record (vocabulary is core-owned).
- **versioning**: `v` is the format version. casu accepts current and previous; a provider on a future version gets a named refusal and a finding, not a best-effort parse. provider version rides every envelope for attribution.
- **auth**: server-side only, both directions. pull: casu holds a per-service bearer token (panel-host env precedent: `CASU_HARNESS_TOKEN`); push: provider holds a casu-issued token scoped to its own service slug — a provider cannot write another service's findings. signed envelopes (delegate ed25519 precedent) are the upgrade path for hosts casu doesn't operate; cors is never auth. tokens never reach the browser; infra renders from casu's store, session-gated like every sensitive panel section.
- **failure semantics**: provider down ≠ service down, and the module says which. fetch failure produces a `provider-unreachable` observation against the provider itself, last good data stays visible stamped with its age, stale is labeled stale — never re-stamped, never fabricated, never silently emptied. a service with no provider is listed as such in infra (absence is shown, not hidden); zero findings ≠ no problems, it may mean nobody is reporting.

## storage + query

- one casu-owned sqlite store for the module (wal, fts5 over summary/detail/fields), typed tables per record kind, provenance twin columns on every row. per-service sqlite precedent applies to services; the module is itself a service, so it gets one store, not one per provider.
- retention: observations keep episode history; events keep everything by default with per-check retention declared in the check (ledger rows are the point); samples downsample after a declared window. retention is declared, never a silent sweep.
- query api, session-gated, server-side: findings by service/severity/verdict/subject/search with count badges; check detail with episode history; event pages by cursor with field filters; series by window. filters compose; search is fts, not substring scans over blobs.
- cli parity: `casu audit` grows verbs over the same store (`casu audit findings [--service] [--severity]`, `casu audit check <id>`) so agents read the same truth oz sees in infra. existing host-audit verbs keep working, re-pointed at the host-audit provider.

## generic presentation (infra)

one `audit` tab in the infra panel. generic strategy, in order of what oz scans:

1. **service strip**: every registry service, provider present/absent, worst current severity with icon + text label (never color alone, protanomaly), finding counts split into badges separate from titles, data age.
2. **findings list**: filter row (service, severity, verdict, search), rows as labeled cards on mobile / table on desktop, summary + subject + age + provenance flag when inferred. load-more paging, no sideways page scroll, full-width tap targets.
3. **finding detail**: summary, detail fields as labeled rows, evidence links, episode history (first seen, last seen, count, verdict changes), provenance twin in plain form.
4. **ledger view**: for ledger-kind checks, filterable event rows with the check's declared columns; series checks render as trend value + delta with shape + number (host-audit ▲▼● precedent), sparkline optional.
5. **provider health**: unreachable/stale/quarantined providers named with reason and age, in the same list, not a separate log nobody opens.

chrome rules bind: lowercase typography, plain canonical/preview + generated local time, no mockup wording, no over-explaining copy, theme/palette/font selector compliance (presentation uses panel tokens, never hard-coded palette). dev/preview exempt from copy rules; prod is not.

## audit providers

a provider is an adapter that lives with the service (its repo, its deploy), translating native data into the canonical format. core/adapter boundary: casu core knows checks, verdicts, provenance; it never learns what a youtube wall or a cooldown is. those words appear only inside provider-owned summaries, detail keys, and check ids.

provider contract:

- **registration**: registry manifest extension, declarative:
  ```json
  "audit": { "provider": "pond-audit", "endpoint": "https://…/audit/report",
             "transport": "pull", "cadence": "15m",
             "presentation": { "tier": 0 } }
  ```
  discovery is reading the registry; no provider, no tab entry beyond "no provider". doctor gains a nag for services with a store or a queue and no provider (nag only, never a prod block at introduction).
- **declaration before data**: first envelope declares checks; casu rejects observations for undeclared checks (quarantine + finding). declaration changes are versioned with the provider.
- **redaction at source**, secrets and other people's business never leave the service (above).
- **honest unknowns**: a provider that cannot observe returns `unknown` with the reason, not silence and not last-known-as-fresh.
- **bounded cost**: envelope size caps, ledger paging by cursor, heavy collectors declare cadence honestly (host-audit storage-audit precedent: daily-cached, labeled). casu pull respects declared cadence; no polling a provider faster than it asked.
- **tests**: provider ships contract tests against the format schema (fixture envelope validates; redaction fixture proves secrets stripped). casu ships the schema + a validator providers run in ci; contract tests cross the seam with real field names.

### example mappings

| service | native data | checks emitted |
|---|---|---|
| 343 harness | usage ledger, provider/key health, quotas | ledger check `harness.usage` (events = ledger rows), state checks per family cooldown/paused, series tokens/cost per window. the existing `/api/infra/*` extension becomes this provider; envelope wraps it, endpoints unchanged. |
| delegate (cloudzy/ec2) | signed report v1, desired-vs-applied doctoring | state checks per host: divergence (subjects = entries), disk-low (series + finding), spot-mismatch, stale/bad-signature as provider-health findings. signature + evidence hash ride the provenance twin. |
| casu doctor | flags + debt ledger over registry | state checks per flag family (readme-lint, embed-metadata, git-feed…), subjects = projects, severity from flag class (blocker vs nag). publish-doctor becomes the pull source. |
| retention pond | queue, youtube-wall breaker, ledger tombstones | state check `pond.youtube-wall` (verdict fail while breaker open, detail: since, retry-after), series queue depth by state, ledger events for failed downloads. |
| host audit | collectors + history | series checks per collector trend key, state check per collector ok/age. heavy collectors keep daily cadence. |
| casu itself | audit.jsonl verbs | ledger check `casu.actions`; existing append-only log is the event source, unchanged at write time. |

## shipped presentation logic

oz's "maybe also allow them to ship presentation logic for things that don't follow a generic presentation strategy" — formalized as three tiers. a service picks the lowest tier that expresses its data; tier is declared in the manifest and doctor-nagged when a higher tier is chosen without a stated reason.

- **tier 0 — generic.** no shipped presentation. findings/events/series render through the strategy above. default, and the expectation for most providers.
- **tier 1 — declarative descriptor.** the provider ships a json descriptor: ledger column order/labels/formatters (from a core-owned allowlist: number, whole-percent, duration, timestamp-local, icon+label verdict), summary-card definitions (label, field, aggregation), detail-field grouping, series chart choice (line/bar/step) with unit. no code, no expressions beyond allowlisted formatters, validated against schema at ingest; invalid descriptor falls back to tier 0 with a finding. this covers most "generic doesn't fit" cases — the harness ledger explorer's by-family cards and filter set are tier 1 expressible.
- **tier 2 — sandboxed component.** for genuinely spatial/interactive presentation (a queue topology, a waveform, a map). the service serves a self-contained page from its own origin; infra embeds it in a sandboxed iframe (`sandbox="allow-scripts"`, no `allow-same-origin`, so no infra cookies, no infra dom, no arbitrary script in infra origin). data crosses by postMessage with a typed contract: infra sends the already-fetched, already-authorized records + theme tokens (palette/font from the panel selector) + locale/timezone; the component sends back height and, optionally, filter intents from an allowlist. the component never fetches with infra credentials and never receives tokens. csp on the embed restricts network to the service origin. load failure, timeout, version mismatch, or contract violation → tier 0 rendering of the same data, with the failure named in provider health. custom presentation is an enhancement over generic truth, never the only copy of it.

presentation rules bind all tiers: mobile-first (390px, no overflow, input reachable), never color alone (icon/shape/label alongside), lowercase typography, prod copy rules enforced by doctor lint over descriptors and tier-2 page text where fetchable (mockup-wording + over-explanation checks), theme tokens honored (a component ignoring the selector is a finding, then a fallback). a tier-2 component that cannot render at mobile width does not ship; generic covers mobile until it can.

## migration path

shadow first, no flag day, existing surfaces keep working until their replacement is proven on preview and oz flips canonical.

1. **format + store + validator** in casu, with contract-test fixtures. nothing user-visible.
2. **first providers, shadow**: doctor flags and delegate reports translate into the store alongside current paths; infra audit tab on preview renders generic presentation; counts reconciled against publish-doctor and delegate doctor output (same findings, or named differences). shadow findings never page anyone.
3. **harness provider**: wrap `/api/infra/report` + ledger as provider envelope; ledger explorer tab keeps its current implementation, then re-renders from the store + tier 1 descriptor on preview; oz compares. explorer is the first custom-presentation candidate and the tier-1 proof.
4. **pond + host-audit providers**; host-audit verbs re-point; name collision retired (collectors = provider, module = audit).
5. **tier 2 seam** only when a real candidate exists that tier 1 cannot express; building the sandbox before a tenant is speculation. first candidate named by need, not by this spec.
6. **canonical flip** per surface, oz's call, preview-first through the driver as always. old paths removed at source once flipped, not filtered (removed means removed).

## evaluation

- reconciliation: shadow period shows finding-for-finding parity with doctor/delegate/harness surfaces, or every difference is named and explained. parity failure stops migration, not the old surface.
- provider cost: adding the second and third provider requires zero casu core changes. if core changes, the format leaked a provider shape — fix the format, record it.
- staleness honesty: kill a provider in preview; infra shows unreachable + age within one cadence, last data labeled, nothing fabricated. this is a test, not a hope.
- oz scan test: from the audit tab alone, "what is broken, what is merely nagging, what is not reporting" answerable in one screen at mobile width.
- tier discipline: count of tier 1/2 providers stays small; each carries its stated reason. tier 2 count of zero after a month is success if generic + declarative covered everything, not a missing feature.

## open questions for oz

- pull-primary vs push-primary for state checks — recommendation: pull (one scheduler, casu-observed staleness), push reserved for events.
- severity vocabulary `ok/info/nag/warn/blocker` — recommendation: adopt; it maps doctor nags and delegate informational without inventing new words.
- doctor nag for providerless services with stores/queues — recommendation: yes, nag only, starts after first three providers land.
- tier 2 sandbox built now or on first real tenant — recommendation: on first tenant; spec the seam, don't build the empty room.
- audit.jsonl as `casu.actions` ledger source vs migrating writes into the store — recommendation: read-side provider over the jsonl first; write path untouched until parity proven.
- retention defaults for events (keep-all vs per-check windows) — recommendation: keep-all default, per-check declaration to shorten, never silent sweeps.

# harness model selector + infra reporting extension + ledger explorer

provenance: `spec-provenance/harness-model-selector-infra-ledger-provenance.md`.

provenance: oz, 2026-12-22 15:59 cst, verbatim: "harness ui should have a model selector somewhere segregated by provider. Gemini sgojod just show one section and then round robin between them as necessary. also I want 343 to have an extension that can interface with infra for reporting purposes and a ledger Explorer for it in infra"

"sgojod" is dictation garble; read as "should" (tacitus inference, unratified): gemini appears as one provider section in the selector, and round-robin across the gemini keys/accounts happens behind it, instead of listing gemini, gemini-2 … gemini-9 as separate entries. open point for oz: confirm that reading.

## verified starting state (2026-12-22)

- harness ui: chat view bundle in 343-harness (`crates/harness-cli/ui/views/chat/`), served by the shell; the view never fetches and never holds a token — shell owns api calls, view emits typed intents. no model selector exists; task.create carries no provider/model from the ui, though the api already accepts `routing: {provider|pinned_entry, model|pinned_model, lane}` and `requested_model`.
- pool: entries are per-account (`gemini`, `gemini-2`…`gemini-9`, `nvidia-qwen`, `nvidia-ultra`, `cohere`, `openrouter`, `groq`, `cloudflare`, `local-ollama`, …). `pinned_entry` is a hard filter to one entry. candidate ranking: pin, local, requested, avoid, lane-explicit, tier, priority, cost, in-flight, key recency. lanes: nim child-only, gemini root (oz 2026-12-21); explicit pin bypasses lane. capability opt-ins: `embed`/`rerank` per entry; nvidia embed gate stays off. pinned model never silently substituted.
- ledger: sqlite `ai_usage_ledger` (timestamp, client, user, provider entry, key_alias, model, requested/served model, prompt/completion/total tokens, cost_usd, pricing_source, status, turn_type, duration_ms, error, request/task/run ids) + `provider_health`/`key_health` cooldown tables + quotas. existing surfaces: `/usage` aggregates, `/quota`, `/api/health` provider state. no row-level query api.
- infra: casu admin panel (`src/panel.js` + `scripts/preview-server.py`), infra.casuconsulto.click canonical, infra.preview preview, login required, tab layout with search + per-section filters, mobile drawer nav. panel server already fetches live server-side data at request time and gates payloads behind session.

## 1. provider family

- a pool entry gains an optional `provider` config field naming its family. derivation when absent: protocol `gemini` → `gemini`; protocol `ollama` → `ollama`; otherwise the entry name up to the first `-` (`nvidia-qwen` → `nvidia`, `cohere` → `cohere`).
- family is presentation + pinning scope only. entries keep their own keys, cooldowns, quotas, priorities, lanes, capabilities. nothing about per-entry accounting changes; ledger rows still record the entry that served.

## 2. model selector (harness ui)

- shell fetches `GET /api/models/grouped` (new, authenticated like every `/api/*`): provider sections in pool-priority order, each with family name, entry count, configured/available counts, lanes served, capabilities, and chat models (id, context, tools/vision, pricing when known). embed/rerank-only models are not offered for chat; capability is labeled per section, never mixed into the chat list. models dedupe across entries of one family (gemini models listed once, not nine times).
- chat view input panel gains a model selector: one expandable section per provider (gemini one section), models inside, plus an "auto (pool routing)" default. search/filter across models. selection rides the existing intent path: task.create intent carries `provider` (family) + `model`; shell maps it to `routing: {provider, model}` on `POST /api/tasks`. routing line in the input panel shows the selection before send, same explicitness rule as modes.
- selecting a family+model pins family and model, not an entry: any entry in the family may serve, chosen by existing ranking with round-robin across family entries (least-recently-selected key first among otherwise-equal family candidates, in-flight aware, cooldown/quota/paused entries skipped as today). pinned model is still never substituted: if no family entry can serve that model, the request fails with the named reason, it does not drift to another provider or model.
- lane rules unchanged for auto routing. an explicit selector pick is explicit caller intent and bypasses lane the same way a pinned entry does today; the selector labels sections with the lanes they serve so the choice is informed (e.g. nvidia: child).
- stateless chat: `/api/provider` pin and a requested model naming a family (`"gemini"`) resolve to the family pin, same round-robin. unknown provider names still 400 with the known list, now including families.

## 3. infra reporting extension (343 side)

- new extension module in harness-cli (`infra_report`) — the adapter; router core stays infra-agnostic. it assembles a versioned report from router + ledger and serves it authenticated:
  - `GET /api/infra/report` — `{v:1, generated_at, service, providers:[{family, entries:[{name, protocol, priority, configured, lanes, capabilities, model_pin, in_rotation, paused, cooling_down, cooldown_remaining_secs}]}], usage:{period totals, by_provider, by_model}, quotas:[…], health:{active_inferences, ollama}}`
  - `GET /api/infra/ledger?limit=&offset=&provider=&family=&model=&status=&turn_type=&client=&since=&until=&q=` — row-level ledger, newest first, limit capped (default 100, max 500), `{v:1, generated_at, total, rows:[{id, timestamp, client, user, provider_entry, family, key_alias, model, requested_model, served_model, prompt_tokens, completion_tokens, total_tokens, cost_usd, pricing_source, status, turn_type, duration_ms, error, request_id, task_id, run_id}]}`. error text redacted through the ledger redactor. filters compose; `family` matches every entry in the family; `q` substring-matches model/client/user/entry.
- auth: same bearer token as the rest of `/api/*`, server-side only. no secrets in any payload (key aliases only, never key material or env values). cors is not auth and is not relied on.
- the extension is read-only reporting. no quota actions, no pause/resume, no config writes through this surface; those stay on their existing endpoints.

## 4. ledger explorer (infra side)

- new panel tab `harness ledger` (slug `harness-ledger`) in casu panel. panel server fetches the harness report + ledger server-side (`CASU_HARNESS_URL`, `CASU_HARNESS_TOKEN` env on the panel host; token never reaches the browser), serves session-gated `/api/harness-ledger.json` (401 unauthenticated, payload absent logged out like every sensitive section). harness unreachable → tab shows the named failure and last-known nothing; never fabricated rows.
- explorer ui: summary cards (calls, tokens, cost, errors for the window; by-family breakdown), filter row (family select, status select, turn type select, search input, window select), ledger rows as labeled cards on mobile / table on desktop, load-more paging. outcome shown with icon + text label, never color alone (protanomaly). count badges split from titles, no sideways page scroll, full-width tap targets, lowercase typography, plain chrome (no mockup wording, no over-explaining copy).
- provider state strip: families with entry counts, cooling/paused entries named with icon + text.

## 5. deploy + proof

- preview only, through the driver, manifests only. harness preview surface + infra.preview. canonical flips are oz's call. success = driver token observed live on the preview surface + the new endpoints/tab answering there.
- tests: router family derivation + family pin round-robin + grouped models shape; ledger query filters/paging/redaction; panel tab render + server gate + fetch failure state. readmes maintained in both repos.

## open points

- "sgojod" reading (above) — oz confirm.
- live harness config may want explicit `provider` fields if derivation ever misgroups an entry; derivation covers the current pool names.
- panel host env (`CASU_HARNESS_URL`/`CASU_HARNESS_TOKEN`) is deploy wiring on cloudzy/ec2; preview proof may run against the harness preview instance.

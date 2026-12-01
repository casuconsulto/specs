# 343-harness as the single inference service — design, 2026-12-01

## tl;dr

- the harness becomes the one place that owns cloud inference for everything: provider table, keys, failover, rotation, quota, ledger.
- shape: an http daemon with an openai-compatible endpoint. tcpbot (and everything else) talks to it as one more provider.
- deployments: same binary, two places — a remote gateway on the aws box (its own dns hostname, its own port, same box) and a local variant on the laptop (the engine for oz's own antigravity round-robin clone).
- the extraction oz is doing (tcpbot's ledger + ollama call structure) is the seed of the harness's provider trait + ledger.

## decisions (dec 1, 2026)

1. **service, not library.** http over ffi or subprocess. rust and ruby can't link directly; ffi means lockstep deploys, same-machine only, and it can't serve "everything" because janus and the pipelines aren't in tcpbot's process. a subprocess call works but the ledger is the problem — every invocation would have to load shared state, decide, and write it back, which is race-prone. http is language-agnostic and network-transparent.
2. **openai-compatible endpoint.** tcpbot already speaks `/v1/chat/completions` to 8 providers; the harness is a ninth entry with its endpoint as the url. no new call code in tcpbot — the existing cascade, retries, and ledger recording just work.
3. **own host = dns hostname, same box, different port** (oz, dec 1 17:50). one box serves multiple hostnames; no second ec2 box, no extra ~$7-8/mo.
4. **the harness lives on the always-on host** (the aws box), because its whole job is surviving the laptop being down.
5. **the ledger moves.** the harness owns the ledger entirely; tcpbot's `:ai.usage` / `:ai.quota` become queries to the harness. no double bookkeeping, no drift.
6. **ollama-first routing lives in the harness.** per request: liveness cache for the laptop ollama, route local if up, else the cloud cascade. the laptop-liveness check exists in one place.
7. **extraction (oz).** tcpbot's ledger system (`TokenLedger`: rotation, quota cycles, cooldowns) + the ollama call structure (`chat_ollama`: request shape, timeouts, fallbacks) ported into the harness as the provider trait + ledger.
8. **no hardcoded model names** (oz, dec 1 17:49). every client negotiates: ask the provider for its current model list, filter by capability, pick the lowest advertised cost with a capability floor. pricing source is per provider — openrouter advertises cost in `/v1/models`, gemini doesn't, so gemini needs a pricing table.
9. **context: antigravity dropped flash-lite dec 1; the lowest tier is now neon-high.** the cheap floor is gone. the harness round-robin across the free tiers (groq, openrouter free, cloudflare, cerebras) is the new cheap floor — which is why the local variant matters more, not less.

## api shape (first cut)

- `POST /v1/chat/completions` — openai-compatible. request: model (optional — if omitted, the harness picks), messages, temperature, etc. response: openai-compatible, including usage. the harness records the real provider + model + tokens in the ledger.
- `GET /v1/models` — the negotiated list: what the harness can currently reach, with advertised cost where known. this is what clients use instead of hardcoding names.
- `GET /usage`, `GET /quota` — ledger reads (replace tcpbot's local `:ai.usage` / `:ai.quota`).
- `GET /health` — harness up, ollama up/down, provider table summary.
- auth: bearer token, same shape as the bouncer (`BOUNCER_API_TOKEN` pattern). one token for the gateway; the local variant can run without auth on localhost or with the same token.
- streaming: the endpoint should support openai-style sse streaming, since tcpbot's llm plugins stream and the streaming-irc work wants it. v1 may start non-streaming; streaming is a named follow-up, not a blocker.

## deployments

- **remote gateway:** aws box (i-0fc9e6d75200a8066, 184.72.161.18), same box as bownser + tcpbot, its own port, its own dns hostname (name tbd, e.g. `harness.casuconsulto.click`). systemd unit shaped like `bouncer.service`. tailscale: reaches laptop ollama at 100.88.160.73:11434.
- **local variant:** same binary on the laptop, pointed at local ollama + local keys. this is the dev copy and the engine for the antigravity round-robin clone: same rotation, same ledger, local models and keys.
- **gated:** the box deploy waits on the aws verdict (dec 2, 12:00). the design, the extraction, and the local variant are not blocked.

## migration order

0. extraction (oz) — ledger + ollama structure out of tcpbot.
1. harness provider trait + ledger (rust) — built from the extraction.
2. harness `serve` mode — the daemon + the endpoints above. the harness stays a cli tool too; serve is one mode of the same binary.
3. tcpbot as first client — provider entry pointing at the harness; `:ai.usage` / `:ai.quota` become harness queries. verify with `:ai <prompt>` laptop up, then laptop down.
4. retire tcpbot's own cloud failover — `CloudInference.rb` becomes a thin client (or is deleted). the tcpbot aws plan's step 3 (flipping priority lists inside tcpbot) is replaced by this whole design.
5. next clients: janus/agy, markus, the suno/gemini pipelines.
6. local variant + the antigravity round-robin clone.

## open questions

- gateway hostname + port.
- if the harness is unreachable, does tcpbot fail closed (no inference) or keep a last-resort local provider list? recommendation: fail closed with a clear error — a stale local fallback reintroduces the drift this design kills. oz's call.
- pricing source per provider for the model negotiation (openrouter: in-list; gemini: table; others: tbd).
- ledger schema: reuse `TokenLedger`'s design (sqlite, per-provider cycle quotas, cooldowns) or reshape for multi-client?
- streaming in v1 or v2?
- does the harness also own the ollama binding on the laptop, or just call it?

## what this replaces

- the tcpbot-on-aws plan (`~/workspace/tcpbot-aws/tcpbot-aws-plan-2026-12-01.md`), step 3 — the priority-list flip inside tcpbot. the rest of that plan (tailscale, ollama binding, box deploy, verification) stands.
- the breakdown's 343-harness proposal (extract the cloud-inference layer into the harness, tcpbot as first client) — this design is that proposal, specified.

## related work

- model-names audit (running dec 1): finds every hardcoded model name across the repos, the vercel projects, and the local scripts. the fix pass replaces them with negotiation per decision 8.
- markus mirror flash-lite fallback: check whether its `gemini-3.5-flash-lite` fallback is the same model antigravity dropped. if so, that fallback path is dead.

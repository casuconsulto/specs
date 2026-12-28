# harness-model-selector-infra-ledger — provenance

created 2026-12-28 doctor campaign wave 1. extracted provenance lines from spec body; body carries current rule only going forward.

provenance: oz, 2026-12-22 15:59 cst, verbatim: "harness ui should have a model selector somewhere segregated by provider. Gemini sgojod just show one section and then round robin between them as necessary. also I want 343 to have an extension that can interface with infra for reporting purposes and a ledger Explorer for it in infra"
"sgojod" is dictation garble; read as "should" (tacitus inference, unratified): gemini appears as one provider section in the selector, and round-robin across the gemini keys/accounts happens behind it, instead of listing gemini, gemini-2 … gemini-9 as separate entries. open point for oz: confirm that reading.
- pool: entries are per-account (`gemini`, `gemini-2`…`gemini-9`, `nvidia-qwen`, `nvidia-ultra`, `cohere`, `openrouter`, `groq`, `cloudflare`, `local-ollama`, …). `pinned_entry` is a hard filter to one entry. candidate ranking: pin, local, requested, avoid, lane-explicit, tier, priority, cost, in-flight, key recency. lanes: nim child-only, gemini root (oz 2026-12-21); explicit pin bypasses lane. capability opt-ins: `embed`/`rerank` per entry; nvidia embed gate stays off. pinned model never silently substituted.

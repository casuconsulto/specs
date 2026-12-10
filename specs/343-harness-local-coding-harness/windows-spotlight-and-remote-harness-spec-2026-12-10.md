# windows spotlight + remote 343-harness — draft spec, 2026-12-10

## tl;dr

- oz asked for a windows variant of hypr-spotlight-harness that asks one-off questions fast, but routes all inference through the 343-harness instead of calling gemini directly.
- that breaks into three jobs: (1) a dumb windows spotlight client, (2) a new `serve` mode for the harness with a bearer token, (3) tailscale-aware ollama so the harness can use the windows box's local ollama when it's up.
- job 2 is mostly already decided: the dec 1 design (`harness-inference-service-design-2026-12-01.md`) already specifies an http daemon with an openai-compatible endpoint, bearer auth, and ollama-first routing. this spec extends that design, it doesn't replace it.
- what's genuinely new since dec 1: the windows client, the ask-only v1 scope for remote calls, and a brand-new tailnet — the old `100.88.160.73` laptop ollama address is dead.
- status: draft for oz's approval. nothing built. open questions at the bottom are the only blockers.
- **decided dec 10 ~12:29 cst (oz): harness lives on cloudzy as the single serve host. the windows box just interfaces with it and is the ollama host for it — no second harness on the windows box.**

## what oz asked (dec 10 ~01:30 cst, side chat "build windows variant for 343-harness")

- hypr-spotlight-harness is useful for rapid one-off questions, but it's hyprland/linux only.
- make a windows variant that plugs into the 343-harness.
- that means the harness needs to open up to remote calls, with some sort of bearer token to authenticate/authorize external sessions.
- update the harness to be tailscale-aware: see if the windows box is up, and if so use the local ollama instance running on it for inference.
- explicit constraint: don't just write a script that calls ollama directly — all inference goes through the harness if possible.

## where things stand in the code (checked dec 10 ~02:45 cst)

### 343-harness (rust workspace, `crates/harness-cli`, `crates/router`, `crates/tools`, `crates/agy-session`)

- cli-only today. commands are `sessions` / `resume` / `run` / `status` (`crates/harness-cli/src/main.rs`). no http listener, no auth check anywhere.
- no http server crate in the workspace yet. tokio 1.41 (full) and reqwest 0.12 are already dependencies; axum / tiny_http / hyper would be a new dependency — that choice is a build decision, not a spec decision.
- config is `providers.toml`, loaded from `%appdata%\harness\providers.toml` on windows (`dirs::config_dir`) or a workspace-local `providers.toml` (`crates/router/src/config.rs`).
- ollama is hardcoded to localhost in two places, both in `crates/router/src/config.rs`:
  - local classifier: `base_url` default `http://127.0.0.1:11434`, model `phi4-mini:latest`, purpose `intent_routing`.
  - sample pool entry `local-ollama-fallback`: protocol `ollama`, `base_url` `http://127.0.0.1:11434/v1`, model `llama3.1:8b`, priority 90 (lowest — last resort after gemini-flash at 10 and anthropic-claude at 20).
- the failover machinery already exists: `PoolRouter` (`crates/router/src/pool.rs`) walks pool entries by priority, skips entries in cooldown, and records failures in router state (`crates/router/src/health.rs`, exponential backoff up to 32x). what's missing is a liveness probe before routing — right now a dead ollama is discovered by a failed request, not checked up front.
- the ollama client already has a 10s timeout (`crates/router/src/ollama.rs`). a probe wants a shorter one (see job 3).
- the harness already runs on the cloudzy box as a systemd service (`harness.service`, live since dec 2), cloud-only, no ollama. tcpbot talks to it and `:ai` works end to end.

### hypr-spotlight-harness (typescript/bun)

- `cli.ts` takes the question from argv, `agent.ts` calls gemini directly with its own api key, `history.ts` keeps a rolling buffer + persistent history.
- the linux shell around it is the whole trick and none of it ports: wofi pill, kitty quake console, yad dialogs, `notify-send`, ffmpeg vad for voice.
- what does carry over: the idea (super+space, type a question, fast answer, rolling history), the answer-vs-execute intent split in `agent.ts` (informational questions get an answer; only explicit imperative commands get `exec_shell`), and the display-mode idea (notification vs floating card vs dialog).
- the hypr version's `exec_shell` / `spawn_widget` actions must not cross over to the windows client in v1 — see job 1 scope.

### tailscale

- dec 2 oz killed tailscale ("it doesn't need tailscale, fuck it") because he couldn't log into the tailscale account on the blocked gmail.
- dec 10 ~01:35 cst oz reversed that: "nvm im just gonna set up a new one" — a new tailnet, new account.
- consequence: every old tailnet address is dead, including the laptop ollama at `100.88.160.73:11434` from the dec 1 design. do not rely on it anywhere.
- oz got stuck on the login step in dia: a cookie for `login.tailscale.com` under the hella.qopta account kept auto-picking that account. fix given in-chat (site data trash-can on `login.tailscale.com`, plus `accounts.google.com` if google still auto-picks hella.qopta). no reply yet — presumably still setting it up.
- the dec 1 design's tailscale line and the tcpbot-aws tracking note ("tailscale deferred until gmail access is restored") are both stale now; the new tailnet replaces that plan.

## job 1 — windows spotlight client (new frontend, not a port)

### shape

- a dumb client. it collects the question, posts it to the harness, displays the answer. it holds no provider keys, makes no provider choice, does no failover. the harness owns all of that.
- v1: powershell + windows terminal cli. fastest honest version, no new framework, no installer. invocation is a command you type (or a shortcut that opens a terminal, prompts, and prints the answer).
- v2 (separate build, not this spec): a real launcher plugin — powertoys run or flow launcher — for the actual super+space pill experience. the cli proves the harness side first; the pill is ui on top of a proven endpoint.
- repo home: undecided — new repo under ozmos343, a folder in 343-harness, or a folder in hypr-spotlight-harness. new repo is the cleanest read (the linux and windows clients share an idea, not code), but oz's call. whichever it is, git from the start per the dec 5 rule.

### behavior (carried over from hypr, adapted)

- one-off question in, answer out, fast. rolling history kept locally (same shape as `history.ts`: a short rolling buffer + a persistent log), so follow-ups have context.
- answer-vs-execute split stays, but with v1 teeth: in v1 the client only ever asks. if the answer is "here's the command to run", the client shows it — it does not run it. `exec_shell` on the windows box from a remote answer is a v2 decision with its own confirmation design, not something v1 smuggles in.
- display: terminal output in v1. notification toast (windows toast, not notify-send) is a small v1.1 — nice for "answer while you're doing something else", not required to prove the loop.
- local commands that need no inference (`clear history`, `new session`, model switching in the hypr version) — v1 keeps only `clear history` / `new session`. there is no model to switch: the harness picks the model.

### config

- harness url + bearer token. token from env var first (`HARNESS_API_TOKEN` or similar — name tbd at build), windows credential manager as the nicer home later. never a plaintext token in the repo, never in a committed config file.
- history file under `%appdata%` (mirror the hypr layout: config dir + history file), not in the repo.

## job 2 — harness `serve` mode (the big job)

this is the dec 1 design's step 2, now with a concrete second client (the windows spotlight, after tcpbot). the dec 1 api shape stands; the deltas are scope and binding.

### endpoint

- `POST /v1/chat/completions`, openai-compatible, per the dec 1 design — not a bespoke `/v1/ask`. reason: tcpbot already speaks it, the windows client can speak it with any http client, and every future client gets the same door. the harness picks the model when the request omits one; no hardcoded model names anywhere (dec 1 decision 8 — negotiate from the provider's advertised list, lowest cost with a capability floor).
- `GET /v1/models` (negotiated list), `GET /health` (harness up, ollama up/down, provider summary), `GET /usage` + `GET /quota` (ledger reads) — all per dec 1. streaming (openai-style sse) stays a named follow-up, not a v1 blocker, per dec 1.
- new subcommand: `harness serve`. the harness stays a cli tool too; serve is one mode of the same binary.

### auth — the part that decides whether this is safe

- bearer token, same shape as the bouncer (`BOUNCER_API_TOKEN` pattern), per dec 1. one token for the gateway.
- fail-closed: no token set means remote calls are refused, not allowed. the server must not start in an unauthenticated state by accident.
- v1 is ask-only: the serve-mode router runs with no tools registered — no shell, no filesystem, no mcp servers. a bearer token that can run shell commands is root-equivalent and one leak is game over; ask-only keeps a leak to "someone can ask questions on oz's quota". the full tool-use loop over remote is a separate decision with its own threat model, not v1.
- bind to the tailnet ip only, never `0.0.0.0` on the open internet. tailnet-only + token is two layers; internet-facing + token is one layer and a much worse day if it leaks. the local variant may run without auth on localhost or with the same token, per dec 1.

### deployment — decided dec 10 ~12:29 cst (oz)

- the harness lives on cloudzy as the single serve host (it's already running there as `harness.service`). the windows client talks over the tailnet to the cloudzy box, and the cloudzy harness reaches back over the tailnet to the windows box's ollama. one harness, one ledger, one place to look.
- the windows box does two things only: it interfaces with the harness (the spotlight client), and it is the ollama host for it. no second harness on the windows box.
- the hardest part is the harness serve work itself — the windows side is just a client + an ollama node.

## job 3 — tailscale-aware ollama (the small job)

- make the two hardcoded localhost urls configurable: `local_classifier.base_url` and the `local-ollama-fallback` pool entry `base_url` both need to accept a tailnet address (ip or magicdns hostname), via `providers.toml` and ideally an env override for the address so a tailnet renumber doesn't need a config edit.
- probe before routing: quick `GET /api/tags` with a short timeout (~2s, not the classifier's 10s), result cached briefly (liveness cache per dec 1 decision 6 — the check exists in one place, not per request). box down → skip the entry, fall back to the classifier heuristic + cloud providers. box up → ollama is a live pool entry at its priority, not a special case.
- the pool already knows how to skip dead entries (cooldown in `health.rs`); the probe just stops paying a failed request to learn it.
- new tailnet addresses: unknown until oz finishes setup. fill in here when known:
  - windows box tailnet ip / hostname: _tbd_
  - windows box ollama models (`ollama list` on that box): _tbd_
  - cloudzy box tailnet ip / hostname: _tbd_
  - anything else on the new tailnet: _tbd_

## build order

1. job 3 first (smallest, unblocks verification of the rest — and it makes the existing cloudzy harness smarter even before serve exists).
2. job 2 next (serve mode, ask-only, tailnet-bound, bearer-gated).
3. job 1 last (windows cli against the live serve endpoint — proves the whole loop end to end).
4. v2 launcher plugin only after v1 is proven in daily use.

## verification (before calling any of it done)

- `harness serve` starts, binds tailnet ip only, refuses unauthenticated requests (401), answers authenticated ones.
- no token set → serve refuses to serve remote at all (fail-closed, verified by trying, not by reading the code).
- windows box ollama down → ask still answers via cloud, no hang past the probe timeout. windows box ollama up → `GET /health` shows it up and a cheap ask routes to it.
- windows cli: question in, answer out, history persists across invocations, `clear history` works.
- tools check: an ask-only request cannot reach shell or filesystem tools even if asked to — verify by asking for a file read / command run and confirming refusal, not just absence from the docs.

## open questions (need oz's answers)

1. ~~where does the harness live — cloudzy as the single serve host (recommended), or a second harness on the windows box too?~~ **decided dec 10 ~12:29 cst: cloudzy, single serve host. windows box is client + ollama host only.**
2. is the windows box the same machine as the dec 1 laptop, or a different box? new tailnet ip/hostname + ollama models when setup is done.
3. serve v1: ask-only (recommended), or do you want the full tool-use loop remote too?
4. windows client v1: cli first (recommended), or is the hotkey pill the whole point and the launcher plugin comes first?
5. repo home for the windows client: new repo, folder in 343-harness, or folder in hypr-spotlight-harness?
6. dec 1 leftovers that still stand: gateway hostname + port (if serve gets a dns name), streaming in v1 or v2, ledger schema for multi-client, and if the harness is unreachable does a client fail closed or keep a last-resort local list?

## sources

- dec 1 design: `~/workspace/goals/343-harness-local-coding-harness/files/harness-inference-service-design-2026-12-01.md`
- harness code checked dec 10 ~02:45 cst: `crates/harness-cli/src/main.rs`, `crates/router/src/config.rs`, `crates/router/src/pool.rs`, `crates/router/src/health.rs`, `crates/router/src/ollama.rs` (local audit copy at `~/workspace/harness-model-audit/repos/343-harness/`)
- hypr spotlight code checked same time: `cli.ts`, `agent.ts`, `config.ts`, `history.ts` (local audit copy at `~/workspace/harness-model-audit/repos/hypr-spotlight-harness/`)
- note: the audit copies may lag the live repos — the tcpbot/343 sweep running dec 10 ~01:27 cst reported `harness-accounting-finish` (cae1f3e, 5 ahead / 1 behind main, diverged) as unmerged, so re-check against the live repo before building.

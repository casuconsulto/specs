# Headless-context design — minimal context for janus headless runs

Research date: 2026-11-20. Question: how should janus invoke `agy` so a headless run (diogenes, eitri) gets its personality/voice card and the task prompt, but not the ~27k-token context dump it gets today?

Decisions already made (not re-litigated here):
- **Ledger: both** — local sqlite working store, synced to Drive.
- **Proxy shape, built on janus** — janus is already the single chokepoint for `agy` calls (verified by reading janus.py Nov 20).
- **Headless runs get minimal context** — keep the voice card, drop the rest (oz, Nov 20). Headless runs are about functionality.
- **Token counting: `agy --output-format json`** — exact per-invocation usage; janus adds the flag + JSON parsing.

## 1. The voice card — where it lives (Task 1, redirected)

**The voice card is NOT in Drive and NOT in the brain directory.** Per oz's correction (Nov 20): it was built by tacitus originally and lives in AntiGravity on the MacBook. Oz will have AntiGravity extract it — and everything else the system uses that isn't in Drive — out to Drive himself.

What I verified in the brain directory (Drive folder `1Z-3PJvZC_xJw6pU6SlGJ2Tmfr84xkixL`, 12 files, all read or grepped Nov 20):
- No dedicated voice/personality card file exists. Grep for `voice|personality|tone|speaking style|voice card` across all 12 files: **zero hits**.
- Every role spec carries personality only as an `## identity` section (line 5 in every spec except tacitus.md and README.md). One line each:
  - `diogenes.md` — "innovator / qa analyst. qa with teeth. the lantern." Name picked by oz over socrates; exposes fraud with a lantern. This identity text is the likely source the card was built from.
  - `eitri.md` — "headless markus worker. the glimmering one." Eitri **is** markus working headless, not a separate person — its voice is markus's voice, not a separate card.
  - `markus.md` — named for marcus aurelius; regular dev; gemini-powered agent in antigravity. No tone/voice guidance beyond the name.
  - `tacitus.md` — the only full voice spec in the brain (`## who i am` / `## how i write`: lowercase law, dry/deadpan/seriously silly, correct plainly). But tacitus is Muse, not an agy headless agent — pattern exemplar only, not part of the janus mechanism.
  - `janus.md`, `seneca.md`, `kronos.md`, `hermes.md`, `q.md`, `charon.md` — scripts/services; identity is role description only, no voice.
  - `oz.md` — the human; not applicable.
- **Implication:** the mechanism must reference the voice card by its future Drive path (most likely under the brain directory). The card's exact filename is unknown until oz's extraction lands. Likely two cards are needed, not one: diogenes, and markus/eitri (shared, since eitri is markus headless).

**Prerequisite for the mechanism below:** oz's extraction of the voice card (and anything else the system uses that isn't in Drive) into Drive. Nothing in the mechanism can be built against the card until that file exists.

## 2. How `agy -p` assembles context (Task 2)

### What the official headless docs say: nothing

The official headless docs (https://antigravity.google/docs/cli/headless/, read in full Nov 20) **never document context loading**. Text search of the whole page:
- "context" appears twice, both about resuming prior conversation context (`--continue` / `--conversation`) — nothing about what gets loaded.
- "AGENTS" appears only inside "subagents" and the `--agent` flag row.
- "workspace" appears only inside `workspace_uris` (subagent info) and "workspace file edits" (permissions).
- No mention of AGENTS.md, GEMINI.md, memory, indexing, or workspace files anywhere on the page.

The only context numbers the docs give are usage examples: a first turn of "Reply with exactly: banana" costs **30,384 input tokens** (cwd `/home/user/project`, per the stream-json `init` example); the second turn costs 278 input tokens with 30,214 cache-read. Oz's own "say hi" on the Lenovo cost **26,727 input tokens**; in `--mode plan` it cost 29,414 input (24,692 cache-read). So a trivial first turn loads ~26–30k input tokens. The docs do not say what composes it.

### What the CLI reference says loads

The CLI reference (https://theloop.sh/antigravity-cli, built from official docs as of 2026-11-09, CLI ~v1.5.3) documents the load-bearing pieces:

| Source | Loads when | Notes |
|---|---|---|
| Workspace directory (= cwd) | Always | "Conversations are scoped to the directory you launched `agy` from." The workspace's files are the agent's working set. |
| `AGENTS.md` / `GEMINI.md` | Always-on | "Loaded from the workspace and each parent up to the repo root, also under `.agents/`." No frontmatter. |
| `.agents/rules/*.md` | Always-on / per trigger | Modular rules; only immediate children scanned. |
| `.agents/skills/<skill>/SKILL.md` | Always-on (discovery) | Read from workspace and parent folders up to repo root; also `~/.gemini/skills/`, `~/.gemini/antigravity-cli/skills/`, `~/.gemini/config/skills/`. |
| `.agents/agents/<name>.md` | When selected | Workspace subagent definition; selected with `--agent <name>`. |
| MCP servers | Always | Global `~/.gemini/config/mcp_config.json`; workspace `.agents/mcp_config.json`. Tool definitions are part of context (the stream-json `init` event lists a `tools` array). |
| Global rules | Always | `~/.gemini/GEMINI.md`, `~/.gemini/AGENTS.md`; modular global rules in `~/.gemini/config/rules/*.md`. |
| `~/.gemini/antigravity-cli/settings.json` | Always | `agentMode`, `toolPermission`, `permissions`, sandbox, etc. |
| `--add-dir <path>` | When passed | Adds a directory to the workspace. Repeatable. janus passes this through today. |
| `--agent <name>` | When passed | "Agent for this run (refer to `agy agents`)." |
| `--model`, `--effort` | When passed | Pin model / reasoning effort. |
| System prompt + tool definitions | Always | Not documented as a line item, but the `init` event shows cwd + tools; the ~26–30k first-turn load exists even for a trivial prompt in a small project dir. |

### Flags that do NOT exist

Neither reference lists any of these: `--exclude`, `--no-context`, `--no-index`, `--instructions-file`, `--no-rules`, `--minimal-context`, or any single-file inclusion flag. There is **no documented way to pass one instructions file instead of a directory**, and **no documented minimal-context mode**. The closest control points are:
- **cwd** — what directory you launch from (sets the workspace scope).
- **`--add-dir`** — adds directories to the workspace (additive only; cannot subtract).
- **`--agent`** — selects a named agent (definition lives in `.agents/agents/<name>.md`).
- **`AGENTS.md` in the workspace** — the documented always-on instruction file.

### What this means for the 27k tokens

The docs example proves the base load alone is ~30k: a first turn in `/home/user/project` (a presumably small project) still costs 30,384 input tokens. So the ~27k is **not** mostly the wiki's files. It is mostly base load — system prompt, tool definitions, always-on rules (workspace + global), skills manifests, MCP definitions — plus whatever workspace-file content agy includes. How the split falls between base load and wiki files is **unmeasured**. Changing cwd may cut only part of the 27k. The A/B test in §4 settles it.

## 3. Proposed mechanism (Task 3)

### Design

**Give each headless agent a minimal workspace that contains only its voice card, and launch `agy` from there.**

Concretely, janus changes (all in `janus.py`, the existing chokepoint):

1. **New default cwd for headless runs.** Stop defaulting to `~/drive/RAG/The Living Wiki`. Instead, per-agent minimal workspace, e.g. `~/drive/agent-projects/headless/<agent>/` (exact path is markus's call when implementing; the requirement is: a directory containing only what the run needs). The directory holds:
   - `AGENTS.md` — the voice card, materialized from the extracted Drive copy. This is the documented always-on instruction channel: agy loads `AGENTS.md` from the workspace automatically. The card rides along for free on every run, at the cost of only the card's own tokens (a voice card is ~100–300 tokens, vs ~27k today).
   - Nothing else by default. No wiki, no queue, no library material.
2. **Drop `--add-dir` by default.** Today janus passes `add_dirs` through. For headless runs, pass no `--add-dir` unless the task explicitly needs files — in which case the calling script (diogenes.py / the eitri driver) names the specific directories, and hermes supplies the file contents as structured JSON in the prompt (the diogenes fix design already works this way: the script pushes file contents to the headless instance; the llm never touches the disk).
3. **Keep the permission banner.** janus already prepends the read-only banner for diogenes (and nothing for eitri/seneca). Unchanged.
4. **Keep `--mode plan` for diogenes.** Unchanged (verified Nov 20: the usage object is present in plan mode).
5. **Add `--output-format json`.** Already decided for token counting; orthogonal to context, but it rides in the same janus change.
6. **Do NOT use `--add-dir` for the voice card.** `--add-dir` adds a whole directory to the workspace — the card would arrive with everything else in that directory, and there is no single-file flag. The card belongs in the minimal workspace as `AGENTS.md`, not in an added dir.
7. **Do NOT put the card in the prompt text by default.** Inlining the card into every prompt guarantees it is present, but costs the card's tokens on every call and duplicates the AGENTS.md channel. Reserve inlining as the fallback if the AGENTS.md test (§4, check C) shows AGENTS.md does not load in `-p` mode.

### Secondary candidate: `--agent`

Define per-agent agent files at `<minimal-workspace>/.agents/agents/<name>.md` and pass `--agent <name>`. This is a second, independent channel for the voice card. **Status: candidate only, not recommended as primary.** What an agent definition file contains (name/model/instructions?) and whether its content becomes system instructions is **not documented** in either source read. AGENTS.md is the documented always-on route; `--agent` needs verification before it can be the mechanism.

### What janus must NOT do

- Keep the wiki as cwd for headless runs (the current default — the main context source).
- Add the brain directory (or any large tree) via `--add-dir` to deliver the card.
- Assume the card loads: verify with check C (§4) before relying on AGENTS.md.

### Expected savings — honest bounds

- **If the 27k is mostly wiki files:** the mechanism cuts it to roughly the card (~100–300 tokens) + base load. Big win.
- **If the 27k is mostly base load** (system prompt + tools + rules + skills + MCP, as the docs' 30k-in-a-small-project example suggests): the mechanism cuts only the wiki portion, and the floor is whatever the base load is — possibly still ~15–25k. Smaller win, and the remaining lever would be trimming the base load itself (fewer MCP servers, fewer global rules/skills), which janus cannot do from the cwd.
- **The A/B test (§4) decides which world we are in.** Do not quote a savings number until it runs.

## 4. Verification — the experiment (Lenovo, needs `agy`)

Run in order. Checks A–C are read-only except the two tiny "say hi" turns (which cost tokens; each is one small turn).

```sh
# A. Baseline: empty directory, no AGENTS.md, no files — measures the base load
mkdir -p /tmp/agy-min && cd /tmp/agy-min
agy -p "say hi" --output-format json | python3 -c "import json,sys; u=json.load(sys.stdin)['usage']; print('input', u['input_tokens'], 'cache_read', u['cache_read_tokens'], 'total', u['total_tokens'])"

# B. Same dir, with a small AGENTS.md present (voice-card stand-in) — measures the card's cost
printf 'you are diogenes. qa with teeth. the lantern.\n' > AGENTS.md
agy -p "say hi" --output-format json | python3 -c "import json,sys; u=json.load(sys.stdin)['usage']; print('input', u['input_tokens'], 'cache_read', u['cache_read_tokens'], 'total', u['total_tokens'])"

# C. Marker test: proves AGENTS.md loads in -p mode
printf 'the marker word is zanzibar.\n' > AGENTS.md
agy -p "what is the marker word?" --output-format json | python3 -c "import json,sys; print(json.load(sys.stdin)['response'])"

# D. Wiki cwd (current janus default) — measures the wiki premium over the base load
cd ~/drive/RAG/The\ Living\ Wiki
agy -p "say hi" --output-format json | python3 -c "import json,sys; u=json.load(sys.stdin)['usage']; print('input', u['input_tokens'], 'cache_read', u['cache_read_tokens'], 'total', u['total_tokens'])"
```

How to read the results (compare **input_tokens + cache_read_tokens**, the full context cost — input and cache-read are disjoint per the token-counting research):
- A = base load. B − A = the AGENTS.md cost. C must print `zanzibar` (or the marker must appear in the response) — if it does not, AGENTS.md does not load in `-p` mode and the fallback is inlining the card in the prompt.
- D − A = the wiki premium — what the mechanism actually saves.
- If A is already ~25k, the base load dominates and the mechanism's savings are small; the next lever is the base load itself (global config, MCP servers), which is a separate investigation.

Also worth one check while at the terminal: `agy --help | grep -i -E "context|exclude|index|instruction"` — settles whether any undocumented context-control flag exists. And `ls ~/.gemini/config/rules/ ~/.gemini/*.md 2>/dev/null; wc -c ~/.gemini/GEMINI.md ~/.gemini/AGENTS.md 2>/dev/null` — sizes the global always-on load janus cannot shed.

## 5. What I could NOT verify

- **Whether AGENTS.md loads in `-p` (headless/print) mode.** The CLI reference states AGENTS.md is always-on for the CLI generally; the headless docs never mention it. Check C above settles it. If it does not load, the mechanism falls back to inlining the card in the prompt.
- **How much of the ~27k is wiki files vs base load.** Needs the A/B test (§4). The docs' 30k-in-a-small-project example suggests base load dominates, but that is inference, not measurement.
- **What `.agents/agents/<name>.md` contains and whether `--agent` injects it as system instructions.** Undocumented in both sources read. Secondary candidate only.
- **Whether any undocumented context-control flag exists.** Docs list none; `agy --help` on the Lenovo settles it.
- **Whether agy indexes workspace files** (embeddings/summaries preloaded into context) or only reads files on demand / when the agent asks. Docs are silent; the ~30k base load in a small project suggests most of it is not file content, but unproven.
- **How large oz's global always-on load is** (`~/.gemini/GEMINI.md`, `~/.gemini/config/rules/`, MCP config, global skills). It loads regardless of cwd and janus cannot shed it. Sizes unknown until checked on the Lenovo.
- **Whether MCP tool definitions contribute materially to the base load**, and whether a minimal workspace `mcp_config.json` can trim them (global config still loads regardless).
- **Whether `--mode plan` itself changes context loading** vs default mode. Plan-mode "say hi" was 29,414 in vs 26,727 default — but those were different runs with different cache states, not a controlled comparison.
- **The exact Drive path the voice card will land at.** Pending oz's extraction from AntiGravity.
- **Whether the voice card needs per-agent variants.** Diogenes and markus/eitri have different identities, so likely two cards (diogenes; markus/eitri shared). Oz's extraction decides.
- **Whether the token-counting ledger's `source` field needs a context variant.** If headless runs later run with different context profiles, per-run context attribution may matter for cost analysis. Not decided; out of scope for this design.

## Update — headless agents take the short form only (oz, Nov 20)

Eitri and diogenes do **not** follow the whole markus personality file. They follow only the basic stylistic guidelines — the short-form card at the top of `drive/GEMINI.md` ("markus persona card — read first, every time": lowercase, dry, no customer-service/therapist mode, no preaching, metaphors only from the real pool). The full cognitive spec below it (v3.1, invariants, memorial anchors) is markus's, not theirs.

Consequences for the mechanism (§3):
- The AGENTS.md materialized in a headless run's minimal workspace holds the **short form only** (~a few hundred tokens), not the full 6.4 KB file.
- No separate diogenes card file is needed. Both headless agents take the same short form.
- **Update Nov 20 — the split is now a file split:** `brain/voice-card.md` holds the short form alone (1,294 bytes); the mechanism reads that file directly. `brain/markus-persona-card.md` keeps the full spec (6,424 bytes). The only wording change in the split was the pointer line, which now reads "the full spec lives in markus-persona-card.md."

## Sources

- Official headless docs: https://antigravity.google/docs/cli/headless/ (read in full Nov 20; context loading undocumented — "context" ×2, "AGENTS" ×0 relevant, "workspace" ×0 relevant)
- CLI reference: https://theloop.sh/antigravity-cli (built from official docs as of 2026-11-09, CLI ~v1.5.3)
- janus.py (Drive, read Nov 20 by the parent agent): builds `["timeout", sec, AGY_BIN, (--mode plan)?, --add-dir..., "-p", prompt]`, cwd defaults to `~/drive/RAG/The Living Wiki`, prepends read-only banner for diogenes
- Brain directory, Drive folder `1Z-3PJvZC_xJw6pU6SlGJ2Tmfr84xkixL` (12 files, listed + grepped Nov 20; diogenes.md, eitri.md, janus.md, markus.md, tacitus.md, README.md read in full)
- Token-counting research: `~/workspace/cloud-hosting/antigravity-token-counting.md` (usage envelope, cache-read/input disjointness, CLI/IDE DB paths)
- Oz's measurements on the Lenovo (Nov 20): "say hi" 26,727 in / 128 out; plan mode 29,414 in / 673 out, 24,692 cache-read; agy 1.5.13

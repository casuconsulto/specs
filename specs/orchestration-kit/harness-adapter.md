# harness adapter — how to swap the worker

the kit is the queue + the protocol + the roles. the harness is a
replaceable adapter behind one interface. this document is the
contract, the two shipped adapters, and what was actually verified
about pi (and what wasn't).

## the interface

```python
spawn_worker(prompt, *, mode, workdir, extra_dirs, timeout_sec, model) -> {
    "exit_code": int,
    "stdout": str,
    "stderr": str,
}
```

- `mode` is `"read"` (look, don't write) or `"write"`.
- `workdir` is the working directory.
- `extra_dirs` is a list of additional directories the worker may
  need. an adapter that can't add directories must say so in its
  `Capabilities` and handle it another way.
- `timeout_sec` kills the run if it overruns.
- `model` is a model pattern/id, or None for the harness default.

`Capabilities` (in `scripts/harness/adapter.py`) declares what a
harness can and cannot do:

- `read_only_enforcement` — how read-only is enforced, in plain
  english. `"none"` means the harness can't enforce it, and the
  traffic cop must refuse read-only calls to it.
- `filesystem_access`, `shell_access` — what the worker can touch.
- `extra_dirs` — whether the harness accepts extra directories.
- `needs_pty` — True means it cannot run headless.
- `json_output` — whether it can emit structured (JSON) output.

the traffic cop (`scripts/traffic_cop.py`) is the only caller. it
maps each caller to a mode (critic: read-only, intern: write),
refuses unknown callers, picks the adapter from config.json
[harness] `type`, and calls `spawn_worker()`. the traffic cop never
builds a command line — all flags live in the adapter.

## adding a harness

write a module in `scripts/harness/` with `CAPABILITIES` and a
`spawn_worker` with the exact signature above, and register it in
`adapter.get_adapter()`. nothing else in the kit needs to change.

## antigravity (reference implementation)

`scripts/harness/antigravity.py`. the harness the kit was originally
built on. the mapping, from the original system's usage:

- one-shot prompt: `-p "<prompt>"`
- read-only: `--mode plan` (plan mode — reasons, never writes)
- write: `--mode auto`
- extra directories: `--add-dir <dir>` (repeatable)
- binary: config.json [harness] `antigravity_bin`

this is the reference, not a verified spec: AntiGravity is a
commercial product and its flags are whatever the installed version
accepts. if a flag stops working, fix this one file.

## pi (verified against a real install)

`scripts/harness/pi.py`. pi is the open-source agent harness
(pi-mono, now `earendil-works/pi`).

### verified

installed and run during the build of this kit:
`npm install @earendil-works/pi-coding-agent@1.5.2`, binary `pi`,
`pi --version` → **1.5.2** (Node v24.22.1). confirmed live:

- `pi -p "<prompt>"` — one-shot, non-interactive, exits when done.
  with stdin closed and stdout piped it runs headless and exits
  promptly (~0.7s, exit 1 when no provider key is configured) — no
  PTY hang.
- `--mode json` — JSONL events; the first record is a session header
  (`{"type": "session", ...}`).
- `--mode rpc` — JSONL commands on stdin, JSONL events on stdout;
  exits 0 on stdin EOF; argv prompts are ignored in rpc mode.
- `--provider <name>` (requires `--model`) and `--model <pattern>`
  (supports `provider/id` and `:<thinking>`). `--provider` without
  `--model` is a hard error.
- `--system-prompt <text>` and `--tools <allowlist>` exist.
- **read-only is a tool allowlist, not a permission system:**
  `pi --tools read,grep,find,ls -p "..."` — pi's own documented
  example. two catches, both confirmed in `pi --help`: the allowlist
  KEEPS mcp tools unless an entry starts with `mcp__`, so the adapter
  also passes `--exclude-tools 'mcp__*'` and `--no-mcp` in read-only
  mode to close that leak.
- **`--approve` / `-a` is NOT tool approval.** it is a project-trust
  override ("trust project-local files for this run"). pi has no
  per-tool-call approval at all — its docs say so outright. the
  adapter never passes `--approve` for permissions.
- **no `--cwd` / `--add-dir` flag exists:** the working directory is
  the working root. outside files are referenced with `@path` in the
  prompt (relative, absolute, and `../` paths resolve; a missing
  `@file` fails fast before auth with `Error: File not found`). the
  adapter handles `extra_dirs` by prepending `@<dir>` references to
  the prompt.
- **auth** is per-provider env vars (`ANTHROPIC_API_KEY`,
  `OPENAI_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`,
  `CEREBRAS_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`,
  `ZAI_API_KEY`, and more), `pi auth login`, or `--api-key`
  (requires `--model`). the adapter never passes a key — set the env
  var for your provider. `pi auth check --provider <name> --json`
  reports readiness (`not_ready` / `credentials_not_configured`
  when nothing is set).

### working commands

```
# read-only
pi -p --no-session --tools read,grep,find,ls --exclude-tools 'mcp__*' --no-mcp "..."
# write
pi -p --no-session "..."
# json events
pi --mode json --no-session "..." > events.jsonl
# provider / model
pi -p --provider anthropic --model <pattern> "..."
pi -p --model openai/gpt-4o "..."
```

### UNVERIFIED — no provider key was available, so no live LLM call was ever made

- that the read-only tool allowlist actually stops a LIVE model from
  writing (flag parsing and headless behavior are verified; the
  model's compliance with the allowlist is not);
- any live LLM output, JSON events past the session header, or an RPC
  `prompt` round-trip completing;
- `--model` fuzzy resolution, the effect of `--system-prompt`, and
  `read`-tool behavior on paths outside the working directory.

if you run this adapter against a real key, verify the read-only
allowlist with a live write attempt before trusting it.

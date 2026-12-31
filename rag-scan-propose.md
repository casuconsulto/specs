# rag scan/propose — portable semantic candidate surfacing

status: slice 1 building 2026-12-31 (memory-claims adapter,
scan + propose evidence pack). spec body is current-rule only;
provenance: [provenance/rag-scan-propose.provenance.md](provenance/rag-scan-propose.provenance.md)

language: javascript on bun/node, existing casu runtime. no new
python.

## problem

`casu rag propose --cadence daily|weekly|monthly` scans `##`/`###`
headings in recent daily memory files + `MEMORY.md`. the memory
format changed to verified-extraction headings with typed claim
bullets, so heading yield collapsed (daily zero, weekly
self-referential run-log headings, monthly a stale firehose).
candidate surfacing is semantic judgment first: similarity
(embeddings, nearest node) buys dedupe and recurrence, not
durability, stance, tension, or whose business material is. the
replacement embeds an llm in the recall layer and keeps every
other layer deterministic or social, in a shape any agent — or a
human at a terminal — can run over a body of material. nothing
in the pipeline may depend on one agent's private memory/chat
access; provenance pointers are ids/paths the runner can resolve.

## layers

1. `casu rag scan <body>` — recall, llm inside. reads a body of
   material as normalized units, asks the model for candidate
   hypotheses citing unit ids. false positives allowed; this
   layer issues no verdict and writes no corpus.
2. `casu rag propose --scan <file>` — precision, deterministic.
   builds an evidence pack per hypothesis: cited units in full,
   recurrence, nearest existing nodes, exclusion/pending check.
   a validator drops hypotheses citing unit ids that do not
   exist. markdown + json out.
3. judge — social. a human or agent reads the pack, merges,
   rejects, recommends. accountability lives with a named judge.
4. promote — social, reviewed. promotion into living wiki or
   casu corpus is a reviewed act with the corpus owner, never a
   pipeline output. skips are recorded in the exclusion ledger
   (`casu rag exclude <proposed_id> --reason ...`,
   `rag-exclusions.json`) and the next scan reads that ledger so
   rejected candidates do not resurrect.

the old `propose --cadence` heading scan stays working until its
scheduled jobs are rewired in a later slice; it is legacy, not
the candidate source of record once scan/propose is proven.

## units and bodies

normalized unit: `{id, date, text, source, type}` plus optional
`salience`, `quote`, `supersedes`, `sources[]` provenance
pointers carried through untouched. ids are stable within a
body; citations resolve against the unit set of the scan that
produced them.

body adapters (dispatch table, unknown body fails loud):

- `memory` (slice 1): typed claim bullets from
  `~/memory/YYYY-MM-DD.md` (`CASU_MEMORY_DIR` override).
  `- [<type>|<salience>] <text>` with `claim:`, `quote:`,
  `supersedes:`, `sources:` sub-bullets. default filter is
  durable types `preference|boundary|correction|decision|fact`
  at `high|medium` salience; `--types` / `--salience` override.
  unit id is the claim id when present, else a content hash.
- `markdown` (specced, not slice 1): a directory of markdown
  files, units are heading sections, id is path + heading slug.
- `chat-export` (specced, not slice 1): json/markdown chat
  export, units are messages or message runs, id is the export's
  message id.
- `stdin` (specced, not slice 1): units jsonl on stdin, for
  piping another tool's output through scan.

## scan contract

`casu rag scan <body> [--since YYYY-MM-DD] [--until YYYY-MM-DD]
[--full] [--dry-run] [--no-watermark] [--out file] [--model m]
[--provider p] [--types a,b] [--salience a,b] [--limit n] [--json]`

- window: `--since`/`--until` bound unit dates. without them,
  the per-body watermark ledger
  (`~/.cache/casu/rag-scan-watermarks.json`) supplies the start;
  a successful scan advances the watermark to the window end.
  `--full` ignores the watermark (whole-body sweep) and does
  not move it backwards. slice 1 implements window + watermark
  read/advance for the memory body.
- `--dry-run`: collects and filters units, prints unit count,
  character/token estimate, model/provider that would be used,
  and sends nothing. no watermark movement, no artifact.
- model/provider: `scan: {provider, model}` in
  `~/.config/casu/rag.json` beside the embed config; env
  `CASU_RAG_SCAN_PROVIDER` / `CASU_RAG_SCAN_MODEL` and flags
  override, in that precedence (flag > env > file > default).
  slice 1 provider is `gemini` direct over the existing key
  pool (`embedKeys`: env keys + `~/.config/casu/gemini-keys.txt`),
  rotating keys on 429/401/403/404 (404 is per-key model
  availability in this pool) like the embedder, never
  printing key material or counts. default model is a named
  constant in code, overridable; the artifact records the model
  actually used. a harness chat route is a later provider
  adapter behind the same interface.
- prompt: versioned in the repo at `prompts/rag-scan-v<N>.md`
  (v2 default, v1 selectable via `--prompt-version` / env
  `CASU_RAG_SCAN_PROMPT_VERSION` / rag.json `scan.promptVersion`),
  loaded at runtime; the artifact records prompt path + version
  + content hash. the prompt instructs: hypotheses only, cite
  unit ids exactly, cluster recurrence across units, flag
  contradiction/tension and update-candidates against named
  existing nodes, scrub other people's business out of
  candidate text, mark recovery/health material
  `oz-explicit` tier instead of plain promote. exclusion
  ledger entries are included as already-rejected, do not
  re-hypothesize. prompt v2 adds: explicit calibration
  criteria + examples for promote vs defer vs oz-explicit
  (recovery/health, sharing/privacy boundaries, and
  north-star/earning-direction commitments are oz-explicit or
  defer, never plain promote); a single-unit penalty (defer
  unless exceptional durability is justified in the
  hypothesis); project-state-is-not-position; and a compact
  canon index (existing wiki/kb node id + title) in the
  prompt, with restatements/extensions returned as
  `relation: "update"` + `update_target` set to the exact
  canon id.
- chunking: units are sent in bounded chunks (character budget
  per request, a labeled inference constant); hypotheses from
  chunks merge cross-chunk: same proposed id, or strong
  title/claim token similarity, or heavy cited-unit overlap
  with moderate similarity (inference thresholds), citations
  unioned, most-conservative recommendation wins
  (oz-explicit > defer > promote), `merges_collapsed` and
  `merged_from` recorded. partial failure keeps succeeded
  chunks and names the failed slice; it never fakes a
  complete scan.
- output artifact (default
  `~/.cache/casu/scan-<body>-<date>.json`, `--out` override):
  `{version, body, window, generated_at, provider, model,
  prompt: {path, version, sha256}, unit_count, units: [...],
  hypotheses: [{proposed_id, title, corpus, kind, visibility,
  recommendation, recommendation_reason, relation,
  update_target, claim, why_durable, unit_ids[],
  nearest_existing[]}], dropped: [{reason, hypothesis}],
  raw_hypothesis_count, merges_collapsed,
  recommendation_counts, canon_count, corpora_written: false}`.
  units travel with the artifact so propose can build packs
  without re-reading the body. `recommendation` is
  `promote|defer|oz-explicit`; `relation` is `new|update`.
- validation at scan time: hypothesis shape checked, citations
  must resolve to scanned unit ids; unresolvable citations are
  dropped with reason recorded in `dropped`, never silently
  kept. v2 artifacts require calibration fields
  (recommendation, recommendation_reason, relation); missing
  calibration drops with reason. deterministic guards enforce
  what the prompt asks: sensitive-class hypotheses
  (recovery/health/sharing-boundary/north-star patterns) are
  forced promote->oz-explicit, and single-unit promote
  without an exceptional-durability justification is forced
  to defer; adjustments are recorded on the hypothesis.
  propose re-validates independently.

## propose contract

`casu rag propose --scan <file> [--out file] [--json]`

deterministic; no model call. for each hypothesis in the scan
artifact:

- re-validate citations against the artifact's units; drop and
  record invented citations.
- dedupe: proposed id already a node in either corpus, or
  title slug matching an existing node, marks the candidate
  `already-node` instead of proposing it fresh. recorded
  exclusions mark it `excluded` with the recorded reason.
  duplicate hypotheses merge, citations union. beyond slug:
  a candidate flags `likely-update` when the scan marked it
  relation=update with a real canon target, or its best
  canon score reaches the threshold. canon score is weighted
  title/slug dice + claim-vs-summary cosine over primary
  wiki/kb nodes (inference weights 0.65/0.35); threshold
  default 0.25 (inference, calibrated on a smoke artifact),
  tunable via `--canon-threshold` / env
  `CASU_RAG_CANON_THRESHOLD` / rag.json `scan.canonThreshold`.
  `canon_match {target, score, via, threshold}` rides the
  pack (md+json). remaining candidates are `new`.
- nearest existing nodes: canon-score ranking over collected
  casu + wiki primary nodes (no embedding call in this
  layer), top few with id/title/score/overlap, so the judge
  sees dedupe evidence.
- recurrence: cited unit count, distinct dates, distinct
  sources.
- pack out: json (stdout with `--json`, else summary) and a
  markdown evidence pack beside the scan artifact or at
  `--out`, one section per candidate with cited units in full.
  `corpora_written: false` always.

## boundaries

- synthesis with provenance pointers is curation; bulk-importing
  raw chats/memory as corpus content is banned
  (`wiki:exclusion/bulk-chat-scrape`). scan/propose write only
  cache artifacts.
- other people's business is scrubbed from candidate text;
  recovery/health candidates are `oz-explicit` tier, minimized,
  never plain promote.
- caps (chunk budget, hypothesis count guidance, pack nearest
  count) are inference constants in code, labeled as such, not
  owner law; they move when sample batches indict them.
- doctor stays deterministic: proposer health (last scan date,
  watermark lag, pending count) is a later doctor check, no
  model judgment in the gate.

## slices

1. memory adapter, gemini provider, scan artifact, propose
   evidence pack, tests with fixture body + injected fake llm.
2. prompt v2 calibration + canon index, cross-chunk merge,
   propose canon-score dedupe (likely-update). done 2026-12-31.
3. markdown + stdin adapters; harness provider adapter.
4. chat-export adapter; pending/defer ledger; doctor proposer
   health; rewire daily/weekly/monthly jobs to scan+propose+
   judge and retire the heading scan.

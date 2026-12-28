# doctor ast evaluation

status: evaluation, 2026-12-28. discussion-first, no build. direction confirmed oz 2026-12-28: js-only pilot fine; tree-sitter eventually, with an adapter layer unifying the different sitter grammars into one grammar the system speaks. commissioned from daily standup batch 1 item 5 (oz decision). parent: `infra-adjudication-seeds.md` seed 6. provenance: `spec-provenance/doctor-ast-evaluation-provenance.md`.

rules being enforced: empty-catch and switch-over-kind block in new code, legacy named debt convert-on-touch; readme/docs lint uniform block; doctor walks syntax trees where possible, regex lint not maintainable. doctor-central with adapters settled oz 2026-12-28 ("doctor central i thought we agreed upon as the shape"; earlier recorded leaning, now confirmed).

## current state (verified 2026-12-28)

- casu src: 38 js modules, 10 empty catches (casu.js, vault.js), 81 switch statements (not all switch-over-kind; kind switches are the violation subset).
- readme lint exists (`src/readme-lint.js`, heuristic kinds: dated-narration, local-path, undefined-jargon, newcomer shape), doctor flags nag-shaped, no block gate.
- conventions doctor is structural (map/anchor checks), no code-shape lint yet.
- estate languages by weight: js/ts dominant (casu, themes, hub, properties), c# casu-deck (lenovo), go backends/clis, python scripts, rust audio/dsp. vm has bun 1.4.4 + python3; no go/dotnet/tree-sitter on vm (deck builds on lenovo/ci).

## per-language parser options

### js/ts
- bun parser: bun transpiles internally, no public stable AST api. `Bun.Transpiler` scan gives imports/exports only, not statement-level AST. insufficient for catch/switch checks.
- typescript compiler api: full AST, one dependency, parses js+ts+jsx, runs under bun. cost: typescript package weight (~8mb) in casu, api verbose but stable; node types well documented. checks are simple walks (CatchClause with empty block, SwitchStatement discriminant shape).
- tree-sitter (wasm grammars): one mechanism all languages, queries declarative. cost: grammar wasm per language vendored, query language to learn, node names differ per grammar (adapter still per-language, just thinner).
- acorn/meriyah: small, fast, js-only (ts needs plugin), estree standard. estate is mostly js; ts properties would need second parser.

verdict sketch: typescript compiler api for js/ts pilot — one dep, covers both, no wasm vendoring. confirmed oz 2026-12-28. tree-sitter is the eventual multi-language mechanism, with an adapter layer on top unifying per-grammar node shapes into one system grammar (checks written once against the unified shape, adapters translate each sitter grammar into it) — that adapter layer is the design work, scheduled when language count justifies it, not pilot scope.

### go
- go/ast + go/parser: stdlib, exact, trivial empty-block/switch checks. cost: needs go toolchain where doctor runs (not on vm today) or a prebuilt checker binary shipped per platform. adapter = small go program emitting json findings, doctor shells to it.

### c#
- roslyn analyzers: correct home is casu-deck build (analyzers run in ci/msbuild on lenovo). doctor-central cannot parse c# on vm today: source is here (347 .cs files in deck checkout), parser toolchain is not (no dotnet/csc/mcs on vm). options: install dotnet sdk vm-side (~200mb+, quota pressure, laziness friction); tree-sitter-c-sharp wasm (no sdk, shape-level checks are all doctor needs, roslyn semantics overkill); ci ingestion until sitter lands. confirmed oz 2026-12-28: sitter when it lands, ci ingestion until then, dotnet install only if vm-side deck builds wanted for other reasons. "hybrid forced" only holds if roslyn assumed; sitter removes the assumption.

### python
- ast module: stdlib, exact, vm has python3. adapter = small python script json findings, or bun shells python3. cheapest adapter of the set.

### rust
- syn (proc-macro crate) or tree-sitter-rust. no rust checker need until audio/dsp code grows; defer, named.

## doctor-central vs per-repo

doctor-central (oz leaning): one check definition, estate-wide coverage reporting, legacy baselines in one place, doctor already owns cross-repo debt naming. adapters per language behind one findings interface {repo, file, line, kind, hash}. cost: adapter maintenance; doctor run time grows with estate scan (mitigate: changed-files mode + full sweep scheduled, progress counters per seed 2).
per-repo: ci-time blocking independent of casu, native tooling per repo. cost: check definitions drift per repo, baselines scattered, coverage invisible centrally — the exact failure census found for components.
hybrid forced where toolchain lives elsewhere (c#): enforcement per-repo, findings ingested centrally, baseline + debt naming central.

verdict: doctor-central adapters (settled oz 2026-12-28), c# ci-ingestion until tree-sitter. per-repo only where a repo needs ci blocking casu cannot provide.

## block-new baseline

- baseline record per legacy instance: {repo, file, kind, hash of normalized node text, first_seen}. stored central (casu snapshots, versioned in git — history practice seed 7).
- new instance = finding with no baseline match -> block. legacy = baseline match -> named debt count, convert-on-touch: touching the file in a feature set re-checks, baseline entries in touched files must shrink or be re-justified.
- hash normalization: whitespace/comments stripped, identifiers kept (renaming a variable in legacy catch re-flags — acceptable, touch means review).
- baseline growth is itself a doctor flag: adding baseline entries requires adjudication note, never silent. baseline only shrinks by default.
- gate surface (settled oz 2026-12-28): preview nag one business week then block, prod blocks immediately; missing readme on new project blocks both. doctor exit nonzero on new instances past deadline; deploy driver consults doctor like embed gate. readme/docs uniform block same deadlines.

## false-positive budget

- empty catch with explanatory comment: still flagged, exception path below (comment is not handling; but some are deliberate best-effort — vault.js instances likely). budget: pilot measures flag precision on casu itself; target zero false blocks after exception adjudication, nag-tier can tolerate noise.
- switch-over-kind detection is the fuzzy one: discriminant is `.kind`/`.type` property or kind-named variable, cases are string literals. legitimate closed-set switches (lifecycle phases) are the false positives. settled oz 2026-12-28: both mechanisms — inline annotation `// closed-set: <reason>` proposes, baseline entry records adjudication; doctor recognizes the annotation and still flags, at informational class. flag classes general: error (blocks per gate deadlines), warning (nag, deadline to error), informational (visible, never blocks, reviewable). annotated+adjudicated sites flag informational; annotated-unadjudicated flag warning until baseline records the call.
- budget rule: a check that blocks wrongly twice gets demoted to nag until fixed; blocking trust is the scarce resource.

## exception adjudication

- exception = baseline entry with rationale + oz adjudication pointer, or inline annotation for closed-set switches. tacitus proposes, oz adjudicates (queue mechanism seed 8 once live; until then standup batch items).
- exceptions expire: re-surfaced at weekly rule review, ratify/restore/retire.

## pilot

js, casu itself: typescript compiler api adapter, two checks (empty-catch, switch-over-kind), baseline seeded with current 10 empty catches + kind-switch census, doctor integration nag-tier first, block-new after one business week clean (settled oz 2026-12-28, replacing 14-day proposals system-wide: one business week = 5 business days counted monday-friday, weekends don't increment, 5-7 calendar days, minimum 5 average 7). success: zero false blocks, baseline shrinks on touch, run time acceptable. then python adapter (cheapest), go adapter, c# ingestion.

## open for oz

all evaluation opens settled 2026-12-28: doctor-central, js pilot, tree-sitter eventual with unifying adapter, c# ci-ingestion until sitter, gate deadlines one business week preview/prod immediate, closed-set both + flag classes, pilot nag one business week. grace rationale oz: one business week is generous when a fix with tacitus is minutes, not hours. next: formalize pilot spec on oz go.

(js-only pilot + tree-sitter-eventually-with-unifying-adapter confirmed oz 2026-12-28.)

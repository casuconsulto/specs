# corebump — reactive: thinking and watching

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done 2027-01-02, ratified by oz 2027-01-01 with degree recording.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: `machine-core.md`, `callbacks.md`, and `field-guide.md`.

## goal

thinking hooks distinct from work hooks, compressed stored thinking, and a watchable run within retention bounds.

## behavior

- thinking degree glance/reflect/deep conditions prompt and token allowance; each thinking entry records degree, allowance, and tokens spent, so degree effect is checkable.
- thinking output caveman-ultra compressed working memory; expanded narration derived timestamped artifact, never stored thinking itself.
- watchable: game, definitions changing, hooks firing, hypotheses, verdicts, thinking notions, occasional screen verification.
- retention bounded like trace, honest horizons; thinking recorded on callbacks/hook changes/hypotheses, not unbounded stream.

## acceptance

- inventory lists existing thinking/watch substrate passing/partial/missing.
- degree test: glance/reflect/deep entries record distinct allowances and spent tokens.
- recorded run renders events, hook changes, hypotheses, verdicts, compressed thinking in order within retention bounds.
- oz eyeball residue: whether watching the machine learn is compelling.

## acceptance evidence (2027-01-02)

- inventory `docs/thinking-watching-inventory.md` against `874132c`:
  thinking hooks/degree allowances/log bounds passing; spent-vs-
  allowance, prompt conditioning, honest horizon partial; compressed
  thinking, derived narration, watchable recorded run missing.
- built delta `src/thinking-watching.js`: THINKING_DEGREES glance
  200/reflect 1000/deep 4000 with prompt conditioning; ThinkingLedger
  records degree, allowance, spentTokens, overAllowance, trigger
  (callback/hook-change/hypothesis/verdict/manual), caveman-ultra
  compressed stored thinking, derived timestamped narration never
  stored/exported, bounded retention with dropped count + horizon;
  WatchableRun merges game/definition/hook/hypothesis/verdict/
  thinking/screen-verification/callback/budget events from machine
  and callback logs in order, renders within retention bounds,
  custody-scanned export. machine thinking-callback record and
  onThinking payload carry allowance + spentTokens distinctly.
- targeted thinking/machine/callbacks/field-guide 26/26; full suite
  574/574 pre-rebase over hypothesis-promotion lane; post-rebase
  thinking+bundle 12/12, bundle and manifest checks pass, secret
  scan clean. corebump `7973980` pushed main.
- dev deployed from clean worktree source; pill verified live
  `◆ dev · corebump-mehiyi 7973980`, ThinkingLedger marker in live
  bundle, canonical placeholder 200 untouched. deploy driver token
  not observed public (known placeholder defect); pill + marker are
  live evidence.
- oz eyeball residue: whether watching the machine learn is
  compelling. live spectator surface remains spectator-feedback.

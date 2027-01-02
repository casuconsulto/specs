# report assembly + anomaly promotion + widget

status: proposed, 2027-01-02. not build authorization.
dependencies: owner-binding-stale-reconcile (stale/idle
states), capture-record (last action, fact fields).
language: javascript (component + assembly).

gate: ui discussion stage required before any presentation
build. visual representation discussed first; tacitus
generates code mockups/sketches oz approves or steers;
approved direction steers the actual presentation. mockups
are sketches for steering, labeled as such, never shipped as
the thing. this spec ratifies report content and rules, not
visual form.

expectations (ratified oz 2027-01-01/02): asking is the
primary contract. oz asks mid-task, gets a detailed,
well-defined, coherent report: where everything is, last task
performed within it, overall state, surrounding history,
planned next.

- default view headline + shallow task; everything else
  expandable without another turn.
- shallow baseline: now (phase, state, meaningful meter) +
  last concrete thing done (when, what it produced) + next
  planned / blocker / owed-from-oz.
- headline + shallow also plain text alongside any widget,
  for quotability/searchability/non-widget surfaces.
- widget/component carries folded depth: task-deep, history
  sequence, one ring around it (parent/children/siblings/
  dependencies), tree/project rollup, drill-down evidence.
- freshness and source in the headline, never buried; stale
  means unknown, not still-running. source, scope, empty vs
  unavailable vs partial, unknowns exposed.
- anomaly promotion: folded layers scanned by deterministic,
  inspectable rules; qualifying anomalies copied into shallow
  as flagged lines naming source layer + promotion reason;
  routine outer detail stays folded. layered by severity and
  distance (direct task before ring before tree), capped with
  counted remainder ("+4 more in tree"). classes:
  failed/blocked, stale/idle/orphan, conflict (note vs
  captured actions, contested attribution, dirty-no-`-m`),
  owed-from-oz, empty receipt.
- state label + icon, never color alone; non-color
  representation always alongside.
- one record, one component, every surface: chat widget when
  asked, infra/dashboard when viewed, text twin always; same
  fields, same freshness. surface disagreement is an anomaly,
  not a rendering choice.
- inferred progress labeled inferred; coherence never
  manufactured from missing fields.

current-state delta (audit tx `tx-7e7097683078`):
`casu tx status` renders phase/meter/state/age/stale/note/
problems/next; no headline source field, no last-concrete-
action field (last progress note stands in). progress-viewer
component has expandable history, glyph+text, text face, wired
in panel; no assembled ask-report component; ring/tree is
children meter rollup only, no siblings/dependencies. no
anomaly promotion rules anywhere. label+icon never-color-alone
implemented and verified; keep. dashboard consumption
unknown-unverified at audit; surface-disagreement anomaly
missing.

acceptance (objective, content/rules; visual form subjective
and gated by ui discussion stage):
- ask-report fixture tx renders headline+shallow text with
  now/last-done/next-blocker/freshness/source, and folded
  task-deep/history/ring/tree in the component payload.
- promotion rule fixtures: each anomaly class promotes with
  source+reason; routine ring/tree detail does not; cap
  enforced with counted remainder; ordering severity then
  distance.
- stale fixture reads stale/unknown in headline, never
  running; empty vs unavailable vs partial distinguishable
  in output.
- same fixture rendered chat/infra/text carries identical
  state fields; injected disagreement surfaces as anomaly.
- ui discussion stage held and direction approved before
  presentation build starts (process evidence: mockups
  labeled sketch, oz steering recorded). visual quality
  itself is subjective, named as such, oz eyeball.

open questions (oz ratification needed):
- promotion cap number and severity order details within
  classes.
- ring definition: siblings/dependencies depth, relevance
  scoping for large trees.
- headline field set final: meter forms per kind.

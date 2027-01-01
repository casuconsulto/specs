# corebump — provenance

spec: `../corebump.md`. this twin carries who ruled what; the spec
body carries the current rule only. all dates 2027-01-01 unless
noted. discussion ran in the corebump side chat
(`2aa4a6b3-173f-4bbd-b2e8-67d3a330ba0e`), extracted from the
clean-room walled gardens chat (`d37e463e-4127-4c20-904d-7fc555866371`).

## origin

- 2026-12-31: oz wants clean-room reimplementations of walled gardens
  for fun, in the name of libre software. ranked candidates put a
  game boy emulator first.
- oz expanded it into a RetroArch-like web shell/manager platform
  with clean-room javascript cores as adapters.
- name: oz answered "corebump" to the final/working/corejmp fork
  10:23 cst; tacitus recorded it as final and invited correction if
  working-name-still was meant; no correction followed. other
  candidates: playback, liminal, corejmp/corejump, vemodalemu,
  freetime, breadboard, freeplay. corepump is the family
  typo/mascot.
- differentiator one-liner (tacitus): an open platform where classic
  machines run deterministically in the browser, anyone can build
  cores/tools/control surfaces on top, and nothing is enclosed.
- oz chose "keep going in seq, spec later" 10:19 cst, then
  spec-detail seq over writing the spec, then 12:05 cst "write the
  design spec now" and, after the spec-means-build gate was named,
  "formalized spec, build follows."

## oz rulings

- cores definitely client-side, never network-bound, so the app can
  be saved offline and roms dragged in to play offline; rollback +
  input relay + deterministic cores confirmed.
- capability-declaring cores: strict mandatory subset + optional
  capabilities declared only when present. capability providers can
  be bolt-on shims around a core, not only the core itself (oz).
- tools: generic tools in shell, per-game via plugins/data; gdb-like
  system optimized for video game interaction; per-core javascript
  api to interface with the machine directly, sophisticated
  breakpoints/predicates; plugins use the same machine api.
- touch first-class where possible; control-surface plugin type.
- three tiers (library, shell plugins incl. control surfaces, data
  packs), registry manifests, sandboxed plugins, default-deny
  permissions, per-capability api version pinning with security-fix
  floor.
- registry moderation: list immediately labeled unreviewed; llm
  triage behind listing, flags only, never approves; deterministic
  heuristics + llm high-severity flags hold for manual review; human
  decides; no queue delay (oz).
- accuracy: test-verified, determinism first, cycle-accurate as the
  goal; accuracy is a granular declared capability defining
  measurable areas, for all cores (oz). granular per-area plus
  derived tier; derivation weakest-area global tier, per-area labels
  visible (oz, after c&c against per-area-only and weighted score
  bands).
- embed all three layers: library, web component, hosted iframe.
- roster: exhaustive first-party core list as possible (chip-8 slice
  zero, game boy, nes, snes, plus c64, the ataris, intellivision,
  sega systems, etc.), others contribute, multiple cores per
  system, user chooses by design philosophy; netplay inter-core
  compatibility adapters where possible (oz); roster open-ended,
  order by verification quality (oz). roster order settled
  12:02 cst: chip-8, game boy, nes, snes, then by verification.
- standalone libre project; casuconsulto first/canonical instance;
  easy local-webserver run; client gameplay from a bare html file
  with no server.
- backend: frontend fully functions without server; server
  enhances/adds only; everything backend does doable frontend+local
  storage too, netplay excepted; rooms/replays/saves/community and
  distribution parallel-but-separate.
- offline first-class from day one (oz reiterated): drag games in
  offline, local library in local storage, remote
  sync/download-for-offline later; bundled library only where
  rights are clean.
- mandatory principle (oz): mandatory means only the bare minimum
  necessary to run a game as it is supposed to run; named state
  regions/inspection are not mandatory, they belong to the tool
  tier.
- declared capabilities can live in the core; users can add their
  own on top; first-party uses that same public pattern, no
  privileged path (oz).
- snapshot/restore + determinism stay mandatory as a named
  platform-promise exception (oz picked this option).
- exact mandatory subset confirmed by oz, including reset/power not
  being core operations.
- shell shape (oz): "features are plugins and overlays over the base
  shell; it is an assembly job, but the default install does that
  assembly automatically." all core plugins ship with the full
  thing as client-side code, included depending on config, default
  setup includes them (oz).
- input: fixed universal gamepad schema with per-core extensions
  (oz); refined 10:20 cst: "keyboard, mouse, etc, anything outside
  of the standard console controller map, should be an extension on
  top of the base controller map"; then "base pad + platform-
  standard extensions + per-core maps of the platform-standard
  extensions" (oz). tacitus recorded the interpretation that the
  per-core layer maps standard inputs onto the machine rather than
  inventing new input shapes and invited correction; none followed.
- manifest declares consumed input subset, only those relayed (oz).
- base pad: oz pushed back on tacitus's list ("base pad might need
  more face buttons; think original xbox, or the sega controller
  with 6 face buttons"), then ruled eight face buttons as the base:
  "cores that don't need the extra ones just declare what they need
  and that's all that gets served for them." core × game
  control-surface mapping (oz, 12:01 cst). programmable inputs
  probably a custom control surface (oz, hedged "maybe").
- clean-room: formal two-team approach (oz): "that way we can
  ensure it… that also ensures that it is clean room like i wanted
  it to be." two-team required for first-party; contributed cores
  labeled by regime (oz).
- snapshot schema: universal per-system mandatory for first-party,
  documented format floor for contributed (oz). header bundle
  accepted hedged ("prolly fine", oz, 12:02 cst).
- netplay: both rollback and delay-based, default rollback,
  configurable delay; inter-core allowed but advised against (oz).
  mutator agreement hedged ("i think", oz, 10:41 cst). session
  bundle ratified 11:58 cst ("ratify the bundle").
- slice zero: thin vertical through every layer (oz). acceptance
  strictness 10:31 cst: core set blockers, atlas/touch stretch.
- license values (oz): "all i care about is that the core code has
  to be redistributed under a license that is as-or-more permissive
  as the current one"; "anything built on top of it and not part of
  the core i don't care about"; "i think the best analogy is
  CC-SA"; "man i want to just define my own license"; "i want the
  network interaction thing of agpl with regards to the core
  stuff"; ratchet requires remain open source, not merely allows;
  "at some point I want to build a custom one from scratch but for
  now we'll do the NPL based network clause and the copyleft list
  ratchet" — read as mpl-2.0 base + network clause + copyleft-list
  ratchet; tacitus flagged the mpl reading of "npl", oz did not
  correct it. ratchet mechanism: oz said 10:24 cst he is not
  familiar enough with licensing to formulate an opinion and may
  defer, "not trying to be an ultracrepidarian"; tacitus's hybrid
  recommendation accepted as tacitus's recommendation, recorded
  that way 10:25 cst. specs/data instrument not settled; oz ruled
  10:25 cst licensing mechanics are bikeshedding for now.
- manifest authoring: generation tool automates as much as
  possible, manual authoring very minimal (oz); all three surfaces
  (seed file, full inference, wizard) wanted (oz). fields bundle
  ratified 12:01 cst.
- atlas: data packs define where to look, ingesting games over
  time, database shipped with corebump (oz). both pointers, machine
  address and state-schema path (oz, 10:18 cst). user superset +
  aliases (oz, 11:17 cst): "users should be able to layer their
  own superset over the atlas and have their own aliases over it if
  they want to use them"; local and shareable as a data pack (oz,
  11:18 cst, "all of the above"). ingestion all sources,
  provenance-tiered, verification gates promotion (oz, 11:45 cst).
  bundled requires observe + poke both (oz, 11:46 cst).
- tools/gdb: predicate form declarative + js callbacks + translation
  layer (oz, 10:33 cst); javascript dsl with escape hatch (oz,
  10:39 cst); "predicates should be immutable. predicates map to
  conditions in the cash ecosystem. actions mutate, and actions can
  fire on predicates, and predicates can apply on hooks, similar to
  what we are doing with cash, i think" (oz, 10:41 cst; "cash" read
  as casu). logging action namespace (oz, 10:42 cst). action timing
  (oz, 10:43 cst): "prefer quantum boundary, but look into both at
  some point labeled by determinism." execution control quantum
  step mandatory, finer cooperative (oz, 10:58 cst). trace (oz,
  11:12 cst): "trace: event sourcing replay." dev console (oz,
  11:13 cst): "i like the idea of it being a js repl with machine
  api bound. but also the view over the same registries. idk. let's
  discuss this one." poke (oz, 11:17 cst): "users need to be able
  to poke things to experiment easily."
- embed: component independent from library (oz, 11:20 cst): "well i
  want the component to be indepednent from the library. the
  library handles all the registry stuff and the bookkepping, and
  the component handles the actual running and presentation
  (throuhg plugins etc)" [sic]. running agnostic to frontend (oz,
  11:21 cst). runtime public, library optional (oz, 11:22 cst,
  after c&c). host methods + events (oz, 11:41 cst). assembly
  manifest canonical, attrs sugar, registry ids (oz, 11:42 cst):
  "assembly manifest canonical, attrs sugar, with registry ids for
  simplicty" [sic]. storage adapter, local default (oz, 11:43 cst).
- llm mechanism (oz, 11:46 cst): "i think we also need to come up
  with a mechanism for making this easy for llm's to process
  because llm's work with language not bytes, so having an llm
  testing mechanism as a first class citizen would be a really
  important thing here." shape observation + scenario both (oz,
  11:47 cst). scenario restatement 11:48 cst (minecraft idea,
  assertions/test harness, goals + apparatus in same suite). dsl
  for assertions/observation/scenario (oz, 11:50 cst). plain
  language version + tas-as-language (oz, 11:51 cst). js-builder
  reference + freeform plain language, equally expressive to a
  degree, escape hatch (oz, 11:52 cst). constrained plain language
  default, llm freeform not default, pipeline llm freeform →
  constrained plain language → ast (oz, 11:53 cst).
- governance (oz, 11:55 cst): "rules decide, humans only on appeal,
  appeals act as precedent for future rule decisions. maintainer
  council decides and the maintainer council to start is you and
  me"; "every decision publicly loggeed" [sic]; "think of legal
  system as the prior art." precedent strength (oz, 11:56 cst):
  "binding with reproducible evidence, persuasive without."
- accuracy derivation bundle ratified 12:04 cst.

## tacitus calls bound by mu

- tier labels untested / self-reported / test-verified /
  cycle-verified, playability a separate declared field: tacitus's
  call bound by mu (無), not oz's ruling.

## tacitus proposals, unratified in detail

carried into the spec body as current design where unopposed, or as
labeled gaps where the spec says so:

- default-profile mechanics (versioned manifest, reproducible
  assembly, profile as release/test unit); three states shipped/
  included/enabled (oz settled the shipping rule; the three-state
  framing is tacitus's gloss, unopposed).
- strict shell system-agnosticism: direction, not a settled
  invariant; oz chose features-as-plugins instead of ratifying it.
- inspection fidelity labels observed/derived/inferred; tool-core as
  assembled-stack profile with provenance per capability.
- overlay vs cooperative capability distinction (explained to oz
  10:57 cst; oz then picked quantum-step-mandatory).
- atlas shape details: hash-keyed entries, named values with
  location/encoding/fidelity/provenance, verification via input
  script + expected transitions, bundled snapshot + registry
  updates + local override, differential-watching ingestion.
  canonical-id alias mechanism. unverified entries in registry
  layers labeled, bundled snapshot verified only. observe-only =
  read-verified label.
- input details: frame = base + extension section, schema version
  and extension declaration pinned in replay/netplay header,
  translation before frame exists, frame encoding generated from
  declaration, dynamic-device renegotiation, additive-only schema
  growth, keyboard lane carries physical positions.
- clean-room protocol mechanics (reader/implementer split, logged
  spec revisions, attestation, provenance log contents) and the
  llm-weights honesty constraint with mitigations.
- snapshot completeness declaration + labeled private extension;
  schema grows system by system.
- manifest generation sources (mechanical), check mode, permissions
  explicit cross-checked (ratified as part of the fields bundle;
  the generation-source mapping itself was unopposed proposal).
- predicate module shape (map name → label/description/callback/
  declarative form), shell preference for declarative form.
- hook/condition/action elaboration of oz's casu mapping;
  `log.*` naming, structured entries, sink permissions; log actions
  outside netplay mutator agreement.
- trace elaboration (checkpoint/branch/filter, desync = replay
  artifact).
- dev console synthesis (two panes, one substrate, registry
  overlay, save-session export, event-sourced history, ephemeral
  labeling); poke substrate mechanics (ephemeral mutator event at
  quantum boundary, promotion from history).
- embed three-organ synthesis (runtime/component/library) built on
  oz's split; iframe as transport; headless = runtime alone.
  dev-mode machine-api opt-in, exact host methods/events, assembly
  manifest fields: proposed, not ratified.
- llm suite anatomy (goal/apparatus/orchestration/assertions/
  budget), one-dsl-three-sections shape, equal-expressiveness
  conformance corpus. suites shareable vs local-only: asked, never
  answered.
- governance legal-system mapping (statutes, case law, burden,
  standing, notice + hearing, codification, jurisdiction) built on
  oz's rulings, unopposed in detail.
- accuracy derivation mechanics (published/versioned, recomputable,
  known failures cap, version in manifest): ratified as bundle
  12:04 cst.
- slice-zero ten acceptance criteria (tacitus, 10:25 cst); oz
  settled the blocker/stretch split.

## process notes

- objective acceptance criteria convention (oz, stolen from
  berserker) entered into casu same day: kb bullet + conventions
  surfacing gate, verified live.
- a discord summary write-up was delivered ~09:25 cst; it predates
  most settlements and is stale; read the original before reusing.
- prior art to verify live before relying on it: trackist
  clean-room game boy gbs engine + spc engine, player-only.

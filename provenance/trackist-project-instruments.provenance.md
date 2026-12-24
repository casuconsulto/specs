# trackist project instruments — provenance

- 2026-12-23 ~22:10 cst oz, after asking what trackist mcp endpoints are exposed: "it needs to be able to associate instruments, etc, with projects. that way i could have you build something and open it up and have it actually BE something. so we may need to expand the api surface as well as the mcp surface"
- tacitus verified current state in code (backend opaque json, converter discards instrument fields beyond name, identical generated saw per instrument) and proposed the two-phase shape: parametric synth instruments first (no storage change), content-addressed sample asset store second, base64-in-json and sample-by-url rejected, stale-proposal overwrite named as a footgun.
- 2026-12-23 ~22:15 cst oz chose: "spec both phases (synth + sample assets) before building".
- everything beyond that — schema fields, validation strictness split, caps (10mb/500mb), public-by-hash read, tool names, patch kinds, base-version guard, rollout order — is tacitus design, unratified until oz ratifies the spec. open calls in the spec body carry the decisions that are oz's.
- 2026-12-23 ~22:17 cst oz amended direction: live subtractive synth instrument, a live drum synth instrument to build off of, template songs formalized (no notes, preformed instruments/structures, acknowledging tracker difficulty), more synthesis instruments as the interest, samples eventually since people would upload their own. spec amended same turn: phase 1b live drum, template songs section, phase 2 deprioritized with frontend upload as primary path. kit-as-several-instruments vs meta kit, seed template picks, and live-engine order are tacitus proposals in open calls, unratified.
- 2026-12-23 ~22:45 cst oz: "do the meta instrument too" — meta moved from out-of-scope/open-call into phase 1c, following instrument-system-SPEC.md section 5 (dec 13: kit/pads, layer, split, generator; consolidated ui row, children + meta in file from dec 11). generator sequencing, per-pad export fallback, and depth cap are tacitus proposals in open calls.
- 2026-12-23 ~22:45 cst oz: "and also maybe include a way for the api to run one of the prebaked instruments as well?" clarified same minute: "like bake an instrument into a project". spec amended: phase 1d bake-instrument api, server runs the same synth-gen.js engines, rendered wav content-addressed (phase 2 asset store arriving early, server-rendered only), agent bake lands as proposal, baked_from provenance in the instrument entry. caps and create-time bake:true shorthand are tacitus proposals.
- 2026-12-23 ~22:46 cst oz ratified the whole amended spec and authorized building phase 1 through 1d.
- 2026-12-23 build (phase 1-1d, coordinator + three builder slices): underspecified edges settled at build — meta mapping is an object {type,pads|layers|zones}; bake render-spec cache for non-deterministic noise engines; schema fetch canonical-then-preview fallback pre-flip; pattern numberOfLines/lines_count known fields in validator. seed templates acid + phonk authored through mcp; phonk second seed per coordinator brief, oz can swap.
- 2026-12-23 ~23:22 cst oz authorized the canonical flip ("flip it canonical"); executed same night, service deploy + ingest bundle, verified live canonical.
- 2026-12-23 ~23:24-23:26 cst oz, playing the acid kit: meta kit needs its own note-input modality in the bottom sheet like the piano; "when a selected instrument is a meta kit the piano button shouldn't be a piano. it should change if it's like a meta drum kit or whatever"; symptom was the same kick drum over and over. tacitus verified root cause in code: project load left selection at index 0 (kick child), pads existed only in a sidebar tab. oz also proposed nano mouse-wheel scrubbing over a step as the desktop form of drag up/down.
- 2026-12-23 ~23:28 cst oz amended: switching the pattern cursor to a track selects that track's defaultInstrument, so playing/entering in that track plays that instrument; folded into the modality slice. sub-instruments (meta children nested, flatten on export) raised same stretch as a separate later slice.
- 2026-12-23 ~23:27-23:29 cst oz ratified sub-instruments (pool/membership version) to build after the modality slice in the same preview batch: meta children should not be top-level numbered instruments competing with the kit; shared pool with stable ids, membership not ownership, export flatten/dedupe, xrns split-map import folds to kit + pool. canonical flip remains oz's call.

- 2026-12-23 ~23:37 cst: pool slice built same preview batch as
  modality. frontend 93e8ef37 preview token observed; backend
  d14ee14 + mcp b0d6018 pushed undeployed (shared canonical
  backend process, no mcp preview channel — flip is oz's call).
  template pool-form re-author waits on that deploy; converter
  normalization covers the ui meanwhile.

- 2026-12-23 ~23:41 cst oz authorized flipping the
  modality+pool batch canonical. executed same night:
  backend d14ee14 driver dev deploy, casu-mcp b0d6018
  deploy.sh from clean worktree (dirty local-proposal work
  in main tree not shipped; exit 1 caddy reload
  pre-existing, service verified manually), frontend
  service sync + ingest bundle 1e2c4cfbd552237a @ 93e8ef37
  inst-3 token_verified canonical, switch prod before/after.
  template pool-form proposals acid #3 / phonk #4 pending
  oz accept; pool bake verified on throwaway
  p-9e5fee4c83a0ae77f998 proposal #5. rollback bundle
  17b1048da9954173 @ d4b8b7be.

# trackist-project-instruments — provenance

created 2026-12-28 doctor campaign wave 1. extracted provenance lines from spec body; body carries current rule only going forward.

status: ratified 2026-12-23 ~22:46 cst, oz: build phase 1 through 1d. phase 2 (sample uploads) spec'd, builds when oz calls it. preview-first, canonical flips are oz's call. open-call proposed defaults stand as ratified defaults; second seed template and editor save-back remain oz picks/slices.
- api: `POST /api/projects/<p-id>/bake-instrument` (oz session or agent bearer) with one of:
- seed templates ship with phase 1b, authored as projects through the same api agents use (dogfood): at minimum an acid template (live subtractive bass + live drums + section skeleton) and one contrasting skeleton (oz picks the second). templates are starting points agents and oz both instantiate, then propose/build on.
- editor save-back (oz edits a loaded project and persists it) — named open call below, not smuggled into either phase.
- editor save-back: when oz edits a loaded `p-<id>` project, does saving write a new version directly (oz session), land as a self-proposal, or stay local-export only? proposed: direct new version under oz session, agent path unchanged. separate slice either way.

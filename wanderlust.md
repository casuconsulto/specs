# wanderlust — walking telemetry, template instance 1

status: ratified, 2026-12-26. build authorized same day, preview deploy only; no canonical/prod flip, no public signup, no billing, no recurring ingest in this slice.

provenance: [provenance/wanderlust.provenance.md](provenance/wanderlust.provenance.md)

## idea in one paragraph

wanderlust is a self-hostable walking-telemetry log and the first instance of the open-source-life pattern: every project ships as a repo that does the thing, docs that explain it well enough to point at, and later a managed version. it imports phone health telemetry and location-timeline segments from files, joins them into walking legs and journeys, and shows daily telemetry, trips, and patterns. it is a telemetry base layer only — no goals, streaks, or targets; a goal layer may sit on top later as a separate consumer of the same store.

## shape

one project, three parts, same as every later instance:

1. **repo** — `casuconsulto/wanderlust`, public, code-first. runs end-to-end on the owner's box; the repo is the explanation.
2. **docs** — readme front door plus `docs/setup.md`, `docs/how-it-works.md`, `docs/decisions.md`, `docs/api.md`. a stranger goes from clone to running without asking anything.
3. **managed version** — documented shape and limits only in this slice. no public signup exists; private use is local/self-hosted until authenticated hosting is designed.

shared pieces are declared, not reinvented: identity (passkeys + discord/github oauth) and billing (stripe) arrive with the managed slice; inference is 343-harness if a feature ever needs it; the hub lists the project with two doors, "do it yourself" (repo) and "managed" (when it exists).

free/paid line: the repo is free forever self-hosted. a future managed free tier is limited by history length and import volume; paid buys capacity, history, and support. payment is for compute and time, never for the idea or the code.

## contract

### sources and import

- file import first, manual cadence. drag-and-drop upload in the ui; the same parsers run from the cli.
- apple health-style telemetry: daily aggregates and timestamped samples (steps, distance, flights, walking speed, step length, asymmetry, double support, energy, headphone audio exposure). accepted shapes: the json export this project defines in `docs/api.md`, and apple health `export.xml` records for the walking quantity types.
- google timeline/takeout-style segments: activity segments with mode, start/end, distance, and place visits. accepted shapes: takeout semantic-location-history json (`activitySegment` / `placeVisit`) and the project's own segment json.
- recurring takeout ingest is a later, separately authorized step. nothing in this slice reads a mailbox.
- imports are idempotent: re-importing the same file changes nothing. every record keeps its source and import batch.

### store

- per-service sqlite, typed tables, wal. no kv shim.
- raw imported records are preserved as imported; derived legs/journeys are rebuildable from raw at any time.
- the public repo and any public preview contain synthetic demo data only. real health/location data never enters git, a public preview, or logs.

### legs and journeys

- a **leg** is the atomic trip unit: one continuous segment in one mode (walk, bus, …). legs group into a **journey** when they chain door-to-door with short gaps or place visits between them.
- timeline mode is primary for a leg's mode. motion/health evidence (step cadence, speed samples) is stored alongside; when evidence disagrees with the primary mode, the conflict is preserved and visible, never silently resolved.
- each walking leg reports duration, distance, and **raw speed** (distance over elapsed time) always. **moving speed** is reported only as a labeled estimate, computed from sample evidence inside the leg window when that evidence exists; absent evidence, no estimate is shown.
- health samples join to a leg by time-window overlap; the join is recorded so a leg can show which samples support its numbers.

### api and export

- json api over the store: days, legs, journeys, patterns, import, export. shapes documented in `docs/api.md`; contract tests pin field names.
- export speaks provider language: fhir-shaped `Observation` bundle for telemetry and legs, plus a healthkit-shaped json form. export is complete — everything out, no lock-in — and re-importable.
- the export shape is the contract later instances copy.

### ui

- mobile-first, sensible desktop; units get panes/tabs (days, trips, patterns, import), scrolling is for reading.
- lowercase display typography; theme/palette/font selection per site convention, persisted, applied immediately.
- nothing depicted by color alone: mode, conflict, and estimate states carry shape/label encodings alongside color.
- finished surfaces carry no process narration: no placeholder, pending, or not-wired naming. a feature is wired or absent.
- drag-and-drop upload; autocomplete never off on form inputs.

### template obligations

- repo layout, docs skeleton, deploy shape, and free/paid line are the template instance 2 copies without re-deciding.
- static fallback: same renderer and data shape, standalone, stamped, verified, not deployed.
- embed/og identity declared at scaffold and verified on the preview surface.
- preview-first deploy through the driver; canonical flip is a separate decision.
- laziness default: no always-on process beyond the declared service; the store and renderer load on demand.

## open calls

- managed free-tier history limit (natural lever; decided with the managed slice).
- recurring takeout ingest cadence and mailbox route (separately authorized).
- authenticated private hosting shape for real data (passkey per-host rp per site convention).
- journey gap threshold tuning against real data once private use starts.

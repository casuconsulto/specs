# wanderlust — walking telemetry, template instance 1

provenance: `spec-provenance/wanderlust-provenance.md`.

status: ratified, 2026-12-26. slice 1 preview deploy only. slice 2 authorized 2026-12-26: authenticated private real-data instance, apple health ingest cadence, timeline ingest path, journey-threshold tuning when real segments exist. no public canonical flip, no public signup, no billing, no managed free-tier decision.

provenance: [provenance/wanderlust.provenance.md](provenance/wanderlust.provenance.md)

## idea in one paragraph

wanderlust is a self-hostable walking-telemetry log and the first instance of the open-source-life pattern: every project ships as a repo that does the thing, docs that explain it well enough to point at, and later a managed version. it imports phone health telemetry and location-timeline segments from files, joins them into walking legs and journeys, and shows daily telemetry, trips, and patterns. it is a telemetry base layer only — no goals, streaks, or targets; a goal layer may sit on top later as a separate consumer of the same store.

## shape

one project, three parts, same as every later instance:

1. **repo** — `casuconsulto/wanderlust`, public, code-first. runs end-to-end on the owner's box; the repo is the explanation.
2. **docs** — readme front door plus `docs/setup.md`, `docs/how-it-works.md`, `docs/decisions.md`, `docs/api.md`. a stranger goes from clone to running without asking anything.
3. **managed version** — documented shape and limits only. no public signup exists. slice 2 adds one authenticated private instance for the owner; that is not the managed offering.

shared pieces are declared, not reinvented: private identity is the casu passcode+passkey shape; discord/github oauth and billing (stripe) arrive with the managed slice; inference is 343-harness if a feature ever needs it; the hub lists the project with two doors, "do it yourself" (repo) and "managed" (when it exists).

free/paid line: the repo is free forever self-hosted. a future managed free tier is limited by history length and import volume; paid buys capacity, history, and support. payment is for compute and time, never for the idea or the code.

## contract

### sources and import

- file import first. drag-and-drop upload in the ui; the same parsers run from the cli.
- apple health-style telemetry: aggregates and timestamped samples (steps, distance, flights, walking speed, step length, asymmetry, double support, energy, headphone audio exposure). accepted shapes: the json export this project defines in `docs/api.md`, and apple health `export.xml` records for the walking quantity types. the owner's cadence converts synced apple health metric buckets to wanderlust json and imports them into the private store on a schedule; fidelity is bucket aggregates, not raw samples, and partial current buckets are excluded so re-import stays idempotent.
- google timeline/takeout-style segments: activity segments with mode, start/end, distance, and place visits. accepted shapes: takeout semantic-location-history json (`activitySegment` / `placeVisit`), modern device `Timeline.json`, a takeout zip containing either, and the project's own segment json. coordinates and raw paths are never stored; only segment mode/time/distance/place label and minimal non-coordinate metadata persist.
- takeout delivery is owner-generated (drive zip, scheduled export if google offers it) or device-exported `Timeline.json`; ingest checks for new exports and imports idempotently. no google credential is held.
- imports are idempotent: re-importing the same file changes nothing. every record keeps its source and import batch.

### store

- per-service sqlite, typed tables, wal. no kv shim.
- raw imported records are preserved as imported; derived legs/journeys are rebuildable from raw at any time.
- the public repo and any public preview contain synthetic demo data only. real health/location data never enters git, a public preview, screenshots, or logs. the private instance has its own database outside the staged app directory and outside git, mode-restricted, demo mode off.

### private instance and auth

- one authenticated private host serves the owner's real store. the public preview remains a separate synthetic instance with import refused.
- auth is the casu shape: passcode bootstrap/fallback (sha256 hash in env, rate-limited), passkey enrollment only from a session, discoverable passkey login, per-host rp equal to the private host, resident key required, transports internal+hybrid, rp name = host, user name/display name `oz@<host>`, user handle `sha256('oz:'+rp)[:16]`, challenge bound to purpose and rp, counter regression refused.
- session cookie is hmac-signed, 24h, httponly, samesite=strict, secure on https. logout clears it. auth fails closed when unconfigured; a corrupt credential store fails closed rather than resetting.
- unauthenticated surface is the login page, minimal health (no counts), deploy token, and static assets the login page needs. panes, api, export, and import require a session; private data is absent unauthenticated, not hidden. html redirects to login, api answers 401.
- secrets live in driver-assembled env files mode 600, never in git, chat, or logs. credential store holds public keys only, mode 600, beside the private database.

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
- granular reporting: hourly health buckets are the finest synced grain; each day drills down to hours and every leg; patterns aggregate by hour. daily-only reporting is not sufficient.
- lowercase display typography; theme/palette/font selection per site convention, persisted, applied immediately.
- nothing depicted by color alone: mode, conflict, and estimate states carry shape/label encodings alongside color.
- finished surfaces carry no process narration: no placeholder, pending, or not-wired naming. a feature is wired or absent.
- drag-and-drop upload; autocomplete never off on form inputs.

### template obligations

- repo layout, docs skeleton, deploy shape, and free/paid line are the template instance 2 copies without re-deciding.
- static fallback: same renderer and data shape, standalone, stamped, verified, not deployed.
- embed/og identity declared at scaffold and verified on the preview surface.
- preview-first deploy through the driver; the private instance deploys through the driver service channel with token observed live; public canonical flip is a separate decision.
- laziness default: the private instance is socket-activated with idle exit; no unjustified always-on process.

## later slice: coarse live location transitions

approved in principle, not built in the private retrospective slice:

- coarse state only: home / not-home / known-place. transitions between
  those states are the record; there is no trail, no coordinate stream,
  and no stored path.
- current state plus a transition log the owner controls (view, export,
  delete). nothing finer is retained, and nothing leaves the private
  instance.
- known places are owner-named labels; the mechanism that detects a
  transition never persists where the owner was between places.

## open calls

- managed free-tier history limit (natural lever; decided with the managed slice).
- journey gap threshold tuning against real timeline segments once an export lands; synthetic data does not tune thresholds.
- phone-width visual proof on the owner's device for the private surface.

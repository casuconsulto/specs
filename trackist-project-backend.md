# trackist project backend

status: ratified, 2026-12-23. build authorized; preview-first, canonical flip is oz's call.

provenance: [provenance/trackist-project-backend.provenance.md](provenance/trackist-project-backend.provenance.md)

## idea in one paragraph

trackist user projects live server-side under permanent unguessable `p-<id>` ids, openable in editor and player by link. an agent can create a project from pattern json (a song from a description) and propose pattern changes as new versions; oz accepts or rejects proposals — agent writes never overwrite the accepted grid.

## shape

- small stdlib service, sqlite (wal) on the box outside deploy dist.
- project = metadata + current accepted song json + version history. song json is opaque-but-bounded (title, bpm, tracks, patterns, sequence); unknown fields round-trip.
- proposal = versioned pattern/song payload against a project, status pending|accepted|rejected, with rationale + author. accept applies payload as new current version; reject leaves current untouched. every accept is a new version row, never an in-place overwrite.
- links: editor `https://trackist.casuconsulto.click/p-<id>`, player `.../player/p-<id>` (frontend load is a named slice gap until wired); api read by id is the interim truth.

## contract

- auth: public read by unguessable id (128-bit); writes require oz passcode session cookie (SameSite=Lax) or agent bearer token; accept/reject oz-session only, never agent token, no mcp accept tool.
- api: `POST /api/projects`, `GET /api/projects/<p-id>`, `GET /api/projects` (authed list), `POST /api/projects/<p-id>/proposals`, `GET .../proposals`, `POST .../proposals/<n>/accept|reject` (oz only), `GET /healthz`.
- caps: song json <= 512kb, <= 200 projects, <= 50 pending proposals/project, write rate limit per token/ip; fails closed 503 when auth unconfigured.
- mcp: `trackist_project_create`, `trackist_pattern_propose` lands a real proposal when given a project id; no accept tool.
- born visible: casu verb stub `casu trackist projects|doctor` + registry entry; infra viewer via existing host-audit/registry surfaces.

## open calls

- canonical host/flip and frontend p-<id> load: oz call after preview proof.
- public-vs-private default for agent-created projects (v1: unguessable-id read).
- sample audio storage: out of v1 (json only, render stays browser).

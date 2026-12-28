# trackist project backend

provenance: `spec-provenance/trackist-project-backend-provenance.md`.

status: ratified, 2026-12-23. build authorized; preview-first, canonical flip is oz's call. amended 2026-12-23 (oz ruling): trackist-projects is part of trackist, not its own canonical subdomain.

provenance: [provenance/trackist-project-backend.provenance.md](provenance/trackist-project-backend.provenance.md)

## idea in one paragraph

trackist user projects live server-side under permanent unguessable `p-<id>` ids, openable in editor and player by link. an agent can create a project from pattern json (a song from a description) and propose pattern changes as new versions; oz accepts or rejects proposals — agent writes never overwrite the accepted grid.

## shape

- small stdlib service, sqlite (wal) on the box outside deploy dist.
- project = metadata + current accepted song json + version history. song json is opaque-but-bounded (title, bpm, tracks, patterns, sequence); unknown fields round-trip.
- proposal = versioned pattern/song payload against a project, status pending|accepted|rejected, with rationale + author. accept applies payload as new current version; reject leaves current untouched. every accept is a new version row, never an in-place overwrite.
- links: editor `https://trackist.casuconsulto.click/p-<id>`, player `.../player/p-<id>`, frontend loads the accepted grid same-origin.
- host: no `trackist-projects.casuconsulto.click` canonical (or preview) subdomain. public api lives under the trackist host: `trackist.casuconsulto.click/api/projects/*` canonical, `trackist.preview.casuconsulto.click/api/projects/*` preview (preview-server proxies to the backend service; `/api/session` + `/login` ride along for the proposals ui). frontend uses a same-origin relative base; casu verb + casu-mcp default to the preview host until the flip. `trackist-projects.dev.casuconsulto.click` stays the dev backend / direct host only. canonical caddy routing is staged in the trackist registry service snippet, un-deployed; the flip (service deploy + canonical frontend bundle together) is oz's call.

## contract

- auth: public read by unguessable id (128-bit); writes require oz passcode session cookie (SameSite=Lax) or agent bearer token; accept/reject oz-session only, never agent token, no mcp accept tool.
- api: `POST /api/projects`, `GET /api/projects/<p-id>`, `GET /api/projects` (authed list), `POST /api/projects/<p-id>/proposals`, `GET .../proposals`, `POST .../proposals/<n>/accept|reject` (oz only), `GET /healthz`.
- caps: song json <= 512kb, <= 200 projects, <= 50 pending proposals/project, write rate limit per token/ip; fails closed 503 when auth unconfigured.
- mcp: `trackist_project_create`, `trackist_pattern_propose` lands a real proposal when given a project id; no accept tool.
- born visible: casu verb stub `casu trackist projects|doctor` + registry entry; infra viewer via existing host-audit/registry surfaces.

## open calls

- canonical routing flip (staged registry caddy handle + canonical frontend bundle): oz call after preview proof.
- public-vs-private default for agent-created projects (v1: unguessable-id read).
- sample audio storage: out of v1 (json only, render stays browser).

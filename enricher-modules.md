# enricher modules — content injection into existing routes

status: built + live 2026-12-28 (oz gogogo). contract in
deploy-budget router/modules.mjs, admin + store modules,
paste first tenant, themes catalogue enricher, infra mounts.
provenance: spec-provenance/enricher-modules-provenance.md

## idea

a project type: a module whose job is injecting files or file
structures into existing routes, enriching them, rather than
owning a route itself. themes is the obvious instance: it does
not own a surface, it supplies the theme catalogue other
surfaces consume. in the one-process bun estate this is cheap:
enumeration already discovers modules, ctx already carries
injected roots, dispatch already knows every route.

## shape

manifest declares, in addition to normal module fields:

- enriches: target hosts/paths/route patterns, or named
  injection points (catalogue, sidebar section, infra row,
  og/embed identity, help overlay, static overlay, headers).
- content: root dir per env, injected via ctx; handler
  resolves absolute paths under it, never cwd-relative,
  never chdir.
- precedence: order among enrichers on the same point;
  later wins, conflicts named in doctor, never silent.
- fallback: target route serves unenriched when enricher
  absent/evicted/erroring — enrichment is additive, a broken
  enricher degrades the route, never breaks it.
- isolation/pin: same declarations as any module; an enricher
  may pin while its content is actively served.

host contract: injection points are declared by the route
owner (or estate core for sidebar/infra/og), enrichers fill
them. enumeration builds point -> enrichers dispatch table;
doctor reports unfilled points, conflicting enrichers, and
enrichers targeting points that do not exist.

## candidate instances

- themes catalogue (first, exists).
- og/embed identity per subdomain: enricher supplies 1200x630
  + title/description into core og injection point; deploy
  gate already wants this declared — enricher is the shape.
- sidebar/infra sections: module enriches hub chrome with its
  own section instead of hub hand-wiring it.
- help/docs overlay per property: enricher injects help
  content into a standard help route.
- pet assets/behaviors: enricher supplies sprite/behavior
  packs to pet surfaces desktop+web.
- static overlay: files shadowing/extending a route's static
  tree (favicon sets, well-known files, robots).
- /admin injection point (oz, 2026-12-28, refined same night):
  /admin is a generic admin interface core renders per
  property, populated with data from the property itself via
  a vendored extension — the module vendors an admin extension
  declaring its sections, views, and actions (same vendored-
  extension seam as tri-surface specialized tiers); core
  supplies chrome, auth, audit. one standard view ships with
  core: /admin/store, an sqlite explorer in line with
  phpmyadmin — browse tables/rows/schema for modules with a
  database, schema discovered live (sqlite_master + pragma
  table_info) so it cannot drift and declaration never gates
  which tables are exposed (oz, 2026-12-30); declaration is
  only the writable opt-in overlay: read-only vs writable
  per table, nothing hidden — authenticated admin sees all
  tables, all columns, all rows as stored, hashes/ciphertext
  as stored values, no decrypt machinery (oz, 2026-12-30).
  auth oz-session tier today; direction (oz, 2026-12-30,
  separate design discussion, not built): standard session
  token from a unified ec2 auth system, login once
  everywhere, multi-user-ready acl/permissions/scopes,
  oz = admin/everything.
  every mutation audited. specialized admin needs live in the
  vendored extension, never in core. every property exposes
  an admin surface this way, accessed in-property at /admin —
  and the same declaration wires into infra: admin sidebar
  menu enumerates properties from manifests, select one and
  its admin interface opens inside infra (same rendered
  surface, infra chrome around it, /admin/store included).
  one declaration, two mount points: property-local and
  infra-aggregated. the datastore admin is additionally its
  own infra sidebar item: sql browser on a per-property basis,
  select property, same /admin/store surface mounted inside
  infra — not a second implementation, the same view at its
  second mount point. /admin and /admin/store are each their
  own module (oz, 2026-12-28), not one handling both: admin
  module renders generic admin from vendored extensions,
  store module renders the sqlite explorer from schema
  discovered live (sqlite_master + pragma table_info;
  phpmyadmin prior art, oz 2026-12-30) — declared
  store.tables is only the writable opt-in overlay, never
  the source of tables and never hides rows/columns from an
  authenticated admin; separate manifests,
  separate caps/isolation,
  independently evictable, shared chrome/auth/audit from core.

## open

- content versioning/cache invalidation when injected files
  change under a resident module.
- scaffold type for new enrichers (flag exists; scaffold owed).
- more tenants: store/admin declarations beyond paste,
  og/sidebar/help enrichers.

## as built (2026-12-28)

- core injection points: catalogue, sidebar, infra, og, help,
  static-overlay, headers, admin, admin/store; route owners
  declare more via injection_points[]. enriches[] precedence
  later-wins; host enrich() fallback: broken enricher logged
  + skipped, route serves unenriched.
- doctor estate-enricher: nonexistent point, precedence
  conflict, required point unfilled.
- admin module /admin + store module /admin/store, separate
  manifests/caps, oz-session auth, audit jsonl; store
  discovers schema live, all rows/columns visible to authed
  admin as stored (2026-12-30). mounts: property-local (paste host) and
  aggregated api face /host-router/admin?property= (infra host
  is panel-direct via caddy, not router — iframe target is
  the api face). one canonical host owns the auth flow: the
  api face mount holds callback, pending cookie, and session
  cookie; property-local /admin entry redirects to the mount
  preserving property, and chrome links preserve mount +
  property (2026-12-31; an infra-host callback 404ed on the
  panel and its host-only cookie never reached the mount).
  infra sidebar admin + datastore sections
  enumerate properties from declarations.

## generic enrollment (oz 2026-12-31)

every host-router module is wired into admin + datastore with
no per-property declaration: admin renders generic sections
(overview, operations, env-need names, datastore summary, data
files) from manifest + prod data_dir, vendored extension
sections append when declared. datastore discovers stores at
request time — declared store.db, env-var data paths, bounded
prod data_dir scan (sqlite by header, json/jsonl by ext);
discovered stores read-only, writable stays the declared
overlay on the declared db; json/jsonl content view capped,
secret-shaped filenames listed but withheld. infra selectors
list every module, declared labeled. properties outside the
host-router module set have no manifest/data_dir to enroll
from — named exception, not silently absent.

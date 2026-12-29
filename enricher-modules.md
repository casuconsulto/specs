# enricher modules — content injection into existing routes

status: draft, discussion 2026-12-28. not a build order.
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
  database, schema introspected live so it cannot drift.
  module declaration controls which tables exposed and
  read-only vs writable per table. auth oz-session tier,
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
  store module renders the sqlite explorer from declared
  tables; separate manifests, separate caps/isolation,
  independently evictable, shared chrome/auth/audit from core.

## open

- injection point registry: core-owned list vs route owners
  declaring points in their manifests (lean: route owners,
  core owns sidebar/infra/og).
- content versioning/cache invalidation when injected files
  change under a resident module.
- whether enricher is a manifest flag on normal modules or a
  distinct project scaffold type (lean: flag + scaffold).

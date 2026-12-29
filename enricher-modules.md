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
- /admin injection point (oz, 2026-12-28): injectable backend
  admin for modules with a database, phpmyadmin-shaped —
  explore tables visually, run operations derived from the
  module's own code. module populates admin options via
  declaration/annotation: which tables/models exposed, which
  declared operations appear as admin actions (with tiers),
  custom views/queries. core renders one admin surface per
  property from the declaration; module never hand-builds
  admin ui. auth oz-session tier, every mutation audited,
  read-only by default per table unless declared writable.
  derived-from-code is the point: schema introspected from
  the module's sqlite, operations from its manifest, so admin
  cannot drift from the module it administers.

## open

- injection point registry: core-owned list vs route owners
  declaring points in their manifests (lean: route owners,
  core owns sidebar/infra/og).
- content versioning/cache invalidation when injected files
  change under a resident module.
- whether enricher is a manifest flag on normal modules or a
  distinct project scaffold type (lean: flag + scaffold).

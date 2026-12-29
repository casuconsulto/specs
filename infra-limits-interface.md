# infra limits interface

status: formalized 2026-12-28 from infra seed 3. browse slice built same day; breaker thresholds/state + edit-route naming built 2026-12-28 (delegate-fetch 3/1800s/14400s, errors retention/rate, queue aging; every changeRoute edit-route: prefixed; breakerState probe-or-unreadable). provenance: `spec-provenance/infra-limits-interface-provenance.md`.

## rule

all limits documented with rationale, obviousness no exemption, browsable in infra. a limit is any bound the system enforces or nags on: caps, thresholds, ttls, queue bounds, size budgets, deadlines. registry is an index, not a second config store: entries mirror the owning system's value, doctor flags registry value != live value where the live value is readable.

## entry shape

`{id, owner, value, unit, rationale, source, configurable, changeRoute}`

- `id` stable slug, owner-prefixed where ambiguous.
- `owner` system that enforces it.
- `value`/`unit` the bound as declared.
- `rationale` why this number, one or two sentences; "obvious" is not a rationale.
- `source` where the live value lives (code constant, manifest, env, kb).
- `configurable` bool: a write seam exists in the owner today.
- `changeRoute` how a change lands (code edit + commit, settings save, oz ruling); browse slice never writes.

## surfaces (browse slice)

- `casu limits list [--owner X]` verb: table of entries, live value + drift marker where readable.
- panel `limits` section via dispatch registry (seed 1): same entries, grouped by owner, search/filter, no edit controls.
- doctor: `limit-drift` flag per entry whose readable live value differs from registry value; unreadable live values named as such, never assumed equal.

## later slices

edit paths for configurable subset through owning system's write path, change audit + approval for prod-affecting limits, circuit-breaker thresholds + per-lane state in doctor, queue bounds as first configurable instance.

## open

registry generates code constants vs mirrors them (browse slice mirrors); which code constants earn config seams; breaker lane inventory.

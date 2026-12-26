# canonical travel — one computed answer, every surface renders it

status: spec formalized 2026-12-26; build order 2 of 5 in the
friction-systems set (proposed order item 3). implementation
lane: infrastructure + ci (dashboard property routes there).

provenance: [provenance/canonical-travel.provenance.md](provenance/canonical-travel.provenance.md)

related: dashboard travel destination registry (existing,
`taskitus/dashboard/tools/build-travel-config.js`,
`api/dashboard/_travel-live.js`).

## problem, from the user of the answer

on 2026-12-26 three surfaces gave three different bus plans for
the same trip to 4110 Guadalupe: leave 15:38 via 310→route 1
(dashboard live), leave 16:57 via 7→route 1 (dash space snapshot),
leave 16:08 via 310→801 (dashboard after the destination was
switched to the rapid). each generator was internally consistent;
the estate had no single answer, so the person walking to the
stop had to reconcile his own tools before boarding. any surface
that computes its own travel answer will eventually disagree with
the others, and the disagreement surfaces at the worst moment.

## design

travel computation happens in exactly one place; surfaces render.

- **one endpoint**: the dashboard api's travel computation
  (`_travel-live.js` lineage) is the canonical generator. it owns
  destination registry, route chains, walk legs, and schedule
  math. no other surface contains route logic.
- **answer shape**: `{destination_id, generated_at, chains:
  [{legs: [{mode, route, depart, arrive, from, to}], arrive_at,
  slack_min}], chosen: <chain index>, source}`. every leg carries
  depart and scheduled arrival, transfers included. `generated_at`
  is always rendered next to the answer, in local time.
- **surfaces render, never compute**: dashboard live view, dash
  space snapshot, and tacitus's chat answers all read the same
  endpoint (or its stamped snapshot when offline). a snapshot
  older than its stated freshness window renders as stale-labeled,
  never as current.
- **destination registry is data, edited once**: destinations,
  preferred chains, and walk overrides (e.g. the 4110 Guadalupe
  walkDestMin override, because geocoding returns a campus
  centroid) live in the registry the endpoint reads. changing a
  preferred chain is one edit; every surface follows.
- **alternatives are chains, not generators**: "any other routes"
  is answered from the same computation's chain list, ranked by
  arrival then slack. a chain a surface invents on its own is a
  bug by definition.
- **return leg included**: every answer carries the return chain
  for the event's end time when known, same shape.

## slices

1. freeze the endpoint contract above; dashboard live view reads
   only it (remove any duplicate computation in view code);
   contract tests pin the shape.
2. dash space snapshot consumes the endpoint (stamped snapshot,
   stale labeling past freshness window); delete the space's own
   travel generation.
3. tacitus chat path: travel questions read the endpoint first;
   map/transit tools are fallback only when the endpoint has no
   destination, and the answer says so.
4. destination registry editing surface (small): list/add/edit
   destinations + preferred chain, so new recurring trips are
   data entry, not code.

## acceptance tests

- same destination queried via dashboard, dash snapshot, and api
  directly: identical chosen chain and times, identical
  `generated_at` within the freshness window.
- snapshot past freshness window renders stale-labeled with its
  generated-at; never presented as current.
- editing a destination's preferred chain in the registry changes
  all three surfaces with no code change (test with a fixture
  destination).
- answer for an event destination includes return chain when end
  time is known; omits it cleanly when not.
- no route/chain literals remain in surface code (grep test over
  view/space sources for route numbers in travel context).

## reuses

existing `_travel-live.js` computation and travel-config builder,
destination registry added 2026-12-26, dashboard auth/gate
unchanged. preview-first; canonical flip remains oz's call.

## open questions

- open: freshness window length (proposed 30 min for same-day
  trips, stale label after). infrastructure lane may tune with
  schedule-change cadence data.
- open: live vehicle positions in chains, or schedule-only?
  default schedule-only; live data is a later slice if missed-bus
  incidents justify it.

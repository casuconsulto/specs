# canonical travel — one computed answer, every surface renders it

provenance: `spec-provenance/canonical-travel-provenance.md`.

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
  is answered from the same computation's chain list. a chain a
  surface invents on its own is a bug by definition.
- **all feasible routes, ranked**: the endpoint returns every
  realistic chain between the endpoints, not only a preferred
  one. enumeration is a bounded graph search over routes, stops,
  walk legs, and transfers within a departure window; a chain is
  feasible when it arrives by the deadline plus a stated grace
  window (or, with no deadline, within a stated horizon), walk
  legs stay under a stated maximum, transfers stay under a
  stated maximum, and each transfer buffer meets a minimum
  scaled by the connecting route's headway. infeasible chains
  are excluded, never ranked low and shown anyway.
- **ranking is transparent and tunable**: chains are first
  reduced to the Pareto frontier (a chain dominated on arrival,
  duration, transfers, and walk by another chain is dropped,
  with the dominator named in debug output), then scored.
  score components, each exposed per chain so the ranking can
  be inspected and reweighted without code archaeology:
  arrival slack against the deadline (asymmetric: late is
  penalized far more than early; early arrival itself is
  near-neutral to mildly positive and never a heavily weighted
  criterion in either direction — a long exposed wait en route
  is what gets penalized, under longest-wait, not earliness at
  the destination), total duration,
  transfer count, total walk distance, longest single wait,
  missed-connection recovery (headway of the connecting route:
  a 10-minute-headway transfer is cheaper than a
  30-minute-headway one at equal buffer), and registry
  preference/familiarity as a small tiebreaker only.
  `chosen` is the top-ranked chain; the full ranked list with
  component scores is the answer, so "why this one" and "what
  else" are both answerable from the same payload. default
  weights are data in the registry, not constants in code.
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
5. next-event travel page: one openable endpoint/page that
   shows, for the next calendar event with a known destination,
   the ranked list of travel plans (all feasible chains with
   legs, depart/arrive per leg, generated-at, chosen marked),
   plus the return plans when the event end is known. no
   destination picking, no parameters required for the common
   case — open it, read the plans. same payload as the api;
   the page is a renderer, not a second computation.
   surface shape: the dashboard is that page; travel for the
   next event sits near the top. tapping/clicking an event
   entry/row itself (in the events list, including the side
   list) pops out a window/pane with full directions for the
   chosen chain, and the other feasible chains are present in
   that pop-out, collapsed/hidden by default but viewable —
   alternatives one tap away, not cluttering the main surface
   and not requiring a chat question to surface.
6. feasible-route enumeration + ranking: bounded graph search,
   feasibility filters, Pareto reduction, exposed score
   components, weights as registry data. surfaces render the
   ranked list; chosen remains the top rank. fixture: the
   4110 Guadalupe trip must return at least 310→801,
   7→801 via Vic Mathias, and 7→Duval walk, ranked with
   reasons, from the same payload.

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
- fixture trip returns all feasible chains (310→801, 7→801 via
  Vic Mathias, 7→Duval walk for 4110 Guadalupe), each with
  component scores; no dominated chain in the list; changing a
  weight in registry data re-ranks with no code change.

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

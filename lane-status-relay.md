# lane status + relay queue — shared state for side chats

provenance: `spec-provenance/lane-status-relay-provenance.md`.

status: spec formalized 2026-12-26; build order 4 of 5 in the
friction-systems set (proposed order item 4, biggest leverage).
implementation lane: casu (registry/front gate) with main chat as
first consumer.

provenance: [provenance/lane-status-relay.provenance.md](provenance/lane-status-relay.provenance.md)

related: [la-logia.md](la-logia.md) (same supervisor instinct on
the laptop: one sink, cursor polling, toast-only data is a bug),
[casu-deck-supervisor.md](casu-deck-supervisor.md),
side-chat routing table (`~/workspace/side-chats/routing.md`).

## problem, from the user of the lanes

side chats share no state, so the main-chat agent is the shared
state: it carries messages between rooms in the same house,
remembers which lane owns what, and answers "what is pending"
by interviewing every lane — the 2026-12-26 pending census asked
80 lanes individually and waited for 80 replies. relayed feedback
has no receipt until the destination happens to respond, which is
how five casu-deck feedback items sat unrelayed for ~90 minutes
on 2025-12-25 while being "confirmed" in main chat. state that
lives only in one agent's context dies with compaction and
cannot be queried.

## design

lanes publish small status briefs to casu; relay is a queue with
receipts. main chat reads state instead of being state.

- **lane status brief**: per official chat, a machine-readable
  record in casu: `{lane_id, property_ids, current_work,
  blocked_on: [{who, what}], pending_oz: [...], last_touched,
  updated_by}`. updated by the lane as it works (start, block,
  finish), not on a schedule. stale briefs render stale-labeled
  with their age; a lane that never updates reads as unknown,
  never as idle.
- **census is a query**: "what is pending" reads briefs, ranks by
  blocked-on-oz first, and names lanes whose briefs are stale as
  coverage gaps. interviewing lanes becomes the fallback for
  stale briefs only.
- **relay queue**: a relayed batch is a record
  `{id, from, to_lane, items, created_at, state}` with states
  queued → delivered → acknowledged → done. delivery is the
  chat.send_message receipt; acknowledgment is the destination
  lane marking it (or its next status brief referencing the id).
  main chat may claim "relayed" only at delivered, and "handled"
  only at acknowledged. unacknowledged relays older than a
  threshold surface in the census query.
- **routing table is data**: lane ↔ property mapping moves from
  the markdown routing file into the casu registry the briefs key
  on; the markdown becomes a rendered view. one official chat per
  property stays the rule; this spec only gives it a queryable
  home.
- **briefs are small and honest**: current_work is one line,
  blocked_on names a who, pending_oz items are decisions only oz
  can make. no narrative, no status theater. a brief that takes
  effort to write will not be written; the write path is one
  command / one tool call.
- **privacy boundary unchanged**: briefs carry work state only.
  pinned chats (cad/pems, lifelog, dashboard) and the peer chat
  are excluded from briefs and census by construction.

## slices

1. brief schema + casu storage + write/read commands; seed briefs
   for the active lanes from the 2026-12-26 census file (dated,
   labeled as seed, stale from birth until lanes touch them).
2. census query over briefs + stale-lane coverage report; main
   chat uses it for "what's pending" instead of interviewing.
3. relay queue records + states; main-chat relay path writes a
   record before sending and updates it on receipt.
4. lane-side habit: seed instructions for official chats gain
   "update your brief on start/block/finish"; doctor flags lanes
   with briefs stale > 7 days that have had chat activity.

## acceptance tests

- census query returns ranked pending items from briefs with no
  lane interviews; stale briefs named as gaps with ages.
- relay batch: record exists before send, state delivered on
  receipt, unacknowledged past threshold appears in census.
- brief write is one call and round-trips; malformed brief
  (missing blocked_on who, narrative-length current_work) is
  rejected with the field named.
- pinned/peer chats absent from brief store and census output
  (test asserts exclusion list).
- routing markdown rendered from registry matches lane set;
  adding a lane in registry appears in render without hand edits.

## reuses

casu registry + front gate, routing table content, census file
as seed data, la.logia cursor-polling pattern for consumers that
want changes since a point.

## open questions

- open: who updates briefs for lanes that only wake on relay —
  the relay record itself touching last_touched may suffice.
  default: relay delivery updates last_touched, brief content
  still lane-owned.
- open: brief storage as casu module vs. plain registry tables.
  default: registry tables first; module only if tool surface
  demand appears (born-visible rule: stub verb namespace either
  way).

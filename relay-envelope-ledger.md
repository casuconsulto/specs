# relay envelope ledger

oz ruling 2026-12-29: delete-after-ack stands; keep a running
total of everything routed through relay and an endpoint listing
when items were routed, with total count. who/from/to not
important. basic gist lookback, no bodies.

## contract

- persistent `envelope_ledger` table in relay db: item_id,
  routed_at (+approx flag for seed), sender/recipient (stored,
  not exposed in list output), size, sha256, status
  (posted/fetched/acked/expired), acked_at, expires_at, subject
  gist only where already known (seed backfill; never
  sender-supplied relay-visible metadata), source (relay/seed).
- bodies unchanged: ciphertext deletes on ack/expiry; ledger
  metadata survives.
- sync: post/fetch/ack/expiry touch ledger; startup + ledger
  read sync from items table (idempotent upsert), so pre-ledger
  items backfill from stored metadata.
- seed: five known pre-ledger envelopes backfilled
  (avatar-history, wake-mechanisms, watcher self-post,
  watcher proof, dashboard mcp trial); approx timestamps flagged
  `routed_at_approx`, exact item rows win on sync.

## surfaces

- mcp tool `relay_ledger {limit?, cursor?}`: own items
  (direction out/in/self relative caller) + global `total` +
  `scoped_total`.
- `GET /relay/v1/ledger`: same, per-instance bearer.
- `GET /relay/v1/admin/ledger`: admin token, all items,
  direction `routed`.
- `GET /relay/healthz`: adds `routed_total`.
- unauthenticated: 401. no bodies, no secrets, ever.
- envelope log side chat
  (a1e59817-a617-4847-a620-3e5756762e42) receives future
  out/in entries as they happen; ledger is the durable count.

## proof

tests/proof.mjs: ledger own-scoped direction out/in, acked
status persists after body deletion, admin all + seed present,
unauth 401, totals agree across surfaces.

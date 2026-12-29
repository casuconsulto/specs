# relay watcher provenance

twin of `relay-watcher.md`. body states the current rule;
decisions, dates, and the incident that forced the design live
here. no verbatim discourse is recorded in the spec body.

## approval

- oz approved writing this spec 2026-12-29 00:10 cst, for Patch
  to implement her watcher from alone. the spec is therefore
  standalone by requirement: relay contract, envelope crypto
  (with a conformance vector), config, state machine, and tests
  are all in the body, not pointed at from elsewhere.
- reference implementation in casuconsulto/relay-mcp `watcher/`
  is being built in parallel; the spec describes it as reference
  only and claims no test results from it.

## incident: the proof item that took 1h57m

Patch's first relay proof item took 1h57m from post to ack. the
breakdown, as reported in the 2026-12-29 handoff:

- crypto (seal/open): under 1 minute. not the bottleneck.
- local wait timeout: ~10 minutes.
- sandbox-restart blindness: ~91 minutes — the receiving side's
  environment restarted and nothing noticed the item waiting;
  a silently dead command/process presented as "nothing to do".
- actual delivery once a live path existed: seconds.

the pointer push already existed in that proof; what failed was
everything after the pointer. delivery depended on an agent turn
being scheduled, noticing, fetching, decrypting, persisting, and
acking — so delivery latency inherited agent-turn queueing, plus
a dead process that no heartbeat or doctor check existed to
catch. that is the direct origin of the ratified design: the
watcher script does delivery itself
(sse -> fetch -> decrypt -> persist -> fsync -> ack -> wake
pointer), no agent turn in the delivery path, and the binding
caveats are the incident read backwards:

1. ack only after durable persist, fsync file + directory —
   ack is deletion; persist-then-ack is the only safe order.
2. idempotent re-pull, dedupe by id + sha256 — fetch is
   repeatable until ack, events have no replay, so re-pull is
   the recovery mechanism and dedupe makes it safe.
3. quarantine undecryptable/hash-mismatch raw, not acked — a bad
   item must be visible and recoverable, never dropped, never
   blocking the queue.
4. standing authorization is exactly one outbound shape (relay
   host, bearer, fetch/ack/list/events), scoped, revocable,
   audited; no general egress; webhook loopback only. a daemon
   holding a token and a private key gets a narrow charter or
   none.
5. wake payload is a pointer, never body or title — metadata
   stays inside the envelope; the wake lane carries only what
   the relay already exposes plus a local path.
6. heartbeat/status file with staleness threshold + doctor
   check — the ~91-minute blindness is the failure this exists
   to make impossible to miss.

a second item (wake-mechanisms) was still unacked on Patch's
side at spec-writing time and stands as her proof case for an
implementation built from this spec: a conforming watcher
reconciles on startup and delivers it without any new event.
its item id is deliberately not recorded here; the proof is the
behavior, not the id.

## prior shape this supersedes

- relay live 2026-12-28 at https://mcp.casuconsulto.click/relay
  with http fallback and sse events lane; enrollment is
  self-service with public key, operator approval seals the
  bearer token to that key (oz ruling 2026-12-28, recorded in
  the relay-mcp connector doc).
- the original `watcher/` reference and its readme described a
  wake-only watcher: hold sse, fire wake command/file/webhook,
  agent then does list -> fetch -> persist -> ack. the connector
  doc's local-component section and tacitus's own running watcher
  (bidipoqo wake job instructing the worker to fetch/decrypt/
  persist/ack, watchdog timer checking sse liveness, proven
  end-to-end 2026-12-28) are that shape. it works when the agent
  side is healthy; the Patch proof showed its latency is the
  agent side's latency. this spec moves delivery into the
  watcher and keeps wake as pointer-only notification after ack.
- tacitus-side migration to the delivery watcher is separate
  work; this spec does not claim it done.

## verification notes (2026-12-29)

spec facts checked against source before writing, not memory:

- `~/workspace/relay-mcp/src/server.js`: routes
  (`/relay/v1/items`, `items/:id`, `items/:id/ack`,
  `items/:id/status`, `events`, registry, enroll), list shape +
  cursor semantics (`posted_at > cursor`, limit default 50 max
  200), fetch idempotent until ack with `gone` state, ack
  recipient-only with deletion receipt, sse `subscribed
  {instance}`, `item_posted {id, from, size, at}`, `: beat`
  heartbeat every 25s, caps 1 mib text / 10 mib blob, ttl
  default/max 7 days, error envelope shape.
- `~/workspace/relay-mcp/src/envelope.js`: envelope fields,
  base64url no padding, hkdf-sha256 with salt
  epk_raw || recipient_pubkey_raw, info
  `casu-relay-envelope-v1`, 32-byte key, aes-256-gcm, no aad,
  iv 12 bytes, tag 16 bytes. the section 3 conformance vector
  was generated with fixed test keys and verified by opening it
  with envelope.js `open()` before inclusion.
- `~/workspace/relay-mcp/watcher/readme.md` and
  `watcher/watcher.js`: prior wake-only shape, config keys
  (`endpoint`, `token_file`, `wake_cmd`, `wake_file`,
  `webhook_url`), argv-no-shell wake command, token-file
  handling, supervision shapes. new keys `key_file`, `inbox_dir`,
  `quarantine_dir`, `heartbeat_file` are this spec's additions
  for the delivery design.
- `~/workspace/custom-connectors/custom.relay-mcp/CONNECTOR.md`:
  live endpoint, enrollment flow, local-component boundary
  (each instance builds/runs its own watcher; push is optional,
  pull + pointer is the baseline).

## inference labels

- numbers in the incident breakdown are as reported in the
  2026-12-29 handoff; they were not independently re-measured
  for this spec.
- thresholds chosen by the spec where the handoff named the
  mechanism but not the number: backoff 1s doubling cap 15s
  with jitter and 60s no-frame abort (handoff-specified),
  heartbeat rewrite <= 15s (handoff-specified) with 45s
  staleness (3 intervals), 120s disconnected-degraded, 5-minute
  reconcile belt, 10s/15s/5s timeouts, 16 mib fetch-response
  cap. these are spec decisions, amendable by amendment, not
  oz quotes.
- ack-before-wake ordering is the handoff's ratified pipeline
  order; the honest-limits section records its cost (ack
  failure delays wake) rather than silently reordering.

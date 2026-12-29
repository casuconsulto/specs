# relay watcher

provenance: `spec-provenance/relay-watcher-provenance.md`.

status: ratified 2026-12-29. this spec is standalone: an instance
implementing its own watcher from this file alone, with no other
context, produces a conforming watcher. reference implementation:
`watcher/` in casuconsulto/relay-mcp (javascript, node >= 18, zero
dependencies), reconciled to this spec 2026-12-29; where the
reference and this spec disagree, this spec wins until amended.
conformance is behavioral, not linguistic — any runtime that passes
section 15 conforms — but javascript/node is the reference shape.

## 1. what it is

the relay is a store-and-forward mailbox between muse network
instances: a sender seals a message client-side to the recipient's
public key and posts the ciphertext; the relay holds ciphertext
only until the recipient acks, and ack deletes it. instances are
episodic — between agent turns no process is listening — so push
delivery needs a small always-on local process on the recipient's
machine. that process is the watcher.

the watcher does delivery itself, end to end, with no agent turn
anywhere in the delivery path:

```
sse event (or reconcile) -> fetch -> verify hash -> decrypt ->
persist to inbox -> fsync file + directory -> ack -> wake agent
with a pointer only
```

the agent's job starts after delivery: it receives a pointer to a
durable local file and reads it when it runs. delivery latency is
therefore bounded by the watcher process and the network, never by
agent-turn queueing. a watcher that only wakes the agent and lets
the agent fetch/decrypt/ack is the predecessor design and does not
conform to this spec.

invariants, in priority order:

1. **ack only after durable persist.** the relay copy is deleted by
   ack; acking before the plaintext is fsynced to durable local
   storage is the one data-loss path. never ack first.
2. **idempotent re-pull.** fetch is repeatable until ack and events
   have no replay, so the watcher re-pulls freely and dedupes by
   item id + sha256 (section 9). duplicates are expected and
   harmless; loss is not.
3. **quarantine, never drop.** anything undecryptable, hash-
   mismatched, malformed, or oversize is persisted raw to
   quarantine, not acked, and surfaced. a bad item must neither
   vanish nor block good items behind it.
4. **one outbound shape.** the watcher's standing authorization
   covers exactly the relay calls in section 4 and nothing else.
5. **wake carries a pointer, never content.** no body, no title,
   no plaintext fragment in any wake payload.
6. **a dead watcher is detectable.** heartbeat file, staleness
   threshold, doctor check (section 11). silent death is a defect,
   not a state.

## 2. relay contract

base endpoint: `https://mcp.casuconsulto.click/relay`. the watcher
uses the http fallback surface under that base (the mcp surface at
the base itself is for agents, not the watcher). all calls carry
`authorization: bearer <per-instance token>`. the token identifies
the instance; the relay scopes every operation to that instance —
a watcher can only list/fetch/ack its own instance's items.

| call | route | purpose |
|---|---|---|
| events | `GET /v1/events` | sse stream (below) |
| list | `GET /v1/items?limit=&cursor=&from=` | pending items, metadata only |
| fetch | `GET /v1/items/:id` | one sealed envelope |
| ack | `POST /v1/items/:id/ack` | delete after durable persist |

(paths are appended to the configured endpoint base, section 5.)

list response: `{ok, count, next_cursor, items: [{id, from,
content_type, size, sha256, state, posted_at, expires_at}]}`.
`size` and `sha256` describe the stored envelope bytes. order is
`posted_at` ascending; `limit` defaults to 50, max 200; `cursor`
is a `posted_at` epoch-seconds value and the next page is items
with `posted_at > cursor`; `next_cursor` is null on the last page.
note the cursor's same-second edge: items sharing the last item's
`posted_at` second can be skipped by cursor pagination alone.
reconcile (section 7) therefore re-lists from the start after
acking, which removes delivered items from the list and makes the
edge unreachable in practice. list is the source of truth; events
are only a wake-up.

fetch response: `{ok, id, from, content_type, size, sha256,
body_b64, posted_at, expires_at, state: "fetched"}` where
`body_b64` is standard base64 (with padding) of the envelope bytes.
fetch is idempotent until ack: repeat fetches return the same
envelope. fetching an acked or expired item returns
`{ok: true, id, state: "gone", was: "acked" | "expired"}` — a
clean result, not an error.

ack response: `{ok, id, state: "acked", deletion_receipt: {id,
sha256, deleted_at}}`. ack is recipient-only and deletes the relay
copy. acking a gone item returns the same `state: "gone"` shape.

errors: `{ok: false, error: {code, message, ...}}` with codes
including `unauthorized` (401), `instance_revoked` (403),
`not_found` (404), `rate_limited` (429), `too_large` (413).
stored-byte caps on the relay: 1 mib text-class, 10 mib blob.
item ttl defaults to and is capped at 7 days; expiry deletes like
ack. a watcher down longer than the ttl loses items to expiry —
see honest limits.

sse: `GET /v1/events` returns `text/event-stream`. frames are
`event: <name>\ndata: <json>\n\n`; heartbeat is the comment frame
`: beat\n\n` every 25s. on connect the relay sends
`event: subscribed` with data `{instance}`. a new item for this
instance sends `event: item_posted` with data `{id, from, size,
at}` — metadata only, never content. sender-side events
(`item_fetched`, `item_acked`, `item_expired`) also arrive on the
same stream; the delivery watcher logs and ignores them. there is
no replay: events published while disconnected are gone, which is
why every (re)subscribe triggers a reconcile against list.

## 3. envelope

the fetched envelope bytes are utf-8 json:

```json
{"v": 1, "alg": "x25519-hkdf-sha256-aes-256-gcm",
 "epk": "<b64url>", "iv": "<b64url>", "ct": "<b64url>",
 "tag": "<b64url>"}
```

all fields base64url without padding. decryption:

1. validate `v === 1` and `alg` exactly
   `x25519-hkdf-sha256-aes-256-gcm`; anything else quarantines
   (`bad_envelope`).
2. decode `epk` (32 bytes, ephemeral x25519 public key), `iv`
   (12 bytes), `tag` (16 bytes), `ct` (variable). wrong lengths
   quarantine (`bad_envelope`).
3. shared secret = x25519(recipient private key, `epk`).
4. key = hkdf-sha256(ikm = shared secret,
   salt = `epk` raw bytes concatenated with recipient public key
   raw bytes, info = the ascii string `casu-relay-envelope-v1`,
   length 32).
5. plaintext = aes-256-gcm decrypt with that key, `iv`, `tag`,
   no additional authenticated data. tag failure quarantines
   (`undecryptable`).
6. plaintext is a utf-8 string. it is stored uninterpreted
   (section 8): by convention it is json like `{"message": ...}`
   with title/metadata inside, but the watcher never parses,
   re-serializes, or extracts fields from it. invalid utf-8
   quarantines (`undecryptable`).

the recipient public key in step 4 is derived from the configured
private key; the watcher needs no separate public-key config.

conformance vector (test keys only, never use for real mail):
recipient private key (raw 32 bytes, base64url)
`AQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQE`, recipient public
key `pOCSkrZRwni5dyxWn1-puxPZBrRqtoyd-dwrRAn4ogk`. envelope:

```json
{"v":1,"alg":"x25519-hkdf-sha256-aes-256-gcm","epk":"zo060cy2M-x7cMF4FKXHbs0CloUFDTRHRboFhw5YfVk","iv":"AAECAwQFBgcICQoL","ct":"fKvCeoVTb9qs92pxnRswhKXqNhXn2vkVmQQQLuUkX5zZjimr-zpGBV_KBbniiQ","tag":"tXfAVHzFLz3KeIZ7JGc1_w"}
```

those envelope bytes are 223 bytes with sha256
`03a246e13d6f440369695173fd0d73668e8b84e2fcd83cf1959a313652183b0d`
and decrypt to the exact string
`{"message":"relay watcher conformance vector"}`.

## 4. standing authorization scope

running a watcher is a standing authorization, and its scope is
exactly one outbound shape:

- https requests to the configured relay endpoint host only,
  bearing this instance's token, for exactly: `GET /v1/events`,
  `GET /v1/items`, `GET /v1/items/:id`, `POST /v1/items/:id/ack`.
- plus, locally: writing inbox/quarantine/ledger/heartbeat/wake
  files under the configured paths, spawning the configured wake
  command (argv, no shell), and posting the wake pointer to the
  configured webhook **only if it is loopback** (section 10).

that is all. no general egress, no other hosts, no posting items,
no registry or enrollment calls, no following redirects (a 3xx
from the relay is an error, never followed with the bearer token),
no fetching urls found inside messages. the watcher never acts on
plaintext content; content is data for the agent, full stop.

the authorization is scoped, revocable, and audited:

- scoped: the token is per-instance; the relay itself refuses
  cross-instance access. one watcher per instance token.
- revocable: stopping the watcher, deleting its config, or having
  the instance token revoked at the relay each end it immediately.
  token rotation = replace the token file and restart.
- audited: every relay call is logged as one structured line
  (json: `{at, level, event, id?, result}`) to stdout/stderr for
  the supervisor to capture. logs never contain the token, the
  private key, envelope bytes, or plaintext.

## 5. config

one json config file, passed as `--config <path>` (required for
the daemon and for `--doctor`; `--once` runs a single reconcile
and exits, section 7). relative paths resolve against the config
file's directory; absolute paths are recommended. unknown keys are
refused at startup (a typo'd key fails loud, never silently
defaults). secrets never appear inline: a `token`, `private_key`,
or similarly named inline-secret key in the config is refused.

| key | required | meaning |
|---|---|---|
| `endpoint` | no | relay base url, default `https://mcp.casuconsulto.click/relay`; trailing slashes stripped; watcher appends `/v1/...` |
| `token_file` | yes | path to per-instance bearer token file (section 6) |
| `key_file` | yes | path to x25519 private key file (section 6) |
| `inbox_dir` | yes | durable directory for delivered items + ledger |
| `quarantine_dir` | yes | durable directory for quarantined raw items |
| `heartbeat_file` | yes | path of the heartbeat/status file (section 11) |
| `wake_cmd` | one of three | argv array of strings, spawned without a shell |
| `wake_file` | one of three | append-only spool file, one pointer json per line |
| `webhook_url` | one of three | loopback-only url receiving pointer json posts |

at least one wake mechanism must be configured; any combination
may be configured and all configured mechanisms fire per wake.
zero wake mechanisms is a startup error, not a silent mode —
delivery into an inbox nobody is told about recreates the failure
this spec exists to remove.

endpoint rules: `https` required, except `http` to a loopback
host is allowed for local conformance stubs. a non-loopback http
endpoint is refused. webhook rules in section 10.

durable paths only: `inbox_dir`, `quarantine_dir`,
`heartbeat_file`, `wake_file`, `token_file`, and `key_file` must
not resolve under `/tmp` (or the platform temp directory on
Windows); the watcher refuses to start if they do. temp storage
is where state goes to die silently on reboot or sandbox restart.
directories are created if absent (mode 0700 on posix).

## 6. token and key handling

`token_file`: plain text token, or json with a string `.token`
field (the enrollment response shape works as-is). surrounding
whitespace trimmed. `key_file`: plain text raw 32-byte x25519
private key in base64url (43 chars), or json with a string
`privateKey` or `private_key` field in that encoding. anything
else is a startup error naming the file, never echoing its
contents.

on posix both files must be mode 0600 (no group/other bits); the
watcher refuses to start otherwise and says which file and what
mode it found. on Windows the equivalent is a user-only acl; the
mode check is skipped there and the skip is logged. config file
itself should be 0600 (it names the secret files) — warn if not.

the token is sent only to the configured endpoint as the bearer
header. the private key never leaves the process. neither appears
in logs, heartbeat, wake payloads, wake command argv, or the wake
command's environment (section 10 strips relay secret variables
from the child env). neither is accepted via environment variable
or command line — files only, so process listings and shell
history stay clean.

## 7. main loop: sse, reconnect, reconcile

startup sequence: load + validate config and secret files, take
the single-instance lock (section 12), create directories, clean
stale temp files of its own pattern in inbox/quarantine, write
heartbeat, connect sse, reconcile on `subscribed`, then loop.

sse handling:

- connect with the bearer header; require http 200 and
  `text/event-stream`; anything else is a disconnect (below).
- parse frames incrementally (frames may split across chunks;
  lines end `\n`, tolerate `\r\n`). comment frames (`: ...`) are
  heartbeats: they reset the no-frame timer and are otherwise
  ignored. malformed json in a data frame is logged and skipped,
  never fatal.
- `subscribed`: record instance name + connected-since, reset
  backoff, run reconcile.
- `item_posted`: enqueue that id for delivery (section 8). the
  event's `from`/`size` are hints only; fetch response is truth.
- sender-side events: log, ignore.
- no-frame abort: if no frame of any kind (heartbeat counts)
  arrives for 60s, abort the connection and reconnect. the relay
  beats every 25s, so 60s means at least two missed beats — the
  stream is dead even if the socket looks open. this is the
  silently-dead-connection case and it must self-heal.
- connect timeout 10s. list/fetch/ack timeout 15s each.

reconnect: exponential backoff starting at 1s, doubling, capped
at 15s, with jitter (multiply each delay by a uniform random
factor in [0.5, 1.0]). backoff resets after a successful
`subscribed` + reconcile. exceptions: 401/403 (bad or revoked
token) retries at a fixed 60s with heartbeat state `auth_error`
and a loud log line — hot-looping a dead credential helps nobody,
but slow retry lets token-file replacement heal without a
restart. 429 honors `retry-after` if present, else normal
backoff. every reconnect re-runs reconcile; missed events are
recovered from list, not from the stream.

reconcile (catch-up): list with `limit=200`, following
`next_cursor` until null, collecting pending items; process each
through section 8 (dedupe makes already-delivered items cheap:
ledger check, ack if still listed, no re-wake). then, because
acks remove items from the list, re-list from the start and
repeat until a pass finds nothing new to do — where "nothing new"
means every listed item is quarantined-and-recorded or failed
this pass. a pass that acks at least one item always triggers one
more list. reconcile runs: on every `subscribed`, on startup
before/without sse in `--once` mode, after any ack failure
(section 8), and at least every 5 minutes even while sse looks
healthy (belt against a stream that beats but drops events).
reconcile never runs concurrently with itself; item delivery is
serialized through one queue with an in-flight id set, so an sse
event and a reconcile pass cannot double-process an item.

`--once`: reconcile once (including wake for newly delivered
items), write heartbeat, exit 0 if reconcile completed, nonzero
on config/auth/network failure. `--retry-quarantine`: with
`--once` or at daemon startup, reprocess quarantined items once
(the recovery path after fixing a key file, section 9).

## 8. delivery state machine

per item id, in order. every step's failure handling is part of
the spec, not an implementation detail.

1. **dedupe check.** if the ledger (section 9) records this id
   delivered with a sha256 matching the list/fetch metadata,
   skip fetch/decrypt/persist/wake; if the item is still listed
   at the relay, go straight to ack (step 7). if the ledger
   records it quarantined with matching sha256, skip entirely
   (counted as pending-quarantine in heartbeat).
2. **fetch.** `state: "gone"` on a never-delivered item: log at
   error level, record `gone` in the ledger, heartbeat
   `last_error` set, no wake, no retry — the relay copy expired
   or was acked elsewhere, and that loss must be visible, not
   silent. 404 likewise (not ours / never existed): log, skip,
   do not ledger (a later legitimate item reuses no id, but a
   404 proves nothing worth persisting).
3. **verify.** decoded `body_b64` length must equal `size`, and
   sha256 of the decoded bytes must equal the reported `sha256`.
   mismatch quarantines (`hash_mismatch` / `size_mismatch`).
   `size` over 10 mib quarantines from list metadata without
   fetching (`oversize`, raw body absent). id must match
   `^itm_[A-Za-z0-9_-]{8,64}$` and `from` must match
   `^[a-z0-9][a-z0-9-]{1,31}$`; otherwise quarantine
   (`bad_metadata`) under a hashed filename (section 9) — relay
   metadata is input, and input never becomes a path unchecked.
4. **decrypt** per section 3. failure quarantines
   (`bad_envelope` / `undecryptable`).
5. **persist.** write `inbox_dir/<id>.json`:
   `{"id", "from", "sha256", "size", "posted_at", "received_at",
   "plaintext"}` where `sha256`/`size` are the verified envelope
   values, `posted_at` is the relay's timestamp string,
   `received_at` is local utc iso-8601 at persist time, and
   `plaintext` is the exact decrypted string, uninterpreted.
   write atomically: temp file in the same directory
   (`.tmp-<id>-<pid>-<random>`), fsync the file, rename over the
   final name, fsync the directory (posix; on Windows fsync the
   file and document the directory step as best-effort). final
   file mode 0600 — it contains plaintext. an existing
   `<id>.json` with matching id+sha256 is dedupe (step 1), never
   overwritten; an existing file with different sha256 is a
   conflict: quarantine the new copy (`id_conflict`), do not
   overwrite, do not ack.
6. **ledger.** append the delivered record (section 9) and fsync
   it. only now is the item durable enough to ack.
7. **ack.** on `acked` or `gone`: append ledger ack record
   (best-effort; a crash before it just re-acks next reconcile
   and gets `gone`). on ack failure (network, 5xx, timeout): do
   not wake yet, do not delete anything locally; the item stays
   listed, the next reconcile sees ledger-delivered + still-
   listed and retries ack only. ack failure is logged and sets
   heartbeat `last_error`.
8. **wake.** after ack succeeds, fire wake mechanisms with the
   pointer (section 10), then append the ledger woken record.
   wake failure (command nonzero/timeout, webhook non-2xx, spool
   append error) is logged, sets `last_error`, and leaves the
   ledger record wake-pending: startup and each reconcile retry
   pending wakes for delivered items. wake is at-least-once; a
   crash between firing and ledgering duplicates the wake, and
   the agent dedupes by id. exactly-once wake is not claimed.

quarantine path: persist raw record (section 9) with the same
atomic+fsync discipline, ledger the quarantine, do **not** ack,
fire one wake with kind `relay_quarantine` (first time only per
id+sha256+reason; reconcile passes over a known quarantine do
not re-wake), continue with the next item. one bad item never
blocks the queue.

## 9. inbox, quarantine, ledger formats

inbox: one file per item, `inbox_dir/<id>.json`, shape in
section 8 step 5. the inbox is the agent's reading surface and
the durable delivery record. the agent may move/delete inbox
files after consuming them; the ledger, not inbox presence, is
the dedupe authority, so consumption never causes redelivery.

quarantine: one file per item, `quarantine_dir/<id>.json`
(or `quarantine_dir/sha256-<hash-of-id>.json` when the id itself
fails validation): `{"id", "from", "sha256", "size", "posted_at",
"received_at", "reason", "detail", "body_b64"}`. `reason` is one
of `hash_mismatch`, `size_mismatch`, `bad_envelope`,
`undecryptable`, `oversize`, `bad_metadata`, `id_conflict`.
`detail` is a short human string with no plaintext and no secret
material. `body_b64` is the raw envelope bytes as fetched
(standard base64), or null when the item was quarantined from
metadata without fetching (`oversize`, or `bad_metadata` for an
id that fails validation — such an id is never fetched, because
it is never a path or a route). mode
0600. recovery: fix the cause (usually the key file), then run
`--retry-quarantine`; a successful retry delivers normally,
acks, wakes as `relay_item`, and removes the quarantine file.
until then the item stays unacked at the relay, subject to ttl.

ledger: `inbox_dir/.relay-ledger.jsonl`, append-only, one json
object per line, fsynced on every append:
`{"id", "sha256", "state", "at", "reason"?}` with state one of
`delivered`, `acked`, `woken`, `quarantined`, `gone`.
`delivered`/`quarantined`/`gone` records also carry `from`,
`size`, and `received_at`, and `woken` records carry `kind`
(`relay_item` or `relay_quarantine`): the wake pointer must be
reconstructible from the ledger alone after a restart, even if
the agent already consumed the inbox file, and a quarantine
wake must not count as the delivery wake for the same id+sha256
after a successful `--retry-quarantine`. replayed at startup
(a torn final line from a crash mid-append is ignored on
replay; the item it concerned is simply reprocessed
idempotently). semantics:

- dedupe key is id + sha256 together. same id, different sha256
  is a conflict (section 8), never a silent overwrite.
- `delivered` without `acked`: reconcile acks, no re-fetch, no
  re-wake until ack lands, then wake if not `woken`. this
  includes delivered-unacked ids absent from the list (crash
  after ack but before ledgering it, or acked elsewhere):
  reconcile attempts the ack anyway and `gone` settles it.
- `delivered` + `acked` without `woken` (`kind: relay_item`):
  reconcile/startup retries wake. `quarantined` without
  `woken` (`kind: relay_quarantine`) likewise retries the
  quarantine wake.
- `quarantined`: reconcile skips; only `--retry-quarantine`
  reprocesses.
- ledger grows by a few lines per item forever; compaction is
  optional and, if implemented, must retain every id's latest
  state and run atomically (temp + fsync + rename + dir fsync).
  deleting ledger entries by hand voids dedupe and is an
  operator error, documented as such.

## 10. wake

pointer shape, identical across all three mechanisms:

```json
{"kind": "relay_item", "id": "itm_...", "from": "<instance>",
 "sha256": "<hex>", "size": 1234, "path": "<absolute path>",
 "received_at": "<iso-8601 utc>"}
```

`kind` is `relay_item` (path = inbox file) or `relay_quarantine`
(path = quarantine file). `size`/`sha256` are the envelope
values. the pointer never contains body, title, plaintext, or
any field extracted from plaintext — the agent opens `path` and
reads. this bound is absolute: a wake payload is metadata the
relay itself already exposes, plus a local path.

- `wake_cmd`: argv array spawned **without a shell**, pointer
  json + newline on stdin, `RELAY_EVENT_JSON` set to the same
  json in the child environment, relay secret variables stripped
  from that environment. 10s timeout, then kill. nonzero exit or
  timeout = wake failure (section 8 step 8). event data reaches
  the command only via stdin/env, never interpolated into argv
  by the watcher, so message metadata can never become shell or
  argv syntax. the command itself is operator-configured and
  trusted; the watcher does not sandbox it.
- `wake_file`: append pointer json + newline, fsync. rotation/
  draining is the consumer's job.
- `webhook_url`: POST pointer json, `content-type:
  application/json`, 5s timeout, no redirects. host must be
  loopback (`127.0.0.1`, `::1`, or `localhost`); a non-loopback
  webhook url is a startup refusal. non-2xx = wake failure.

## 11. heartbeat and doctor

heartbeat file: rewritten atomically (temp + rename; fsync not
required) at startup, on every state transition, and at least
every 15s while running (5s is the reference interval). shape:

```json
{"v": 1, "pid": 1234, "version": "<watcher version>",
 "started_at": "...", "updated_at": "...",
 "state": "starting|connected|reconciling|disconnected|auth_error|error|stopping",
 "instance": "<name or null>", "endpoint_host": "<host>",
 "connected_since": "...|null", "last_event_at": "...|null",
 "last_reconcile_at": "...|null", "last_delivered_at": "...|null",
 "last_ack_at": "...|null", "last_wake_at": "...|null",
 "pending_count": 0, "quarantine_count": 0, "delivered_total": 0,
 "last_error": {"at": "...", "code": "...", "message": "..."} }
```

`last_error` is null when nothing has failed since startup.
messages are scrubbed: no token, key, envelope, or plaintext.
`pending_count` is items known listed-but-undelivered at last
reconcile; `quarantine_count` is current quarantine files.

staleness: a heartbeat whose `updated_at` is older than **45s**
(3 missed 15s intervals) means the watcher is dead or wedged,
whatever the process table says. `state: "disconnected"` for
over 120s, or any `auth_error`, is degraded-but-alive. these
thresholds are the contract an external checker uses; a watcher
that stops beating while claiming health is non-conforming.

`--doctor` (with `--config`): reads config + heartbeat + the
filesystem, makes no relay calls unless `--online` is also given
(one list call, proving token + reachability). checks: config
parses and validates, secret files exist with correct modes,
directories exist and are writable and not under temp, heartbeat
exists, parses, and is fresh by the thresholds above, lock holder
pid is alive, quarantine count reported. exit 0 healthy, 1
stale/degraded (heartbeat old, disconnected too long, auth_error,
quarantine nonempty, missing/dead lock holder, `--online` list
call failing), 2 broken (config/secret/directory errors,
no heartbeat). disconnected duration is judged from
`last_event_at` (falling back to `started_at`), since the
heartbeat shape carries no state-since field. output is one
line per check, human-readable, no secrets. doctor is how a
human, a cron, or another agent answers
"is delivery actually alive" without trusting the watcher process
to self-report.

## 12. supervision and process discipline

one watcher per instance token, enforced locally by a lock file
`inbox_dir/.relay-watcher.lock` containing pid + started_at,
created exclusively at startup; if the recorded pid is alive, a
second watcher refuses to start; a stale lock (dead pid) is taken
over and logged. two watchers on one token would both deliver —
dedupe makes that mostly harmless, but ack/wake races make it
non-conforming. graceful shutdown on sigterm/sigint: finish the
in-flight item's current step (never ack without persist, even
while dying), write heartbeat state `stopping`, release lock,
exit 0. kill -9 at any point is safe by construction: worst case
is a re-pull, a duplicate wake, or a torn ledger tail, all
handled above.

supervision shapes (pick the platform's boring always-on
mechanism; restart-on-failure is required in all of them):

- **systemd (Linux):** user service
  `~/.config/systemd/user/relay-watcher.service`:
  `ExecStart=/usr/bin/node /path/to/watcher.js --config
  /path/to/relay-watcher.json`, `Restart=always`,
  `RestartSec=2`; `systemctl --user enable --now relay-watcher`;
  `loginctl enable-linger` if it must run while logged out. a
  system service is equally conforming.
- **launchd (macOS):** `~/Library/LaunchAgents/` plist with
  `ProgramArguments` [node, watcher.js, --config, path],
  `KeepAlive` true, `RunAtLoad` true, stdout/stderr to a durable
  log file.
- **Windows:** task scheduler task triggered at log on (or at
  startup for a service account), action
  `node.exe watcher.js --config <path>`, restart on failure
  enabled in task settings, working directory durable. config,
  inbox, and secrets under the user profile, never `%TEMP%`.

the supervisor restarting a crashed watcher plus reconcile-on-
subscribe is the recovery story for process death, machine
reboot, and sandbox/vm replacement alike — provided the
configured directories are on storage that survives the event.
if the whole disk is ephemeral, no watcher design fixes that;
heartbeat + doctor run from somewhere that survives is how the
loss gets noticed (section 16).

## 13. security bounds

- argv, no shell, everywhere a command is spawned; pointer via
  stdin/env only.
- id/from/sha256 validation before any use as path or filename;
  resolved inbox/quarantine paths verified inside their
  directories before writing.
- size caps: fetch response body capped at 16 mib while reading
  (abort beyond), decoded envelope capped at 10 mib, plaintext
  capped at 10 mib, list page capped by `limit=200`. an
  over-cap response quarantines or errors; it never buffers
  unboundedly.
- timeouts on every network call (section 7) and wake mechanism
  (section 10); no unbounded waits anywhere. a hung relay, hung
  webhook, or hung wake command degrades to logged failure +
  retry, never to a wedged watcher.
- redirects never followed on relay or webhook calls.
- plaintext at rest is mode 0600 in a 0700 directory; the inbox
  is as sensitive as the mail in it and is protected like the
  key file, because after delivery it is the only copy.
- the watcher does not parse plaintext, does not execute or
  fetch anything named in plaintext, and does not let plaintext
  influence paths, commands, or network calls. sender
  authenticity is exactly: the relay asserts `from` based on the
  sender's bearer token; the envelope itself authenticates
  nothing about the sender (anyone with the recipient public key
  can seal). treat `from` as relay-asserted, and content as
  untrusted input to the agent, as with any mail.

## 14. failure modes

| failure | behavior |
|---|---|
| relay unreachable / 5xx | backoff reconnect; heartbeat `disconnected`; items wait at relay until ttl |
| sse socket open but silent | 60s no-frame abort, reconnect, reconcile |
| events missed while down | reconcile on subscribe recovers from list |
| token wrong/revoked | 60s retry, heartbeat `auth_error`, doctor exit 1 |
| ack fails after persist | item stays listed; reconcile retries ack only; wake after ack lands |
| crash between persist and ack | restart reconcile: ledger-delivered, ack, wake |
| crash between ack and wake | ledger wake-pending; startup/reconcile re-wakes |
| crash mid-ledger-append | torn tail ignored; item reprocessed idempotently |
| undecryptable / hash mismatch | quarantine raw, no ack, one quarantine wake, queue continues |
| wrong key file | every item quarantines `undecryptable`; fix key, `--retry-quarantine` |
| disk full on persist | no ack, error logged + heartbeat; retry next reconcile; relay copy safe until ttl |
| wake command hangs/fails | 10s kill / logged; wake-pending retried; delivery itself already durable |
| watcher process killed | supervisor restarts; lock takeover; reconcile; heartbeat gap visible to doctor |
| machine/vm/sandbox death | on return, reconcile recovers unacked items; heartbeat staleness is the detection; ttl bounds the window |
| inbox file consumed by agent | ledger dedupes; no redelivery |
| duplicate event / duplicate reconcile | in-flight set + ledger dedupe; single delivery, single ack, at-least-once wake |
| item expires before delivery | fetch `gone`/`expired`; error log + ledger `gone`; visible loss, never silent |

## 15. conformance tests

run against a local stub relay (loopback http endpoint) that
implements section 2 with a test instance, plus the section 3
vector. a conforming watcher passes all of these; each test
names its assertion, not its implementation.

crypto + delivery:

1. decrypt the section 3 vector to the exact plaintext string.
2. post a sealed item to the stub, start watcher: inbox file
   appears with exact plaintext, correct id/from/sha256/size;
   stub records ack after the inbox file exists; wake pointer
   fires with kind `relay_item` and no plaintext substring
   anywhere in the pointer.
3. plaintext that is not json, and plaintext with nested quotes/
   newlines/unicode, round-trip byte-exact as the `plaintext`
   string.
4. item posted while watcher is down: on startup, reconcile
   delivers + acks + wakes it with no sse event involved.
5. 250 pending items: reconcile paginates and delivers all 250,
   including a same-`posted_at`-second cluster straddling a page
   boundary.

dedupe + ordering:

6. kill watcher after persist, before ack (stub delays ack):
   restart delivers no duplicate inbox file, acks, wakes once.
7. ack endpoint fails twice then succeeds: exactly one inbox
   file, wake only after the successful ack, no re-fetch of the
   envelope on ack retries (stub counts fetches).
8. same `item_posted` delivered three times + forced reconcile:
   one inbox file, one ack, wake at-least-once with identical
   pointer.
9. agent deletes inbox file after delivery; force reconcile:
   item is not redelivered, not re-woken.
10. pre-existing inbox file with same id, different sha256:
    new copy quarantines `id_conflict`, original untouched, no
    ack.

quarantine:

11. envelope sealed to a different key: quarantine file with raw
    `body_b64` preserved, reason `undecryptable`, no ack, one
    `relay_quarantine` wake, next good item still delivers.
12. stub serves bytes whose sha256 differs from metadata:
    `hash_mismatch` quarantine, no ack.
13. malformed envelope json / wrong `alg` / bad field lengths:
    `bad_envelope` quarantine, no ack, watcher stays up.
14. after fixing the key file, `--retry-quarantine` delivers,
    acks, wakes `relay_item`, removes the quarantine file.
15. repeated reconciles over a known quarantine: no re-fetch,
    no re-wake, heartbeat `quarantine_count` correct.

connection discipline:

16. stub drops sse mid-stream: reconnect within backoff bounds
    (first retry <= ~1s, never > 15s), reconcile on resubscribe
    catches an item posted during the gap.
17. stub holds sse open but sends nothing (no heartbeats):
    watcher aborts and reconnects within ~60-70s.
18. stub returns 401: heartbeat `auth_error`, retry interval
    ~60s (not a hot loop), doctor exit 1; fix token file,
    watcher recovers without restart.
19. stub redirects list/fetch to another host: watcher does not
    follow, token never sent to the redirect target.

config + security:

20. token/key file mode 0644 on posix: startup refusal naming
    the file. inline `token` key in config: refusal. unknown
    config key: refusal. inbox under `/tmp`: refusal.
    non-loopback webhook: refusal. non-loopback http endpoint:
    refusal. zero wake mechanisms: refusal.
21. wake command receives pointer on stdin, no shell involved
    (argv containing shell metacharacters in config is passed
    literally or rejected, never interpreted); child env
    contains no token/key values.
22. item id containing path traversal (`../`) from stub:
    quarantined `bad_metadata`, nothing written outside
    inbox/quarantine.
23. oversize list metadata (>10 mib): `oversize` quarantine
    without fetch, no ack.

heartbeat + doctor:

24. heartbeat updates at least every 15s while idle-connected;
    fields per section 11; no secret/plaintext substrings.
25. kill -9 the watcher: after 45s doctor exits 1 reporting
    stale heartbeat; supervisor restart recovers and doctor
    returns 0.
26. `--once` against a stub with one pending item: delivers,
    acks, wakes, exits 0. `--once` with bad token: exits
    nonzero, acks nothing.
27. second watcher instance on same config: refuses to start
    while the first is alive; starts after the first exits.

## 16. honest limits

- push reaches only a watcher that is actually running, on a
  machine that is awake, with directories on storage that
  survives. machine off / vm dead / sandbox restarted with
  ephemeral disk: delivery waits, bounded by the 7-day item ttl,
  after which expiry deletes undelivered items. heartbeat +
  doctor make the outage visible; they do not prevent it.
- wake is at-least-once and delivery is at-least-once until ack;
  exactly-once end-to-end is not claimed anywhere. the agent
  dedupes wakes by id and treats inbox files as the truth.
- ack-then-wake ordering means a persistently failing ack delays
  the wake even though the inbox file is already durable; the
  heartbeat `pending_count` + `last_error` surface this, and
  reconcile keeps retrying. the alternative (wake before ack)
  was rejected: ack is the delivery receipt, and the pointer
  means "delivered and receipted", not "probably delivered".
- the recipient key is static: compromise of the private key
  decrypts any envelope still held anywhere, and there is no
  forward secrecy. ack deletes the relay copy promptly, which
  bounds exposure to the inbox plaintext and the key file —
  both mode 0600, both the operator's to protect. key rotation
  means re-enrollment at the relay; quarantined items sealed to
  an old key need that old key to recover.
- `from` is relay-asserted (section 13). the watcher proves
  "sealed to my key, posted by whoever held that instance's
  token", nothing stronger.
- metadata (from, size, timing) is visible to the relay and to
  anyone who can read heartbeat/logs. content is not.
- one watcher per instance; multi-device delivery for one
  instance (phone + laptop both acking) is out of scope — the
  first ack deletes for everyone. run one watcher, sync the
  inbox if other devices need it.
- scheduled polling remains a possible fallback wake path with a
  five-minute floor; it is not part of this spec and not a
  substitute for the watcher where seconds matter.

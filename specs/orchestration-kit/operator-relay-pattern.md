# operator relay pattern — signal <-> queue

the signal relay is the bridge between the queue and the boss's
phone. it is OPTIONAL: the queue works without it; the boss just
can't be reached by sms. this document describes the shipped polling
relay, the daemon mode, and the streaming upgrade path.

## the pieces

- **the relay** (`scripts/signal-relay.py`) — the transport/pipe. it
  bridges the queue to the bouncer and sms. it is not a gate: it does
  not approve or block messages, it carries what it is given.
- **the courier** (`scripts/courier.py`, role in `brain/courier.md`)
  — the worker that owns the signal channel and accesses the relay.
  the relay is the pipe; the courier is the ferryman who uses it.
- **the bouncer** — the commercial assistant on the other end of the
  signal channel. it only acts when the boss messages it, and every
  send needs the boss's approval of the exact text.

## the shipped relay (polling)

`signal-relay.py` runs on a 1-minute systemd timer
(`systemd/signal-relay.timer`). each tick:

1. runs `signal-cli receive` and reads the envelopes.
2. turns bouncer messages into queue items / updates (strict
   prefixes only — untagged free text never becomes an item).
3. scans the queue for items addressed `to: boss` and posts them to
   the signal group prefixed `[for boss]`, completing the send
   handshake with the bouncer (the bouncer relays `[for boss]` to
   sms on sight — no `"send this to my sms:"` wrapper, no re-post).
4. logs to `<cache_dir>/courier.log`.

account and group ids live ONLY in config.json [relay] (`account`,
`group_id`). the relay refuses to run unconfigured rather than
guessing.

## dependencies

- `signal-cli` (java) — set the path in config.json [relay]
  `signal_cli`. the relay shells out to it.
- a JVM. signal-cli is java; each `send`/`receive` invocation spins
  one up, which is slow — that is the known 60-second send timeout
  in the polling design (cold jvm startup + data-dir lock contention
  per call).
- a linked signal account (`signal-cli -a <account> ...`).
- a systemd user service if you want the daemon mode below.

## daemon mode (upgrade path)

run signal-cli as a daemon under a systemd user service instead of
spawning a fresh jvm per call:

```
signal-cli -a <account> daemon --http 127.0.0.1:8080
```

one persistent jvm, json-rpc over http for sending (a cheap http post
to the daemon — set config.json [relay] `daemon_url`), and the daemon
holds a persistent connection to signal's servers. this is the fix
for the 60-second send timeout.

## streaming subscriber (upgrade path)

the polling relay's 1-minute timer is the part to retire next. the
relay becomes a long-running streaming subscriber:

- **sse stream preferred** — the daemon's `--http` mode exposes an
  sse stream for receiving. the relay processes each inbound
  message/event the instant it arrives.
- **dbus `messagereceived` signal as the fallback.**
- sending stays json-rpc (a cheap http post to the daemon).
- the subscriber reconnects with exponential backoff if the stream
  drops, and pings the daemon if there's no activity for ~120
  seconds, so it never silently goes deaf.

the polling relay ships as the reference implementation. the daemon
mode and the streaming subscriber are described here so the next
operator can build them without rediscovering the design.

## the send handshake

outbound traffic is pull-only, except for the relay's per-message
handshake on items addressed to the boss:

- the relay posts `[for boss] <line>` to the group once.
- the bouncer previews it back and asks to confirm; the relay
  auto-replies `go` only when the bouncer is explicitly previewing
  and asking to confirm — never at confirmations, `"nothing
  pending"`, or `[queue update]`.
- claimed events on items from the boss are also pushed (`[for
  boss]`) — the "we got it" ack.

regular queue updates are not pushed. the boss pulls those by pinging
the bouncer.

## sms limits

the bouncer relays to sms, and sms is 280 characters
(config.json [relay] `sms_limit`). the relay shortens outbound lines
to fit (`scripts/lib/sms_shorten.py`). full outputs go in the queue;
the sms is a pointer, never the whole thing.

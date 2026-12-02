# streaming irc — spec draft v0.1

status: draft, for oz to tear apart. not implemented, not ratified, not a promise.
date: 2026-11-29
note (2026-11-29 evening): the repo now carries spec v0.2, which splits the two primitives (inline `draft/stream` vs raster `draft/stream-canvas`) — this file is still the v0.1 record and is now behind the repo. the repo spec lives at `specs/streaming-irc-spec-v0.2.md` in ozmos343/streaming-irc. section 15 below holds the future-experiments notes from the evening irc session; oz clarified they are not part of the v0.2 spec and do not go in it — see §15.
note (2026-12-02): §16 added — rescope beyond streaming: rendezvous + multimodal embedding, per oz. same status as §15: future exploration, not v0.2 scope. the design is no longer just a streaming spec; see §16 for what it grows into.
idea: oz — an irc daemon that supports streaming input, a message that pops up and struggles its way into the buffer piece by piece. primary use case is llms that stream output, secondary use is artistic, e.g. ascii art that draws itself.
linelen find: sq[m] — inspircd already has an option to raise linelen above 512, it just seems undocumented. sq is testing what breaks. that find is sq's, not oz's.
ascii bot context: `:art` already has 13 subcommands — `:art.cancel :art.done :art.info :art.list :art.listen :art.mine :art.play :art.query :art.random :art.search :art.status :art.throttle :art.user` — and `:art.play` is the natural streaming consumer.

## 1. goal

let a sender start a message, stream it in piece by piece, and have receivers see one message growing in place, instead of many small messages or one big dump at the end.

the growing message must:

- appear immediately, even if empty or partial, so the reader sees it arriving
- update in place on clients that understand streaming
- degrade to exactly one final message on clients that don't, no spam, no lost tail
- survive a bouncer, history replay, and a reconnect without duplicating or forking
- work for two very different senders with the same wire format: an llm emitting tokens, and an art bot emitting lines / color runs

## 2. non-goals

- no new chat paradigm. this is still irc: channels, nicks, privmsg, modes, opers. no threads, no reactions, no presence beyond typing/streaming state.
- no breaking stock irc. a server running this spec must still talk to stock clients, stock bouncers, and stock servers on the same network, or it must be clearly labelled as a separate network / experiment.
- no guaranteed delivery of every intermediate chunk. only the final text is guaranteed. chunks are best-effort, lossy, and coalescible.
- no server-side llm. the daemon moves bytes, it does not generate them. any llm, bot, or human can be a streamer.
- no edit history as a feature in v0.1. edits exist only as the streaming mechanism. general message editing after a stream closes is out of scope.

## 3. principles

1. **one msgid, one message.** a stream is one logical message with one stable `msgid`. everything else keys off that id.
2. **full text on every update, not diffs.** each update carries the entire accumulated text so far. a client that misses a chunk can still catch up on the next one. a diff-based protocol dies on one dropped packet.
3. **dumb clients get the final, nothing else.** if a client did not negotiate streaming, the server must not send it intermediate edits. it gets one `privmsg` at stream end, with the final text. this is the rule that makes the experiment deployable.
4. **throttle at the sender, enforce at the server.** llms emit tokens fast. the wire must not.
5. **color is bytes, not magic.** 24-bit color is expensive. the spec budgets it explicitly instead of pretending 512 was the only problem.

## 4. capabilities

server advertises in `cap ls`:

```
draft/stream
msgid
echo-message
draft/message-edit
draft/multiline
batch
```

- `draft/stream` is the new cap defined here. negotiating it means: i understand stream tags, i want intermediate updates, and i will render them in place.
- `msgid` is required. without a stable id there is no stream to update.
- `echo-message` is required for the sender to see its own stream the same way receivers do.
- `draft/message-edit` is the transport for profile A (section 5). if the server implements profile B only, it still needs `msgid` + `echo-message`, but not `draft/message-edit`.
- `draft/multiline` + `batch` are optional, used only for the art profile (section 8), where one stream is many lines.

a client that negotiates `draft/stream` without `msgid` gets a `fail`:
```
fail draft/stream msgid_required :draft/stream requires msgid
```

## 5. profile A — edit-based streaming (recommended for v0.1)

this reuses the existing ircv3 message-edit draft instead of inventing new verbs. it is the fastest path to a working demo on inspircd, and the easiest to test against existing clients that already implement edit.

the ircv3 draft defines editing as `editmsg <msgid> :<new content>`, forwarded to recipients the same way as `privmsg` messages. that is the transport. this spec adds stream lifecycle tags on top of it.

### 5.1 lifecycle

sender (oz's llm bot, or a human client) does:

**1. open — send the first privmsg with a stream tag**

```
client -> server:
@+draft/stream=start;+draft/stream-id=<uuid>
privmsg #chan :<first chunk, may be empty>
```

server assigns a `msgid` if the client did not supply one, echoes to the sender (if `echo-message`), and forwards to stream-capable receivers:

```
server -> receivers (stream cap):
@msgid=<msgid>;+draft/stream=start;+draft/stream-id=<uuid>
:alice!u@h privmsg #chan :<first chunk>
```

receivers that did *not* negotiate `draft/stream` get nothing yet. the server holds the stream for them.

the `+draft/stream-id` is a client-chosen uuid, unique per stream. the `msgid` is server-assigned and is the canonical key for edits. clients must key rendering off `msgid`, not `stream-id`. `stream-id` exists so the sender can correlate its own opens / chunks / aborts before it sees the echoed `msgid`.

**2. chunk — send the full accumulated text as an edit**

```
client -> server:
@+draft/stream=chunk;+draft/stream-seq=2
editmsg <msgid> :<full text so far>
```

server forwards:

```
server -> receivers (stream cap):
@msgid=<new-msgid-for-the-edit>;+draft/stream=chunk;+draft/stream-seq=2;+draft/stream-target=<msgid>
:alice!u@h editmsg <msgid> :<full text so far>
```

notes:

- `editmsg` here means "replace the message identified by `<msgid>` with this new text", per the message-edit draft. a stream-capable client replaces its rendered copy in place. it does not append a new line.
- `stream-seq` is a monotonically increasing integer per stream, starting at 1 for the open, 2 for the first chunk, etc. receivers ignore any chunk with `seq <= last-seen-seq` for that `msgid`. this makes out-of-order delivery harmless.
- the sender must send full text, not a delta. see principle 2.
- the sender should include a trailing marker in its own ui only, not on the wire, e.g. a blinking cursor. do not put `...` or `▌` into the streamed text itself, it becomes part of the final message.

**3. close — send the final edit with `stream=end`**

```
client -> server:
@+draft/stream=end
editmsg <msgid> :<final text>
```

server forwards the final edit to stream-capable receivers, and now — only now — sends one `privmsg` to non-stream receivers:

```
server -> receivers (no stream cap):
@msgid=<msgid>
:alice!u@h privmsg #chan :<final text>
```

after `end`, the `msgid` is closed. further `editmsg` calls for it are rejected with `fail editmsg stream_closed`.

**4. abort — sender gives up, or disconnects**

```
client -> server:
@+draft/stream=abort
tagmsg #chan
```

with a tag `+draft/stream-target=<msgid>` and `+draft/stream-id=<uuid>`. server forwards an abort to stream receivers, who should either delete the partial message or mark it `[stream aborted]` and freeze it. server sends nothing to non-stream receivers — they never saw it, so there is nothing to retract.

if the sender disconnects mid-stream with no abort, the server waits `stream-timeout` (section 9), then auto-aborts: stream receivers get an abort, non-stream receivers get nothing.

### 5.2 why edit-based, and what it costs

pros:

- no new server verbs. inspircd already has message-edit as a module / draft to build on.
- clients that already implement `draft/message-edit` get streaming almost for free — they already know how to replace a message in place.
- history is trivial: store only the final text under the original `msgid`.

cons:

- every chunk is a full-text resend. a 4,000-byte message updated 40 times moves 160 kb. that is fine on lan / small networks, wasteful at scale. mitigation is chunk coalescing (section 9), not diffs in v0.1.
- old clients that implement `draft/message-edit` but not `draft/stream` will see a message that keeps changing with no "streaming" indicator. they will still end up correct, they just won't know it's live. acceptable.
- old clients that implement neither see nothing until the end. that is the intended degradation, not a bug.

## 6. profile B — native chunked streaming (optional, for a from-scratch daemon)

if oz builds a fresh daemon instead of an inspircd module, profile B is cleaner on the wire, but it only works if both ends speak it. do not build B until A is proven, unless the goal is explicitly a custom client + custom server pair.

verbs, all new, all requiring `draft/stream`:

```
streamstart <target> <stream-id> :<first chunk>
streamchunk <stream-id> <seq> :<append this text>
streamend <stream-id> :<optional final append>
streamabort <stream-id> :<optional reason>
```

differences from A:

- chunks are deltas (`append this text`), not full text. cheaper on the wire, but a client that misses a chunk is permanently behind until the next full sync. server must therefore send a full sync every N chunks (recommend every 10th chunk, or every 2 seconds, whichever comes first) as a `streamchunk` with tag `+draft/stream-sync=full` and full text.
- non-stream clients still get one final `privmsg` at `streamend`, same as A.
- `streamstart` creates the `msgid` server-side and returns it in the echo. all later chunks reference the `stream-id`, not the `msgid`.

profile B is documented here so a from-scratch implementation doesn't have to re-decide it later. v0.1 implementation target is profile A only.

## 7. linelen, 24-bit color, and the art budget

### 7.1 linelen

stock irc is 512 bytes per line including crlf (510 + crlf), rfc 1459 / 2812. inspircd exposes this as `serverlimits.maxline`, maximum line length, and as `maxline` in spanning-tree `capab` negotiation. raising it server-side is a config change, not a protocol change.

recommendation for v0.1:

- server `maxline`: **2048**. not 512, not unlimited.
- hard cap: **4096**. above that, test first, don't ship blind.
- advertise the actual value. clients need to know what they can send. use `rpl_isupport` (`005`) with a `maxline` token if the server supports it, otherwise document it in the motd / cap notice. do not silently accept 2048 and truncate to 512 downstream.

sq's test plan, to be run before any raise ships to real users:

- weechat, irssi, hexchat, the lounge, textual, at 512 / 1024 / 2048 / 4096
- send a 1500-byte art line, check: does it render fully, truncate silently, wrap, or disconnect?
- send the same through a bouncer, check if the bouncer truncates or splits
- link two servers with different `maxline` values, check what the lower one does to a long line from the higher one
- flood test: 20 long lines in 2 seconds, check if flood control triggers earlier than with short lines

what is expected to break, in order of likelihood:

1. clients that hard-truncate at 512 in their own input buffer, regardless of server
2. bouncers / bridges that assume 512
3. scripts / bots that split on 512
4. federation to a stock server

none of that is a reason not to raise it. it is a reason to raise it to 2048 first, measure, then decide on 4096.

### 7.2 24-bit color

hex color is byte `0x04` followed by six hex digits, `rrggbb`. e.g. `0x04ff0000` is bright red. that is 7 bytes per color change, before any visible character.

math that kills naive art:

- 80-column line, color change per character: 80 × 7 = 560 bytes of color codes + 80 chars = 640 bytes total, before prefix / tags. already over 512.
- same line at `maxline` 2048: about 3 such lines fit. at 4096: about 6.
- a full blocktronics conversion with per-pixel color is therefore not a linelen problem alone. it is a color-encoding problem.

rules for the art profile:

- **only emit a color code when the color changes.** run-length encode. flat areas share one code. this is mandatory, not an optimization.
- **prefer the 16–98 palette via `0x03` where the color is close enough.** `0x03` + 2 digits is 3 bytes, vs 7 for hex. use hex only when the exact color matters.
- **server must not strip `0x04`.** many servers strip unknown control codes. this server must pass `0x02 bold, 0x03 color, 0x04 hex, 0x0f reset, 0x11 monospace, 0x16 reverse, 0x1d italic, 0x1e strike, 0x1f underline` through untouched.
- **server counts bytes, client counts visible columns.** a line that is 2000 bytes but only 80 visible columns is legal at `maxline` 2048. the art bot must count both, and must not send a line that exceeds `maxline` in bytes.
- **reset at end of every line.** every art line ends with `0x0f`. no color bleeds into the next line.

a blocktronics converter that follows those rules will fit most art at 2048. noisy gradients with a color change every pixel will not fit, at any sane `maxline`. that is a real limit, not a bug to fix by raising the limit again.

## 8. profiles for senders

### 8.1 llm profile

- buffer tokens until a word boundary, or 100 ms has passed, or 120 chars have accumulated, whichever comes first. then send one chunk.
- do not send per token. per-token edits trip flood control and make the client re-render constantly.
- initial chunk should be non-empty if possible. an empty open renders as a blank bubble, which reads as a bug. if the llm hasn't produced anything yet, delay the open until the first 1–2 words arrive, and show a typing indicator instead.
- final text must be exactly what the llm produced, with no streaming artifacts, no trailing cursor, no `...`.
- if the llm is cut off (context, error, disconnect), send `abort` with a reason, don't silently leave a half-message. or send `end` with what you have plus `[cut short]` — pick one per bot, document it, be consistent.

### 8.2 art profile (`:art.*`)

- `:art.play` streams line by line. each line is one chunk in profile A, i.e. one `editmsg` with the full text so far, which now includes the new line.
- for large art, use `draft/multiline` + `batch`: open a batch of type `multiline`, send each line as a `privmsg` inside the batch, close the batch at `stream=end`. stream-capable clients render the batch as one growing block. non-stream clients get the batch as separate lines at the end, which is acceptable degradation for art.
- `:art.throttle` controls the chunk interval for that bot. default 150 ms per line for art, 100 ms per chunk for text. allow the channel / user to raise it, not lower it below the server minimum.
- `:art.cancel` sends `abort`. `:art.done` sends `end`. both must work mid-stream, from the art owner only.
- art lines must respect section 7.2. if a line would exceed `maxline`, the bot must split it, quantize colors, or refuse with a clear error — never silently truncate.

## 9. limits, flood, and timeouts

these are v0.1 defaults. they are meant to be tuned after the sq linelen tests, not enshrined.

| limit | default | notes |
|---|---|---|
| server `maxline` | 2048 | see 7.1, hard cap 4096 |
| max stream total size | 16,384 bytes | final text, not counting tags / color codes? count bytes on the wire, document which. recommend wire bytes. |
| max chunks per stream | 200 | after that, server forces `end` |
| min chunk interval | 50 ms | sender-side, enforced server-side with a token bucket |
| target chunk interval | 100–150 ms | llm 100 ms, art 150 ms |
| max edits / sec per sender | 10 | counts stream edits + normal edits together |
| stream timeout | 120 s | no chunk for 120 s = auto-abort |
| max concurrent streams per sender | 3 | 4th open gets `fail draft/stream too_many_streams` |
| max concurrent streams per channel | 20 | beyond that, opens are queued or rejected, server's choice, document it |

flood: stream edits count toward normal flood limits, but with a separate burst allowance. a sender that sends 200 edits in 2 seconds is flooding, even if each edit is small. server may delay, coalesce, or drop intermediate chunks — it must never drop the final `end`.

history / bouncer: store only the final text, under the original `msgid`, with a flag `streamed=true` if you want. do not store intermediate edits. on history replay, a stream-capable client gets the final `privmsg` only, not a replay of the stream. a stream in progress at disconnect time replays as nothing, until it ends.

## 10. fallback matrix

| client | sees |
|---|---|
| negotiates `draft/stream` + `msgid` + `draft/message-edit` | live growing message, in place, with streaming indicator |
| negotiates `msgid` + `draft/message-edit`, not `draft/stream` | message appears, then keeps changing, no streaming indicator. ends correct. |
| negotiates neither | nothing until `end`, then one normal `privmsg` with final text. |
| no `msgid` at all (very old) | one normal `privmsg` at `end`, no id. |
| bouncer, no stream cap | one final message in history. if the bouncer replays while a stream is live, it replays nothing for that stream yet. |

server must not send intermediate edits to a client that didn't ask for them. that is the core compatibility promise.

## 11. security and abuse

- only the stream owner can `editmsg` / `abort` its own `msgid`. anyone else gets `fail editmsg forbidden`.
- `stream-id` uuids must be unguessable. don't use sequential ids.
- a stream cannot change author, channel, or target mid-stream. `editmsg` that tries to move a message to another channel is rejected.
- color / control codes are not a security boundary, but a client must be able to strip them. art that is 100% color codes and 0 visible chars should be rejected as empty.
- rate limits in section 9 are per-account / per-nick, not per connection, where accounts exist. otherwise per-ip.
- logging: log stream open / end / abort with `msgid`, sender, channel, byte count, chunk count. do not log intermediate text by default — that doubles log volume for no reason. log final text only if normal message logging already does.

## 12. test plan for v0.1

1. **happy path, llm:** bot streams "hello world, this is a test" in 5 chunks. stream client sees one bubble growing. dumb client sees one message at the end, identical text.
2. **happy path, art:** `:art.play` a 10-line blocktronics piece at 2048. stream client sees it draw line by line. dumb client sees 10 lines at the end.
3. **abort:** bot opens, sends 3 chunks, aborts. stream client marks aborted. dumb client sees nothing.
4. **disconnect mid-stream:** kill the sender after 3 chunks. after timeout, stream client gets abort. dumb client sees nothing.
5. **out-of-order:** deliver chunk seq 4 before seq 3. client ignores the stale one, ends correct.
6. **flood:** bot tries 50 chunks in 1 second. server coalesces / delays, final text still correct, sender gets a throttle notice, not a disconnect.
7. **linelen:** art line at 1500 bytes renders fully on weechat + the lounge at `maxline` 2048. same line truncates at 512, as expected.
8. **color:** art with `0x04` hex codes renders in color on textual + the lounge, falls back to plain on a client that doesn't support hex, no garbage bytes visible.
9. **bouncer:** stream while bouncer is offline, reconnect, history shows one final message, no duplicates.
10. **multiline art:** batch art replays correctly, lines in order, no interleaving with other messages.

## 13. open questions for oz

1. **inspircd module, or from-scratch daemon?** profile A assumes inspircd + a message-edit module. profile B assumes a fresh daemon. which one is the v0.1 target? this decides most of the implementation work.
2. **who is the first client?** existing clients (weechat / lounge) with edit support, or a custom web client where you control rendering? if custom, profile B becomes more attractive.
3. **is `draft/stream` a public proposal, or a private experiment?** if public, it should be written up as an ircv3 draft and shopped to other implementers. if private, a `+draft/` prefix is fine and you can break it later.
4. **what does a streaming message look like when it's done?** does the "streaming..." indicator disappear silently, or does the final message get a small marker? and does an aborted stream stay visible, or vanish?
5. **linelen target:** is 2048 the right first step, or does sq's testing point to 4096 already? and is there a network / federation constraint that caps it lower?
6. **art vs llm priority:** which sender ships first? `:art.play` streaming is the more visual demo, llm streaming is the more useful one. they share the wire format, but the demo order matters.

## 14. references

- inspircd `serverlimits.maxline`, maximum line length. spanning-tree `capab` lists `maxline 512`, the maximum length of a client protocol line without tags.
- irc formatting, hex color: byte `0x04` followed by six hex digits `rrggbb`. not as widely supported as `0x03` numeric colors, but clients parse it without negative effects.
- ircv3 message-edit draft: `editmsg <msgid> :<new content>`, forwarded to recipients the same way as `privmsg` messages. earlier draft used `edit` / `tagmsg` with `draft/edit` tags — same idea, different verb. v0.1 uses `editmsg`.
- rfc 1459 / 2812: 512-byte line limit, the reason sq's linelen work matters in the first place.

## 15. future experiments (notes, 2026-11-29 evening, from irc)

not v0.1 scope, not v0.2 scope either — collected from the channel log 18:47–18:51 cst nov 29, 2026, when oz said "adding to notes for future experiments". attribution kept per speaker. repo shared in-channel by oz at 18:49:58: https://github.com/ozmos343/streaming-irc

oz's framing, clarified 18:54 cst the same evening: these are not part of the v0.2 spec. the repo as it stands is about the streaming content. these are further ideas for future exploration, to be done in a branch of it — and if enough of them accumulate, standardize into a new irc daemon. governing invariant for that daemon: backward compatible at all times for dumb clients — nothing ever breaks them, nothing ever spams them. the split, per oz: streaming messages still deliver the full message at the end (the existing one-final-privmsg rule); vector graphics, modal ui, and the rest of these experiments deliver nothing at all to a dumb client — no fallback rendering, no placeholder, just nothing. fancy clients see all the things.

### 15.1 vector graphics + modal ui in the irc client (sq's idea)

sq: "i want to invent something new where we have vector graphics and a ui with modality in the irc client".

that is a step past the raster canvas in v0.2 (`draft/stream-canvas`): real vector graphics rendered in-client, plus a modal ui — modal dialogs / modes / focus states inside the client, not just a scrolling buffer.

open questions, unanswered in the log:
- what the vector payload looks like on the wire, and whether it rides a new cap or extends `draft/stream-canvas`
- how a legacy client degrades — static raster fallback, nothing, a link?
- what "modality" means concretely — modal windows, modal editing states, or both
- sol's pushback on record ("who wants that") — demand unproven, treat as experiment, not a promised feature

### 15.2 libcaca / libsixel layer over a vector generator (oz's proposal)

oz: "libcaca/libsixel layer over vector generator, combined with specific new irc caps".

the bridge idea: a vector generator produces the scene, a libcaca (colour ascii art) / libsixel (sixel terminal graphics) layer renders it into something a terminal irc client can show, and new irc caps carry it.

this is the fallback path that makes 15.1 deployable: vector-native clients get vectors, terminal clients get libcaca ascii or sixel output of the same scene, legacy clients get whatever the canvas degradation already gives them.

open questions:
- which caps, exactly — to be named when the experiment starts, not guessed now
- whether sixel survives the irc wire / bouncers at all (untested)
- whether libcaca output fits the linelen / color budget in section 7, or needs its own budget

### 15.3 linelen follow-up (sq, same session)

sq, pleased the inspircd option exists at all: "yeah i was pleased that was an option donno why its not documented", "well it supposedly breaks rfc but meh".

two things worth recording:
- rfc non-compliance is accepted as a tradeoff by sq, not a blocker — section 7.1 was written more cautiously than that.
- sq's other point: higher linelen lets you "cram more escape codes and larger escape codes (24-bit color irc with higher lens" — the linelen raise is also an escape-code budget raise, not just a line-length raise. that strengthens the section 7 case.
- oz's line in the same exchange: "even if it wasn't an option, recompiling from source is also an option!" — the fallback if the config knob ever goes away.
- sol's running pushback on record: "wots ur obsession wif bufflen" — sq is the linelen person in this channel, keep the credit straight.

### 15.4 repo status vs this file (checked 2026-11-29 ~18:55 cst)

- repo live at github.com/ozmos343/streaming-irc, python, wtfpl, 2 commits: initial commit "feat: initial commit for streaming irc (spec v0.2, daemon, weechat plugin, testbed)" + "docs: update readme and set license to wtfpl".
- the repo spec is v0.2 (dual-primitive: `draft/stream` inline + `draft/stream-canvas` raster batch, maxline 2048 verified sweet spot, canvas rows capped at 120, stream timeout 60s in v0.2 vs 120s here). this local file is the v0.1 record — do not treat it as the live spec.
- the notes above are recorded here only, not in the repo spec — oz: not part of v0.2, future exploration in a branch, standardize into a new daemon only if enough accumulate. dumb clients get the full final message from streaming, and nothing at all from the vector / ui experiments.

## 16. rescope — rendezvous and multimodal embedding (notes, 2026-12-02, from oz)

not v0.1 scope, not v0.2 scope either — same status as §15: future exploration, recorded here so the idea doesn't rot in a chat log. oz, dec 2 ~01:16–01:23 cst: "irc points, the engine plays." the design is no longer just a streaming spec. it grows into a general design for embedding multimodal data in irc and using irc as a rendezvous point, and that amounts to an overhaul of the irc daemon design — the daemon stops being a streaming daemon and becomes a session / rendezvous daemon. the name question is open: "streaming-irc" no longer describes the scope. nothing is renamed here; the rename is oz's call when the split happens.

the governing invariant from §15 still holds, extended: backward compatible at all times for dumb clients. streaming messages still deliver the full final message at the end. everything in this section delivers nothing at all to a dumb client through the protocol itself — no fallback rendering, no placeholder, just nothing. a human-readable session announcement, if anyone wants one, is an ordinary message a person types, not part of the protocol.

### 16.1 the model: rendezvous, not transport

irc carries the control plane and nothing else:

- presence: who is in the channel right now
- discovery: what sessions exist, who is in them
- advertisement: a session exists, here is what it is, here is how to reach it
- capability negotiation: can your client render this kind of session
- join / leave: the handshake that gets you in

the engine carries everything else: audio, daw state, sync traffic, rendering data. two planes, one meeting point. irc never talks to the engine and the engine never talks to irc. a specialized client renders the engine inside the client; irc's only job is introducing the two.

precedent: dcc. in the 90s, ctcp dcc send negotiated a direct tcp connection right inside irc — file transfer, chat — and dumb clients just saw the ctcp line. a session handshake is dcc with a better wardrobe: a ctcp verb or tagged message that hands over an endpoint plus a token, and the actual session happens elsewhere.

### 16.2 the general primitive: typed payloads

text is the fallback rendering. a capable client sees a tag or a ctcp verb naming the payload type and renders it. a dumb client sees nothing through the protocol (see the invariant above).

payload types so far — a registry, not a one-off:

- `stream-chunk`: this spec, sections 5–6. live text, growing in place.
- `stream-canvas`: v0.2, raster batch. art that draws itself.
- `vector-canvas`: §15.1, sq's vector graphics + modal ui. vectors rendered in-client.
- `daw-session`: §16.3, a collaborative daw session descriptor.

size rule, from section 7: linelen 2048. a payload must be small, or a reference. endpoint + token + schema version fits. the daw state, the audio, the canvas pixels never ride in irc — they live on the engine and the client fetches them there.

fallback is decided per payload type and recorded in the registry, not assumed globally:

- streaming: full final message at end (existing rule, unchanged).
- vector / ui / session descriptors: nothing at all to a dumb client through the protocol.

### 16.3 first use case: collaborative daw session in a channel

the flow, as oz described it:

1. user joins a channel where a session is advertised.
2. user sends a join message — form undecided: a bot command like `!daw join <session>`, a ctcp `daw-join`, or a cap-negotiated handshake. see open questions.
3. a bot or session service replies — a notice back to the user — with the session endpoint, a one-time token, and the schema version.
4. the specialized client connects its daw session to that endpoint. irc is out of the loop from here on.
5. the session renders inside the client: piano roll / mixer panel / whatever the frontend schema describes, in-channel, alongside the chat.

capability negotiation: the client advertises it can render a daw session; the session descriptor names the schema version, so an old client can decline cleanly instead of rendering garbage.

permissions: map irc's existing trust hierarchy onto the session. ops and voice become who can edit what. no new auth system — the channel's modes are the session's permissions.

sync: the daw engine already has what a collab session needs — multi-client sync + crdt + sse + a transaction log (built dec 2, go-all-out milestone). the transaction log is the shared truth; irc only points people at it. a collab session is the daw's anarchy mode with more than one person in it.

what irc never does: carry audio, carry daw state, carry sync traffic. rendezvous only.

### 16.4 daemon overhaul

the daemon design grows with the scope:

- from a streaming daemon (routes stream lifecycle, enforces stream limits) to a session / rendezvous daemon (routes typed payloads from the registry, holds session advertisements, answers join / negotiation, enforces the dumb-client invariant for every payload type, not just streams).
- what stays from this spec: the §3 principles (one msgid one message where messages apply, dumb clients get the final or nothing, throttle at the sender / enforce at the server), the §9 limits shape (per-type budgets, per-sender and per-channel caps), the §10 fallback matrix shape (extended per payload type).
- what changes: the daemon needs a payload registry, a session directory, and a join/negotiation path. none of that exists in the v0.1 / v0.2 streaming design.

### 16.5 open questions for oz

1. **name:** does the project stay "streaming-irc", or get a new name for the rescoped daemon?
2. **repo home:** does this section live in the streaming-irc repo (a branch), the drive repo copy, or a new repo when the daemon splits?
3. **session descriptor wire form:** ctcp verb, tagged privmsg, or a new verb?
4. **join form:** bot command (`!daw join`), ctcp, or cap-negotiated handshake?
5. **session announcement:** is a human-readable plain-text line naming the session wanted at all, or should a session be entirely invisible to dumb clients?
6. **who answers the join:** a bot in the channel, a channel service, or the session engine itself speaking through a bot?

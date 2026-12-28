# la.playa automatic audio cache

provenance: `spec-provenance/player-audio-cache-provenance.md`.

oz, 2026-12-22 22:30 CST: "~65mb/hour still seems egregious. for audio
streaming we should probably add a notion of caching tracks so they can
be played offline maybe? we already support downloading for offline
play so".

two surfaces, one notion: **saved** = explicit download, pinned, never
evicted by the cache. **cached** = automatic, from listening, evictable
least-recently-played first. a cached track plays offline and replays
cost zero egress; it is not a promise the way saved is.

this file: web player sections written 2026-12-22 (tacitus, web slice).
the casu-deck half appends its own sections below the deck marker —
shared semantics are §1–§2, surface mechanics are per-surface.

## 1. shared semantics

- qualify: a track earns caching by being listened to, not started.
  listened seconds (real played time, seeks don't count) reach at
  least half the track and at least the play-count threshold
  (30s, or the whole track when shorter). skips and previews cache
  nothing.
- size guard: tracks over 25 mb never auto-cache (long lectures /
  mixes stay explicit-save territory).
- metered guard: where the platform reports data-saver or a 2g-class
  connection, auto-caching pauses. explicit saves are never gated.
- cap + eviction: automatic cache has its own cap (web default
  500 mb, settings-adjustable including off). over cap, evict
  least-recently-played cached tracks until it fits. saved downloads
  are outside this pool and are never eviction candidates; promoting
  a cached track to saved removes the cached copy (one copy on device).
- honesty: cached is labeled distinctly from saved everywhere it
  shows (glyph + word, never color alone), listed with its size, and
  clearable in one tap. if the os evicts bytes, the record reconciles
  away instead of pretending.

## 2. audit that motivated it (2026-12-22, web)

- `audio.casuconsulto.click` (caddy on ec2) sends **no
  Cache-Control** on track urls. verified live: `200`, etag +
  last-modified + accept-ranges, cors for tunes origin, range `206`
  correct, conditional request `304`. with no cache-control, browsers
  fall back to heuristic freshness (~10% of age since last-modified)
  and media-element range traffic largely re-fetches: a repeat play
  costs essentially the whole file again.
- catalog: 2,486 tracks, median duration 198s, mean 215s. at oz's
  observed ~65 mb/hour the average track is ~5.4 mb, so the 500 mb
  default holds roughly 90 average tracks — weeks of heavy rotation.
- egress reasoning: first qualifying play may cost one extra copy
  (see §3); every replay after that is zero. break-even is the second
  replay in the worst case, the first replay when the background fetch
  is served from the browser http cache. listening that never repeats
  a track pays the extra copy for nothing — the half-track qualifier
  and the cap bound that waste, and the setting turns it off.
- recommended server follow-up (not in this slice, ec2 caddy config is
  a separate surface): `Cache-Control: public, max-age=31536000,
  immutable` on audio files. track urls are content-stable (id in the
  filename); that alone would make repeat plays http-cache hits even
  where the service worker is absent, and make the §3 background fetch
  a guaranteed cache hit instead of a probable one.

## 3. web player (tunes.casuconsulto.click)

- store: Cache Storage `laplaya-audio-auto-v1`, records in IndexedDB
  `laplaya-device` store `autocache` (db v2; v1 stores untouched).
  separate from `laplaya-audio-v1` so eviction can never reach a
  saved download, and shell updates preserve both.
- no double-download design: the media element's range stream is not
  teed (reading a clone to completion would pull the whole file even
  when oz skips at 10s; reassembling ranges in the worker is a bigger,
  riskier machine, especially on ios). instead, when a play finishes
  or switches away and qualifies (§1), the page background-fetches the
  full file once with `cache: 'force-cache'` — served from the
  browser http cache when the just-streamed bytes are reusable there,
  one network copy when they are not — and stores it in the auto
  cache. one fetch at a time, deduped, failures silent (next
  qualifying play retries). oversize aborts mid-fetch at 25 mb.
- serving: service worker checks saved cache first, then auto cache,
  same 206 range slicing for both; a miss in both is network
  passthrough and stores nothing (caching is a page decision with
  listened-time knowledge, never a worker guess).
- lru: `last_played_at` on the record, refreshed on every finished
  play of a cached track; eviction plan is a pure function
  (tests/offline.test.js). the auto pool also respects the overall
  storage cap: saved + local bytes shrink the room auto may use.
- offline: queue skip logic treats cached as available, same as
  saved/local.
- ui: row badge `↺ cached` (italic) vs `↓ saved` (solid);
  /offline/ gains a cached section (meter, per-track remove, clear
  all); settings gains an auto-cache cap select (off / 250 mb /
  500 mb / 1 gb / 2 gb) beside the storage cap. lowering the cap
  evicts down to it immediately; off clears the cache.
- hooks: `PlayerOffline.notePlayed(track, listenedSeconds)` called
  from index-player `finishTrack()` and the track-page `ended`
  handler. crossfade, repeat-one, and queue advance all pass through
  finishTrack, so every finished play is judged once.
- ios: no network-information api — metered guard is inert there,
  size/cap guards still apply. cache storage + indexeddb quotas are
  browser-granted and evictable under pressure; records reconcile
  against cache keys on load, same as saved.

<!-- deck half appends below this line -->

## 4. casu-deck la.playa module (lenovo, go daemon + wpf shell)

oz, 2026-12-22 22:31 CST: "it's not just the browser there's also
the local casudic [casu-deck] player playing audio and that would
need its own specific caching mechanism."

### audit (2026-12-22, deck + ec2 logs)

- how deck streams: go daemon (`laplaya.exe`) plays the library
  `audio_url` (audio.casuconsulto.click) as progressive http with
  range-restart seek; station mode plays
  `api.casuconsulto.click/player/radio.mp3`. nothing stored by
  default since dec 14 (oz: download-before-play was the bug).
- existing cache before this slice: opt-in `[audio]
  stream_cache=1` teed a byte-0 stream to
  `<cache_dir>/stream-cache/<sha256(url)[:8]>.mp3`, completed file
  served later plays. but: unbounded (no cap/LRU/index), no
  per-track cap, no pin/download, no ui indication (status
  `stream_kind` parsed by wpf, never rendered), cache ignored
  when the toggle was off, and station radio + stream_cache grew
  a `.part` forever. stream GETs carried no user-agent (go
  default), so deck audio was unattributable in server logs.
- egress attribution, ec2 caddy access logs 2026-12-22 18:13Z →
  12-23 04:33Z (12:13–22:33 CST, ~10.3h, all retained logs):
  audio host 330.6 mb total, of which **303.8 mb was
  Reflectionbot/1.0** (81 full-file GETs from 16.216.94.x) and
  24.5 mb an iphone; **zero deck audio** — no go-http-client or
  casu-deck user-agent on the audio host, no radio.mp3 fetches.
  the deck daemon was alive the whole window (20.6k
  /player/command+/player/now polls, 0.6 mb) but not playing.
  hourly totals (audio 20–51 mb + api 11–30 mb ≈ the observed
  ~65 mb/hr) are mostly crawler audio + api self-polling
  (/blog/posts.json 81.6 mb from ec2 itself). conclusion: deck
  streaming was **not** part of dec 22's 65 mb/hr; the crawler
  is the audio-egress story that day, deck caching is for
  repeat-play egress + offline, not the observed burn.
  evidence level: direct caddy log aggregation on ec2.

### deck mechanics (implemented 2026-12-22, casu-deck repo)

shared semantics §1, deck naming: **saved = pinned** (verb
`cache-pin`, palette "pin / download track"), **cached** =
auto-cache tee. differences named, not faked:

- qualifier: the tee only completes on clean EOF of a byte-0
  stream, and the producer back-pressures ~4s ahead, so a skip
  discards the partial — completion ≈ listened-through, the
  deck equivalent of the half-track rule, with zero extra
  egress (no background re-fetch like web §3). seek-restarted
  plays don't tee.
- opt-in stays: auto-cache default off is oz's dec 14 ruling
  ("nothing downloaded by default"); §1's cap/eviction apply
  when `[audio] stream_cache=1`. saved/pinned is independent
  of the toggle.
- store: `<cache_dir>/stream-cache/<hash>.mp3` (unchanged
  layout; pre-existing files adopted) + `index.json` sidecar
  {url, track_id, title, bytes, pinned, plays, cached_at,
  last_played_at}. missing/corrupt index rebuilds from disk;
  missing file drops its record (pinned intent survives and
  re-downloads on next pin).
- cap + eviction: `stream_cache_max_mb` default 2048 (desktop
  disk; web default 500), options-ui adjustable, LRU by
  last-played with play count breaking ties, enforced on tee
  completion, unpin, and daemon startup (stale `.part` swept).
  saved/pinned outside the pool, never evicted.
- size guard: `stream_cache_track_max_mb` default 25 (shared
  §1); known-length oversize never tees, unknown-length tee
  abandons past the cap while playback continues. station
  radio never caches. explicit pin bypasses the per-track cap.
- metered guard: n/a desktop (no platform signal); named
  exception.
- offline: cached (toggle on) and saved (always) serve from
  disk, `stream_kind=cache`; corrupt cache file drops and
  falls through to http.
- ui: bar subtitle text label, never color alone — `↓ saved` /
  `↓ downloading` / `↺ cached` / `local file`, nothing for
  plain streaming. status `audio_cache` {enabled, tracks,
  pinned, bytes, pinned_bytes, max_bytes, track_max_bytes,
  current}. verbs `cache-pin` / `cache-unpin` (current track
  or {track_id}) / `cache-status`.
- attribution: stream + pin-download GETs send
  `user-agent: casu-deck-daemon/<version>`.
- owed device proof (oz/lenovo): pin a track from the palette,
  see `↓ saved` in the bar, replay with network down; enable
  stream_cache in options, play a track through, replay shows
  `↺ cached` and ec2 log shows no second audio fetch. ci
  builds/tests the wpf half; go tests cover cap/LRU/pin/
  offline/ua locally.

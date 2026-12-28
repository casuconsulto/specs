# gmod media player — rip-and-play youtube + jellyfin, no provider player

provenance: `spec-provenance/gmod-media-player-provenance.md`.

status: ratified 2026-12-26; slice 0 answered, slice 1 built and
proven end-to-end on oz's lenovo 2026-12-26 (host backend, youtube
rip, webm playback in stock cef). slice 2 jellyfin library built 2026-12-26 (backend source,
shelf/cases/room kit; dedicated .bsp later), oz test owed.
deployed preview at gmp.preview.casuconsulto.click (socket-activated,
driver token verified live). open empirical blocker: youtube
bot-checks both hosted-box ips (ec2, cloudzy) even with a po-token
provider; resolve/fetch proven from a residential-shaped egress (vm)
but not from the preview host. search works from the preview host.
backend placement settled by oz 2026-12-26 21:48 cst: backend on the
host computer (lenovo first) — the release shape, not a stopgap.
windows host package built same night: zip with gmpd.exe, deps fetch
(yt-dlp + ffmpeg into tools/), secret generated locally, https via
tailscale serve on :8443 (443 root left to other services). jellyfin
probe also landed 2026-12-26: webm transcode confirmed (below), so
the header line "jellyfin probe still owed" is stale.

provenance: [provenance/gmod-media-player.provenance.md](provenance/gmod-media-player.provenance.md)

## idea in one paragraph

a garry's mod addon that plays video on an in-world screen without ever
embedding a provider's player. a small backend service resolves a youtube
url to an actual media file (yt-dlp + ffmpeg remux, cached), or resolves a
jellyfin library item to a stream, and serves plain media over https with
range requests. the addon loads one tiny self-owned html page containing a
bare `<video>` element pointed at that file. the gmod server owns the
playback clock and the queue; every client seeks to the server's offset.
youtube's player, its codec negotiation, its ads, its error states, and its
javascript never enter the room. jellyfin is the same player surface with a
library behind it instead of a url box.

## why the existing shape fails

the established addons — samuel maddock's media player (mit), its
community continuation media player redux, and the cinema gamemode lineage
(pixeltail, now cinema fixed edition) — all share one architecture: a
per-service lua adapter that loads the provider's own embed page in a
`DHTML` panel and drives it with javascript. playback quality is therefore
whatever the provider's player does inside gmod's embedded chromium.

that embedded chromium is the weak joint:

- stock gmod ships cef 86 (chromium 86, 2020) on windows; linux main/dev
  still ships awesomium (chromium ~17), linux x86-64 ships cef 80.
- valve's cef build is compiled without proprietary codecs. stock `DHTML`
  panels cannot decode h.264 video or aac audio — which is to say, mp4 as
  normally produced does not play on a stock install.
- the community fix, gmodpatchtool (formerly gmodcefcodecfix), replaces
  cef with a chromium 137 build with `proprietary_codecs=true`. it is
  client-side, per-player, opt-in, and it re-enables site isolation,
  which breaks addons that call `AddFunction` / `QueueJavascript` /
  `RunJavascript` before the page begins loading.
- youtube has also dropped the old encodings the original media player
  relied on, which is what broke it on the default branch.

consequence: any design whose media is h.264/aac silently requires every
viewer to have patched their game. that is a support burden and an
exclusion, not a default. this spec treats stock cef as the target and
patched cef as a capability upgrade, never a requirement.

## the codec decision (load-bearing)

the canonical rendition is **webm: vp9 video + opus audio**, because that
pair decodes in stock cef 86 and youtube already publishes it — the rip is
a download plus a container remux (`ffmpeg -c copy`), not a transcode.
vp8 + vorbis is the fallback pair for sources with no vp9. av1 is not
assumed: cef 86's av1 support is not something to bet a screen on without
the slice 0 probe.

- default cap 720p. a screen texture in-world rarely justifies 1080p, and
  every viewer pulls their own copy of the stream, so bitrate multiplies
  by audience. the cap is a server convar, not a constant.
- format selection prefers `bestvideo[height<=720][vcodec^=vp9]` +
  `bestaudio[acodec^=opus]`, falling back down the vp9/vp8 ladder before
  it ever considers a transcode. a source with only h.264 (rare, old
  uploads) gets transcoded to vp9 by the backend, queued as a slower job
  and labeled as such in the queue ui.
- each client probes `video.canPlayType()` for the canonical pair and for
  h.264/aac on first use and reports the result to the server. the probe
  result is shown in the player ui (stock / patched) so a black screen is
  diagnosable from inside the game. slice 1 serves one rendition to
  everyone regardless; per-client rendition selection is a later slice
  only if the probe data says the audience is actually split.
- the player page is ours: one html file, one `<video>`, a javascript
  bridge (`AddFunction` callbacks registered after document load, so the
  page works under both stock cef and gmodpatchtool's site isolation).
  no provider javascript, no tracking, no autoplay policy fights — the
  page is loaded by the addon and told what to play.

## shape

three parts, one contract between each pair:

1. **addon** (glua, `casuconsulto` org repo, name open) — a spawnable
   screen entity, a queue, server-authoritative playback state, a request
   ui (paste url / browse jellyfin), and the player page. client lua owns
   the `DHTML` panel, reads its html material, and draws it on the screen
   entity; the panel is pooled and reused, not created per video.
2. **backend** (go, per house convention) — resolves urls and library
   items to media, downloads/remuxes/caches files, serves them with range
   support, and holds every credential. the addon never sees a jellyfin
   token or a youtube cookie; clients never see either.
3. **sources** — adapters behind one backend interface: `youtube`
   (yt-dlp), `jellyfin` (api client), and later `direct` (a plain media
   url the backend fetches and normalizes). a source turns a request into
   `{title, duration, thumbnail, rendition}` or a typed failure.

the backend is a separate process from the gmod server and from every
client. it can run on the same box as a dedicated server, on a home
machine, or on a hosted box; the addon only needs its https base url and
a shared secret. where it runs for any given group is an open call below,
because egress is the real cost: a 720p vp9 stream is roughly 1–2.5
mbit/s per viewer, so a two-hour film for four viewers is on the order of
4–9 gb of egress from wherever the backend lives.

## contract

### playback state and sync

- the gmod server is the only clock. state per screen:
  `{item, state: playing|paused|buffering|idle, started_at (CurTime),
  offset_at_start, rate}`. a client's target position is
  `offset_at_start + (CurTime() - started_at) * rate` while playing.
- state changes (play, pause, seek, skip, queue edit) are server lua
  decisions broadcast over `net` messages; clients never originate
  position truth. every `net.Receive` handler re-checks permission
  server-side and rate-limits per player — no handler trusts client-sent
  values, and nothing received over the network is ever fed to
  `RunString`/`CompileString`.
- drift correction is tiered: under ~0.25s, ignore; 0.25–2s, nudge
  `playbackRate` (0.95 / 1.05) until converged; over 2s, hard seek.
  thresholds are convars. cef's `currentTime` on a playing video is
  known-unreliable (gmod-html issue #6982), so the client treats its own
  reported position as approximate and the server clock as truth; slice 0
  measures how bad the reporting actually is before thresholds are tuned.
- late joiners and players who walk into range get current state on
  request and seek straight to the live offset. nobody waits for a
  restart, nobody hand-syncs two players.
- buffering is a first-class state, not an error: when a queued item is
  still downloading/remuxing, the screen shows title, thumbnail, and
  progress; playback starts when the backend marks the rendition ready,
  or earlier only if progressive serving proves reliable in slice 0.

### backend api

all endpoints require the shared secret (`Authorization: Bearer …`) except
signed media urls, `GET /health` (unauthenticated minimal, driver
verification), and `GET /.deploy-token` (public deployment nonce). json in/out; field names are the contract and get
contract tests.

- `POST /resolve` `{source, url|item_id}` → metadata + a job id, or a
  typed error (`unsupported`, `private`, `too_long`, `unavailable`).
- `GET /jobs/{id}` → `{state: queued|fetching|remuxing|ready|failed,
  progress, error}`. polling at a polite interval from server lua via
  `http.Fetch`; no websocket requirement in slice 1.
- `GET /media/{rendition_id}?sig=…&exp=…` → the file, `Range` honored,
  correct `Content-Type: video/webm`. signatures are short-lived and
  bound to the rendition, so a leaked url is a leaked viewing window, not
  a public catalog.
- `GET /jellyfin/libraries`, `GET /jellyfin/items?parent=…&search=…` →
  browse/search results normalized to the same metadata shape.
- `GET /health` → version, yt-dlp version, cache size, queue depth. the
  addon surfaces backend-down as a screen state, not a lua error.

### youtube source

- yt-dlp is invoked as a subprocess with an argv array, never a shell
  string; the url is validated to a youtube host and a single video id
  before it reaches yt-dlp. playlists are out of slice 1 (a playlist url
  resolves to its first video only if that is unambiguous, else a typed
  error — open call).
- caps, all configurable: max duration, max file size, max concurrent
  jobs, per-requester cooldown. a request that exceeds a cap fails at
  resolve time with the reason shown in the queue ui, not after a
  download.
- cache key is video id + rendition parameters. a second request for the
  same video is a cache hit and starts immediately. eviction is lru by
  total bytes with a configured ceiling; eviction never deletes a
  rendition currently playing on any screen the backend knows about.
- age-gated / members-only / region-locked videos fail typed. the backend
  does not carry a logged-in youtube session in slice 1; whether it ever
  should is an open call with account-risk attached, not a default.

### jellyfin source

- the backend authenticates to jellyfin (`POST /Users/AuthenticateByName`
  or an api key) and keeps the token server-side. browse goes through
  `/UserViews` and `/Items`; playback negotiation through
  `POST /Items/{id}/PlaybackInfo` with a device profile that declares
  only what stock cef can decode (webm container, vp9/vp8 video,
  opus/vorbis audio).
- the open technical question is whether jellyfin will actually emit that
  profile — direct-play a webm file as-is, remux to webm, or transcode to
  vp9/vp8 — or whether its transcoding pipeline only realistically
  produces h.264/aac hls, which stock cef cannot play. slice 0 includes
  answering this against a real jellyfin server before the jellyfin slice
  is designed around an assumption. if jellyfin cannot emit a stock-safe
  stream, the fallback is the backend pulling jellyfin's stream and
  transcoding/remuxing it itself with ffmpeg — workable, but realtime
  vp9 encode is expensive and vp8 or a lower cap becomes the honest
  setting. that trade is decided with numbers, not vibes.
- stream urls handed to clients are backend proxy urls with signatures,
  never jellyfin urls carrying `api_key`. progress reporting
  (`/Sessions/Playing`, `/Progress`, `/Stopped`) is sent by the backend
  so watched-state and resume points stay true in jellyfin.
- subtitles: jellyfin subtitle streams are exposed as a selectable track
  rendered by the player page (`<track>` / vtt) in the jellyfin slice;
  youtube captions are a later slice via yt-dlp subtitle download,
  converted to vtt by the backend. neither is slice 1.

### the request computer (youtube browsing as a place)

the youtube request surface is a physical computer in the world: a desk,
a monitor, a keyboard. to queue something you walk to it, look at the
keyboard, and type what you want to watch; the monitor shows the search
and results as you type, and picking a result queues it on the linked
screen. typing is the ritual the same way picking up a case is — the
request happens in the room, visible to everyone in it, not in a private
menu. a fast path (chat command / menu) may exist as the shortcut, the
same way search is the shortcut to walking the shelves; the computer is
the default surface.

results layout: list left, selected pane right — big thumbnail plus
title/channel/length of the highlighted result, updating as the
highlight moves. capture starts at the computer only; screen use
queues the highlighted result or toggles play/pause, never typing.

results interaction: the wheel is what scrolls the list — captured
for the whole results phase, never weapon switch; look-hover sets the
highlight only when aim moves to a new row and never fights the wheel.
left click on the screen selects, e selects too.

no menu at all: look at the computer, press use, and keystrokes are
captured in-world until enter — characters appear in the search
interface on the tv as typed, enter submits, results page draws on the
tv and is interacted with by looking at it. escape releases capture.
the derma panel is retired as the input surface.

screen tool (built 2026-12-26): a toolgun-style tool draws the display
surface — click the top-left corner, click the bottom-right corner
(two clicks; drag-release made unintended proportions), preview
rectangle follows aim between clicks, right-click/esc/tool-switch
cancels a pending corner. a pane of that size appears on the wall,
video letterboxed centered inside it. projector setup on any wall, tv
entity is just the preset. drawn panes link to the same queue/computer.

multi-pane: every screen/pane mirrors the same queue/clock. default
audio is nearest-pane only — one shared panel/video/audio source per
client, its texture drawn on every quad, volume from the nearest
pane, late-drawn panes join mid-video at the server-clock offset.
`gmp_pane_audio all` restores per-pane panels (each pane its own
audio source, desync chaos opt-in), capped at 8 panels.

diegetic rule: any random person walking up can see what you are doing
in the world, no private menus. the search surface replicates the
visuals of a video streaming website — query typed letter by letter,
thumbnails and titles popping up, selection, loading — without
embedding the provider's own page. interaction split: type the query at
the computer, then interact with the screen itself for the rest: look
at a result and use to select it, scroll the list while looking at it.
an all-on-screen variant (button by the screen enables search mode) is
acceptable where no computer is spawned; the tv remains the display
either way.

the request computer is connected to the screen like a pc over hdmi:
using the computer puts the search interface on the tv itself, results
render on the tv, selection happens there, and the tv shows a loading
state ("now loading...", title, progress where known) from queue until
playback starts. the computer monitor mirrors or idles; the tv is the
display. loading state is part of the screen at every stage — resolving,
fetching, buffering — never a silent black rectangle.

search over playback is a layer, not an input switch: searching while
a video plays shrinks the playing video to a corner picture-in-picture
(same video element, css resize only, source never reloads, server
clock keeps running), now-playing title captioned in the corner.
selecting a result queues it next — play-now only via skip — and the
tv footer says so ("e queues next"). a queued item loading under
current playback shows as a small indicator, never a full-screen
takeover; full-screen loading is only for when nothing is playing.
escape/tab leaves search and returns to the full video, query
preserved hidden for resume at the computer.

### the library analog (jellyfin browsing as a place)

the jellyfin library is presented as a physical library you walk into, not
only as a menu. both forms ship: a dedicated library level, and the
generated shelves/cases as spawnable furniture usable in any map. the
generated pieces are themed and built around the level's look, but nothing
about them requires the level — the level is the home, not a dependency.
shelves in the world hold movie cases; each case is an
entity carrying its item's poster art and title. picking a case up — or
using it in place — is the selection gesture: the case is what gets
queued or played on the linked screen. browsing is walking the shelves.

- shelves are organized the way a real shelf is: by library, then genre /
  decade / alphabetical runs, with end-cap signage rendered as text.
  a search box still exists in the request ui for when walking is not the
  point; the shelf is the default surface, search is the shortcut.
- a case shows poster (jellyfin primary image), title, year, runtime, and
  watched/resume state on its spine or back. using a case opens its
  detail — overview, cast, resume point — before anything plays; a second
  deliberate action (insert / play) starts the stream. picking a thing up
  to read the back is not the same act as putting it in the player.
- the selected case has a physical state while its item plays: it sits by
  the screen / in the player, and returning it to the shelf is how you
  stop or eject. queueing is a stack of cases by the screen, in order,
  visible to everyone in the room — the queue is furniture, not a list
  only one player can see.
- series are box sets: one case per season or one box per series with
  episode discs inside; the episode pick happens on the case, not in a
  menu tree. exact granularity is an open call.
- performance is the design constraint, not an afterthought: poster art
  is fetched through the backend, cached client-side as image files, and
  drawn as materials — never one `DHTML` panel per case. shelves page or
  stream cases by distance, poster resolution is capped, and a shelf of
  a thousand-item library is a room you walk through in sections, not a
  thousand entities spawned at once. slice 2 includes a case-count /
  fps budget measured on a real library before the shelf layout is
  committed.
- the youtube source gets the same furniture treatment where it makes
  sense: a queued youtube item is a blank labeled case / tape in the
  stack, so both sources read as objects in the room. it does not get
  shelves — there is no library to shelve.

### audio

- `<video>` audio in a `DHTML` panel is not spatialized by the engine.
  the addon attenuates volume by listener distance to the screen
  (lua computes, javascript applies), with per-player volume and mute
  convars and a mute-when-unfocused option. that is the slice 1 answer
  and it matches what the existing addons do.
- true positional audio would mean splitting audio out to
  `sound.PlayURL` with a 3d channel and keeping two clocks in agreement;
  named here as a possible later slice, not assumed.

### permissions and abuse posture

- who may queue, skip, seek, and clear is server configuration: everyone /
  screen owner / admin, per action. defaults are permissive for a private
  server and restrictive enough that a public server is not an open
  ripper by accident.
- the backend is private infrastructure. it serves signed urls to one
  group's screens; it is not a public youtube-download service, publishes
  no catalog, and keeps no index of what was watched beyond its cache.
  cache contents are deletable on demand, per item and wholesale.
- the workshop addon, if it ever ships there, contains no backend address
  and no credentials; self-hosting the backend is documented in the repo
  readme so any server owner can run their own. shipping a hosted backend
  for strangers is explicitly not part of this spec.

## slice 0 results (gmod half, 2026-12-26, oz's lenovo, stock 64-bit)

- cef is chromium 86, stock. `canPlayType`: vp9+opus "probably",
  vp8+vorbis "probably", av1+opus "probably", h264+aac "" (empty).
  h264/aac mp4 fails with media error 4 (src not supported), exactly as
  predicted. the webm substitution is confirmed necessary and sufficient
  on stock installs.
- vp9 and vp8 both play from an https range server; seek to 60 lands
  frame-exact (seeked event at 60.015 against a 60.000 server offset).
- `DHTML` hangs forever loading `http://127.0.0.1` — panel never paints,
  `loading` never clears. https on a real host loads immediately. media
  and player page must be https in every deployment shape, including
  self-hosted on the same machine as the client.
- `currentTime` reporting is unreliable after seek: reported position
  raced ahead of the server clock by seconds within a few samples
  (drift +2.2s growing to +8.7s, +9.4s) while pre-seek samples held a
  near-constant offset. playback itself looked and sounded normal
  throughout (oz, same run): the reported clock lies, the video does
  not. server clock is truth, client position is approximate, and
  slice 1 drift correction must not chase reported position naively —
  correction anchors on seek/play events and server time, not on
  `currentTime` samples.
- dev loop that works: dev-fetch bootstrap addon pulling lua from github
  raw (`gmp_reload`), media/player on a preview https vhost with range
  support. per-iteration grants are dead.

jellyfin probe (2026-12-26, jellyfin 12.4.0 on oz's lenovo, three test
items h264/hevc/mp3-audio): best case. a webm-only device profile gets
`SupportsTranscoding=true` with an http `stream.webm` transcoding url,
`VideoCodec=vp9,vp8&AudioCodec=opus,vorbis`, for every item. jellyfin
does the transcode; the backend proxies it and never transcodes
jellyfin media itself. auth note: 12.4 wants the api key in
`Authorization: MediaBrowser ..., Token="..."`; `X-Emby-Token` and
`api_key=` query both 401.

still owed from slice 0: ten-minute drift run, texture/fps cost at
720p, patched-cef behavior.

## slices

0. **proof spike** (local gmod, no repo commitment beyond notes): a
   throwaway addon entity whose `DHTML` panel plays a vp9/opus webm from
   an https range server; measure seek accuracy, `currentTime` reporting,
   drift over ten minutes, texture update cost at 720p, and behavior on
   stock cef vs gmodpatchtool. in parallel, probe a real jellyfin server
   with a webm-only device profile and record what `PlaybackInfo`
   actually returns. slice 0 answers: does the canonical rendition play,
   does sync hold, can jellyfin feed it.
1. **youtube rip-and-play**: backend resolve/fetch/remux/cache/serve;
   addon screen entity, queue, server clock, drift correction, request
   ui. one screen type, sandbox-friendly. this is the proof the whole
   idea stands on.
2. **jellyfin library-and-play**: the library analog — shelves, cases,
   pick-up-to-inspect, insert-to-play, queue as a case stack — plus
   search in the request ui as the shortcut. playback through the
   backend proxy, progress reporting, subtitle track selection. shape
   depends on slice 0's jellyfin answer and on the case-count/fps budget
   measured against a real library.
3. **polish**: captions for youtube, per-client rendition selection if
   probe data warrants it, playlist handling, workshop packaging with
   self-host docs, contribution back upstream where a fix belongs to the
   existing addons instead of this one.

## distribution shape (settled 2026-12-26)

one host runs the backend and hosts the gmod server (or a dedicated
server points at their backend). joining players install nothing by
hand: gmod sends the addon lua to clients automatically on join
(workshop collection or fastdl), each client renders the screen locally
in its own cef, and media streams from the host's backend to every
client. the backend is the host's machine because it holds credentials,
cache, and egress; clients hold nothing. a player who wants their own
library runs their own backend for their own server — hosts are
per-group, clients are everyone who joins.

## open calls

- project name and repo name (`casuconsulto` org either way); license
  (mit matches the ecosystem this sits beside).
- where the backend lives for the first real users: hosted box (egress
  cost, always-on), the host player's own machine (free, only up when
  they are), or each group self-hosts. this decides whether slice 1
  needs multi-tenant secrets or one shared secret.
- quality cap default: 720p as specced, or 1080p for film nights with
  the egress bill named.
- cache ceiling and retention: how many gb, how long, whose disk.
- playlist urls: reject, first-video-only, or queue-the-playlist.
- a logged-in youtube session for age-gated videos: account risk vs
  coverage; default no.
- whether the screen entity is a tv prop, a resizable panel, a theater
  screen, or all three; and whether this ever becomes a gamemode
  (cinema-shaped) rather than an addon. addon-first is the draft
  position. library form is settled: dedicated level plus generated
  shelves/cases themed around it, usable anywhere.
- library analog details: case granularity for series (box per series vs
  case per season), shelf organization default (genre / decade /
  alphabetical), and how much of the pick-up/inspect/insert ritual is
  mandatory vs a fast path for people who just want the movie on.
- copyright posture beyond the private-infrastructure stance above:
  what, if anything, is said publicly about the youtube source, and
  whether the backend repo is public code with the rip path included or
  the rip path is a documented-but-separate component.

## references

- samuelmaddock/gm-mediaplayer — the original addon, mit; per-service
  browser embeds in `DHTML` panels.
- PurrCoding/gm-mediaplayer (media player redux) and PurrCoding/cinema
  (cinema fixed edition) — current community continuations; both note
  playback depends on the cef codecs in the player's install and
  recommend gmodpatchtool.
- solsticegamestudios/GModPatchTool — cef 137 replacement with
  proprietary codecs; site-isolation breaking change for early
  javascript calls; lua detection snippet via `canPlayType`.
- gmod wiki, html web engine — cef 86 stock on windows, awesomium on
  linux main/dev, known media issues including unreliable `currentTime`.
- jellyfin api — `AuthenticateByName`, `/UserViews`, `/Items`,
  `POST /Items/{id}/PlaybackInfo` with device profile, direct stream vs
  transcoding url, `/Sessions/Playing*` progress reporting.

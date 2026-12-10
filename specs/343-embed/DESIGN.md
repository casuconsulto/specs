# 343 embed for la.playa — survey + design

survey date: 2026-12-09 ~22:15 cst. status: SURVEY + DESIGN ONLY. the build
(embded variant code, branch, preview deploy) is BLOCKED on an execution-risk
flag that fired when the repo was cloned — see "blocker" at the end. nothing
below was built, committed, or deployed.

## 1. source of truth: repo vs live — they have diverged both ways

- repo: ozmos343/343-engine, local checkout `~/workspace/343-engine`, main,
  remote `git@github.com:ozmos343/343-engine.git`. engine.js 3025 lines,
  118,910 bytes. index.html 487 lines, 24,262 bytes.
- live: https://343.casuconsulto.click. served engine.js 115,114 bytes,
  sha256 `0140dd86…` vs repo `fcdbf2f2…`. served index.html 25,626 bytes vs
  repo 24,262 bytes. diff: 155 lines engine.js, 23 lines index.html.
- the repo is NEWER in engine: local has the "343·Eternity Engine (343·E²)"
  rebrand plus a procedural fallback (`createProceduralFallback`,
  `addRuntimeImage`, drag-drop runtime images, `onImagesUpdated`, res.ok
  manifest handling) that live does not have. live still says
  "Ozmos-343 // Infinity Datamosh Studio & Sequencer".
- live is NEWER in page metadata: served index.html has full opengraph tags,
  apple-touch-icon, and the "OZMOS-343 // INFINITY STUDIO" title — none of
  that is in the repo's index.html.
- neither is a strict superset. before the embed (or any 343 redeploy) the
  divergence needs reconciling: og tags into the repo, redeploy live with the
  eternity engine. parent decision.
- image library: local `images/` is EMPTY (0 files) and there is no
  `manifest.json` in the repo. live serves `manifest.json` (200, 51,445
  bytes): total 271, landscape 28 / portrait 169 / square 74 — exactly the
  counts the ui labels show. the embed's images must come from the live
  served manifest/images (or the drive originals); they are not in the repo.
  `generate-manifest.js` rebuilds manifest.json from `images/` with node.
- the engine core is ~the same (155-line diff). this design is based on the
  repo (newer) engine. if the parent wants the embed to match live exactly,
  say so — the build base changes.

## 2. auto vj: it already exists

`PlaylistVJEngine` in engine.js, three modes:

- `loop` (default): the current dsl scene loops.
- `playlist`: cycles the 4 scene presets (cyberpunk 24s, vhs_ghost 20s,
  glitchstorm 16s, canibus_flow 30s) on scene end.
- `generative` (auto-vj ON): sequencer paused, `composeGenerativeScene()`
  every 16–32s — random fade style (perlin / macroblock / blend_if /
  slitscan), random stem swaps, random ascii palette + color + cell size,
  one random fx trigger + mosh burst. badge reads "VJ: AUTO-PILOT".

toggles that already exist: the 🎲 auto-vj button, key `v`, the playback-mode
select, and url params — `?autovj`, `?wallpaper`, and `?mode=wallpaper` all
call `playlistVJ.setMode('generative')` at boot (already wired in
`bootstrap()`).

automation that runs even without auto-vj: the director autonomously swaps a
random stem every 9s (`isAutonomous`, checkbox on by default), random-cycles
the fade style, lfo breathing (on by default, depth 0.45), and auto-fx-on-beat
(on by default — a detected beat triggers a random fx from the 10, bass
> 0.8 also fires a mosh burst).

consequence: "auto vj on by default" in the embed is not a new feature. it
is `playlistVJ.setMode('generative')` at boot — one call the embed variant
defaults to. no generative logic needs writing.

## 3. chrome-less: wallpaper mode is most of it, not all of it

- `?mode=wallpaper` / `?wallpaper` toggles `body.wallpaper-mode`. css fades
  the dock panels + orchestrator drawer to opacity 0 + pointer-events none.
  js has a `keep-topbar` variant for the top bar.
- what wallpaper mode does NOT hide: the floating ⚙ controls button
  (`#btn-hud-toggle`, fixed, z-index 9999, always visible) and the
  double-click-canvas toggle. the embed needs those gone too.
- cheapest faithful route: `embed.html` ships the SAME dom as index.html
  (same ids, so all of bootstrap's wiring runs unchanged — note bootstrap
  calls `getElementById(...).addEventListener` without null checks in
  several places, so a stripped dom would crash it), with css hiding
  `#studio-shell` + `#btn-hud-toggle` entirely. the canvas `#glcanvas`
  lives in `#viewport`, outside `#studio-shell`, so it stays visible.
  mouse tracker listens on window; in embed default mouse mode off (option
  to re-enable).
- the alternative (null-guarding every wiring call and building a minimal
  dom) is a bigger, riskier diff for no benefit. don't do it.

## 4. options interface

primary: url params (bookmarkable, shareable). runtime: postmessage from the
embedder (the only channel that crosses the iframe boundary), origin-checked.

url params (embed defaults in brackets):

- `embed=1` — chrome-less embed mode. implies the rest of the defaults.
- `autovj=1|0` [1 in embed] — generative auto-vj on/off.
  `vjmode=loop|playlist|generative` — explicit mode, overrides autovj.
- `scene=cyberpunk|vhs_ghost|glitchstorm|canibus_flow` — starting preset
  (ignored in generative mode after the first compose).
- `fx=chroma,ascii,vhs` / `fx=all` [all] — the fx pool the auto-fx-on-beat
  and generative composer may pick from. ten fx: chroma, scanlines, jpeg,
  dither, pixelsort, ascii, vhs, crt, bitcrush, slitscan.
- `gain=0.6` [0.6] — audio sensitivity, 0.05–2.5. `sensitivity` is an alias.
- `mosh=0.2` [0.2] — base datamosh smear, 0–1.
- `mouse=off|smear|xray|ripple|brush-*` [off in embed] — mouse mode.
- `speed=1.0`, `lfo=1|0` [1] — playback speed, lfo breathing on/off.
- `images=343` [343] — image source. v1 is the bundled 271-image manifest
  only; a custom manifest url is a later option, not v1.

postmessage (embedder → iframe, `{type:'343-viz', ...}`):

- `{cmd:'audio', data:<uint8array 128 bins>}` — frequency data, see §5.
- `{cmd:'set', gain|mosh|autovj|fx|scene|mouse|speed|...}` — runtime option
  changes, same names as the url params.
- `{cmd:'burst'}` — fire a mosh burst. `{cmd:'pause'}` / `{cmd:'resume'}` —
  suspend/resume the render loop when the viz is hidden.
- iframe → embedder: `{type:'343-viz', event:'ready'}` on boot,
  `{event:'error', message}` on webgl/manifest failure.

no counts or image lists are hardcoded anywhere in the embed: pools, filter
counts, and the filmstrip all derive from manifest.json at runtime (the
engine already does this; the embed must not reintroduce the literal 271 /
28 / 74 / 169 that index.html's filter buttons carry).

## 5. audio handoff — the one thing that needs new engine code

what the engine has today (`AudioEngine`, modes `off` / `mic` / `system` /
`lively`):

- mic: `getUserMedia` → `MediaStreamSource` → analyser (fftSize 256,
  smoothing 0.82) → bass/mid/treble from bins (bass first 8, mid next 40,
  rest treble) with a noise-floor gate + gain, plus beat detection (bass
  > 1.5× moving average, > 0.45, 320ms cooldown).
- system: `getDisplayMedia` tab-audio picker. needs a user gesture + picker;
  unusable headless inside an iframe.
- lively: `window.livelyAudioListener(array)` — an external array feed that
  computes the same three bands and sets mode `lively`; `update()` returns
  early for it. this is the precedent for the embed path.

what it does NOT have: any way to take an external <audio> element or an
external analyser. confirmed by reading the whole file — the audio path is
mic / tab-capture / lively-array only.

smallest change (mirrors the lively path, no new audio math):

- `AudioEngine.feedExternal(uint8array)` — stores the array, sets
  mode `external`; `update()` computes bass/mid/treble from it exactly the
  way the lively branch does, so beat detection + auto-fx-on-beat behave
  identically to mic mode. plus a postmessage listener in embed mode that
  routes `{cmd:'audio'}` into it.
- send frequency BINS (128 bytes/frame at ~30fps, transferable via
  postmessage), not precomputed bass/mid/treble — that keeps the engine's
  band computation, noise gate, gain, and beat detection as the single
  source of truth instead of duplicating them in the player.

who creates the analyser: la.playa (the embedder) owns the AudioContext.
on first play (the play tap is the required user gesture):

```js
ctx = new AudioContext();
src = ctx.createMediaElementSource(audioEl);   // audioEl = <audio id="player">
analyser = ctx.createAnalyser();
analyser.fftSize = 256;                        // match the engine's constants
analyser.smoothingTimeConstant = 0.82;
src.connect(analyser); analyser.connect(ctx.destination);
```

then a raf loop reads `getByteFrequencyData` and postmessages the array to
the viz iframe. pause → stop posting (or send `{cmd:'pause'}`); resume on
play. the viz degrades gracefully with no audio: bands read 0, the director
+ lfo + generative scenes keep the picture moving, fx-on-beat just never
fires.

HARD DEPENDENCY — player-side, wiring step (not this task):

`MediaElementSource` from a cross-origin <audio> outputs ZEROS unless the
media is cors-clean. both halves must land together:

1. caddy on audio.casuconsulto.click sends `Access-Control-Allow-Origin`
   (tunes origin, or `*` — the audio files are public, no credentials).
2. la.playa's `<audio id="player">` gains `crossorigin="anonymous"` —
   today it is `<audio id="player" preload="metadata">` (build.py:875, no
   crossorigin; track pages build.py:1271 likewise).

warning: adding `crossorigin` WITHOUT the caddy header breaks playback
entirely (the media fails to load). land both together. this is the same
cors dependency the offline/pwa spec already named for cached-audio
seeking — one fix serves both.

architecture consequence: deploy the embed ON the 343 project
(343.casuconsulto.click/embed/ or /viz/) and iframe it from la.playa.
then the manifest + images stay same-origin (the engine already loads
images with `crossOrigin='anonymous'`, but vercel static hosting sends no
acao headers, so cross-origin images would fail as webgl textures), and
the ONLY cors fix needed is the audio-origin one above. deploying the
embed under the tunes origin instead would flip the problem: audio
same-origin, images cross-origin, same amount of work, worse fit.

## 6. build list (for when the go-ahead lands)

1. reconcile repo ↔ live divergence (og tags into repo; redeploy live with
   the eternity engine) — parent decision, or the embed preview differs
   from live.
2. branch in 343-engine from local main (newer engine). commit frequently.
3. `embed.html` — chrome-less shell, same dom ids, css hides `#studio-shell`
   + `#btn-hud-toggle`; disables dblclick toggle; mouse off by default.
4. engine.js — embed options parsing (url params §4), postmessage audio
   feed + control channel, `AudioEngine.feedExternal` (§5), generative
   mode default in embed.
5. stage `manifest.json` + the 271 images for the deploy — they are NOT in
   the repo checkout (same deploy-set trap as the nov 27 hub note: copying
   only the code 404s the library).
6. preview deploy only (new vercel project or a path on the 343 project),
   node syntax check + isolated build, then parent browser check.
   no production deploy from this task.

## 7. proposed la.playa wiring (parent approval needed — NO player changes in this task)

- full-screen player gets a visualizer toggle; when on, the 343 embed
  iframe fills the fs player full-bleed as a background layer (controls
  float above it), `pointer-events:none` on the iframe in v1 so every
  control stays clickable.
- `index-player.js` creates the AudioContext + analyser on first play
  (reusing the play gesture), posts bins to the iframe each frame while
  playing; sends pause/resume with playback state; hides/suspends the
  iframe when the fs player closes.
- settings toggle for the visualizer (suggest default on; phone default is
  the parent's call — webgl fullscreen + analysis is fine on modern
  phones, but it is a battery cost).
- player-side changes for the wiring step: build.py `<audio>`
  `crossorigin="anonymous"` (shell + track pages), caddy acao on the audio
  origin, index-player.js analyser + postmessage loop, fs-player viz toggle
  + iframe, settings toggle.
- verification still owed after the build: real-browser check of the embed
  preview (canvas renders, auto-vj composes new scenes, fx fire on beats),
  then of the la.playa wiring (viz reacts to the actual playing track,
  survives spa navigation, pauses with playback, no cors errors in the
  console, iphone check).

## 8. what was verified / not verified

verified by reading (no browser, no execution — see blocker):

- engine.js read in full (3025 lines): shaders, 10 fx envelopes, ascii
  atlas + 10 palettes, 4 dsl scene presets, sequencer, recorder,
  audioengine, mousetracker, imagelibrary, renderer, director, playlistvj,
  bootstrap/wiring, main loop.
- index.html read in full (487 lines): canvas, studio shell, all panel ids.
- style.css wallpaper-mode rules read: panels/drawer fade to opacity 0.
- live manifest.json fetched: 271 total, 28 / 169 / 74.
- live-vs-repo diff computed (not executed): 155 lines engine.js, 23 lines
  index.html, hashes in §1.
- player audio tag checked (read-only): `<audio id="player"
  preload="metadata">`, no crossorigin — build.py:875, track pages:1271.
  `index-player.js:55` grabs it with getElementById.

NOT verified (all need the build + a real browser): that the embed renders,
that generative auto-vj composes, that the postmessage audio feed drives
bass/mid/treble + beat detection, that the cors fix unblocks the analyser,
iphone behavior. no syntax check, no isolated build, no preview deploy was
run — blocked, see below.

## blocker

when this task cloned ozmos343/343-engine, the result tripped an
execution-risk check: no running, building, testing, committing, deploying,
or copying of that content until a go-ahead. this task therefore did the
read-only survey + this design and stopped. the /tmp duplicate clone was
removed; the working checkout is `~/workspace/343-engine` (pre-existing,
main, never modified by this task). the parent needs oz's go-ahead to run
the §6 build list — same pattern as the retention-pond steps 3/5 flag
earlier tonight, where oz's "go" unblocked it.

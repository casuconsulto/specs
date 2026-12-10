# 343 eternity engine — mobile layout spec (draft)

date: 2026-12-10
status: draft for oz to poke at — no code changed yet
source: `~/workspace/343-engine/` — `index.html`, `style.css`, `engine.js`
live: https://343.casuconsulto.click/

## tl;dr

desktop stays exactly as it is. under a narrow-screen breakpoint the studio
becomes a full-bleed canvas with floating pills on top, a bottom tab bar,
and one sheet open at a time. auto-vj is on when it loads, so a first-time
visitor sees it alive instead of a static frame.

## the problem, as measured

- `style.css` has no `@media` query at all. it is a desktop studio shrunk
  onto a phone.
- `--left-width: 320px`, `--right-width: 330px`, `--top-height: 38px`,
  `--bottom-height: 180px`. on a ~390px phone the two side panels alone
  are 650px wide, so they overlap each other and the canvas.
- the top bar (`#top-bar`) crams the title, mouse fx selector, power
  slider, mirror button, five status badges, a clock, and twelve more
  buttons into 38px.
- touch does not work yet. `engine.js` `initEvents()` (~line 1832) only
  listens for `mousemove` / `mousedown` / `mouseup` on `window`. a finger
  drag on a phone does nothing to the canvas.

## locked decisions (from oz, 2026-12-10)

- auto-vj on load: yes.
- top pills: title + play + auto-vj + clean view. nothing else up top.
- top bar: no solid bar. pills float over the canvas, transparent gaps
  between them, each pill carrying its own dark blurred background so it
  reads over a bright frame. sits just below the notch.
- bottom tab bar with sheets for everything else, one sheet at a time,
  starting at half height so the canvas still peeks above them.
- audience: oz does not use it on his phone right now. this is for other
  people opening it on mobile — it has to read as "you can do something
  with this" from the first second, and every interface element has to
  be reachable, just not all at once.

## shape

```
┌─────────────────────────────┐
│ [343·e²]    [▶] [🎲] [👁]  │  ← floating pills, over canvas
│                             │
│                             │
│        canvas, full-bleed   │
│        (glcanvas, 100vw     │
│         x 100dvh)           │
│                             │
│  ┌───────────────────────┐  │
│  │ sheet, half height    │  │  ← one at a time, drag to expand
│  └───────────────────────┘  │
│ [stems] [fx] [film] [more]  │  ← bottom tab bar, always visible
└─────────────────────────────┘
```

- breakpoint: `@media (max-width: 768px)`. everything in this spec lives
  inside it. above 768px, nothing changes.
- canvas is always full-bleed. nothing is ever docked beside it on mobile.
- tap the canvas or swipe the sheet down and you are back to just the
  image. only one sheet open at a time — opening one closes the other.
- safe areas: pills sit below `env(safe-area-inset-top)`, tab bar above
  `env(safe-area-inset-bottom)`. use `100dvh`, not `100vh`, so the mobile
  browser chrome does not clip the canvas.
- touch targets: minimum 44px. faders and fx tiles get thumb-sized hit
  areas, not the desktop 9px text.

## top pills

four pills, reusing the existing controls (no new state, just new placement):

| pill | existing control | behaviour |
| --- | --- | --- |
| title | `.app-title` in `#top-bar` | short form on mobile (`343·e²`), truncated, not a button |
| play | `#btn-seq-play` | toggles the sequencer, ▶ play / ⏸ pause, same as desktop |
| auto-vj | `#btn-toggle-autovj` | toggles generative vs loop mode, same `playlistVJ.setMode()` call as desktop |
| clean view | `#btn-wallpaper-mode` | reuses `toggleWallpaperMode()` — hides pills + tab bar, canvas only |

- pills: transparent gap between them, each pill `rgba(10,12,18,0.8)` +
  `backdrop-filter: blur(20px)` (same treatment as the current top bar
  background, just per-pill instead of one solid strip).
- everything else currently in `#top-bar` is gone from the top on mobile:
  mouse fx selector, power slider, mirror button, the five status badges,
  the clock, rec, mic, gain, system audio, the three panel toggles,
  fullscreen. where each one lands is in the mapping below — nothing is
  deleted, it just moves.
- the five status badges collapse into nothing on mobile for v1. if a
  state pill is wanted later ("vj live" / "dsl idle"), it is a follow-up,
  not part of this build.

## bottom tab bar + sheets

four tabs. tap one, its sheet slides up over the bottom half. tap it again
or tap the canvas and the sheet closes.

### stems — `#panel-left`, restyled as a sheet

- same three stem cards (bed / texture / glitch lead) plus the master card,
  stacked vertically, same ids (`#stem-1-vol`, `#stem-2-vol`,
  `#stem-3-vol`, `#param-mosh`, `#select-fade-style`, `#btn-shuffle-all`,
  etc.). no logic changes, only layout: faders full-width, thumb-sized.
- the left panel's resizer (`#resizer-left`) is disabled on mobile.

### fx — `#panel-right`, restyled as a sheet

- the 28 fx tiles in a 3-column grid, inspector underneath whichever tile
  is selected (`#select-active-fx`, intensity / decay, `#fx-custom-options`,
  fire / latch). same ids, same behaviour.
- the mouse / brush rack inside this panel (`#side-select-mouse-mode`,
  strength, radius, mirror) is the home for brush picking on mobile —
  this is where the top bar's mouse fx selector moves to. a small brush
  picker on the canvas was discussed and dropped for v1: one home, in fx.
- the right panel's resizer (`#resizer-right`) is disabled on mobile.

### film — `#panel-bottom`, restyled as a sheet

- filter chips as a horizontal chip row (all / wide / square / portrait,
  same counts), filmstrip horizontal underneath (`#filmstrip-container`),
  same as desktop, just inside a sheet instead of a docked footer.
- the audio transport deck (vu meters, `#param-audio-gain`, mouse brush
  select) moves out of this panel into more — it does not belong in film.

### more — overflow sheet

everything that does not fit stems / fx / film, in this order:

1. audio: mic (`#btn-audio-mic`), gain (`#top-param-audio-gain` /
   `#param-audio-gain`), system audio (`#btn-audio-system`), vu meters.
2. orchestrator: opens the dsl editor (`#orchestrator-drawer`) full-screen,
   not as a half-height sheet — a dsl editor in a half sheet with a
   keyboard open is unusable. includes rec (`#btn-seq-record`), presets,
   export.
3. transport / view: shuffle all (`#btn-shuffle-all` is also in stems —
   one home only, keep it in stems, do not duplicate), fullscreen
   (`#btn-fullscreen`), clean view (same toggle as the top pill).
4. status detail: the five badges' state (audio, mouse, dsl, vj, clock)
   as plain text lines, for anyone who wants it. v1 can ship without this
   and add it later — flagging it so it is a conscious cut, not a loss.

## first-load behaviour

- auto-vj on. on narrow screens the studio starts in generative mode,
  the way the embed already does (`engine.js` ~line 3821:
  `playlistVJ.setMode('generative')` when no url option is given). the
  studio today only does that when `?autovj` is in the url (~line 2940);
  mobile adds: narrow screen counts as autovj-on unless `?autovj=0` is
  explicitly present.
- hint pill over the canvas: "drag to smear · tap fx to fire". fades after
  the first touch, never shows again that session. this is the "you can do
  something with it" affordance, alongside the tab bar being visible from
  the first second.
- no sheet open on load. first thing anyone sees is the image, alive and
  moving, with four pills and four tabs.

## touch (the prerequisite, not a polish item)

- replace the mouse-only listeners in `initEvents()` with pointer events:
  `pointermove` / `pointerdown` / `pointerup` (+ `pointercancel`), so
  mouse, touch, and pen all go through the same path. keep the same
  normalisation (canvas-relative 0–1 x/y, velocity, `clickWave` on down).
- `touch-action: none` on `#glcanvas` / `#viewport` while smearing, so a
  drag paints instead of scrolling the page. sheets keep normal scrolling
  — the canvas rule must not leak into sheet content.
- clean view restore: the desktop restore is double-click on the canvas
  (~line 2923). on mobile that conflicts with smearing, so v1 restore is
  the floating show-controls control (`#btn-hud-toggle`, already exists:
  "⚙ show controls" in wallpaper mode) — not a new gesture to learn.
  see open questions.

## what does not change

- desktop (`>768px`): pixel-identical. no panel, top bar, or orchestrator
  change outside the breakpoint.
- `embed.html`: untouched. it is already chrome-less with auto-vj on.
- all engine ids and state: the mobile layout re-parents / restyles
  existing panels, it does not rebuild them. no new fx, no new stems,
  no dsl changes.
- wallpaper mode on desktop: untouched.

## verification (before calling it done)

- [ ] 390px wide, portrait: canvas visible on load, auto-vj moving, four
      pills + four tabs visible, no horizontal scroll, no panel overlap.
- [ ] each tab opens its sheet at ~50% height with the canvas peeking
      above it; opening a second tab closes the first; tap canvas closes
      the sheet.
- [ ] finger drag on the canvas smears (pointer events), tap fx fires,
      stems faders move, filmstrip scrolls horizontally.
- [ ] clean view hides pills + tab bar; show-controls brings them back.
- [ ] hint pill shows on first load, fades after first touch.
- [ ] orchestrator opens full-screen with the keyboard usable, closes
      back to the canvas.
- [ ] desktop at >768px: unchanged — top bar, panels, and orchestrator
      exactly as before.
- [ ] `?autovj=0` on mobile still starts still (explicit override wins).

## open questions for oz

1. sheet height: 50% default, drag to expand to ~85%? or start at 70%?
   (50% keeps more canvas visible; 70% shows more controls.)
2. clean view restore: floating show-controls button (proposed, reuses
   `#btn-hud-toggle`) — or single-tap canvas, or both?
3. more tab: is the orchestrator happy living inside more, or does it
   want its own tab (five tabs) after all? five tabs on 390px is right at
   the edge of thumb-friendly, which is why it is inside more for v1.
4. status detail in more: ship v1 without it, or include the five badges
   as text lines from the start?
5. landscape phones: out of scope for v1 (portrait first), or does it
   need a landscape pass in the same build?

## build order (if approved)

1. pointer events + `touch-action` (touch has to work before anything
   else is testable on a phone).
2. breakpoint shell: pills + tab bar + sheets, panels re-parented, no
   logic changes.
3. auto-vj on load for narrow screens + hint pill.
4. clean view wiring + more sheet contents.
5. orchestrator full-screen on mobile.
6. verify on a real phone at 390px, then desktop regression check.

# trackist themes, palettes, nanoloop view + mobile layout — spec draft

status: draft for oz to check before any code moves. no build started.
date: dec 10, 2026. settled in the "trackist theme and palette customization" side chat.

## 0. tl;dr

trackist gets the most customizable graphics of anything on the site: 11 tracker reskin
themes, a deflemask-scale shared palette library under all of them, a real nanoloop
16-step 4x4 grid view (not just a skin), and a mobile layout built in from the start.
sequencing is engine first, then reskins in batches, nanoloop view last.

## 1. settled scope (oz's calls, dec 10)

- 11 themes, renoise as default. fasttracker ii, impulse tracker, protracker,
  milky tracker / openmpt, lsdj, famitracker, deflemask, sunvox, nanoloop, hub.
- nanoloop is both a theme and a real view.
- hub theme included. per the standing rule it gets no palette picker: its palette
  is the site language, font gohu, halftone + hard shadows.
- mobile-friendly mode/layout is in scope from the start, not a retrofit, per the
  standing mobile-early rule. verified at phone width early.
- discussion first: this spec gets checked before code moves.

## 2. the model (same as hardchats / player, settled dec 10)

- theme = a reskin. layout, chrome, borders, spacing, pattern grid treatment,
  preferred font. the reskins should actually feel like the tracker they're named
  after, not just a recolor.
- palette = a color scheme inside a theme. deflemask advertises 40 skins plus named
  color themes (jeiji, ricky, paper, coral, blowup, qbell), so "a whole bunch" means
  that scale, not 4 or 5.
- font follows the theme. a manual font pick after that sticks until the next theme
  change.
- palette choice persists per theme, like the player does.
- hub is the exception: no palette picker, no font picker. its palette is the site
  language.

## 3. palette token system (what makes "all of them" feasible)

hand-making 20–40 palettes ten times over is a combinatorial mess, so there is one
shared token set and one palette library. each theme decides how the tokens get
used: same palette, different tracker skin on top.

### 3.1 tokens

- background, panel background, panel border
- text, dim text, header text
- row line (pattern row separator), bar line (every 4/16-row emphasis)
- note, note octave emphasis, empty cell
- volume column, effect column, instrument column
- cursor (cell + row highlight), selection
- playhead / playing row, playing step (nanoloop)
- transport buttons, active tab, inactive tab
- accent (the one loud color a theme is allowed, e.g. renoise amber, hub yellow)

a palette is a value for every token. a theme is a mapping from tokens to the
chrome: which token paints the pattern grid background, how heavy the borders are,
row spacing, font, corner labels, that kind of thing.

### 3.2 the library

- target scale: ~40 palettes at v1, deflemask-style. seed with named ones first
  (jeiji, ricky, paper, coral, blowup, qbell are deflemask's own names — the
  library needs its own names, not copies of theirs, unless a palette is a
  faithful homage and says so).
- palettes live in one data file (registry, not per-theme copies). adding a palette
  is one entry, not ten edits.
- contrast floor, non-negotiable: note vs volume vs effect columns must stay
  distinguishable, cursor and selection must stay visible, playing row must read
  at a glance. a palette that looks retro and kills contrast is a bad palette and
  doesn't ship. check per palette, not per theme — the token set is shared, so a
  bad token value breaks all eleven themes at once.

### 3.3 settings + persistence

- settings ui: theme picker (11, with a short line each on what it is), palette
  picker (grid of swatches, current theme's palette remembered), font picker
  (theme default shown, manual override sticks until theme change).
- persistence in localstorage, following the keys already in use
  (`tracker_has_active_module`, `tracker_auto_seq_nav`): `trackist:theme`,
  `trackist:palette:<theme>`, `trackist:font` (empty = theme default).
- switching theme must be instant and must not touch the song. switching palette
  must be instant and must not touch the song.

## 4. the eleven themes

renoise is the current look, kept as-is, and becomes theme 1 rather than the
absence of a theme. each reskin below is a faithful-recreation job (standing rule,
nov 25): fonts, spacing, chrome, not just colors.

1. **renoise** — default. current look, amber accent, as it ships today.
2. **fasttracker ii** — dos, blue-grey, chunky borders, ft2's blocky pattern grid
   and its font feel.
3. **impulse tracker** — dos, it2's denser chrome, its status lines and panel
   treatment.
4. **protracker** — amiga. the 4-channel classic: its color handling, its
   unmistakable top bar and pattern area.
5. **milky tracker / openmpt** — the modern classic-tracker look: milky's clean
   grey-green, openmpt's windows chrome. one theme, two close cousins — the
   palette library is what separates them in practice.
6. **lsdj** — game boy, 4 shades. the hardest contrast case in the set: everything
   has to read in four greys. if a palette can't survive lsdj, the token set is
   wrong.
7. **famitracker** — nes-era, its dark grid and bright note colors.
8. **deflemask** — deflemask's own look as a theme, distinct from its palette
   library being the model for ours.
9. **sunvox** — sunvox's modular, dark, node-y chrome.
10. **nanoloop** — minimal monochrome, tiny corner labels like the original
    (channel upper left, parameter upper right), playing step darker. the theme
    version of the view in section 5.
11. **hub** — the site language. gohu font, halftone, hard shadows, hub yellow.
    no palette picker, no font picker. the "this is part of the site" option next
    to renoise as the "this is a tracker" default.

## 5. nanoloop step view (the functional piece)

nanoloop is a step sequencer, not a tracker: a pattern of 16 1/16 notes played
repeatedly, shown as a matrix of 4x4 squares with the currently playing step
marked darker. game boy / gba / ds / ios / android, oliver wittchow.

### 5.1 what it is

a real view inside trackist, alongside the pattern editor. pick a channel and a
pattern, get 16 steps in a 4x4 grid. tap a square to place or remove a note.
edit pitch and volume per step. it loops. it maps back onto a 16-row tracker
pattern, and edits in either view show up in the other.

### 5.2 behavior

- channel picker + pattern picker at the top, same channel/pattern the editor is
  on when you switch in.
- 4x4 grid, one square per step, row-major (steps 1–4 top row, 5–8 next, etc.).
  filled square = note present, empty = no note. currently playing step marked
  darker, like the original.
- tap a square: place a note (default pitch = last used / channel default) or
  remove it if present.
- per-step pitch + volume editing: tap a filled square to select it, then set
  pitch (note picker / octave stepping) and volume. the exact control is a
  design detail for the build, but it has to work by touch — no keyboard
  required.
- plays in the loop like any pattern. switching back to the pattern editor shows
  the same 16 rows, notes in the note column, volumes in the volume column.
- patterns longer than 16 rows: the view covers the first 16 rows. longer
  patterns stay in the full editor. (open question, section 8: page through
  16-row blocks, or cap at 16?)
- empty pattern: all 16 squares empty, tap to start sketching. this is the drum /
  melody sketchpad use: tap out a beat, open it in the full editor when it needs
  more than 16 steps or effects.

### 5.3 why it's also the mobile answer

the 4x4 squares are big touch targets by construction. on a phone, the nanoloop
view is the touch-friendly way to edit a pattern — no fiddly tracker cells. see
section 6.

## 6. mobile layout

### 6.1 where it stands now (grounded, dec 10)

- the live app is a single-page app: `index.html` (1,011 lines), `style.css`
  (1,364 lines), `js/app.js` (3,358 lines), vercel project `renoise-tracker`,
  live at trackist.casuconsulto.click.
- `style.css` contains zero media queries. the layout is desktop-only; the
  viewport meta tag is present, so the phone renders the desktop page and
  overflows sideways.
- oz's screenshot, dec 10 ~22:17 cst, iphone:
  - header eats about a third of the screen. title wraps to four lines
    ("untitled song — artist (untitled song.xrns)"), then a huge dead black gap
    underneath, and play / stop / rec / follow are squeezed in next to it and cut
    off at the right edge.
  - matrix on the left and pattern editor on the right, side by side, both
    clipped. pattern columns truncated to "not" and "in". matrix panel mostly
    empty black void below the one `[intro] pat 00` row.
  - bottom bar is desktop keyboard hints (z-m, q-u, space, esc, del) — exactly
    useless on a phone with no keyboard.
  - tabs visible: matrix, inst, sampler, mixer, files. transport: play, stop,
    rec off, follow.

### 6.2 the fix (a different layout, not a shrunk desktop one)

- breakpoint at phone width (exact px value set at build time from the real
  device widths, not guessed here). below it, the mobile layout takes over.
- one panel at a time instead of side by side. the tabs (matrix / inst / sampler
  / mixer / files) become the panel switcher — they already are, they just need
  to own the full width.
- compact header: title on one line (truncated, full title on tap), transport on
  its own row, full-width buttons, nothing cut off at the right edge.
- pattern editor full width, cells big enough to tap accurately. where the grid
  has to stay wide, horizontal scroll inside the pattern panel — the page itself
  must not scroll sideways.
- bottom bar stops being keyboard hints. on touch devices it becomes touch
  controls: transport, octave, rec toggle, note entry. keyboard hints only show
  when a keyboard is actually present.
- tap targets: 44px minimum on anything tappable, transport bigger.
- nanoloop view slots straight in as the mobile pattern-editing mode: big
  squares, no precision tapping.
- the dead black gaps go: panels size to their content on mobile, the matrix
  panel doesn't reserve desktop height for one row.

### 6.3 verification

- checked at real phone width in a real browser session (cloud browser default),
  portrait, on the live deploy — not just a narrow desktop window.
- the screenshot's exact failure list re-checked one by one: header fits, no
  right-edge cutoff, matrix and pattern each full width, no keyboard-hint bar on
  touch, no sideways page scroll.

## 7. build sequence

usable chunks, not one giant drop. serialized, one chunk at a time, same repo
rule as the other projects (commit per feature, deploy and verify each chunk).

1. **engine** — palette token set, theme registry, settings ui, persistence
   (`trackist:theme`, `trackist:palette:<theme>`, `trackist:font`), font follows
   theme. renoise kept as-is as theme 1, plus the palette library on top of it.
   mobile layout starts here too, not as a later retrofit.
2. **reskins, batch 1 (dos/amiga classics)** — fasttracker ii, impulse tracker,
   protracker.
3. **reskins, batch 2 (chip)** — lsdj, famitracker, milky tracker / openmpt.
4. **reskins, batch 3** — deflemask, sunvox, nanoloop theme, hub theme.
5. **nanoloop step view** — last, since it's the only functional piece and it
   depends on the engine. ships with the mobile editing story (section 6).

each batch deploys and gets verified live before the next starts. a reskin that
breaks pattern readability doesn't ship, however retro it looks.

## 8. open questions for oz

1. **palette seed list** — which named palettes first? deflemask's names are a
   reference, not a list to copy. want a first batch named, or should the first
   batch just be the obvious ones (dark, light, paper, amber, green-screen,
   game boy) and named ones come later?
2. **nanoloop + long patterns** — patterns longer than 16 rows: page through
   16-row blocks in the grid view, or cap the view at the first 16 rows?
3. **randomize** — the dashboard got a random theme picker tonight (a "random"
   entry that rolls a different theme each load + a shuffle button). want the
   same for trackist themes, palettes, or both?
4. **mobile default** — on phones, should the nanoloop view be the default
   pattern-editing mode, or an option you switch into from the pattern editor?
5. **per-step pitch editing** — in the nanoloop view, tap a filled square then
   pick pitch from a small note strip, or step pitch up/down with +/- buttons?
   (the build can pick one, but this is the kind of detail that's cheaper to
   settle now.)

## 9. what this spec does not decide

- exact hex values for any palette. the token set is the contract; the library
  gets filled in during the build, and oz checks the first batch on screen.
- exact breakpoint px. set from real device widths at build time.
- whether milky tracker and openmpt split into two themes later. one theme for
  now; the palette library does the separating.

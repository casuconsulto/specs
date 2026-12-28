# la.playa mobile pager + playlist layout

provenance: `spec-provenance/player-mobile-pager-playlist-layout-provenance.md`.

status: building 2026-12-22. repo: casuconsulto/player
(`~/workspace/taskitus/player`). preview only until oz flips canonical.

## provenance (oz, 2026-12-22)

- 16:14 CST, screenshot of the mobile playlist list: "this playlist
  layout is terrible." the screenshot: playlist name squeezed into a
  narrow left column wrapping word-by-word ("vap0r pp4l (10 tracks)",
  "yung innane (144 tracks)", "soundcloud mine (893 tracks)") beside
  huge play/download/copy link buttons, delete below, a "tracks (n)"
  expander.
- pager, widened verbatim: "Probably the same thing for the playlist
  viewer too and any other thing where it's like lists of lists and
  lists like huge lists of things. Um at least for the mobile
  interface."
- earlier same thread: when browsing all songs/artists/sections,
  instead of putting all on screen, a pager; search still works and
  brings up the page containing what he's looking for; once results go
  over a threshold the pager scrolls through pages.

## what exists today (verified in repo, 2026-12-22)

- no pager. `assets/index-player.js` has lazy reveal: first 50 rows
  shown, a "scroll for more…" sentinel reveals 50 more on scroll
  (IntersectionObserver + scroll fallback). filter/search clears
  paging and shows every match at once.
- lists render two ways with the same markup/classes: build.py static
  pages and `api/player/_ssr.js` live ssr (index sections, /files/,
  /artists/, /albums/, /artist/, /album/); client-rendered lists in
  index-player.js (playlist list, playlist expander tracks, playlist
  share page, expanded artist rows) and offline.js (offline/local).
  one client primitive in index-player.js therefore covers both
  render paths; no ssr markup change needed except search keys
  (`data-title`) on artist/album rows, which lack them today.
- playlist rows are one flex row: name `flex:1` beside four buttons —
  the buttons take their full width first and the name gets the
  leftovers, hence the word-by-word wrap. css lives in build.py
  (assets/style.css is a build product).
- system playlists (`sys:*`, incl. `sys:dl:*` downloaded playlists
  from commit 9ebebb14) carry `system:true` and, when partial,
  `total_count` > `track_count`. delete on a system playlist is a
  server no-op, so the delete button on those rows does nothing.

## list-surface inventory

gets the pager (can grow unbounded):

- index section track lists (`details.group > ul.tracks`: suno
  groups, yung innanet, stems)
- index artist rows (`ul.artist-rows`: soundcloud, youtube) — a
  list of lists
- expanded artist tracks (`ul.artist-tracks`)
- /files/ all tracks, /artist/<slug>/, /album/<slug>/ (`ul.tracks`)
- /artists/ (`ul.artist-list`), /albums/ (`ul.album-list`)
- /playlists/ playlist list (`#playlist-list`) — list of lists
- playlist viewer: /playlist/<id>/ share list + the per-playlist
  tracks expander on /playlists/
- /offline/ and /local/ track lists (client-rendered by offline.js)
- search/filter results on all of the above (pager pages the match
  set; see below)

deliberately no pager:

- queue sheet (`ul.queue`): playback order in an overlay; the current
  position and played-above context are the point, and it already
  scrolls inside the sheet. paging it would hide what's next.
- add-to-playlist chooser: a modal pick-one list; paging a modal
  picker is worse than scrolling it. revisit if playlist count makes
  it unwieldy (it has no max-height today — separate fix if needed).
- recaps tables, settings lists, /add queue: bounded by construction
  (years, settings, in-flight downloads).
- track page prev/next: not a list.

## pager design (one shared primitive)

- pure logic in `assets/list-pager.js` (same shape as track-sort.js:
  load before index-player.js, require()-able from node tests);
  dom wiring in index-player.js. replaces lazy reveal entirely —
  one mechanism, not lazy-reveal-plus-pager.
- page size: 40 rows below 1024px, 100 at/above (desktop columns
  stay). a list only pages when its row count exceeds the page size;
  at or under, no pager chrome at all.
- controls: « ‹ "page x of y · a–b of n" › », 44px targets, disabled
  state at the ends, lowercase, plain counts. bar sits directly
  under its list (inside the group/expander when nested).
- only the current page is rendered: other rows `display:none`
  (existing `pg-hidden`). rows stay in the dom because ssr ships
  every row (no-js rule) and the registry/queue/filter/sort all key
  off row elements; paged-out rows remain in queue context exactly
  as lazy-revealed rows did — tapping a track still queues the whole
  view from that track, not just the page.
- search: typing filters to the match set (existing semantics:
  groups with hits open, groups without hide) and the pager pages
  the matches. page resets to the page containing the first match;
  the first match carries a non-color marker (▸ + outline), never
  color alone (protanomaly). clearing the query restores group open
  states (existing snapshot) and re-pages the full lists.
- sort: re-pages in place, keeping the current page (clamped).
- state survives back navigation: page per list is stored in the
  existing per-path view state (sessionStorage `player:viewState`,
  alongside open groups / expanded artists / scroll), keyed by list
  id or group+class. spa back/forward and refresh restore it.
- page change scrolls the list top into view only when it is above
  the viewport (no yank when the bar is already visible).
- playing row: marker class only; a track advancing to another page
  does not yank the pager. the ▶ marker is there when you land on
  its page.
- resize across the 1024px breakpoint re-pages, keeping the first
  visible row on screen.

## playlist row layout

mobile-first, name wins:

- row is a block: head line = name (full width, wraps normally,
  lowercase display) + count inline at the end ("893 tracks", or
  present/total "12/40 tracks" for partial `sys:dl` playlists).
- actions on their own line under the name: play primary (filled),
  download / copy / delete secondary, one compact row, each a 44px
  target, no sideways scroll at 390px. copy keeps the full
  "copy link" as its aria-label.
- delete only on user playlists; system playlists get no delete
  button (it was a no-op).
- tracks expander stays, full width under the actions; its track
  list pages like every other list.
- no mockup wording, no explanatory copy; labels are the actions.

## proof owed

- node tests: list-pager pure logic + wiring/layout assertions
  (tests/list-pager.test.js, tests/layout.test.js extended).
- preview deploy through the deploy driver, token observed live on
  tunes.preview.casuconsulto.click; canonical flip is oz's call.
- oz phone check owed: playlist list at phone width, paging a big
  section, search landing on the match page. jsdom/headless/curl
  proof does not cover ios safari feel.

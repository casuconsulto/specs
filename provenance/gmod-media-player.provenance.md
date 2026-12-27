# gmod media player provenance

- direction, attribution, quotes, and incident narrative for
  `gmod-media-player.md` live here, not in the spec body.
- status of the design (proposed/ratified, what is inference) is stated in
  the spec status line; evidence for it accumulates here.

## origin

- 2026-12-26, discord conversation oz pasted into main chat: 【𝄹🆨🆧】⟅𒀱﷽
  "hello, world!" (NFA) was watching youtube in a gmod media player addon
  with his grill; videos played about a minute, then the player errored.
  the same error occurred in waterfox outside gmod. it did not occur in
  ungoogled-chromium — oz tagged that as the important datum. the
  workaround was a browser on another monitor, hand-syncing two players.
  a separate oom/tty death during the workaround had btrfs blamed; not
  part of this project.
- oz's proposal, same conversation: "what about a gmod media player that
  takes a youtube video, rips the video file, then plays the mp4 locally
  without any bullshit codec problems implicit in using youtube's
  player". hello, world suggested he would be interested in a mechanism
  to integrate a jellyfin viewer/player into gmod. oz: "so i think we
  have a project before us".
- oz, main chat 2026-12-26 08:41 cst: "yeah, spec draft, side chat. and i
  got gmod too so i can actually test it". that authorizes this draft and
  local testing; it does not ratify the design or authorize a build.

## tacitus framing (unratified, in the spec as draft position)

- one addon, two sources behind the same player surface: youtube-via-rip
  is the proof, jellyfin is the library. backend mediates both so
  credentials never reach clients and both sources normalize to one
  stream contract.
- the mp4 in oz's proposal becomes webm vp9/opus in the spec, because
  research (2026-12-26) found stock gmod cef 86 has no h.264/aac
  decoding; mp4 would require every viewer to run gmodpatchtool. this
  substitution is tacitus's, flagged in the spec as the load-bearing
  decision, and is oz's to overrule — if the intended audience all runs
  patched cef, mp4/h.264 is back on the table and jellyfin gets easier.
- server-owns-the-clock sync, tiered drift correction, signed media urls,
  slice order (proof spike → youtube → jellyfin → polish), and the
  private-infrastructure abuse posture are all tacitus draft positions,
  not oz rulings.
- the jellyfin webm-emission question is genuinely open: no evidence was
  gathered on 2026-12-26 that jellyfin's transcoding pipeline will emit
  vp9/vp8 webm on request. the spec makes answering it part of slice 0
  rather than assuming either way.
- oz, 2026-12-26 08:44 cst, tapped: "ratified — run the slice 0 proof
  spike". ratification covers the design as drafted including the
  webm vp9/opus substitution; slice 1 build remains unauthorized until
  slice 0 results are in.
- oz, 2026-12-26 08:44 cst, right after ratifying: "i think it would be
  interesting with the jellyfin thing to be able to present this as an
  actual \"library\" analog you can walk in and pick movies or whatever
  from cases and by picking one it would select what would be streamed".
  the library-analog section is that idea developed by tacitus —
  pick-up-to-inspect vs insert-to-play, queue as a visible case stack,
  box sets, poster-as-material performance budget are tacitus framing,
  unratified in detail.

## 2026-12-26 17:44 cst — library form ruling

oz: "yeah. I want the level and the generated stuff itself can be themed
and built around the level but they sgojod be usable anywhere"
(sgojod = should, dictation/typing noise). settles the spawnable-furniture
vs dedicated-map open call: both, generated pieces themed around the
level, no dependency on it.

## 2026-12-26 21:23 cst — request computer

oz: "I think it would be hilarious if for the YouTube thing it would
require you to actually go to a computer in game and then look at a
keyboard and you have to type in what you want to watch and find it."

## 2026-12-26 21:43 cst — distribution question

oz asked whether everyone needs the same script installed to view, or
one host has it and it translates to other players; and said ultimately
there will have to be hosts and client ones. answer recorded in spec:
host runs backend + server, clients auto-download addon lua on join.

## 2026-12-26 21:48 cst — backend on host computer

oz: "backend on host computer (aka lenovo in this case)".

## 2026-12-26 22:12 cst — hdmi search + loading ui

oz, after slice 1 proof: "the computer is crazy. but the proof of
concept works. it needs some sort of ui showing that it is loading,
etc, as well as finding a way to put the actual search and results on
the computer screen. for youtube could just have it ike te computer is
connected via hdmi to the tv and the seearch interface pops up on the
tv, you select it on the tv, etc, and then "now loading..." until the
video plays"

## 2026-12-26 22:15 cst — diegetic search

oz: "it should be the case that any random person can walk up on the
thing and seee what youre doing diegetically. obviously we can't
directly ebed youtube in there but whatever we can do to replicate the
visuals of loading up a video streaming website, typing in a query,
thumbnails and titles etc popping up, then selecting a video. maybe
could have it be that the results pop up on the screen and then you can
look at the result you want and interact with it to select it somehow.
and scroll the list while looking at it. basically you go to the
computer to type in the search and then interact with the screen to do
the rest. or we could just have it all on the screen itself, with a
button next to it to enable the search mode or whatever"

## 2026-12-26 22:24 cst — keystroke capture, no menu

oz: "yeah it not show anything on tv.really it shouldn't pop up a menu
at all. i know this probably is difficult but it would be cool if what
it popped up was a search interface on the tv, and then it captured
your keystrokes while you were looking at the computer (look at it,
press e, then captures keystrokes until you hit enter) and while you
are typing it puts the characters in the interface on the tv, then upon
pressing enter it submits it and draws a results page that you interact
with by looking at"

## 2026-12-26 22:40 cst — selected-pane thumbnails

oz unsure between thumbnails beside every row vs list + thumbnail of
currently selected video in pane to the right; selected-pane design
implemented per relay. same round: e at screen locked into typing
(capture must be computer-only), wheel switched weapons instead of
scrolling.

## 2026-12-26 22:43 cst — draw-a-screen tool

oz: "Another thought I had is it'd be cool if there could be a tool
that you could use to just draw the surface on which you want it to be
like cast into and by draw I mean like you aim at one corner and then
you drag and you let go at the other corner and it'll make a pane of
that size and it'll size whatever you're going to play onto that so you
can make like a projector type setup or whatever on a wall instead of
just having just this TV."

## 2026-12-26 22:40-22:42 cst — search over playback, pip

oz asked how searching works while something is playing. tacitus
proposed picture-in-picture corner + queue-next (play-now only via
skip), esc back to full video. oz: "your call is good"

## 2026-12-26 22:44 cst — wheel scrolls, click selects

oz: "Okay so it does track where I'm looking but like it tracks where
I'm looking not the scroll the scroll wheel is the thing it needs to
capture and have it be what scrolls it not where I happen to be looking
at. Also maybe allowing it to be the case you can left click to select
it as well would be a good idea I think. I'ma try using E to select it."

## 2026-12-26 23:08-23:10 cst — multi-pane, audio, two-click draw

oz: ~7 drawn panes, only one playing, rest black. then: multiple
panes each own audio source, funny desync possible. tacitus design,
oz direction: default audio nearest pane only, `gmp_pane_audio
nearest|all` keeps desync chaos opt-in.

oz on draw interaction: click twice — first click top-left corner,
second click bottom-right; drag-release makes unintended proportions;
preview follows aim between clicks; right-click cancels pending
corner; esc/tool switch cancels.

## 2026-12-26 23:11 cst — slice 2 authorized

oz: "and then we can start on the jellyfin thing"

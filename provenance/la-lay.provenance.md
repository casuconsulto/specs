# la.lay — provenance

- origin 2026-12-25 evening: discord's legacy overlay
  (the browsable mini-discord) would not hook
  Slormancer even with the per-game legacy toggle on;
  the new widget overlay shows but cannot browse
  servers/channels. oz: "I just need to make my own
  video game overlays that do what I want them to do.
  I need an IRC overlay", then named it la.lay, then
  clarified: "la.lay is the generalized overlay layer,
  la.lay:irc is la.irc embedded in la.lay", with its
  own side chat because "casu-deck should be
  specifically for things that have to do with the
  deck itself."
- oz rulings, 2026-12-25, in the la.lay chat:
  borderless is fine (no exclusive-fullscreen
  requirement); fully invisible until the hotkey;
  la.lay:irc and la.irc should reuse the same code;
  la.lay is its own module and embeds other casu-deck
  modules within itself; new la.lay:<mod> integrations
  should be as easy as new la.<module> integrations
  into casu-deck, with customization and extension
  supported; canvas style ultimately, with capacity to
  pin overlay elements visible while the overlay is
  closed; start with a single pane and tenant tab
  switcher; summon lands on the last tenant; clicks
  outside pass through to the game; esc or the overlay
  keybind returns to the game.
- oz on hotkeys, same chat: modules declare the actions
  they allow plus a default, and do not handle their
  own hotkeys. checked against source: la.keybinds
  (renamed la.keys later that night, own chat) owns
  RegisterHotKey; the shell owns bind resolution and
  the central defaults table; command descriptors
  carry no chord field. oz did not care whether
  defaults move into the descriptor; tacitus picked
  central defaults for slice 1, revisit at second
  tenant. default chord ctrl+alt+win+t is tacitus's
  pick (l is library), unratified beyond being
  rebindable.
- tacitus framing, unratified until built and used:
  element (not tenant) as the contract unit, three
  states plus summoned-but-unfocused, esc local-only
  reasoning, separate surface instances over shared
  state, slice order (host+irc, pinning, canvas),
  extension test as a kept test.
- spec written 2026-12-25 ~21:49 cst at oz's explicit
  "write the spec", after being told a formalized spec
  triggers the build across la.lay, la.irc, and
  casu-deck lanes.
- context the same night: dec 25 casu-deck feedback
  (la.pet click pass-through, alt-tab hiding,
  approvals only when pending, notifications queue
  over fullscreen) shipped in snapshot 439; new
  casu-deck modules are developed as modules, never
  standalone shells (oz, via la.logos); overwolf is
  installed on purpose for overlay instrumentation
  interest.
- slice 1 shipped 2026-12-25 night, snapshot 456
  (host contract v17, la.irc surface extraction,
  la.lay pane). oz device-tested outside a game
  ~23:48 cst: overlay popped up, everything worked.
  his feedback reversed one spec rule: clicking
  outside the overlay should hide it and go back to
  the game — and even with elements pinned, clicking
  outside exits overlay mode while pinned elements
  stay visible. this supersedes the earlier
  click-through-and-pane-stays ruling from the same
  evening's discussion. spec body amended to the new
  rule the same night; implementation detects focus
  loss rather than intercepting the click, so the
  click still reaches the game.
- slice 2 + dim layer from oz in-game device
  feedback 2026-12-26 ~01:12 cst, verbatim: "feedback
  from inside of overlay in game: it hides certain
  elements in the game but that isn' thee overlays
  fault i don't think? no obvious way on how to pin
  overlaid windows. when overlay mode is on it should
  darken the screen underneath it to clarify that it
  is on. and also when the overlay window is on,
  la.pet and la.pet toy are visible on screen".
  rulings taken from it: pinning needs an obvious
  surface (header toggle + tab label + palette
  commands), dim layer while overlay mode is on,
  pet/toy hide during overlay mode as host policy
  (shell seam, casu-deck lane; la.lay does not reach
  into la.pet). game elements covered by the pane:
  no rule change, drag/resize geometry persistence
  already covers it. tacitus framing: pinned windows
  hide during overlay mode and return on dismiss,
  full surface at pinned geometry (no compact mode),
  dim on the pane display only.

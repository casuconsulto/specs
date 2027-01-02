# casu-deck — modal chords (la.keys)

provenance: [provenance/casu-deck-modal-chords.provenance.md](provenance/casu-deck-modal-chords.provenance.md)

status: spec + build, 2027-01-01. replaces the
semantic `ctrl+alt+win+<key>` family with a modal
prefix tree. contract v26.

## law

- one modal prefix arms a key tree. after the
  prefix, the keyboard is the deck's until a command
  fires, esc cancels, or the timeout lapses. keys
  pressed while armed never reach the foreground app.
- prefixes nest. a prefix of prefixes is a tree, and
  dispatch is tree descent, not a flat second key.
- three node kinds, named everywhere (defaults,
  ini, descriptor, indicator):
  - `modal-prefix`: one-shot. a command under it
    fires once and the tree disarms (back to the
    enclosing `mode-prefix`, if any, else closed).
  - `mode-prefix`: sticky. a command under it fires
    and the mode stays armed for the next key. esc
    pops one level; the timeout still closes the
    whole tree.
  - `command`: leaf. fires its action.
- modal keybinds are configurable like every other
  bind: ini `[keys] <slug>=<sequence>`, palette /
  options rebind, live re-register. a sequence is
  space-separated steps; the first step is a chord
  (`win+/`), later steps are bare keys or modified
  keys (`f`, `shift+f`, `left`). a prefix node's
  sequence is a strict prefix of its children's.
- preserved unchanged: command palette
  `ctrl+alt+win+/` (and `ctrl+alt+win+c`), keypad
  transport / bar binds, media keys, double-alt
  prompt, hold binds. modal chords replace the
  semantic family only.
- conflicts fail loud by name, never silent: a
  sequence that is both a command and a prefix, a
  duplicate sequence, an unknown step, a prefix
  with no children, or a root prefix colliding with
  a registered default chord all surface in the
  registration report and the resolve errors. the
  one exception is a local custom bind, below: it
  shadows, it does not error.
- local custom binds shadow modal defaults. a
  custom ini override wins per slug: that slug
  fires on the custom chord or sequence exactly as
  written, kept literal — never rebased onto a
  rebound ancestor, never rewritten into the tree —
  and its modal default sequence does not also
  fire. shadowing is per slug, not whole-tree:
  slugs without a custom override keep their modal
  defaults.
- a custom chord equal to the resolved root
  prefix (`win+/` by default) stands: it fires as
  the ordinary chord it was written as, and the
  modal tree stands down — it does not arm on that
  chord, never steals it, and the stand-down is
  named in the registration report and the resolve
  output (the custom slug, the chord, and the tree
  stood down), never silent. the tree stays down
  until `modal-prefix` is rebound to a free chord;
  custom literal binds outside the tree keep
  firing while it is down.

## the prefix: win+/

`win+/` is free in the deck: no default bind uses
it (`ctrl+alt+win+/` is the palette, `ctrl+alt+/`
is the cheat sheet; both are different chords and
stay). a local custom bind may already claim it;
then the custom chord stands and the modal tree
stands down named, per the law above. windows
itself claims `win+/` for IME reconversion. that
is a real conflict, named here and in the
known-combo note: absent a custom claim, while
la.keys holds the hook, `win+/` arms the tree and
IME reconversion does not fire. the prefix is an
ordinary rebindable slug (`modal-prefix`), so
moving it is one ini line; a registration/hook
failure names the chord instead of dying silent.

## default tree

root `modal-prefix` = `win+/` (slug `modal-prefix`).
every former semantic slug keeps its slug and
action; its default display becomes the sequence
below, preserving the terminal-key mnemonic where
the tree allows.

direct commands under the root:

| sequence | slug | action |
|---|---|---|
| `win+/ space` | sem-toggle | toggle |
| `win+/ f` | sem-search | search |
| `win+/ h` | sem-bar | bar |
| `win+/ q` | sem-queue | queue |
| `win+/ l` | sem-library | library |
| `win+/ o` | sem-options | options |
| `win+/ r` | sem-pond | pond |
| `win+/ x` | sem-kill | kill |
| `win+/ g` | sem-logs | logs |
| `win+/ i` | sem-irc | irc |
| `win+/ t` | sem-lay | lay-toggle |
| `win+/ c` | sem-palette | palette |
| `win+/ v` | sem-viz | viz |
| `win+/ k` | sem-np-insert | now-playing-insert |

`win+/ p` is a `mode-prefix` (slug
`mode-player`, player): sticky transport.

| sequence | slug | action |
|---|---|---|
| `win+/ p space` | sem-player-toggle | toggle |
| `win+/ p left` | sem-previous | prev |
| `win+/ p right` | sem-next | next |
| `win+/ p up` | sem-volume-up | volume-up |
| `win+/ p down` | sem-volume-down | volume-down |
| `win+/ p m` | sem-mute | mute |
| `win+/ p p` | sem-daemon | daemon |

`win+/ p v` is a nested `modal-prefix` (slug
`modal-volume`, volume) inside the player mode:
`win+/ p v up` / `win+/ p v down` (slugs
`sem-volume-up-modal` / `sem-volume-down-modal`)
fire once and return to the player mode, which is
still armed. this is the prefix-of-prefixes proof
in the defaults, not only in tests.

`win+/ a` is a `mode-prefix` (slug
`mode-approvals`, approvals): sticky sign-offs.

| sequence | slug | action |
|---|---|---|
| `win+/ a s` | sem-approvals | approvals |
| `win+/ a y` | sem-approve | approve-top |
| `win+/ a n` | sem-veto | veto-top |
| `win+/ a u` | sem-other | other-focus-top |
| `win+/ a a` | sem-audit | audit |

## semantics

- arming: the root prefix chord is observed on the
  la.keys low-level hook (same lane as hold binds,
  suppressing). its terminal key is swallowed;
  modifiers are never swallowed. auto-repeat of the
  prefix does not re-arm or extend. when a custom
  chord claims the root prefix, the tree is stood
  down: the hook does not arm or swallow for the
  tree, and the custom chord fires untouched.
- descent: each next key-down is one step. modifier
  keys alone are not steps; the step carries the
  held modifier set (shift+f is a different step
  from f). a step matching a prefix node descends;
  a step matching a command fires it. key-ups of
  swallowed keys are swallowed. auto-repeat while
  armed is swallowed and fires nothing twice.
- esc: pops one level. esc at the root prefix
  closes the tree. esc is swallowed only while
  armed; unarmed esc is untouched.
- timeout: `[keys] modal_timeout_ms`, default
  3000 (inference, labeled: long enough to read the
  indicator, short enough that a forgotten prefix
  does not eat a sentence). every step refreshes
  it, mode-prefix included. expiry closes the whole
  tree and clears the indicator. a key arriving
  after expiry is not consumed by the tree.
- unknown step: closes the tree, swallows that key
  (it was typed into an armed mode, not into the
  app), and names the step in the log + indicator
  flash. never a silent fall-through.
- armed indicator: while armed, the shell status
  segment shows the path and the live children,
  e.g. `win+/ › p player (mode) › space toggle ·
  left prev · … esc back`. text + shape, never
  color alone. it clears on close, fire-and-close,
  esc-out, and timeout. the indicator is host
  chrome fed by a contract callback; la.keys stays
  headless.
- capture suspend, rebind, drain/swap, dispose:
  the tree disarms first, indicator cleared, no
  armed state survives a generation.
- hold binds and double-tap keep their lanes and
  their priority: a hold-swallowed key never
  reaches the tree; while the tree is armed, steps
  are consumed by the tree before double-tap
  detection sees them.

## migration

- defaults: the semantic `ctrl+alt+win+<key>`
  chords are gone. nothing registers them.
- ini overrides on `sem-*` slugs: an override equal
  to the old semantic default is removed on load
  with a logged note (the sequence default takes
  over; ini stays minimal). a custom override —
  chord or sequence — is kept literal, exactly as
  written, keeps firing, and shadows that slug's
  modal default, which does not also fire. a
  custom chord equal to the root prefix (`win+/`
  by default) likewise stands, with the modal tree
  stood down named and never stealing it, per the
  law above. `modal-prefix`,
  `mode-player`, `mode-approvals`, and
  `modal-volume` are ordinary slugs in `[keys]`;
  rebinding a prefix moves its whole subtree
  (children declare full sequences in the defaults
  table; resolution rebases a child
  sequence onto a rebound ancestor prefix by
  replacing the ancestor's default steps with its
  resolved steps. a child with its own override is
  taken literally and does not rebase.
- contract v26: `HotkeyBindDescriptor` gains
  `Kind` (`command` | `modal-prefix` |
  `mode-prefix`) and `Sequence` (the display
  string); the host gains
  `NotifyModalChordArmed(string?)`. la.keys floor
  rises to 26: a pre-v26 la.keys generation on a
  v26 shell is refused by name at the manifest
  gate, never silently downgraded to chords.

## acceptance criteria

objective, checkable:

1. core tests: sequence parse/normalize (chord
   first step, bare/modified later steps, bogus
   steps refused); tree build (duplicate sequence,
   command-and-prefix, orphan prefix, root
   collision with a default chord named; root
   collision with a custom chord stands the tree
   down named, the custom chord fires, and the
   tree never arms on or steals it); state machine
   (arm, descend nested, modal fire disarms, mode
   fire stays, modal-in-mode returns to mode, esc
   pops one level, esc at root closes, timeout
   closes and the late key passes, unknown step
   closes +
   swallows + names, repeat fires once, indicator
   text carries path + children).
2. defaults test: no default display starts with
   `ctrl+alt+win+` except the preserved palette
   binds; `router-palette` is `ctrl+alt+win+/`,
   keypad/media defaults byte-identical to before;
   every former `sem-*` slug resolves to its table
   sequence above; default tree builds with zero
   errors.
3. migration test: ini `sem-search=ctrl+alt+win+f`
   is stripped with a note; `sem-search=ctrl+alt+s`
   survives literal, fires, and shadows the modal
   default (`win+/ f` no longer fires search),
   while uncustomized slugs keep their defaults; a
   custom sequence override is kept literal, not
   rebased; a custom chord equal to `win+/` stands
   and fires with the modal tree stood down named,
   never arming on or stealing it, and custom
   literal binds outside the tree still fire;
   rebinding `modal-prefix` rebases children
   without their own override.
4. hook/engine tests: prefix arms via hook feed,
   steps dispatch through the engine, unregister
   disarms + clears indicator, registration report
   counts the tree as its binds and names failures.
5. ci green on the pr (core + wpf suites), snapshot
   published from the merge, feed verified.
6. device eyeball owed, non-blocking: `win+/` arms
   with indicator, `f` searches, `p` mode repeats
   transport, esc/timeout clear, palette + keypad
   binds still fire, IME reconversion conflict
   observed or not on the lenovo.

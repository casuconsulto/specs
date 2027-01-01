# casu-deck — core extraction and la.broker

provenance: `spec-provenance/casu-deck-core-extraction-provenance.md`.

status: spec, 2026-12-27; steps 1-5 built. re-audit
2027-01-01 at casu-deck main `d006afd` (snapshot 609):
steps 6-9 + contracts split remain, scope below. law
restated 2027-01-01: no domain code in core.

provenance: [provenance/casu-deck-core-extraction.provenance.md](provenance/casu-deck-core-extraction.provenance.md)

## law

- a module owns its domain. logic required by one
  module lives in that module — not in shell core, not
  in contracts, not link-compiled into a sibling.
- logic or services shared between modules get a
  broker: `la.broker`, one generic mediation module.
  modules never reference each other directly.
- shell core holds only shell: module host, update,
  window/geometry, tray, passkey, proposal signing,
  daemon dialogue rendering.
- new module domain never lands in core to save a seam.
  a core touch that exists for one module is a defect
  with a named owner, not rent.

## why it costs

`deploy/select_components.py`:
`SHARED_MODULE_DEPS = ("wpf/CasuDeck.Contracts/",
"wpf/Laplaya.Core/")` — any path under either rebuilds
shell + every module and snapshot-publishes. only
`modules/<id>/**`-only changes get module-channel
publish. 54 of 127 commits since 2026-12-14 touched
Core/Contracts. `Laplaya.Core` is 127 files / 40,522
lines; ~17k lines (~42%) is single-module domain.

## what moves

single-module domain out of `Laplaya.Core`, by owner:

| chunk | lines | target |
|---|---|---|
| `Core/Pet/*` (15 files) | 6,095 | la.pet |
| `Core/Hub/Irc*.cs` + `SlashComplete.cs` | 5,105 | la.irc |
| `Core/Hub/Screenshots*.cs` | 1,266 | la.screenshots |
| `Core/Midi/*` | 1,081 | la.midi |
| `Core/Hub/Themes.cs` cluster | 802 | la.themes |
| `Core/Hub/Toast*.cs` | 685 | la.toasts |
| `Core/Hub/Approval*.cs` | 595 | la.approvals |
| `Core/Cast/*` | 534 | la.cast |
| `Core/Hub/Logia*.cs` | 519 | la.logia |
| `Core/Hub/ShareImage.cs` | 323 | la.irc |
| per-module `*Commands.cs` in `Core/Hub` | ~970 | respective modules |
| `LibrarySelection/LibraryCommands/SearchCommands` | 139 | la.library / la.search |

known seams to re-cut per move (consumers outside the
owner become broker/contract calls, never references):

- pet: shell preview/settings (`PetPreview`,
  `PetSettingsResolver` in MainWindow), la.options pet
  tab + `PetActionWeightsEditor` (also link-compiled
  into la.themes — the repo's one cross-module
  link-compile, deleted by this move), la.palette
  preview entries, 14 core test files move with it.
- irc: shell `IrcWrap`; `UploadRules` (defined inside
  `IrcFormat.cs`, used by la.screenshots) is shared —
  broker, not irc.
- screenshots/toasts/themes/logia/approvals: one
  shell-service seam each (watcher, toast sink,
  catalogue apply, crash producer, queue/badge) becomes
  a brokered service or contract.
- commands: `Hub/CommandRegistry.cs` hardcodes the
  concat of all 15 module `*Commands.All` lists — open
  set, hardcoded. modules already declare
  `ModuleCommandDescriptor`s; core command definitions
  are a second declaration site and are deleted, not
  moved. registry becomes pure dispatch over declared
  descriptors.

structural, after the brains move:

- `Hub/OptionsRegistry.cs` (1,742 lines, highest-churn
  core file) hardcodes per-module settings rows;
  `Config.cs` (932) same shape. modules register their
  own rows/sections through the broker; core keeps the
  registry mechanism only.
- `CasuDeck.Contracts/Contracts.cs` (2,979) is ~half
  per-module snapshot DTOs. splitting per-module
  contract assemblies pays only if select_components
  learns finer deps; decide after extraction, with
  churn data.
- `Core/Player/*` (2,881) + `wpf/Player/` + MainWindow
  player partials: la.playa is its own module. player
  domain moves into it like every other brain;
  la.library/la.search already consume `LibraryCache`/
  `Playlists` across the line — those become brokered
  capabilities, not core references.

stays in core: `Hub/Modules/*` (host, dependencies,
manifest, overlay registry), `Hub/Update*.cs`,
`ShellState`, `UiSnapshot`, `WindowGeometry`,
`ComponentVersion`, tray/passkey/proposal-signing,
`AgentView`/`Dialogue` (shell-rendered daemon domain).

## la.broker

one generic broker module mediating between any two
modules. it owns mediation, never domain.

- **capability matching**: a module registers with
  the broker declaring capabilities it **provides**,
  capabilities it **needs** (required; module degrades
  or refuses load without a provider, per declaration),
  and capabilities it **wants** (optional; feature
  lights up when a provider appears, hides when it
  leaves). each capability is named + versioned with a
  declared interface. the broker matches needs/wants
  to providers — a module never names the module it
  depends on, only the capability. matching is
  continuous: provider loads, matches form; provider
  unloads, matches dissolve to absence; a better or
  nearer provider registering later can re-match.
- **methods, not just names**: each capability
  declaration carries its methods. a provider registers
  the method(s) that *provide* the capability (typed
  signature: inputs, output, sync/async, streaming if
  it streams); a consumer registers the method that
  *receives* it — handler invoked when the capability
  is delivered, matched, changed, or withdrawn. the
  broker routes calls through the registered methods;
  neither side ever holds a reference to the other.
  a capability with no method on either side is an
  incomplete declaration and refuses registration.
  either side may register a *collection* of methods
  instead of one: a provider's method set jointly
  satisfies the capability (broker dispatches each
  call to the method whose signature fits), and a
  consumer's receiver set splits delivery by kind.
  partial sets are declarable — a provider satisfying
  some methods of a capability registers exactly those,
  and the broker matches the remainder from another
  provider or reports the capability partially met in
  the graph, never pretending it is whole.
- **multiple providers**: when several modules provide
  one capability, the broker picks by declared
  preference, then provider priority, then first
  registered; the consumer can see and override the
  match in the registry view. ambiguity is surfaced,
  never silently bound.
- **capability graph**: provides/needs/wants across
  all modules is a visible graph in the deck — who
  provides what, whose needs are unmet, whose wants
  are dark. unmet needs are doctor findings, not
  runtime surprises.
- **events**: publish/subscribe topics with typed
  payloads declared by the publisher; subscribers
  tolerate publisher absence (hot-swap unload is
  normal, not an error).
- **absence is a value**: resolving a service whose
  provider is unloaded/absent returns absent, and the
  consumer's declared fallback runs (feature hides,
  queue holds, retry on register). broker notifies on
  register/unregister so consumers re-resolve.
- **lifecycle**: broker composes with declared module
  dependencies — host starts declared dependencies on
  load, restarts on crash, kills on unload; broker
  registrations follow the same lifecycle, no zombie
  services from dead generations.
- **versioning**: service interfaces are versioned;
  provider may register multiple versions during
  transition; broker refuses incompatible resolution
  loudly, never silently binds a wrong shape.
- **shared primitives**: pure shared logic (Vim 1,407
  irc+prompt, Readline 434 irc+prompt, keybinds cluster
  ~1,817 keys+palette, `UploadRules`, Fonts,
  WindowTopmost, JsonView, LogLines, Anchor) is hosted
  by la.broker as versioned primitive packs, each pack
  separately selectable in select_components so a Vim
  tweak rebuilds broker + its consumers, not the world.
  a primitive pack with one consumer is a defect —
  it moves into that consumer.
- **observability**: broker exposes a registry view
  (services, versions, providers, subscribers, absent
  resolutions) in the deck; doctor flags direct
  module references, single-consumer packs, and domain
  code in core.
- **grants**: cross-module service calls that act on
  the user's behalf (send, write, exec) carry the same
  grant discipline as shell actions; broker is where
  the check lives, providers do not re-implement it.

non-goals: broker as domain dumping ground (a service
with domain logic belongs to its provider module),
remote/distributed brokering, replacing contracts for
shell↔module (contracts stay the shell seam).

## how it moves

- one module per feature-set commit; behavior frozen
  during a move — characterization tests first where
  coverage is thin, `git mv` preserves history,
  namespace follows owner.
- seams re-cut in the same commit: outside consumers
  switch to broker/contract in the move, never after.
- tests move with the code; core test project shrinks,
  module test projects grow; counts reported per move.
- publish proof per move: a follow-up no-op domain
  tweak in the moved module must select module-channel
  publish in select_components, verified in ci output.
  a move that still snapshots is not done.
- select_components learns broker primitive-pack deps
  when the first pack lands; until then broker changes
  snapshot and that cost is named per commit.
- rollback per move is the previous snapshot; moves are
  independent, any one can revert without the others.

## order

1. la.broker skeleton: registry, events, absence,
   lifecycle, observability view. no domain.
2. la.pet `Core/Pet/*` — pain compounds fastest, every
   parametric slice lands there until moved.
3. `*Commands.cs` deletion + CommandRegistry dispatch.
4. la.irc (+ `UploadRules` to broker pack).
5. midi + cast + trackist-commands batch — mechanical,
   proof of pattern.
6. screenshots/toasts/themes/logia/approvals cluster,
   one shell-service seam each.
7. shared primitive packs: Vim, Readline, keybinds.
8. OptionsRegistry/Config row registration.
9. la.playa module extraction (player domain out of
   shell + core; library/search seams brokered).
10. contracts split decision, with post-extraction
    churn data.

## open questions

- broker primitive packs as separate assemblies per
  pack, or one broker assembly with select_components
  path granularity? (publish cost decides)
- service interface declaration site: provider module
  assembly (consumer compiles against broker + a
  contract stub) or broker-owned interface packs?
- la.logia absent from `LaplayaWpf.csproj` references —
  channel-only or unbundled bug? independent of this
  spec, answer before its move.

## re-audit 2027-01-01 (main d006afd)

core: 91 files / 32,589 lines (was 127 / 40,522).
contracts: 4 files / 4,365 lines (was ~2,979 in one
file; pet/upload DTOs already split out). churn since
2026-12-27: 101 commits, 66 touched core paths, 18
touched contracts paths — shared-dep drag is live, not
theoretical (a contracts+core pull rebuilt shell + all
19 modules on 2027-01-01).

domain residue by owner, lines in core:

| step | chunk | lines | consumers outside owner |
|---|---|---|---|
| 6 | screenshots | 1,204 | core Config only |
| 6 | themes + material | 731 | shell 7 files, la.pet |
| 6 | toasts cluster | 789 | shell, la.lay, la.pet, core 13 |
| 6 | logia cluster | 489 | shell, core 6 |
| 6 | approvals cluster | 539 | shell, core 8 |
| 7 | vim + readline | 1,841 | irc, prompt, shell |
| 7 | keybinds cluster | 1,880 | keys, palette, shell, core |
| 7 | jsonview/loglines/fonts/anchor/topmost | 1,090 | many |
| 8 | OptionsRegistry + Config + ModuleSettings | 2,942 | shell 27 files, 13 modules |
| 9 | player domain in core | ~2,870 | shell, library, search |
| 9 | player windows + queue in shell | ~2,680 | shell-internal |
| 10 | contracts per-module DTOs | ~half of 4,365 | every module |

legitimate core (mechanism, stays): module host,
broker engine, surfaces, dependencies, update,
manifest, dialogue/agent view rendering, command
dispatch, shell state, bar/tray allocators, geometry,
proposal signing, passkey/device-auth shell service.

findings that change the order:

- Config.cs holds a typed section per domain
  (e.g. `ScreenshotConfig` resolved in core), and
  OptionsRegistry hardcodes per-module rows. every
  step-6 move hits that coupling. step 8's
  registration mechanism is therefore a prerequisite
  seam, not a follow-up: modules register config
  sections + option rows through the broker/contracts,
  core keeps parse/registry mechanism only. order
  becomes 8-mechanism, then 6, then 7, then 9, then 10.
- themes/toasts are consumed by shell rendering and
  by pet/lay: those become brokered capabilities
  (theme catalogue apply, toast sink) in the move
  commit, per the seam rule. toast routing owner
  decision is still open and blocks the toasts move.
- contracts split (step 10) decision, with churn
  data: split. 18 contracts touches in five days,
  each rebuilding every module, is the cost the
  split exists to remove. per-capability contract
  assemblies + select_components finer deps, after
  steps 6-9 so DTO ownership is settled by the moves.

acceptance, per move (objective):

- moved domain types exist only in the owner module;
  grep of core + contracts for the type names is empty
  outside mechanism seams named in the commit.
- behavior frozen: full ci green, test counts move
  with the code and are reported per move.
- publish proof: a follow-up tweak in the moved
  module selects module-channel publish in
  select_components, verified in ci output. a move
  that still snapshots is not done.
- no new hardcoded open set: registration is
  dispatch-table/declared, unknown fails loud.
- rollback per move is the previous snapshot; moves
  revert independently.

total remaining scope: ~14k lines of domain/primitive
code across five moves plus the contracts split.
that is a program, not a slice; each move ships and
publishes independently.

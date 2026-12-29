# specs

the design-spec archive for casuconsulto.click — oz's constellation
of personal sites, tools, and ai-agent infrastructure, built with
tacitus, his ai collaborator. every project here starts as a written
spec before it becomes code ("a spec means build"), and this repo is
where those specs live in one place, so the history of *why* things
are shaped the way they are survives instead of scattering across
project repos and chat logs.

this is a corpus, not a program: nothing to install or run. read it
on github, or clone it and grep. specs are kept verbatim — never
edited, reformatted, or summarized after the fact, including the
parts that aged badly. a spec says what was decided (and what was
merely proposed, and what was left open) at the time it was written;
the code in each project's own repo is the truth about what actually
got built.

## how it's organized

- **repo root** — current specs, one file per project or feature,
  added as they are written. this is where new specs land.
- **`specs/<project>/`** — the back catalog: specs rounded up from
  across the workspace into an archive, indexed in the table below.
  commit author dates are the source files' modification times, so
  `git log` reads as the actual timeline. distinct versions of the
  same spec are kept as separate entries (with a `--yyyy-mm-dd`
  filename suffix where names would collide); identical copies found
  in several places were collapsed to one.
- **`living-wiki/`** — specs for the living-wiki project.

names you will meet repeatedly: **casu-deck** is oz's desktop app
shell, and `la.*` files (la.pet, la.cast, la.midi…) are its modules;
**casu** is the org's infra/registry tooling; **bidipoqo** is the
agent wake/job system; **bownser** is the irc bouncer; **hardchats**
is its web chat client; **343-harness** is the inference gateway.
each spec usually glosses its own project in its first lines.

## current specs (repo root)

- [affect-state-chassis.md](affect-state-chassis.md) — affect-state chassis — instrumentation first, motivation fork second
- [approval-history.md](approval-history.md) — approval history — api ledger + deck lookback
- [approval-card-identity.md](approval-card-identity.md) — approval card identity — dedupe, consequence, one card per question
- [bacalima.md](bacalima.md) — bacalima — gibberish dictation / phoneme engine
- [bacchus-nauer.md](bacchus-nauer.md) — bacchus-nauer — a language kit for making dsls
- [bidipoqo-handler-reconciliation.md](bidipoqo-handler-reconciliation.md) — handler reconciliation — standing handler chats, formalized
- [blog-daily-post.md](blog-daily-post.md) — blog + daily post — spec draft
- [card-bus.md](card-bus.md) — card bus — api routes, surfaces answer
- [canonical-travel.md](canonical-travel.md) — canonical travel — one computed answer, every surface renders it
- [casu-deck-supervisor.md](casu-deck-supervisor.md) — casu-deck supervisor + daemon modules
- [casu-hub.md](casu-hub.md) — the hub: laplaya becomes the casuconsulto.click mcp harness
- [casu-paste.md](casu-paste.md) — casu paste — pastebin service + tcpbot paste providers (draft)
- [dashboard-grammar.md](dashboard-grammar.md) — dashboard grammar — multi-tenant dashboard units, builder, mcp, split-field encryption
- [dashboard-mcp-usability.md](dashboard-mcp-usability.md) — dashboard mcp usability — discoverability, dry-run/rollback, teaching errors, Patch trial gate
- [devlog-gitlog.md](devlog-gitlog.md) — two-variant devlog: #devlog + #git-log (+ #git-projects)
- [discord-admin-bot.md](discord-admin-bot.md) — discord admin bot + casu-mcp discord module — spec v0
- [discord-control-surface.md](discord-control-surface.md) — tacitus discord bot — control/configuration surface spec v0
- [elicit.md](elicit.md) — elicit — structured elicitation from oz over arbitrary data (formerly ratify)
- [divergence-baseline.md](divergence-baseline.md) — divergence baseline — diff-only alerting for delegate ingest
- [gmod-media-player.md](gmod-media-player.md) — gmod media player — rip-and-play youtube + jellyfin, no provider player
- [go.md](go.md) — go — casuconsulto.click link minifier
- [hot-swap.md](hot-swap.md) — casu-deck update-in-place / hot-swap roadmap
- [interface-patterns.md](interface-patterns.md) — interface patterns — all interfaces
- [irc-predicate-search.md](irc-predicate-search.md) — structured predicate search over irc logs
- [irc-sessions.md](irc-sessions.md) — sessions + holder/brain — uniform accounts, reload without disconnect
- [irc-state-store.md](irc-state-store.md) — irc state store — central layout/prefs for la.irc + hardchats
- [la-cast.md](la-cast.md) — la.cast — casu-deck sends media to the tv, and drives it
- [lane-status-relay.md](lane-status-relay.md) — lane status + relay queue — shared state for side chats
- [la-lay.md](la-lay.md) — la.lay — generalized overlay layer hosting casu-deck module elements over games
- [la-logia.md](la-logia.md) — la.logia — log sink, object stream, viewer
- [la-midi.md](la-midi.md) — la.midi
- [la-pet.md](la-pet.md) — la.pet — desktop tacitus pet
- [la-toys.md](la-toys.md) — la.toys — little toys in casu-deck
- [la-trackist.md](la-trackist.md) — la.trackist
- [local-agent-proposals.md](local-agent-proposals.md) — local-agent proposal surfacing in casu-deck
- [local-agent.md](local-agent.md) — local-agent — gated local harness for oz's machines
- [mcp-dialogues.md](mcp-dialogues.md) — mcp dialogues + approvals queue
- [memory-retrieval-ranking.md](memory-retrieval-ranking.md) — memory retrieval ranking — answers, not volume
- [module-feed.md](module-feed.md) — casu-deck per-module shipping feed + hash-diff update apply
- [music-pond.md](music-pond.md) — :music.pond — retention pond commands in tcpbot
- [pet-battery.md](pet-battery.md) — pet × battery — behaviour from oz's current state
- [phone-approvals.md](phone-approvals.md) — phone approvals — every casu-deck card, both surfaces
- [player-api-box-migration.md](player-api-box-migration.md) — la.playa api on the api box — spec + migration
- [prompt-harness.md](prompt-harness.md) — prompt dispatch → 343-harness: agent-onboarding test surface
- [rd2000-image-player.md](rd2000-image-player.md) — rd2000-image-player — spec
- [reaction-prosthesis.md](reaction-prosthesis.md) — reaction-prosthesis — spec v1
- [relay-envelope-ledger.md](relay-envelope-ledger.md) — relay envelope ledger — running total + routed metadata endpoint, bodies delete-on-ack
- [relay-watcher.md](relay-watcher.md) — relay watcher — delivery in the watcher, wake pointer only
- [tcpbot-mirror-discord.md](tcpbot-mirror-discord.md) — tcpbot mirror — discord split spec v0
- [tcpbot-on-bownser.md](tcpbot-on-bownser.md) — tcpbot-on-bownser (f35)
- [themes-components-registry.md](themes-components-registry.md) — global component registry
- [themes-deck.md](themes-deck.md) — casu-deck themes — site catalogue port
- [themes-v2.md](themes-v2.md) — themes v2 — directory bundles, manifest, negotiated loading

## archive index (`specs/`)

the rounded-up back catalog, oldest first. titles are the specs' own
headings.

| date | title | spec |
|---|---|---|
| 2026-11-11 | MARKUS COGNITIVE SPECIFICATION & SYSTEM PROMPT | [specs/assessment/MARKUS_SYSTEM_SPEC.md](specs/assessment/MARKUS_SYSTEM_SPEC.md) |
| 2026-11-12 | MIRROR-CALIBRATION-PROPOSAL.md: AI Persona Calibration & 12-Prompt Battery | [specs/assessment/MIRROR-CALIBRATION-PROPOSAL.md](specs/assessment/MIRROR-CALIBRATION-PROPOSAL.md) |
| 2026-11-12 | MARKUS COGNITIVE SPECIFICATION & SYSTEM PROMPT | [specs/markus-web/MARKUS_SYSTEM_SPEC.md](specs/markus-web/MARKUS_SYSTEM_SPEC.md) |
| 2026-11-14 | Journal–Dossier Proposal — 2026-11-14 | [specs/assessment/journal-dossier-proposal-2026-11-14.md](specs/assessment/journal-dossier-proposal-2026-11-14.md) |
| 2026-11-14 | innovator redesign: standalone, hourly, with feedback | [specs/assessment/queue-innovator-redesign.md](specs/assessment/queue-innovator-redesign.md) |
| 2026-11-15 | rearchitecture roadmap — decoupling the queue, the relay, the watcher, and the projects | [specs/assessment/rearchitecture-roadmap-2026-11-14.md](specs/assessment/rearchitecture-roadmap-2026-11-14.md) |
| 2026-11-15 | paradox engine — v2 genesis spec (filed 2026-11-15 18:46 CST, queue item `2026-11-15-1846-tacitus-to-markus-paradox-engine.md`) | [specs/paradox-engine/paradox-engine-spec.md](specs/paradox-engine/paradox-engine-spec.md) |
| 2026-11-17 | critic spec — the qa analyst loop | [specs/orchestration-kit/critic-spec.md](specs/orchestration-kit/critic-spec.md) |
| 2026-11-17 | design notes — why the system is shaped this way | [specs/orchestration-kit/design-notes.md](specs/orchestration-kit/design-notes.md) |
| 2026-11-17 | harness adapter — how to swap the worker | [specs/orchestration-kit/harness-adapter.md](specs/orchestration-kit/harness-adapter.md) |
| 2026-11-17 | operator relay pattern — signal <-> queue | [specs/orchestration-kit/operator-relay-pattern.md](specs/orchestration-kit/operator-relay-pattern.md) |
| 2026-11-18 | plan object — spec v0.1 (draft, spec only, no code) | [specs/assessment/plan-object-spec.md](specs/assessment/plan-object-spec.md) |
| 2026-11-19 | Project spec — multilingual phonological database | [specs/ipa-phonetic-database/ipa-repository-project-spec.md](specs/ipa-phonetic-database/ipa-repository-project-spec.md) |
| 2026-11-20 | Headless-context design — minimal context for janus headless runs | [specs/cloud-hosting/headless-context-design.md](specs/cloud-hosting/headless-context-design.md) |
| 2026-11-21 | diogenes funnel — decision-model spec, draft v0.1 (spec only, no code) | [specs/assessment/diogenes-funnel-spec.md](specs/assessment/diogenes-funnel-spec.md) |
| 2026-11-22 | hub contents proposal — 2026-11-22 | [specs/projects-hub/hub-contents-proposal.md](specs/projects-hub/hub-contents-proposal.md) |
| 2026-11-26 | Journal watcher — spec | [specs/journal-watcher/journal-watcher-spec.md](specs/journal-watcher/journal-watcher-spec.md) |
| 2026-11-27 | MARKUS COGNITIVE SPECIFICATION & SYSTEM PROMPT | [specs/markus-character-assessment/markus-spec-draft.md](specs/markus-character-assessment/markus-spec-draft.md) |
| 2026-11-27 | Spec draft — provenance & working notes | [specs/markus-character-assessment/spec-provenance.md](specs/markus-character-assessment/spec-provenance.md) |
| 2026-11-28 | Project Spec: Lean Decomp/Recomp Launcher, Background Indexer & Web Catalog | [specs/recomp-launcher/spec.md](specs/recomp-launcher/spec.md) |
| 2026-11-28 | recomp-launcher: asset manifest, folder scan, easy setup, store detection | [specs/recomp-launcher/recomp-asset-manifest-spec-for-markus.md](specs/recomp-launcher/recomp-asset-manifest-spec-for-markus.md) |
| 2026-11-30 | queue-in-a-box + federation — design sketch | [specs/queue-federation/federation-design-2026-11-30.md](specs/queue-federation/federation-design-2026-11-30.md) |
| 2026-11-30 | imap mcp design — generalized email for muse | [specs/email-mcp/imap-mcp-design-2026-11-30.md](specs/email-mcp/imap-mcp-design-2026-11-30.md) |
| 2026-12-01 | daw as an api — spec draft v0.1 | [specs/daw-engine/daw-as-api-spec-2026-11-30.md](specs/daw-engine/daw-as-api-spec-2026-11-30.md) |
| 2026-12-01 | stateful dictation — spec v0.1 | [specs/stateful-dictation/stateful-dictation-spec.md](specs/stateful-dictation/stateful-dictation-spec.md) |
| 2026-12-01 | 343-harness as the single inference service — design, 2026-12-01 | [specs/343-harness-local-coding-harness/harness-inference-service-design-2026-12-01.md](specs/343-harness-local-coding-harness/harness-inference-service-design-2026-12-01.md) |
| 2026-12-02 | streaming irc — spec draft v0.1 | [specs/irc-streaming/irc-streaming-spec.md](specs/irc-streaming/irc-streaming-spec.md) |
| 2026-12-04 | markus spec — provenance | [specs/spec-provenance/markus-spec-provenance.md](specs/spec-provenance/markus-spec-provenance.md) |
| 2026-12-04 | phase 2 design avenues — provenance | [specs/spec-provenance/design-avenues-provenance.md](specs/spec-provenance/design-avenues-provenance.md) |
| 2026-12-04 | master — specifying capacity across the specs | [specs/spec-provenance/master-specifying-capacity.md](specs/spec-provenance/master-specifying-capacity.md) |
| 2026-12-04 | daw as an api — provisional decisions for the bounded experiment | [specs/daw-engine/daw-as-api-provisional-decisions-2026-12-01.md](specs/daw-engine/daw-as-api-provisional-decisions-2026-12-01.md) |
| 2026-12-05 | blocks + aliases — design spec | [specs/gigglebitch-core/blocks-aliases-design.md](specs/gigglebitch-core/blocks-aliases-design.md) |
| 2026-12-05 | Antigravity (`agy`) Format & Discovery on Windows | [specs/harness-accounting-work/agy_format.md](specs/harness-accounting-work/agy_format.md) |
| 2026-12-05 | harness accounting build notes — 2026-12-05 | [specs/harness-accounting-work/accounting-build-notes-2026-12-05.md](specs/harness-accounting-work/accounting-build-notes-2026-12-05.md) |
| 2026-12-05 | [0] AI & Cloud Inference Subsystem Reference | [specs/tcpbot/AI_AND_OLLAMA.md](specs/tcpbot/AI_AND_OLLAMA.md) |
| 2026-12-05 | [0] Architecture & Plugin Inventory Reference | [specs/tcpbot/ARCHITECTURE_INVENTORY.md](specs/tcpbot/ARCHITECTURE_INVENTORY.md) |
| 2026-12-05 | [0] Authentication & Security Architecture | [specs/tcpbot/AUTH_AND_SECURITY.md](specs/tcpbot/AUTH_AND_SECURITY.md) |
| 2026-12-05 | [0] Database & Storage Architecture | [specs/tcpbot/DATABASE_AND_STORAGE.md](specs/tcpbot/DATABASE_AND_STORAGE.md) |
| 2026-12-05 | [0] Flood Prevention & Throttling System | [specs/tcpbot/FLOOD_AND_THROTTLING.md](specs/tcpbot/FLOOD_AND_THROTTLING.md) |
| 2026-12-05 | [0] Operations, Deployment & Hot-Reloading Guide | [specs/tcpbot/HOT_RELOAD_AND_OPERATIONS.md](specs/tcpbot/HOT_RELOAD_AND_OPERATIONS.md) |
| 2026-12-05 | [0] IRC Bot - Plugin Developer Guide & LLM Primer | [specs/tcpbot/PLUGIN_DEVELOPMENT.md](specs/tcpbot/PLUGIN_DEVELOPMENT.md) |
| 2026-12-05 | [0] Core Ruby API Reference | [specs/tcpbot/CORE_API.md](specs/tcpbot/CORE_API.md) |
| 2026-12-05 | [0] Plugins Method & API Reference | [specs/tcpbot/PLUGINS_API.md](specs/tcpbot/PLUGINS_API.md) |
| 2026-12-05 | MARKUS COGNITIVE SPECIFICATION & SYSTEM PROMPT | [specs/tcpbot/MARKUS_SYSTEM_SPEC.md](specs/tcpbot/MARKUS_SYSTEM_SPEC.md) |
| 2026-12-05 | MARKUS COGNITIVE SPECIFICATION (DISTILLED CLOUD VARIANT) | [specs/tcpbot/MARKUS_SYSTEM_SPEC_DISTILLED.md](specs/tcpbot/MARKUS_SYSTEM_SPEC_DISTILLED.md) |
| 2026-12-06 | kinetic typography lyric videos — design | [specs/suno/design-2026-12-02.md](specs/suno/design-2026-12-02.md) |
| 2026-12-07 | etymology explorer — schema 02, affixes draft | [specs/etymology-explorer/schema-02-affixes-draft.md](specs/etymology-explorer/schema-02-affixes-draft.md) |
| 2026-12-07 | etymology explorer — schema 01 | [specs/etymology-explorer/schema-01.md](specs/etymology-explorer/schema-01.md) |
| 2026-12-07 | locational jitter for `ascii` / `ghost_ascii` | [specs/gigglebitch-core/ascii-locational-jitter.md](specs/gigglebitch-core/ascii-locational-jitter.md) |
| 2026-12-07 | gigglebitch DSL — spec | [specs/gigglebitch-core/gigglebitch-dsl-v2.md](specs/gigglebitch-core/gigglebitch-dsl-v2.md) |
| 2026-12-07 | gigglebitch DSL parameter range audit | [specs/gigglebitch-core/param-range-audit.md](specs/gigglebitch-core/param-range-audit.md) |
| 2026-12-07 | rust engine core for gigglebitch — design | [specs/gigglebitch-core/rust-engine-core-design.md](specs/gigglebitch-core/rust-engine-core-design.md) |
| 2026-12-07 | set-palettes / density-ordered palettes | [specs/gigglebitch-core/set-palettes-density-ordered.md](specs/gigglebitch-core/set-palettes-density-ordered.md) |
| 2026-12-07 | paren form + optional `layer` — DSL spec | [specs/gigglebitch-core/paren-form-layer-optional.md](specs/gigglebitch-core/paren-form-layer-optional.md) |
| 2026-12-07 | subs + aliases — design spec | [specs/gigglebitch-core/subs-args-design.md](specs/gigglebitch-core/subs-args-design.md) |
| 2026-12-07 | harness accounting: per-model + per-caller — design | [specs/email-signup/harness-accounting-design.md](specs/email-signup/harness-accounting-design.md) |
| 2026-12-07 | email + password signup — endpoint contract for the frontend step | [specs/email-signup/contract.md](specs/email-signup/contract.md) |
| 2026-12-08 | the gigglebitch community — design spec | [specs/email-signup/community-design.md](specs/email-signup/community-design.md) |
| 2026-12-08 | beat-grid pulsation in the DSL — design proposal | [specs/suno/beat-grid-proposal-2026-12-08.md](specs/suno/beat-grid-proposal-2026-12-08.md) |
| 2026-12-08 | streaming irc — spec draft v0.2 | [specs/streaming-irc/streaming-irc-spec-v0.2.md](specs/streaming-irc/streaming-irc-spec-v0.2.md) |
| 2026-12-08 | kinetic typography DSL — spec v0.3 | [specs/kinesys-service/dsl-spec-2026-12-04.md](specs/kinesys-service/dsl-spec-2026-12-04.md) |
| 2026-12-08 | deploy / orchestrate script — spec (draft, dec 8, 2026) | [specs/github-sync/deploy-orchestrate-spec-2026-12-08.md](specs/github-sync/deploy-orchestrate-spec-2026-12-08.md) |
| 2026-12-08 | wake-trigger spec — v1 | [specs/wake-trigger/SPEC.md](specs/wake-trigger/SPEC.md) |
| 2026-12-09 | worker tool inventory — what the wake-trigger worker can actually call | [specs/wake-trigger/worker-tools.md](specs/wake-trigger/worker-tools.md) |
| 2026-12-09 | bidipoqo boundary map | [specs/wake-trigger/boundary-map.md](specs/wake-trigger/boundary-map.md) |
| 2026-12-09 | stem enrichment for kinesys — design proposal | [specs/suno/stem-enrichment-design-2026-12-09.md](specs/suno/stem-enrichment-design-2026-12-09.md) |
| 2026-12-09 | media downloader — design | [specs/media-downloader/DESIGN.md](specs/media-downloader/DESIGN.md) |
| 2026-12-09 | 343 embed for la.playa — survey + design | [specs/343-embed/DESIGN.md](specs/343-embed/DESIGN.md) |
| 2026-12-10 | la.playa offline / PWA / local files — design spec | [specs/player/offline-pwa-local-files-DESIGN.md](specs/player/offline-pwa-local-files-DESIGN.md) |
| 2026-12-10 | windows spotlight + remote 343-harness — draft spec, 2026-12-10 | [specs/343-harness-local-coding-harness/windows-spotlight-and-remote-harness-spec-2026-12-10.md](specs/343-harness-local-coding-harness/windows-spotlight-and-remote-harness-spec-2026-12-10.md) |
| 2026-12-10 | kinetic typography DSL — spec v0.3 | [specs/kinesys-service/dsl-spec-2026-12-04--2026-12-10.md](specs/kinesys-service/dsl-spec-2026-12-04--2026-12-10.md) |
| 2026-12-10 | 343 eternity engine — mobile layout spec (draft) | [specs/343-engine/mobile-layout-spec-2026-12-10.md](specs/343-engine/mobile-layout-spec-2026-12-10.md) |
| 2026-12-10 | dispatch + read-only — build contract (coordinator, Dec 10 2026) | [specs/dash-refresh/dispatch-contract-2026-12-10.md](specs/dash-refresh/dispatch-contract-2026-12-10.md) |
| 2026-12-10 | trackist themes, palettes, nanoloop view + mobile layout — spec draft | [specs/trackist/trackist-themes-palettes-spec.md](specs/trackist/trackist-themes-palettes-spec.md) |
| 2026-12-11 | harness accounting: per-model + per-caller — design | [specs/gigglebitch-api/harness-accounting-design.md](specs/gigglebitch-api/harness-accounting-design.md) |
| 2026-12-11 | Antigravity (`agy`) Format & Discovery on Windows | [specs/343-harness/agy_format.md](specs/343-harness/agy_format.md) |
| 2026-12-11 | [0] Architecture & Plugin Inventory Reference | [specs/tcpbot/ARCHITECTURE_INVENTORY--2026-12-11.md](specs/tcpbot/ARCHITECTURE_INVENTORY--2026-12-11.md) |
| 2026-12-11 | [0] Database & Storage Architecture | [specs/tcpbot/DATABASE_AND_STORAGE--2026-12-11.md](specs/tcpbot/DATABASE_AND_STORAGE--2026-12-11.md) |
| 2026-12-11 | [0] AI & Cloud Inference Subsystem Reference | [specs/tcpbot/AI_AND_OLLAMA--2026-12-11.md](specs/tcpbot/AI_AND_OLLAMA--2026-12-11.md) |
| 2026-12-11 | theme token schema | [specs/themes/schema.md](specs/themes/schema.md) |
| 2026-12-11 | the selector contract | [specs/themes/CONTRACT.md](specs/themes/CONTRACT.md) |
| 2026-12-11 | the programmatic hub — design | [specs/projects-hub/PROGRAMMATIC.md](specs/projects-hub/PROGRAMMATIC.md) |
| 2026-12-11 | la.playa offline / PWA / local files — design spec | [specs/player/offline-pwa-local-files-DESIGN--2026-12-11.md](specs/player/offline-pwa-local-files-DESIGN--2026-12-11.md) |
| 2026-12-11 | multi-turn bidipoqo: workers as tools, tool calling all the way down | [specs/wake-trigger/multiturn-tool-calling.md](specs/wake-trigger/multiturn-tool-calling.md) |
| 2026-12-11 | wake-trigger spec — v1 | [specs/wake-trigger/SPEC--2026-12-11.md](specs/wake-trigger/SPEC--2026-12-11.md) |
| 2026-12-11 | .tck — the trackist native format (spec v0.1, draft) | [specs/trackist/tck-format.md](specs/trackist/tck-format.md) |
| 2026-12-11 | push transport sketch | [specs/wake-trigger/push-transport-sketch.md](specs/wake-trigger/push-transport-sketch.md) |
| 2026-12-11 | dev preview environment | [specs/trackist/preview-environment.md](specs/trackist/preview-environment.md) |
| 2026-12-11 | deployment budget — spec | [specs/deploy-budget/SPEC.md](specs/deploy-budget/SPEC.md) |
| 2026-12-11 | deployment as ingest — ssr, ci, cd spec | [specs/deploy-budget/INGEST-SPEC.md](specs/deploy-budget/INGEST-SPEC.md) |
| 2026-12-11 | revision brief — how i talk to the machine, realistic edition | [specs/how-i-talk-to-the-machine/revision-brief-realistic-edition.md](specs/how-i-talk-to-the-machine/revision-brief-realistic-edition.md) |
| 2026-12-11 | retention-pond delegates vs p2p colocation | [specs/retention-pond/delegate-vs-p2p-sketch.md](specs/retention-pond/delegate-vs-p2p-sketch.md) |
| 2026-12-11 | audio ransom note — vocal splice engine — spec v0 | [specs/audio-ransom-note/SPEC.md](specs/audio-ransom-note/SPEC.md) |
| 2026-12-12 | incremental game — unfolding systems, spec v0 | [specs/incremental-game/SPEC.md](specs/incremental-game/SPEC.md) |
| 2026-12-12 | euthymia — spec v0 | [specs/euthymia/SPEC.md](specs/euthymia/SPEC.md) |
| 2026-12-12 | metapoiesis — spec v0 (formerly audio-hud slug; names locked 2026-12-13) | [specs/metapoiesis/SPEC.md](specs/metapoiesis/SPEC.md) |
| 2026-12-13 | roland in the deep — spec v0 | [specs/roland-in-the-deep/SPEC.md](specs/roland-in-the-deep/SPEC.md) |
| 2026-12-13 | the expanded rebirth rack — spec v0 | [specs/roland-in-the-deep/RACK-SPEC.md](specs/roland-in-the-deep/RACK-SPEC.md) |
| 2026-12-13 | poop structures — spec seed v0 | [specs/poop-structures/SPEC.md](specs/poop-structures/SPEC.md) |
| 2026-12-13 | player caps data layer — spec v0 | [specs/player-caps-data-layer/SPEC.md](specs/player-caps-data-layer/SPEC.md) |
| 2026-12-13 | aohell — spec v0 | [specs/aohell/SPEC.md](specs/aohell/SPEC.md) |
| 2026-12-13 | discourse api — design formalization v0 | [specs/discourse-api/SPEC.md](specs/discourse-api/SPEC.md) |
| 2026-12-13 | tdd process + test pseudolanguage — formalization v1 | [specs/tdd-process/SPEC.md](specs/tdd-process/SPEC.md) |
| 2026-12-13 | registry api — the site-wide registry service | [specs/registry-api/SPEC.md](specs/registry-api/SPEC.md) |
| 2026-12-14 | agent onboarding + portable knowledge store | [specs/agent-onboarding/SPEC.md](specs/agent-onboarding/SPEC.md) |
| 2026-12-14 | noctis remix (working title) — spec v0 | [specs/noctis-remix/SPEC.md](specs/noctis-remix/SPEC.md) |
| 2026-12-14 | cads expansion — positive inverse dimensions | [specs/cads-api/SPEC.md](specs/cads-api/SPEC.md) |

added to `specs/` since the original roundup, not in the table above:

- [specs/343-harness-local-coding-harness/slice-0-1-concurrent-router-durable-dev-run-kernel-spec-2026-12-19.md](specs/343-harness-local-coding-harness/slice-0-1-concurrent-router-durable-dev-run-kernel-spec-2026-12-19.md) — 343-harness slice 0 + slice 1 — concurrent inference supply and durable dev-run kernel
- [specs/343-harness-local-coding-harness/slice-2-child-agent-spec-2026-12-20.md](specs/343-harness-local-coding-harness/slice-2-child-agent-spec-2026-12-20.md) — 343-harness slice 2 — child agents on the durable kernel
- [specs/343-harness-local-coding-harness/slice-3-representation-spec-2026-12-20.md](specs/343-harness-local-coding-harness/slice-3-representation-spec-2026-12-20.md) — 343-harness slice 3 — representation layer: views as clients
- [specs/343-harness-local-coding-harness/slice-4-self-building-and-roadmap-spec-2026-12-20.md](specs/343-harness-local-coding-harness/slice-4-self-building-and-roadmap-spec-2026-12-20.md) — 343-harness slice 4 — self-building accretion and remaining roadmap
- [specs/audio-ransom-note/phoneme-verification.md](specs/audio-ransom-note/phoneme-verification.md) — phoneme verification — spec v0.1
- [specs/blog/blog-daily-post.md](specs/blog/blog-daily-post.md) — blog + daily post — spec draft
- [specs/casu/delegate-model-spec.md](specs/casu/delegate-model-spec.md) — delegate model spec v1 (first slice)
- [specs/cloud-box/screenshot-indexer-spec.md](specs/cloud-box/screenshot-indexer-spec.md) — semantic screenshot indexer — spec draft v0.1 (discussion-grade, not a build go)
- [specs/hardchats-multiprotocol/SPEC.md](specs/hardchats-multiprotocol/SPEC.md) — bownser in go — spec v0
- [specs/laplaya-daemon/daemon.md](specs/laplaya-daemon/daemon.md) — laplaya daemon -- spec
- [specs/laplaya-daemon/rust-daemon.md](specs/laplaya-daemon/rust-daemon.md) — laplaya rust daemon -- spec
- [specs/player/session-targeting.md](specs/player/session-targeting.md) — session targeting — spec
- [specs/redline/redline-spec-v0.1.md](specs/redline/redline-spec-v0.1.md) — redline — spec v0.1 (2026-12-21)
- [specs/trackist/instrument-system-SPEC.md](specs/trackist/instrument-system-SPEC.md) — trackist instrument system — spec
- [specs/trackist/player-engines.md](specs/trackist/player-engines.md) — player engines — classic game music in trackist

## contributing a spec

new specs land at the repo root as plain markdown, one file per
project/feature, named for the project. keep attributions honest:
decisions, proposals, and open questions labeled as what they are.
don't edit an old spec to match what got built — write a new one or
amend with a dated note, so the record stays a record.

history/design notes: [docs/history.md](docs/history.md) — how the
archive was assembled, what was included or excluded, and its known
coverage limits.

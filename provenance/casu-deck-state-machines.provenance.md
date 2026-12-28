# casu-deck state machines — provenance

- origin: relayed task, 2026-12-28, casu-deck lane:
  capture + evaluate a state-machine spec seed —
  dynamically populated, calculated transitions,
  provenance, relay playbook, summary. the task
  wording arrived compressed; the seed's framing
  (generalize the daemon toggle) is tacitus's
  reading of it, unratified. no oz quote in hand
  for the generalization itself.
- oz ruling in hand, 2026-12-28 ~08:37 cst,
  casu-deck chat: daemon start/stop should collapse
  into one dynamic entry — start if stopped, stop
  if started. that ruling is the seed's motivating
  instance, not a ruling for the general model.
- adjacent oz rulings the seed builds on, all
  recorded in their own provenance twins: tray
  customizable like the appbar (2026-12-28, surfaces
  twin); open sets get dispatch tables, never
  hardcoded switches (2026-12-26, AGENTS.md);
  module owns its domain, shared logic gets a
  broker (2026-12-27, core-extraction twin);
  approval cards carry plain-words consequence
  (2026-12-26, approval-card-identity twin).
- evaluation evidence, checked 2026-12-28 against
  the tree, not memory: daemon toggle worktree
  `~/workspace/casu-deck-daemon-toggle` commits
  ae0a288..3cb4267 (`LiveTitle` probe on
  `SurfaceDescriptor`, `TrayMenuAllocator`
  label logic, shell tray + bar menu); surfaces
  spec tray-customization section (allocator,
  one menu two renderers); supervisor desired-state
  and adoption as reported at snapshot 537;
  dependency lifecycle contract v16 + clean-exit
  reconciliation snapshot 520; la.broker capability
  matching snapshot 515; approval identity
  snapshot 510. snapshot numbers are lane reports,
  verify live before citing as running state.
- scope call, tacitus framing unratified: seed
  only, no build; boundary drawn at offered-
  transition derivation for surfaces/diagnostics,
  explicitly not a workflow/orchestration engine.
  build order and contract/manifest shape are
  proposals awaiting oz.
- amendment 2026-12-28: event sourcing folded in
  on relayed task (fold event sourcing la.logia
  replay into state machine spec seed evaluate).
  framing — machine facts as pinned la.logia entry
  kinds, current state as replay fold, firing as
  intent vs observation as fact — is tacitus's,
  unratified; no oz quote in hand for it. evidence
  checked against la-logia.md as built: seq
  sink-assigned, since_seq replay subscribe,
  retention/collapse/drop/never-reject behaviors
  named as the four conflicts machine kinds must
  be exempt from.
- amendment 2026-12-28: time-delta envelope folded
  in on relayed task (fold time delta envelope
  into state machine event seed). framing —
  mono_ms/dt_ms/mono_clock beside ts/ts_ingest,
  durations from mono within a boot, wall age
  approximate-and-labeled across boots, dt as
  checksum/replay pace never summed by the fold,
  fields under envelope v1 promoting at v2 — is
  tacitus's, unratified; no oz quote in hand for
  it. evidence checked against la-logia.md +
  tree: envelope v1 carries ts/ts_ingest wall
  strings only (go/internal/logia Entry, no mono
  field), promotion rule (universal field joins
  envelope at next v) is la-logia.md's own.

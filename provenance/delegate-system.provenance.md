# delegate-system provenance

- oz, 2026-12-23 23:56 cst (relayed via parent agent): build delegate
  library now; delegate feature with everything; delegate discovery
  protocol (seeded instances + tailscale/local discovery); maintained
  delegate list (discovery adds, falling off network removes);
  per-job use-delegate option on services like kinesys/gigglebitch;
  laptop over tailscale when oz is using it; oz is the only one who
  can use it; juice certain things more heavily.
- oz amendment, same night (relayed verbatim): "yeah but like nothing
  else is going to show up on tailscale, let's be real" — tailscale
  presence is a strong trust signal: tailnet peer advertising delegate
  service auto-adds to list as usable with at most one-time first-use
  approval, then trusted; no heavyweight enrollment for tailscale
  path; scoped token anyway, invisible in normal use; mDNS/local
  stays candidate-only until approved; seeded unchanged.
- verified current state 2026-12-23 by three read-only inventories in
  `~/workspace/delegate-build/`:
  - `inventory-pond.md`: pond master `retention-pond/app.py` (python
    stdlib), agent `delegate/pond_delegate.py`, 11 protocol messages,
    lease 600s/heartbeat 30s, 50mb single-put artifact cap, failure
    classes + breakers, delegate-zero; gaps incl. corrupt
    `delegates.json` silent loss and hello-narrows-forever
    (granted/advertised/effective conflated). extraction boundary in
    that file is the library's starting shape.
  - `inventory-casu.md`: casu delegate module observation-only
    (signed reports, no execution), workpath routes are static prose,
    tailscale peers `cloud` + `flyusa-32` (lenovo), status text-only
    (no `--json`), repo names delegate/delegates/delegate-system/
    workpath all free in casuconsulto org.
  - `inventory-consumers.md`: kinesys has no auth (gate must be
    built, fail closed; `RenderBody.use_delegate` hook at
    `enqueue_render`; package 26mb proof, outputs to 231mb);
    gigglebitch has passkey/oauth sessions + `GIGGLE_OWNERS`, sync
    renders, no job model, form `user_id` caller-asserted;
    local-agent composition verdict: delegate as new grant kind
    inside local-agent, not a separate trust root, not exec-allowlist
    steady state.
- prior proof on record (inventory-consumers): kinesys render
  package 26mb shipped to the lenovo via a local-agent ssh grant,
  rendered 163.9s at 37.7fps, mp4 back, grant revoked.
- tacitus framing/inference, unratified unless oz says otherwise:
  protocol message shapes beyond pond's eleven, routing policy names
  (auto/prefer/require/never), chunk size 4mib, enrollment-delivery
  mechanics for the tailscale token, 30d standing-grant ttl proposal,
  slice ordering after slice 1, discord feed pick (#git-projects).

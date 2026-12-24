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
- oz amendment, 2026-12-24 ~00:10 cst (relayed verbatim): "unless
  the vm is the delegate." context: a preview had been generated on
  the vm instead of the lenovo. meaning ratified with it: the vm is
  itself a delegate node in the list, not a special case outside the
  system; every execution site (lenovo, vm, ec2, cloudzy, macbook)
  is a delegate entry with capabilities, speed profile, and
  presence; "run it here" is routing to the local delegate; result
  delivery names which delegate ran it and where the artifact lives.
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
- oz amendment, 2026-12-24 00:14 cst (relayed verbatim): "for the
  delegate thing, all this really needs to be is a system that can
  relay messages to delegate instances, as well as a mechanism for
  enumerating and querying those instances of their capabilities.
  then consumers of it will look for delegate that advertise the
  right capabilities, and when they find one, they ship a control
  message and payload to whatever delegate satisfies their criteria"
  and "ideally the delegation system doesn't need to know anything
  about the actual logic or structure of the things using it, it
  just exists basically as infrastructure to facilitate
  communication and discovery". meaning ratified with it: the core
  is communication + discovery infrastructure only — addressing,
  presence, capability advertisement/query, delivery, auth — with
  capability names, control messages, and payloads opaque. the
  earlier framing with the job lifecycle (claim/lease, routing
  policies, failure classes, breakers, first-complete-wins,
  tombstone veto) inside the core is superseded by this ruling; that
  lifecycle moves to a consumer-side pattern layer
  (`delegate_jobs`, the slice 1 implementation retained as the
  reference pattern) on top of the relay, and the core relay must
  not depend on it.
- tacitus framing/inference, unratified unless oz says otherwise:
  protocol message shapes beyond pond's eleven, routing policy names
  (auto/prefer/require/never), chunk size 4mib, enrollment-delivery
  mechanics for the tailscale token, 30d standing-grant ttl proposal,
  slice ordering after slice 1, discord feed pick (#git-projects).
- oz amendment, 2026-12-24 ~00:16 cst (relayed verbatim): "yeah.
  and then individual properties can vendor their own specific
  extensions for it, if they want the delegate protocol to speak
  something specific about their language. but it doesn't have to,
  it can just ferry bytes blissfully ignorant." meaning ratified
  with it: properties may vendor delegate extensions (handler +
  capability schema + message vocabulary) plugging into agent/core
  without core changes; core remains byte-ferrying and blissfully
  ignorant; extension versioning is the extension's problem,
  advertised as capability attributes.

# owner/session binding + stale reconcile

status: proposed, 2027-01-02. not build authorization.
dependencies: none. unblocked.
languages: javascript (casu record/reconcile), go (cash
session-end hook).

expectations (ratified oz 2027-01-01/02): transactions bind by
owner type, not uniformly to a terminal session.

- terminal-owned leaf tx die/orphan with their session.
- delegate-owned tx bind to job liveness.
- machine producers heartbeat.
- slice/feature-set/project-owned tx outlive individual
  sessions and stale mainly by inactivity.
- children reconcile beneath longer-lived parents.
- stale + owner dead = orphan, reconcile by evidence: close
  if landed, suspend if resumable, abort if litter.
- stale + owner alive = idle: prompt update or mark
  waiting/idle with reason; never reads "still running".
- suspended = intentionally parked, stale-exempt, reason and
  resume condition shown.
- cash session end fires the session-end path for tx bound to
  that session (close/suspend/orphan-mark per kind), not
  silence.
- legacy ownerless tx classify explicitly; unknown stated,
  never silently assigned a live owner.

current-state delta (audit tx `tx-7e7097683078`, 2027-01-02):
no owner/session/job field on tx record — key census over 804
tx files shows `chat` only; 0 open tx with owner or session
binding. stale proposal is kind-lifetime + idle-from-turns/
actions, proposal only, no liveness check, no evidence
reconcile, no idle prompt. suspended stale-exempt + reason +
resume re-snapshot already implemented and verified; keep.
session-end exists in casu and the json repl; cash (go) session
end does not call it. live at audit: 132 open tx, 129 stale
lines, 110 live non-test — the jan 1 pile of 51 grew.

acceptance (objective):
- tx record carries owner {type, id} for every new tx; a
  census query over new records shows 0 ownerless.
- killing a terminal session leaves its leaf tx orphan-marked
  within one reconcile pass, with evidence fields naming the
  reconcile outcome (closed-landed / suspended-resumable /
  aborted-litter) and the evidence read.
- delegate job death orphans its tx the same way; machine
  producer missing heartbeat past threshold reads stale, not
  running.
- idle-alive tx past threshold shows idle/waiting with reason
  in status output; suspended tx never appears in stale list.
- cash session exit triggers session-end for bound tx,
  proven by a scripted cash session open/exit cycle.
- legacy ownerless tx appear in a named classification report
  with counts; none auto-closed without evidence outcome.

open questions (oz ratification needed):
- stale thresholds per owner type (terminal idle, delegate
  silence, machine heartbeat, slice/feature-set inactivity).
- legacy ownerless classification rules: age/evidence cutoffs
  for close vs suspend vs abort vs leave-listed.
- idle prompt surface: status flag only, or notification
  (see notifications spec).

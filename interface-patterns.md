# interface patterns — all interfaces

provenance: `spec-provenance/interface-patterns-provenance.md`.

oz, dec 18 2026 15:13 cst: pattern all interfaces — settings
more than 2-3 items go in an expandable area, heading click
expands. first application: approve interface card bus
settings area, same day. this file is the standing record;
new patterns append here as oz rules them, each with its
date and first application.

## expandable settings (dec 18 2026)

- any settings area with **more than 2-3 items** goes in an
  expandable area, collapsed by default.
- **clicking the heading expands/collapses** it. the heading
  is the control — no separate chevron-only or button-only
  target, though a chevron shape cue rides along.
- 2-3 items or fewer stay open and visible. no click tax for
  a lone button or a single field.
- applies to all interfaces: web surfaces, deck windows,
  dashboard, phone pwas — not just approve.
- state is shape + text, never color alone (protanomaly
  rule): chevron rotation, expanded/collapsed semantics for
  assistive tech.
- an area that is the point of the page (a deep link lands
  on it, an error needs fixing inside it) may render open;
  settings at rest render collapsed.
- edits in progress must survive unrelated re-renders/polls
  of neighboring areas (separate containers, as approve
  already does for list vs settings).

reference implementation: approve
`assets/ui-patterns.js` — `expandableHtml({heading,
bodyHtml, esc, open})`, native `<details>/<summary>` so
heading click, keyboard, and screen-reader semantics come
free. applied dec 18 2026 to approve card bus settings
(6 standing-answer classes + global allow + min-objection
secs) and the approval history + pending explorer; passkey
registration, enroll, notify, and revoke (≤3 items each)
stay open.

## approval history explorer (dec 18 2026)

companion ruling, same message: the approve interface
explores past + pending approvals. ledger contract in
`approval-history.md`; explorer rules:

- browse/filter/detail, **read-only**: no edit, delete, or
  answer controls in history, ever. auditing, not editing.
- pending entries deep-link to the surface that can answer
  them (approve: `/?request=<id>` passkey signing for
  local-agent proposals, `/?deck=<id>` for deck/bus cards);
  resolved or past-expiry entries offer no action.
- current state is the latest ledger event per id (one row
  per event; resolution appends). "pending" filters on that
  merged state, not on the proposed event alone.
- auth reuses the surface's existing session where the
  ledger already accepts it (approve session = phone
  surface principal) — no second credential for lookback.

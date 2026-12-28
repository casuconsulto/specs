# approval card identity — dedupe, consequence, one card per question

provenance: `spec-provenance/approval-card-identity-provenance.md`.

status: spec formalized 2026-12-26; build order 3 of 5 in the
friction-systems set (proposed order item 2, partly blocked on
surfaces outside this estate). implementation lanes: casu-deck +
local-agent for estate-owned cards; muse surface is upstream.
slice 1 built 2026-12-26 (casu-deck ab38ea0, snapshot 510):
dedupe key + ask-count + coalescing on daemon cards
(approval/dialogue/proposal), consequence line opening every
card body, ledger carries key + count. resolution-reuse after
resolution and agent-side pre-ask (slices 3) not built;
consequence templates are kind/policy-level, per-action-kind
templates (slice 2 remainder) still open.

provenance: [provenance/approval-card-identity.provenance.md](provenance/approval-card-identity.provenance.md)

related: [approval-history.md](approval-history.md) (ledger this
spec feeds), [phone-approvals.md](phone-approvals.md),
[local-agent-proposals.md](local-agent-proposals.md),
[mcp-dialogues.md](mcp-dialogues.md).

## problem, from both sides of the card

on 2026-12-26 three identical approval requests (the same
read-only curl check of three github profile urls, asked at
14:30, 14:40, 14:50 cst) queued as three separate cards. the
person approving could not tell they were the same question, or
what tapping yes actually authorized beyond the raw command; the
agent asking could not see what the card looked like. approvals
are a consent surface: a card that does not state its consequence
in plain words, and a queue that asks the same question three
times, both degrade the consent they exist to collect. unseen or
unreadable approval is denial with extra steps.

## design

every approval request carries identity and consequence; queues
coalesce by identity.

- **dedupe key**: hash of (requester lane, action kind, canonical
  action bytes, scope). a second request with the same key while
  one is pending attaches to the pending card as "asked again",
  with count and last-asked time; it does not create a card. a
  request with the same key after resolution inside a short
  window (default 1h) reuses the resolution and says so in the
  ledger, unless scope widened — widened scope is a new question.
- **consequence line**: every card states, in plain words, what
  yes does, what no does, and what expiry does, generated from
  the action kind's template, not free text from the requester.
  raw command/bytes remain available below the consequence line,
  never instead of it.
- **scope shown = scope consented**: the card names the scope
  (once / session / standing) in the consequence line. standing
  grants name their revocation path on the card.
- **ledger records identity**: approval-history entries carry the
  dedupe key and ask-count, so "how many times did we ask this"
  is answerable from the ledger.
- **estate surfaces first**: casu-deck cards, phone approvals,
  local-agent proposals, and mcp dialogues implement identity +
  consequence. muse-native approval cards are upstream; this spec
  records the requirement and the estate-side workaround (agents
  coalesce before asking: check pending/history for the same key
  before issuing a request).
- **agent-side coalescing**: before issuing an approval request,
  the requesting lane checks for a pending identical request and
  waits on it instead of stacking another. retry loops that
  re-ask on a timer are the specific anti-pattern this kills.

## slices

1. dedupe key + ask-count in the approval ledger; estate card
   surfaces coalesce pending duplicates.
2. consequence-line templates per action kind on deck + phone
   cards; raw bytes demoted below the line.
3. agent-side pre-ask check documented in kb + implemented in the
   shared approval helper paths lanes actually call.
4. upstream requirement written up for muse feedback (card
   identity, coalescing, consequence line), filed only on oz's
   go-ahead.

## acceptance tests

- same request issued three times while pending: one card,
  ask-count 3, one resolution answers all three waiters.
- scope-widened variant of a resolved request: new card, not
  covered by prior resolution.
- every estate card kind renders a consequence line naming yes /
  no / expiry outcomes (snapshot tests per kind).
- ledger entry for a coalesced card shows key + ask-count.
- agent helper, given a pending identical request, waits instead
  of issuing (test with stubbed ledger).

## reuses

approval-history ledger and sync, phone-approvals both-surfaces
delivery, local-agent proposal signing (canonical bytes are the
dedupe input), card-bus routing.

## open questions

- open: resolution-reuse window length per action kind (read-only
  checks long, writes short or none). default: read-only 1h,
  writes never reuse.
- open: does ask-count escalation change presentation (a question
  asked 5 times should look different)? proposed: count shown,
  no auto-escalation; visibility first.

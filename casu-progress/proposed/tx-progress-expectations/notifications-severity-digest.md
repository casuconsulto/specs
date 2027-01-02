# notifications, severity-layered + digest

status: proposed, 2027-01-02. not build authorization.
dependencies: report-assembly-anomaly-widget (anomaly classes
and promotion rules define what is notifiable).
language: javascript.

expectations (ratified oz 2027-01-01/02): being told when
something changed is wanted potentially; asking is the
contract, push is the layer on top, never a substitute.
layered by severity:

- immediate: owed-from-oz, blocked, failed, terminal on
  something watched.
- surface-only: phase changes, meter movement, routine
  completion of unwatched work.
- digest: stale/idle accumulation, git exception counts,
  empty receipts, bypass counts — daily/weekly rhythm, not
  pings.
- never: heartbeats, read-only actions, anything the anomaly
  rules would not promote.
- notification content is the shallow report shape (headline
  + anomaly line naming source/reason), same record, no
  parallel truth.
- approval/attention budget respected: a ping per phase
  trains ignoring, and the owed-from-oz ping drowns in the
  same channel; frequency is a defect signal, counted.

current-state delta (audit tx `tx-7e7097683078`): ntfy topics
exist (doctor-red, deploy, blocked-on-oz, queue-done);
progress terminal transition publishes queue-done for every
terminal, watched or not. no owed/blocked/failed immediacy
from tx state, no digest, no watched concept.

acceptance (objective):
- fixture events per severity class route immediate /
  surface-only / digest / never as specified; terminal
  unwatched does not ping, terminal watched does.
- owed-from-oz, blocked, failed fixtures ping once each with
  shallow-shaped content; repeat/heartbeat fixtures ping zero.
- digest fixture aggregates stale/exceptions/empty/bypass
  counts with drill-down references, on the digest cadence.
- notification counts per class queryable for budget review.

open questions (oz ratification needed):
- watched definition: explicit watch, chat-originated work,
  parent-kind rollup, or layered combination.
- digest cadence and surface (daily note, standup, ntfy).
- immediate channel: ntfy topic, chat, deck, layered.

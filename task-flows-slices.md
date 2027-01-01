# task flows — slice plan

spec: `task-flows.md` (settled 2027-01-01). language: javascript
(bun). build call: oz, 2027-01-01.

## slice 1: graph core in the vm task runner

`depends_on` on unit files; load validation (unknown, self,
cycle through composition, capability negotiation); watermark
default with per-edge per-settlement override; blocked visible
status with reason; failure default block, per-edge stale/skip;
declared retry executed by runner, attempts counted; receipts
carry per-unit sequence and outputs keyed by capability,
missing required output does not settle resolved; downstream
clock per-unit declared, default removed; existing five units
unchanged. criteria 1-5, 9. evidence: runner test suite.

## slice 2: ec2 scheduler, durable queue, subscriber

resident scheduler on ec2, block-to-deadline plus watchdog
poll, offsets declared or name-derived, missed-run fires once.
durable ack-required queue; subscriber on vm holds outbound
connection, watchdog reinstalls after vm replacement; lease
twice declared expected duration, heartbeat extends, expiry
redelivers; payload is registered unit + validated args,
capability-routed dispatch. deploy through driver manifest,
token observed live. criterion 10.

## slice 3: agent nodes and proving edge

agent units as graph nodes via bidipoqo, receipt settles,
budget-visible including retries. chat-backup root daily,
wiki-candidates-scan pure downstream, decrypt-per-run, receipt
names manifest consumed, plaintext deleted. criteria 6, 7.

## slice 4: management surface

casu verb: explore units/edges/settlements/blocked reasons/
declarations, drill into run history and receipts, define/add
new unit validated before scheduling. status names source,
scope, freshness; empty vs unavailable vs partial distinct.
criteria 8, 11.

## slice 5: migration and rollback proof

existing units migrated or explicitly left schedule-fired;
rollback performed in test (graph disabled / edge removed +
clock restored). doctor checks for wedged scheduler, blocked
past deadline, unacked events. criterion 12.

## landed state (2027-01-01)

slice 1 adc3b7a, slice 2 b03997d deployed live, slice 3 81375e6
deployed slice 5, slice 4 casu flows verb live, slice 5:
proving edge registered disabled (no double-fire), dispatcher
installed detached, doctor checks wired casu + doctor.mjs,
rollback test green. activation flip done 2027-01-01 same-day
run: crons disabled, graph enabled, backup seq 1 manifest
chat-backup-2027-01-01t18-32-29-tgz-faa248e1f7b6, scan seq 1
consumed equal, 19 candidates delivered, budget 2. criterion 6
closed. inverted fetch-backup-content migration owed.

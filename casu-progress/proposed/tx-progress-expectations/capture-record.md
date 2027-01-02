# capture record — gloss tiers, scrubbing, streaming output

status: proposed, 2027-01-02. not build authorization.
dependencies: none. unblocked.
languages: go (cash capture), javascript (casu store/record).

expectations (ratified oz 2027-01-02): cash is the capture
surface, tx is the record, output mostly not stored.

- capture every command run in a tx-bound cash session,
  including delegate exec; retain detail by gloss tier, tier
  retention not capture.
  - casu commands: structured verb/args/outcome.
  - known tools (git/tests/builds/deploys): classified gloss
    plus dirty-tree delta (see dirty attribution spec).
  - unknown commands: scrubbed cmd+argv, cwd, exit, duration,
    generic gloss.
  - read-only noise: captured/counted, repeats collapsed,
    latest retained in detail.
- scrubbing layered by gloss tier, fail closed: structured
  fields scrubbed by schema, declared safe args retained,
  others typed placeholders (e.g. `--token <secret:len=40>`);
  unknown commands pattern-scrubbed for token formats,
  credential-ish `key=value`, url userinfo/query secrets, auth
  headers; per-arg length caps; env values never captured,
  names only if at all; credential-shaped unmatched values
  become placeholders, never retained.
- output streaming always: byte count and hash incremental,
  never whole-output buffering.
- short output inline in action record, bounded bytes/lines,
  scrubbed same as argv.
- large output metadata only: hash, bytes, exit, duration,
  bounded tail excerpt, worker summary if retention needed.
  the summary is the retention, not the output.
- blob store hash-addressed, capped, expiry by default,
  referenced from action record; triggers layered: explicit
  retain and failure evidence.
- unbounded acceptance case: `cash -c "yes $(yes `yes 'yes'`)"`
  — innermost never terminates, substitution buffers
  unboundedly in a naive shell; capture must stream, cap
  inline retention, keep the action running with heartbeat/
  elapsed/bytes-so-far, and on kill record signal, totals,
  honest summary. blob retention only on explicit request,
  still capped.
- tx-session binding: tx opened in a cash session binds to
  it; script/delegate owners bind to process/job (owner
  binding spec); captured actions accrue without worker
  reporting discipline.
- auto status authority layered by field: intent fields
  (phase, next, blocker) from worker progress notes; fact
  fields (last concrete thing done, files touched, freshness,
  exit outcomes) from captured actions; conflicts promote as
  anomalies (report assembly spec); silence past threshold
  reads stale/idle, never still-running.
- enforcement layered by command class: read-only free;
  ordinary writes with no tx warn, allow, record the bypass;
  destructive/deploy/git-publication refuse without tx with
  remedy; explicit override recorded with reason, never
  invisible. gloss tiers inspectable and correctable, because
  classification is load-bearing under refusal.

current-state delta (audit tx `tx-7e7097683078`): cash records
every command to local `history.jsonl` raw and unscrubbed,
with tx state not id; tx `actions` only from `casu do`;
exec.post forwards only git-push/file-event commands; 121 of
132 open tx `actions: 0`; delegate exec uncaptured. classify
is 7 coarse classes, unknown = read, no gloss tiers. scrubbing
exists on the shell-log path only; `doAction` stores raw
command + full output, buffers whole output (64mb maxBuffer),
always writes full output to content-addressed store. spec
text still describes hash+summary+tail + full side store —
pre-ratification shape. enforcement: write allowed unless
doctor red, ordinary-write bypass not recorded, overrides are
unrecorded env dismissals.

acceptance (objective):
- scripted tx session running casu/known/unknown/read-only
  commands yields action records per tier; `actions: 0` on a
  session that ran commands is impossible.
- delegate exec inside a tx-bound job appears as actions.
- secret-shaped argv fixtures (flags, url userinfo/query,
  auth headers, env-prefix assignments) appear in records
  only as typed placeholders; grep of store/history finds no
  fixture secret values.
- the `yes` acceptance case runs bounded: memory/disk flat
  past inline cap, action shows running + bytes-so-far, kill
  records signal + totals; no whole-output buffer.
- large-output command stores metadata + tail + summary, no
  full output unless explicit retain or failure trigger;
  blob entries carry cap/expiry and expire.
- no-tx ordinary write records a bypass entry; destructive/
  deploy/git-publication without tx refuses with remedy;
  override path records reason.

open questions (oz ratification needed):
- blob cap and expiry numbers; failure-evidence size class.
- gloss taxonomy contents: which tools are known-tier, what
  each gloss extracts, read-only collapse window.
- inline short-output byte/line bounds.
- bypass warning surface: stderr line, orient count, doctor.

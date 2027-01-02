# git close/push/exceptions over the tx-owned set

status: proposed, 2027-01-02. not build authorization.
dependencies: owner-binding-stale-reconcile (liveness),
dirty-attribution-owned-set (owned set).
language: javascript (casu close modules); go classification
mirror in cash.

expectations (ratified oz 2027-01-01/02): tx is the record,
git is publication. commit is the tx's closing action, not an
agent action inside the tx.

- `git add`, `git commit`, `git push` never manual inside a
  tx unless a named exception class applies:
  - repo surgery: rebase, cherry-pick, merge conflict
    resolution, bisect — intermediate commits are the work.
  - tool-forced: a tool requiring clean tree/commit mid-run,
    named in the record.
  - recovery: fixing a bad close, unstaging a sweep,
    repairing index state.
  every exception use: captured action, reason recorded,
  tx-owned set re-snapshotted after, counted in doctor. a
  class used weekly is a missing mechanism, not an exception.
- close that would commit requires `-m`; subject from `-m`,
  body capped phase/outcome digest (no heartbeats, no action
  log), `tx: <id>` trailer, elision counted.
- close stages exactly the tx-owned set by pathspec and
  commits that; nothing else.
- dirty close without `-m`, layered by owner liveness:
  owner alive refuses seal naming dirty files until `-m` or
  explicit no-commit; owner dead auto-suspends with dirty
  receipt; explicit no-commit seals flagged, dirty files
  named, no commit, nothing swept.
- staged-but-not-tx-owned files, layered by overlap: no
  overlap with owned paths — commit owned by pathspec, name
  foreign staged files in receipt, leave them staged and
  untouched; overlap or contested path being committed —
  refuse seal naming paths; post-commit index verification —
  foreign staged set identical before/after, or close reports
  its own failure as anomaly, never claims clean.
- push layered by kind + explicit intent: feature commits,
  never pushes; feature-set pushes only if tests gate passes
  and push intent declared at open or `--push` at close,
  visible in the record from birth; slice close digest names
  the commit range pushed or already-pushed. push failure is
  loud: flagged seal + anomaly promotion, never "done"
  reading as published when it is not.
- close seals terminal state: terminal overwrites current
  phase/state in every projection, prior phases in history;
  outcome first-class (state, reason, at, via, last captured
  action, file set); empty receipt flagged, not hidden;
  error-class close failure refuses seal, warning-class seals
  with flags; bound progress records terminalize with the tx;
  dead-owner outcome unknown stated honestly, never summary
  invented.

current-state delta (audit tx `tx-7e7097683078`): `git add`/
`git commit` classify read in cash, only push special; manual
push inside tx allowed and discharges feature tx. no exception
mechanism or doctor count. auto-commit stages owned files then
commits the entire index (`git diff --cached --name-only`) —
foreign staged sweep is the mechanism, exhibit specs commit
`6f5c126`; task/prototype/session-with-children close still
blunt `git add -A`. feature auto-commit falls back to tx
title, no `-m` required; body is trailer + last 3 decisions +
file list, no phase/outcome digest or elision count. no
owner-liveness layering, no explicit no-commit flag. push:
kind modules + tests gate exist, no intent at open, no
`--push`, slice digest names no range; repeated
`git-push result:inapplicable` because prerequisite is
footprint roots only — tx opened with `--path` but no
footprint never pushes. terminal does not overwrite phase in
status; outcome lacks last action + file set.

acceptance (objective):
- manual `git add`/`commit`/`push` inside tx refuses with
  remedy; each exception class path runs with reason recorded
  and doctor count incrementing.
- close `-m` commits exactly owned pathspec in a shared tree
  with foreign staged files present; foreign set byte-identical
  in index after; receipt names them.
- overlap/contested staged path refuses seal naming paths.
- dirty close without `-m`: alive refuses+named, dead
  auto-suspends with receipt, explicit no-commit seals flagged
  with no commit created (git log proof).
- commit body matches digest shape: subject, capped
  phase/outcome lines, elision count when capped, `tx:`
  trailer.
- feature close never pushes; feature-set without declared
  intent does not push, with intent + tests green pushes,
  tests red does not; slice digest names commit range.
- sealed tx status shows terminal state, no phase reading
  running; outcome carries last action + file set.

open questions (oz ratification needed):
- push-failure seal semantics final: flagged seal (assumed
  above from anomaly discussion) vs refuse seal.
- digest cap in lines; which phase/outcome events qualify.
- exception reason vocabulary: free text, class + text, or
  enumerated reasons per class.

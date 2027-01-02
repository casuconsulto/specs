# dirty attribution + tx-owned file set

status: proposed, 2027-01-02. not build authorization.
dependencies: capture-record (actions carry the deltas).
languages: go (cash watch/delta), javascript (casu record).

expectations (ratified oz 2027-01-02): an action knows which
files it touched; the tx knows exactly which files its session
changed. detection layered, attribution honest.

- declared scope bounds the search: tx open captures
  path/repo; detection watches inside it.
- filesystem watch during the command where available: paths
  written, created, deleted, renamed, timestamps inside the
  action interval.
- git status delta before/after as fallback and cross-check
  in repos: became dirty, cleaned, staged. known read-only
  gloss tier may skip the after-scan (latency).
- unknown/contested attribution first-class: another lane
  touching the same tree in the interval records the delta as
  contested, never silently claimed by whichever tx closes
  first. watch narrows the interval; it does not create
  certainty in a shared tree.
- tx-owned file set = dirty-at-open snapshot excluded unless
  touched, plus files touched per captured action, with
  contested paths marked contested in the set.
- renames, deletions, generated files, dirty-at-open files
  later touched, touched-then-reverted files each have a
  defined set outcome, recorded per action.

current-state delta (audit tx `tx-7e7097683078`): file events
exist for named tools (touch/cp/mv/mkdir/ln/tee/rm/redirects)
in casu-shell hooks; lazy repo footprint dirty-at-open;
directory snapshot/diff; directory-overlap naming in
reconcile. no filesystem watch, no per-action git delta,
contested attribution only for directory-scope children.
feature auto-commit sweeps pending-in-scope files never
touched by the tx, and attribution depends on exec.post file
events that mostly never fire.

acceptance (objective):
- scripted session touching/creating/deleting/renaming files
  in scope yields per-action touched sets matching the
  script; dirty-at-open untouched files absent from owned
  set; dirty-at-open later-touched files present.
- two concurrent sessions in one tree: overlapping-interval
  deltas record contested on both, neither claims sole
  ownership.
- read-only gloss commands pay no after-scan (timing or
  instrumentation evidence).
- touched-then-reverted file outcome matches the defined
  rule and is visible in the record.

open questions (oz ratification needed):
- watch mechanism per platform (linux vm now; lenovo/mac
  later) and fallback when unavailable.
- generated-file handling: owned, ignored by pattern, or
  named-separately in the set.
- contested resolution path: manual claim, owner-liveness
  tiebreak, or stays contested into close refusal (git spec).

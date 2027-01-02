# script entry into tx, layered

status: proposed, 2027-01-02. not build authorization.
dependencies: capture-record (commands inherit capture).
languages: go (cash directive), javascript (wrapper verb).

expectations (ratified oz 2027-01-01/02): scripts enter a
transaction at the beginning, exit at the end, everything in
the script tracked, progress reported properly — without
doctor parsing or gating every line.

- layered entry, all available:
  - wrapper verb, e.g. `casu tx run -- script`.
  - directive in script header honored by cash.
  - explicit open/close calls inside the script.
- precedence: wrapper outermost, header directive next,
  explicit calls join existing context or open a child; never
  a second root for the same run.
- entry/gates/conventions evaluate once at invocation, never
  per line, never in script stdout.
- commands inherit tx context; exec receipts, touched files,
  exit codes, duration accrue as actions (capture-record).
- explicit phase markers where declared; otherwise last
  completed command is last concrete thing done, heartbeat
  gives freshness.
- script run is an owner type (owner-binding spec): clean
  exit seals under kind semantics; nonzero exit records
  failed/aborted with partial footprint; killed script is a
  dead owner, orphan reconciliation applies.
- nested script joins parent or opens child as declared.
- opt-in: no auto-wrapping every script; read-only/recursive
  ledger flooding avoided.
- tx is a ledger, not atomicity: no implied rollback of
  partial side effects, stated in record and docs.

current-state delta (audit tx `tx-7e7097683078`): no
`casu tx run`, no header directive in cash; only explicit
`casu tx open/close` and the json repl. gates evaluate per
command in cash, not once per script.

acceptance (objective):
- same fixture script via wrapper, directive, and explicit
  calls produces one tx each with accrued actions; combined
  entry forms produce one root, children only as declared.
- gate/convention surfacing appears once at invocation;
  script stdout byte-identical to unwrapped run.
- clean exit seals; nonzero exit records failed with partial
  footprint; killed script orphan-marks and reconciles.
- nested script join vs child behavior matches declaration.
- unwrapped script creates no tx (opt-in proof).

open questions (oz ratification needed):
- directive syntax and which interpreters cash honors it for.
- phase marker syntax inside scripts.
- wrapper argument shape: kind/scope/title defaults.

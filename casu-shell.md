# casu-shell

status: slice 1 built 2026-12-29. provenance: `spec-provenance/casu-shell-provenance.md`.

## purpose

casu-first as physics, not prose. casu-shell is the shell tacitus runs in; every command passes classification, transition validation, and recording before execution. invalid transitions are refused with relevant documentation surfaced. the goal is not more instruction text; it is a binding mechanism at the action point.

## shape

- full posix compatibility target: runs existing scripts, pipelines, redirects, quoting, expansions, job control. slice 1 is a subset (below); compatibility grows by test, deviations named.
- powershell model: pipelines carry structured objects when the producer is known or enrichable; plain text otherwise. enrichment is always attempted; unenrichable output stays text inside a metadata envelope (exit, cwd, duration, hash, classification). formatting happens at the display edge only.
- go core: single static binary, login-shell-safe, fast startup, native process/signal/fd control. javascript extensions: enrichers and builtins declared in js, loaded by the go core over a small protocol; estate code plugs in there. embedded javascript interpreter (goja) is a later option, not slice 1.
- login shell is the end state, not slice 1. slice 1 runs as `-c`, script file, or stdin lines.

## state machine

- enumerated valid transitions: command class × precondition state (doctor ok/red/unknown, transaction open/none) → valid or invalid, each entry carrying a documentation pointer.
- transition table lives in the casu repo (`transitions.json`), versioned there; shell reads it. new command class = table entry. unknown class fails loud with docs.
- invalid transition: refuse before execution, surface the entry's documentation. red doctor is an invalid transition for state-changing classes (git push, ssh, deploy, dns, rm, writes outside workspace).
- every command classified and recorded regardless of class: command, cwd, exit, duration, classification, enriched kind, output hash. recording is not optional; refusal is recorded too.

## enrichment

- enricher dispatch table keyed by command + argument pattern; unknown values fail loud in the table, unenrichable output falls back to text envelope, never silent loss.
- slice 1 enrichers: `ls` → entries, `git status` → path/status objects, json stdout → parsed objects. object-consuming builtins (`count`, `json`, `where`) operate on objects; external downstream stages receive text rendering.

## slice 1

- repo casuconsulto/casu-shell, go.
- parser subset: simple commands, pipelines, redirects (`>`, `>>`, `<`, `2>`, `2>&1`), single/double quoting, `$VAR`/`${VAR}` expansion, env assignment prefix, `&&`/`||`/`;`.
- executor: object pipeline, builtins cd/export/echo/pwd/true/false/count/json/where.
- classification + transition validation + recording as above; state from environment in slice 1 (`CASU_SHELL_DOCTOR`, `CASU_SHELL_TX`), casu doctor/tx wiring next slice.
- tests cover parser, executor, enrichment, refusal.

## later slices

- casu doctor/tx state wiring, receipt freshness, bypass detection.
- js extension protocol + estate enrichers.
- posix completeness: functions, loops, conditionals, job control, globbing, command substitution.
- login shell install + doctor check (vm replacement eats shell entry; canonical install script, same pattern as ssh ensure).

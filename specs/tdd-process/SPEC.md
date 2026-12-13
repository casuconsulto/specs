# tdd process + test pseudolanguage — formalization v1

test-driven development as the standing way code gets built here, and a
test pseudolanguage oz can devise specifications in — readable notation
that translates deterministically into real tests in the repo. the prose
spec says why, the pseudolanguage says what must be true, the generated
tests prove it, the suite remembers it after everyone forgets.

status: formalized dec 13, 2026, on oz's "formalize the TDD process now"
plus, mid-write, "also i want to formalize a notion of a test
pseudolanguage for devising specifications in", and amended minutes
later on his pipeline ruling: translate the pseudolang to actual test
specifications, then work against those (section 7.1); and on his
feature-set intake ruling: capture the actual features and build
test coverage for them before development (section 3.1). this supersedes the
nov 15, 2026 harness/queue design (its enforcement machinery was
markus-era: a Drive wrapper, ozmos-complex registration, a queue-close
rule — none of which exist in the current repo/driver world) and
codifies the dec 11, 2026 standing rules into a process with gates.
oz's decisions, tacitus's proposals, and open questions are labeled
throughout; the mirror test applies. proposals below are process v1
until oz amends them — formalizing means they bind, not that they're
unarguable.

provenance: nov 15, 2026 02:45 cst (pytest, Drive harness, `test/` in
every code project, two enforcement hooks, filed urgent to markus,
stayed open) and its sibling that night (test-first promotion for
agents, section 9); dec 11, 2026 ~03:24 cst (tests published in repos,
proper code-path coverage, switch toward tdd, oz devises test scripts,
a failing oz test is the spec, never quietly weaken); dec 13, 2026
~05:37 cst (formalize now, plus the pseudolanguage).

ground truth at writing: 17 of 50 git repos in the workspace have a
root `tests/` directory — a metric that undercounts (vercel-apps is
a monorepo with tests in 21 of 28 subprojects; email-signup keeps
root-level test files). audit done dec 13, 2026:
`AUDIT-2026-12-13.md` beside this spec; of the 33 without root
`tests/`, 10 are real code projects with no suite, the rest are
spec-only, scratch clones, or covered in nonstandard shape. the
suites that exist mostly run on the runtime's own runner:
`python3 -m unittest discover -s tests` for python (discourse-api
15/15, deploy-budget 102/102 at last count), `node --test` for js
(themes). pytest — the nov 15 pick — survives in casu-mcp's venv
(34/34); an earlier draft of this paragraph claimed that suite
couldn't run here, which was wrong: it ran fine, it just wasn't
reproducible from a clean checkout because pytest was declared
nowhere. fixed dec 13 (requirements-dev.txt, casu-mcp @ 4e1ac2e).
reality diverged from the nov 15 decision for a good reason: the
services are stdlib-only on purpose, and a test runner that needs a
dependency tree and a prayer contradicts the thing it guards.
section 5 codifies reality instead of pretending otherwise.

---

## 1. why (oz, assembled from his rulings)

- ad-hoc checks vanish. a verification that lives in a shell command
  or a chat message protects nothing next week; a test in the repo is
  regression memory with an exit code.
- plausible fakes are the house failure mode. a suite that was red
  before the code existed cannot be a rubber stamp written after.
- oz devising the test is oz devising the spec. the failing test is
  the most precise spec format there is — it cannot hand-wave — and
  the pseudolanguage (section 7) exists so devising one doesn't
  require writing unittest boilerplate.
- friction into traction: the red phase is the friction. skipping it
  doesn't remove the friction, it moves it to production.

## 2. oz's decisions (binding, sourced)

1. tests that are run on code are published in that project's
   repository. no ad-hoc-only verification. (dec 11)
2. every project gets a test suite with proper coverage of code
   paths. a smoke test is the floor, not the target. (nov 15, dec 11)
3. switch toward tdd: oz may devise test scripts for new ideas and
   tacitus implements around them. (dec 11)
4. a failing test from oz is the spec. make it pass without weakening
   it; if it looks wrong, say so and discuss — never quietly edit it
   to green. (dec 11)
5. verification claims cite the suite. (dec 11, with the tests-live-
   in-repos rule)
6. formalize the process, and formalize a test pseudolanguage for
   devising specifications in. (dec 13)
7. the pseudolanguage gets translated to actual test specifications,
   and the implementation work happens against those translated
   tests — not against the pseudolanguage directly. (dec 13, ~05:39)
8. when oz proposes a new feature set, the first move is capturing
   the actual features, then building test coverage for them,
   before development starts. (dec 13, ~05:41; protocol in 3.1)
9. surrounding rules this process plugs into, not re-decided here:
   granular git commits, documentation first-class, preview-first
   with batched prod, deployments through the driver with the token
   observed live, spec means build, repos public and code-first.

## 3. the loop (tacitus proposal, process v1)

### 3.1 feature-set intake — capture, cover, then develop (oz, dec 13)

when oz proposes a new feature set, development is not the first
move. the sequence is:

1. **capture the actual features.** enumerate them as a feature list
   — each feature one line, in oz's terms, separated from the riff
   around them. the list goes in the prose spec (or starts it) and
   is restated back to oz when there's any doubt about what made
   the list; discussion-first still governs the riff stage, and
   this protocol starts when a feature set is actually proposed,
   not every time an idea floats by. features oz mentions in
   passing but doesn't propose go on the list marked as such, not
   silently promoted, not silently dropped.
2. **build test coverage for the feature set.** every captured
   feature gets pseudolanguage cases (section 7) — happy path,
   boundary, error/absence where the feature has one — translated
   to actual tests, shown back where oz-authored or oz-proposed,
   and run red. coverage here means feature coverage: a map from
   each feature to its cases, with no feature caseless. features
   scheduled for later slices get `pending:` cases, so the whole
   set's coverage exists and reports from day one, and a slice is
   "next" precisely when its pending cases get un-pended.
3. **then develop**, slice by slice, against the translated tests
   (section 7.1 pipeline). a feature is done when its cases are
   green and cited; the feature set is done when the map has no
   red and no pending left unaccounted for.

why capture-and-cover first: a feature set that exists only as chat
momentum loses features silently and gains them invisibly, and
coverage built after development tests what was built instead of
what was proposed. the feature list plus its case map is the
contract the development is measured against — and when oz amends
the set mid-build, the amendment lands on the list and the map
first, so the delta is visible instead of absorbed.

proportionality (section 6.5 applies): a one-line tweak is not a
feature set; it enters the loop at 3.2 directly. the intake
protocol is for sets — multiple features, a new surface, a new
project's worth of behavior.

### 3.2 per-behavior loop

for each unit of behavior — a feature, a fix, a contract change:

1. **specify.** state the behavior in the cheapest precise form:
   pseudolanguage case (section 7) for anything oz devises or
   anything contract-shaped; a direct test when tacitus is deriving
   from an existing prose spec. one case, one behavior, named as a
   sentence about the system, not about the code.
2. **red.** translate/write the test, run it, watch it fail — and
   check it fails for the right reason. a failure that is an import
   error, a typo, or a missing fixture is not red, it's broken;
   fix the test until the failure is the behavior being absent or
   wrong. the red observation is recorded in the commit message or
   the work log ("red: 3 cases failing on missing slug conflict").
3. **green.** smallest implementation that makes the case pass
   honestly. no weakening the test, no special-casing the test's
   inputs, no mocking the thing under test. if the case turns out
   wrong, that's a discussion with oz (decision 4), and the amended
   case keeps its history.
4. **refactor.** with the suite green, clean up: rename, extract,
   delete. rerun. refactor commits are separate from behavior
   commits where practical, so a regression bisects cleanly.
5. **cite.** the done-claim names the suite and the count
   ("discourse-api suite 18/18, contract cases included") and the
   proof level above the suite where one exists (jsdom, cloud
   browser, oz's phone). no suite run, no done.

special cases of the loop:

- **bug fixes start red, always.** the first artifact of a fix is a
  failing reproduction case. if the bug is not testable at unit
  level (deploy-set omissions, dns, a phone-only rendering quirk),
  the reproduction is a guard: a manifest required-list, a curl
  check in the deploy path, a checklist entry in AGENTS.md — named
  as the guard in the fix commit. the hub deploy set bit four times
  before it became a script that aborts; that script is this rule,
  learned the expensive way.
- **ports and legacy get characterization cases first.** faithful
  recreation is the standing port rule; characterization cases pin
  current behavior before anything moves, then the port is done
  when the same cases pass against the new implementation.
- **contracts get contract cases.** an api's cases run against the
  real handler (in-process or a throwaway instance), asserting
  status, shape, and error semantics — discourse-api's suite is the
  reference shape. a mock of our own api proves nothing about our
  api.
- **visual/glitch work** tests what is testable (invariants, golden
  frames, jsdom computed styles, determinism under seed) and names
  oz's eye as the acceptance test for the rest. pretending a pixel
  assertion covers taste is a plausible fake.

## 4. who writes what

- **oz-authored cases are spec** (decision 4). they land verbatim in
  the repo — pseudolanguage source unedited, generated test carrying
  provenance — before or with the implementation. tacitus may
  propose amendments; oz disposes.
- **tacitus-authored cases derive from the spec** and are labeled as
  derived. where derivation required inventing behavior the spec
  didn't state, the case is marked `open:` (section 7) and surfaced,
  not silently decided.
- **subagent-written tests are reviewed and run by the parent.**
  delegating the writing is fine; delegating the verification claim
  is not. the parent runs the suite and cites its own observation.
- **test code is code**: docstrings where non-obvious, no dead cases,
  no copy-paste batteries that a table case (section 7) would say
  once. documentation-first-class applies in `tests/` too.

## 5. suite shape and runners (tacitus proposal, codifying practice)

- `tests/` in the repo root, one file per unit:
  `tests/test_<unit>.py`, `tests/<unit>.test.mjs`. pseudolanguage
  sources in `tests/spec/<unit>.ptest` (section 7).
- **one documented command runs the whole suite from a clean
  checkout**, in the readme, exit code truthful. python default:
  `python3 -m unittest discover -s tests`. js default:
  `node --test "tests/*.test.mjs"`. the runner ships with the
  runtime; no dependency tree to test a stdlib-only service.
- pytest is allowed where a project already carries it as a real
  dependency — but the suite must still run with the one documented
  command in the environment that deploys it. a suite that cannot
  run where the code runs is decoration (casu-mcp's undeclared
  pytest, until dec 13, is the cautionary shape: green in the venv
  that happened to exist, unreproducible from a clean checkout).
- **coverage is code-path coverage, not percentage theater.** the
  bar: every branch that represents a decision someone could get
  wrong has a case; error paths and boundaries count double; glue
  and generated code count zero. measure with a coverage tool when
  one is at hand and report the number when claiming, but no
  arbitrary percentage gate — a gate like that buys assertion-free
  tests that execute lines and check nothing. (open question 11.1
  if oz wants a number anyway.)
- suites are **offline, deterministic, and fast**: no network, no
  secrets, no live services, no wall-clock dependence (inject time),
  no unseeded randomness, temp dirs for filesystem, throwaway ports
  or in-process handlers for http. target under a minute; a slow
  suite is a suite that stops being run, which is the same as not
  having one. anything genuinely slow or live is a separate,
  explicitly-named check, never silently inside the default run.
- fixtures are built in the test or in `tests/fixtures/`, small and
  readable. no fixture that requires knowing production data.
  personal data never enters a test fixture (repos are public).

## 6. gates — where the process bites (tacitus proposal)

the nov 15 hooks, re-expressed in current machinery:

1. **bootstrap gate** (was: ozmos-complex registration). a new
   project starts deploy-ready and test-ready together: repo,
   `tests/` with at least a smoke case, readme test command, from
   the first commits — same motion as the preview vhost and the
   registry manifest, not a later retrofit.
2. **done gate** (was: queue-close rule). work that changes code is
   not done until the suite runs green and the claim cites it
   (loop step 5). this applies to tacitus's own reports first.
3. **deploy gate** (new, owed build). the deployment manifest gains
   a declarative `test_command` (argv list, like build steps — no
   shell strings, no per-project scripts, per the manifests-only
   rule). the driver runs it before preview and prod deploys and
   records the result in the ledger next to the deploy token.
   shadow mode first — record and warn, matching deploy
   enforcement's current posture — blocking only when oz flips it.
   until the driver gate exists, the done gate is the enforcement,
   and it is on tacitus's honor plus oz's reading.
4. **commit gate.** a feature commit carries its cases; a fix
   commit carries its reproduction. red-phase commits of oz's
   verbatim cases are welcome history; tacitus's own red is observed
   locally and noted in the message, so main's suite stays green at
   every commit a deploy could pick up. (open question 11.2.)
5. **promotion gate for spikes.** spikes, prototypes, and art toys
   owe no suite while they are honestly labeled spikes. promotion
   — registry entry, prod deploy, other people depending on it —
   triggers the bootstrap gate retroactively: smoke + contract
   cases before the promotion deploy. proportionality is the point:
   the process must not tax a one-evening toy like a service, or
   the toys stop and the process gets routed around.

exceptions, named so they stay exceptions:

- **hotfix**: defect fix to shipped work goes immediately; the
  reproduction case lands in the same commit series, or, if prod is
  actively bleeding, immediately after, with the debt stated in the
  report. never silently dropped.
- **untestable surface**: phone-only, bitwarden-only, devtools-only
  checks remain oz's device checks, labeled owed, never claimed as
  suite-verified.

## 7. the test pseudolanguage (oz's notion, tacitus's formalization)

### 7.1 what it is and is not

a notation for devising specifications as test cases, writable by oz
in chat or in a file, without runner boilerplate. it is deliberately
**not a programming language**: no interpreter, no runtime, no
package ecosystem. it is a specification surface with deterministic
translation rules into real tests (unittest / node --test) that live
in the repo and run under section 5. building a compiler is owed
only if hand/agent translation volume ever makes it pay; the notation
must earn that, not assume it. (this is the pushback built into the
formalization: a pseudolanguage with an interpreter is just a
language, with a language's maintenance bill.)

three layers, each doing one job:

- prose spec (`SPEC.md`): why, shape, decisions, open questions.
- pseudolanguage cases (`tests/spec/*.ptest`): what must be true,
  case by case, in oz's words where oz wrote them.
- generated tests (`tests/test_*_from_spec.py` etc.): the executable
  proof, regenerated from the cases, never hand-edited.

the pipeline, and which layer the work happens against (oz, dec 13,
~05:39 cst: "ideally you would take the pseudolang and translate it
to actual test specifications then work against those"):

1. oz (or tacitus, labeled) devises cases in the pseudolanguage.
   this is the specification act — the cheapest precise form.
2. tacitus **translates** the cases into actual test specifications:
   real tests in the repo's runner, one per case, docstrings quoting
   the case, header carrying source path + hash (section 7.3).
   translation is a distinct, inspectable step, not a mental note:
   for oz-authored cases the translation is shown back (the cases,
   what each became, any `open:` it exposed) before implementation
   starts, because a mistranslation is a spec change wearing a
   compiler's clothes.
3. the translated tests run **red** (section 3, step 2). red is the
   proof the translation actually specifies something the code
   doesn't do yet.
4. **implementation works against the translated tests, not against
   the pseudolanguage directly.** the pseudolanguage is the source
   of truth for intent; the translated tests are the working
   surface — the thing run every few minutes, the thing whose
   failure messages drive the loop, the thing cited at done.
   implementing "to the prose" while the tests say something
   slightly different is how drift starts.
5. if implementation reveals a case is wrong or underspecified, the
   amendment goes **back through the pseudolanguage first** — amend
   the case (oz disposes, per decision 4), retranslate, rerun red,
   then fix code. never patch the generated test to match the code,
   and never patch the code to match a case nobody amended.
6. green suite + cited count closes the loop (section 3, step 5);
   the `.ptest` source, generated tests, and implementation land in
   the same commit series, so the repo always contains all three
   layers in agreement, hash-checked.

### 7.2 shape of a case

lowercase, declarative, one behavior per case, domain vocabulary —
the words the prose spec uses, not implementation names. indentation
groups; blank lines separate. working file extension `.ptest`
(proposal; rename freely before the pilot).

```text
subject: discourse api, subject resolution

given a private discourse exists for subject cads/entry/20
when an anonymous visitor requests it by subject
expect 404, and the response does not confirm it exists

given a public discourse exists for subject cads/entry/20
when a visitor requests it by subject
expect 200 with slug, summary, and revision count
expect no raw visitor commentary in the response

case: second discourse on one subject needs its own slug
given a discourse exists for subject cads/entry/20
when creating another for the same subject without a slug
expect 409
when creating another with slug second-take
expect created, and by-subject still resolves the first
```

constructs (the whole vocabulary; anything else is prose and gets
flagged at translation):

- `subject:` — what surface the file specifies. one per file.
- `case:` — optional explicit name; unnamed cases are named by their
  expect line. names become test names, so they read as sentences.
- `given` — setup state, in domain terms. fixtures by name, not by
  construction detail ("given a public discourse exists", not sql).
- `when` — the action. multiple `when`/`expect` pairs in one case
  are a sequence, in order.
- `expect` — the assertion. forms: `expect <status/value>`,
  `expect <thing> is/equals/contains/matches <value>`,
  `expect <thing> within <tolerance> of <value>` (floats, audio,
  timing), `expect error <kind>`, `expect no <thing>` (absence is a
  first-class assertion — redaction and privacy cases live here).
- `always:` / `never:` — invariants over the subject, translated to
  property-style cases over generated inputs where feasible, or to
  the enumerated cases that probe them where not.
  e.g. `never: a private discourse is distinguishable from a missing one`
- `for each:` — table cases. rows are examples; one generated test
  per row, named by row.
- `eventually:` — async/time behavior with an explicit bound
  (`eventually within 2s: queue drains`), translated with injected
  time where the code allows, real short waits only where it doesn't.
- `golden:` — snapshot/golden-file expectation, named artifact,
  regeneration is an explicit act with a diff oz can read, never
  auto-blessed by a failing run.
- `pending:` — a case that is specified but not yet implemented.
  translates to a skipped test that reports as pending in the suite
  output, so the spec's unfinished edge is visible in every run,
  not buried in prose. pending cases are the pseudolanguage form of
  a scoped hold.
- `open:` — an underspecified point the case exposes. translation
  stops on that case and surfaces the question; it does not invent
  an answer. open lines are collected into the prose spec's open
  questions.
- tags in brackets on a case line — `[smoke]`, `[contract]`,
  `[regression: hub-deploy-set]`, `[oz]` for oz-authored — carried
  into the generated test's name/docstring so suite output groups
  by intent.
- provenance header per file: author (oz/tacitus), date, source
  (chat/spec section). oz-authored files are verbatim-preserved;
  amendments are new versions with the old case visible in git
  history, never silent rewrites.

### 7.3 translation rules

1. each case becomes exactly one test; each `for each` row, one
   test. no case silently merges or splits.
2. generated files carry a header: source `.ptest` path, source
   hash, generator (tacitus, date), "do not edit — amend the case".
   a hash mismatch between source and generated file is a suite
   failure in its own right (a stale translation is a false claim).
3. `given` fixtures are implemented once per subject in a fixtures
   module the generated tests import; fixture code is ordinary
   reviewed test code under section 4.
4. values in cases are literal and concrete — real slugs, real
   counts, boundary values named (`0`, `1`, `4000 chars`, `4001`).
   "some valid input" is not a case, it's a wish.
5. if translation needs a behavior decision the case doesn't make,
   that's an `open:` — stop, surface, record. underspecified is
   fine (spec-means-build); silently specified-by-translator is not.
6. failure messages quote the case: the generated test's docstring
   is the case text, so a red suite reads as the spec being
   violated, in the spec's own words.

### 7.4 worked miniature — invariants and absence

```text
subject: gigglebitch jpeg_corrupt

always: output decodes as an image, or the input is returned unchanged
never: the header bytes are touched
for each: hits in [0, 1, 10, 1000]
  given a 800x600 jpeg
  when corrupted with hits=<hits>, seed=7
  expect output is a valid jpeg or byte-identical to input
pending: corruption strength is monotonic in hits
open: is monotonicity even desirable, or is chaos the point?
```

that last pair is the pseudolanguage doing its real job: the case
oz might devise exposes a design question prose would have smoothed
over, and `open:` keeps it exposed.

### 7.5 pilot

first use: the next new project, or discourse-api's owed slices
(visitor sweep, embedding) — whichever comes first. oz devises at
least some cases in the notation himself; if writing them feels like
filling a form, the notation is wrong and gets revised before any
tooling. success criterion: oz writes a case in chat, unprompted,
because it's the fastest way to say what he means.

translation pilot, done dec 13, 2026 with this formalization:
`examples/discourse-subject-resolution.ptest` (3 cases from the
section 7.2 example, made concrete) translated to
`examples/test_discourse_subject_resolution_from_spec.py` and run
against the already-built discourse api — 3/3 green, which proves
translation fidelity, not red-first discipline; the implementation
predated the cases. the first real use runs the pipeline in order:
cases, translation shown back, red, implementation against the
translated tests.

## 8. anti-patterns (named, so they can be called)

- weakening, deleting, or skipping a case to get green. (decision 4)
- assertion-free tests that execute lines for coverage numbers.
- mocking the thing under test; testing the mock's behavior.
- snapshot-everything, auto-blessed goldens.
- ad-hoc `-c` one-liners or chat-only checks cited as verification.
- tests in `/tmp`, tests needing secrets/network/production data.
- the suite written after the done-claim, as decoration.
- a `.ptest` file nobody translates, or generated tests hand-edited
  away from their cases. either direction of drift kills the layer.
- process theater: gates that tax spikes like services (section 6.5
  exists so the process survives contact with how oz actually works).

## 9. test-first promotion for agents — separate track

the nov 15 sibling idea (a new prompt/config/model ships only if it
beats the baseline on a fixed eval set) is not folded into this
process. it tests agent behavior, not code; its eval sets, thresholds,
and promotion mechanics deserve their own formalization when oz
wants it. recorded here so it isn't lost a second time; status
remains open, undesigned.

## 10. owed build/adoption work (spec means build)

1. ~~audit the 33 workspace repos without `tests/`~~ done dec 13,
   2026 (`AUDIT-2026-12-13.md`): 10 real code projects with no
   suite, priority queue tasks-api → gigglebitch-core/api →
   kinesys-service → dash-refresh → etymology-explorer → ipa-repo →
   343-engine → markus-web/gigglebitch-vscode, plus three
   vercel-apps gaps (gigglebitch frontend, queue-viewer,
   renoise-tracker). bootstrap-gate treatment one repo per slice.
2. ~~casu-mcp's pytest suite reproducibility~~ done dec 13, 2026:
   requirements-dev.txt + readme setup, @ 4e1ac2e pushed, 34/34.
3. driver `test_command` manifest field + ledger recording, shadow
   mode (section 6.3). deploy-budget change, with its own cases
   first, obviously.
4. pseudolanguage pilot (section 7.5) and notation revision from
   oz's actual use.
5. docs.casuconsulto.click operators page for this process, once
   the pilot settles the notation; prose spec stays canonical until
   then.
6. morning/consolidation job bodies already carry the dec 11 test
   standards; update them to point at this process when next touched.

## 11. open questions for oz

1. coverage: code-path bar as written, or a numeric floor too?
2. red commits: tacitus red stays local (main always green), or is
   red history on main honest history worth having?
3. driver gate: shadow-then-blocking as proposed, or blocking from
   the start for prod?
4. notation: `.ptest` name/extension, construct vocabulary — argue
   now or after the pilot? (tacitus's vote: after; use teaches.)
5. agent promotion (section 9): formalize next, or leave parked?

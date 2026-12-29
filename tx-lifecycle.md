# tx lifecycle

status: proposed, 2026-12-29. discussion formalized; nothing built, no build authorization implied by this document alone. design beyond the originating direction is unratified inference until ratified at point of use.

provenance: [provenance/tx-lifecycle.provenance.md](provenance/tx-lifecycle.provenance.md)

language: javascript on bun for registry, evaluation, and daemon surfaces. no new python. the shell-side synchronous check is a thin client of the same javascript core; it adds no second implementation of lifecycle rules.

## idea in one paragraph

transaction lifecycle behavior is not a fixed script with a special close path. it is three registries — hooks, conditions, actions — plus bindings that connect them. a hook is a lifecycle point, a condition is a predicate over transaction context, an action is an effect. close is one hook among others, with no privileged machinery: sealing, committing, pushing, summarizing, and verifying are bindings on the close hook, evaluated the same way bindings on open, turn, action, or abort hooks are. standing rules become bindings; property behavior becomes namespaced adapters; nothing lifecycle-shaped lives as ad-hoc code in a caller.

## the three registries

all three are dispatch tables. entries are adapters, declared in namespaces, resolved by exact namespaced id. unknown ids fail loud at declaration time, never at fire time. no hardcoded switches over hook, condition, or action kinds anywhere a registry entry can exist instead.

### hooks registry

a hook entry declares: namespaced id (`core.tx.open`, `core.tx.close`, `deck.module.publish`), the lifecycle point it marks, the context shape available at that point, whether firing is synchronous-capable (see cost classes), and ordering constraints relative to other hooks at the same point.

core hooks include at minimum: open, turn, exec.pre, exec.post, action-before, action-after, scope-touched, close-requested, seal, abort, stale, condition-transition. close-requested and seal are distinct: bindings on close-requested may refuse the seal; seal is the record that the transaction ended, written after close-requested bindings pass. abort is a hook, not an exception path: abort bindings name state and record flags, they do not unwind.

turn and exec hooks follow the shell-hook analogy (bash preexec/precmd, DEBUG trap): tx.turn marks one cli/agent turn boundary inside a transaction, the unit at which orientation and turn-scoped conditions reset or evaluate. exec.pre fires before a command executes, shell-cheap only, and may refuse — it is the binding point for transition-table validation and orient-receipt checks; any text surfaced there comes from a bound action (refusal, conventions), not from the hook or its conditions. exec.post fires after execution with exit code, duration, and output hash in context; it records, enriches, and queues daemon-async work, and cannot refuse what already ran. every command inside a transaction passes exec.pre/exec.post; commands outside any transaction still fire them against the implicit session context, so bypass is a recorded firing with no transaction, not silence.

properties register their own hooks in their namespace when their lifecycle has points core does not model. a property hook is not a core hook with a flag; it is its own entry with its own context shape.

### conditions registry

a condition entry declares: namespaced id, the context fields it reads, its cost class, and its adapter. specific namespaced condition adapters are the preferred form: `core.cond.repo-dirty`, `core.cond.deployed`, `core.cond.spec-written`, `deck.cond.module-channel-changed`. a specific adapter is testable, costable, and reusable across bindings and tx types.

freeform predicate fallback: a binding may carry an inline predicate when no specific adapter exists yet. the fallback language is full javascript predicates with declared reads: the predicate is a javascript function over a context object containing exactly the fields the binding declares it reads, evaluated sandboxed — no mutation of context or footprint, no external reads beyond declared fields, no ambient globals, no i/o. declared reads are part of the binding, so evaluation cost and audit surface are known at declaration time; an undeclared read is a declaration-time error where statically visible and a recorded evaluation failure where it is not. fallback predicates are declared as data, evaluated by the same engine, and recorded in the seal with their source text hash. a fallback predicate used by a second binding, or surviving past its originating transaction type, is promotion debt: doctor flags it for extraction into a named condition adapter. fallback is a pressure valve, not the normal form.

condition evaluation is pure with respect to the transaction: a condition reads context and footprint, it does not mutate either. a condition that needs fresh external state declares that read in its entry, and the read is costed in its cost class.

condition namespaces are where the power of the system concentrates: hooks are few and structural (pre/post command, open, turn, close, login/logout-shaped points), predicates are many and specific. core condition namespaces:

- `file.*` — `file.created`, `file.modified`, `file.deleted` (event predicates over the firing event), `file.contains` (substring), `file.matches` (regex over content, or over path when declared), `file.exists`. file conditions take a path or glob parameter.
- `git.*` — `git.clean`, `git.pushed`, `git.branch` (name or pattern), `git.dirty-count` (comparison against a declared bound).
- `test.*` — `tests.green` (declared test command or recorded green run); namespace reserved for finer test predicates.
- `endpoint.*` — `endpoint.token` (live body contains declared token); daemon-async by cost.
- `time.*` — `time.after`, `time.before` against a declared instant; evaluation instant is context, injectable for tests.
- `oz.*` — `oz.eyeball` (recorded eyeball/decision); human predicates live here, never inferred.
- `doctor.*` — `doctor.ok`; estate health as predicate.
- `tx.*` — `tx.age`, `tx.actions-count` (comparisons against declared bounds); transaction self-state as predicate.
- `orient.receipt` — orientation receipt present for this shell session / agent instance. scope is the session, never the day: a subagent (fresh agent instance) or fresh shell starts unoriented even if another session oriented minutes ago. session id resolution: `CASU_SHELL_SESSION_ID` (explicit; the shell exports it to children so nested shells, shims, and `casu orient` share the session), else `JARVIS_SESSION_ID` (runtime per-agent-instance id), else a generated per-shell-process id. no session id = no receipt. receipt file `~/.cache/casu-shell/orient-sessions/<sha256(session id)>`, written when `casu orient` actually runs (in-shell or direct), never on prompt show.

a condition reference in a binding is data: `{id, params, negate}` or a bare id string. params are declared at binding time, validated against the adapter's declared parameter shape, and recorded with the verdict. comparison conditions (`git.dirty-count`, `tx.age`, `tx.actions-count`) take `{op, value}` or `{min, max}` bounds; no bound declared is a declaration-time error, not a default.

composition: binding conditions compose as a predicate tree, not only conjunction. a condition node is a reference, `{all: [...]}`, `{any: [...]}`, or `{not: node}`; a bare array is `all`. verdicts record the tree with per-node verdicts, so a seal shows which branch decided. disjunction no longer requires duplicate bindings. composition does not change cost class: a tree's class is the most expensive leaf.

realistic hook points: every condition entry declares `applicableHooks`, the hook points where its context realistically exists — file-event predicates at `exec.post`/`tx.action` (the event exists only after execution), orient receipt at `tx.open`/`exec.pre` (it gates what follows), `git.pushed` at `exec.post`/`tx.close-requested`, time and javascript-fallback predicates anywhere. a condition may be declared at any hook in principle, but a binding whose hook is outside a condition's `applicableHooks` is a declaration-time error naming the condition, the hook, and the realistic set — nonsensical hook×condition pairings fail loud where they are written, not silently-never-true at fire time. the escape hatch is explicit: a binding declaring `allowUnrealisticHooks: true` downgrades the error to a warning carried on the binding and surfaced in binding resolution and firing output, visible the same way loosening is. `applicableHooks` is registry data, exposed in the condition catalog for explorer/toy display; a condition entry without it is a registry defect. this is distinct from dynamic applicability: `applicableHooks` is static sense (where the predicate can mean anything), dynamic applicability is runtime truth-tracking (whether `git.*` can be true in this context right now).

context handles: conditions and actions receive handles, not bare strings, where the subject has identity. a file handle is `{kind: "file", path, exists, size, mtime, sha256, read()}` — metadata eager, content lazy through `read()`, hash over content when present. an event handle is `{kind, file, actor, at, command, exit}`: what happened, to what, by whom. the transaction context carries `event` when the hook is event-shaped (exec.post with file effects, scope-touched); `file.created` and siblings are predicates over `event.kind` plus optional path glob, and are false — not errors — when no event is in context. actor is declared context (`agent`, `oz`, `daemon`, property name), never guessed from environment. handles are read-only views; an action that needs to change a file does so through its own declared effect, not by mutating the handle.

### actions registry

an action entry declares: namespaced id, its adapter, its cost class, its failure class (error / warning / informational), and the context it requires. core actions include commit, push, summarize, verify-live, record-flag, notify, refuse. property actions translate core intent into property form or add operations core does not know, in the property namespace.

action context: an action receives the transaction context, and optionally the hook and condition that fired it. hook and condition are context, not identity: the same action bound at two hooks, or fired by two conditions, is one registry entry receiving different context. an action invoked directly, outside any binding, receives neither and must still be well-defined. actions that genuinely depend on which hook fired them declare that dependency; undeclared dependence on firing context is a defect doctor can flag from recorded invocations.

prerequisites are conditions, not action internals: an action whose prerequisite condition is unmet is inapplicable, not failed, and the binding records inapplicable with the condition id.

core action catalog: `record` (silent), `surface` / `surface-conventions` (declared text), `refuse` (shell-cheap only in effect), `seal` / `seal-summary`, `reindex` / `rag-reindex`, `notify` (recorded notification, surfaces), `repair` (declared repair flag, see below), plus post-seal `kb-gap`, `friction-review`, `propose-abort`. aliases name the same adapter; the catalog is data in the registry, inspectable the same way conditions are.

arbitrary action fallback: `action.javascript` mirrors the condition fallback. a binding may carry an inline javascript action when no specific adapter exists yet, declared as data: `{id: "action.javascript", source, reads, effects}`. `reads` declares exactly the context fields the source may see (same sandbox as condition predicates: no ambient globals, no i/o, no mutation of context). `effects` declares what the action may do, from a closed effect vocabulary — `record`, `surface`, `notify`, `enqueue`, `repair` — and the action's return value is validated against the declaration: an undeclared effect in the result is a recorded evaluation failure and the effect does not run. destructive and external effects are not in the vocabulary; an inline action cannot declare its way into them, those require a named adapter through promotion. declared effects and reads are part of the binding, so audit surface and cost are known at declaration time. the source is hashed in the seal. reuse by a second binding, or survival past its originating transaction type, is promotion debt exactly as with condition fallback: doctor flags it for extraction into a named action adapter. fallback is a pressure valve, not the normal form, on both sides of the binding.

auto-repair is an ordinary action with a declared repair flag, not its own binding kind. a repair-flagged action may run daemon-async only for verified-defect failures: the defect and its fix are identified before the action runs, the firing and outcome are recorded in the transaction record and seal, and repair actions are never destructive and never external (no sends, no spending, no canonical flips). anything outside verified-defect class flags through the errors queue instead of repairing.

## bindings

canonical example — orient injection and conventions surfacing are bindings, not shell special-casing:

```
{ id: "global.orient-inject", hook: "exec.pre",
  conditions: ["orient.not-received"], action: "inject-stdout",
  when: non-trivial command }
{ id: "global.conventions-surface", hook: "exec.pre",
  conditions: [], action: "surface-conventions",
  when: state-changing class }
```

the shell mechanism (buffer first non-trivial stdout, prepend; envelope field for structured output) is the `inject-stdout` action adapter. the predicate (no orient receipt for this session) is the condition. the hook is the point. nothing about orient lives in the shell beyond executing the bound action, and conventions surfacing follows the identical shape with a different action. any future "nag before command" behavior is a new binding in this form, never new shell code.


a binding connects one hook, zero or more conditions, and one action, with an order within its hook and a failure class override only where the action entry permits one. a binding with no conditions fires unconditionally at its hook. conditions on one binding compose as a predicate tree (`all`/`any`/`not`, bare array is `all`); verdicts record the tree.

every firing records: binding id, hook id, condition ids with their verdicts, action id, cost class, outcome (ran / inapplicable / refused / failed / queued), and duration. the seal is the list of firings, not a narrative about them.

## exec.pre veto

exec.pre is a veto point, not only a surfacing point. on command submission, shell-cheap bindings at exec.pre evaluate in declaration order; each bound action returns allow (the default for any action that does not deny) or deny with a reason. deny shapes normalize: `{decision: "deny"}`, `{allow: false}`, `{refused: true}` are the same verdict. first deny wins: later bindings at the hook do not fire, the command never executes — no process spawned, no redirect target created or truncated — and the shell exits 126.

the deny reason is information back to the caller, delivered where the caller actually reads: a structured envelope on stdout, `{hook: "exec.pre", decision: "deny", allow: false, exit: 126, command, class, binding, reason, remedy, doc, doctor, tx}`. stdout because agent harnesses return stdout as the command result and stderr is scenery (measured: launch banner on stdout mentioned-not-followed, injection into command output followed). a concise refusal line may also go to stderr for humans; the envelope is the contract. remedy names the next action that unblocks (`run casu orient in this session, then retry`), doc points at the governing kb entry. in a pipeline the envelope is the stage value, so downstream structured consumers receive it as data.

allow is silent: no envelope, no surfacing, command output untouched. reads are never vetoed by the global bindings. the firing records binding, condition verdicts, decision, reason, and remedy; a denied command records verdict refused with exit 126, same record shape as an invalid transition.

global veto bindings, non-loosenable, in order: `global.orient-receipt` (state-changing class + `orient.receipt` unmet → refuse, remedy run casu orient), `global.doctor-ok` (state-changing + doctor red → refuse), `global.destructive-verify` (`rm` + doctor not ok → refuse), then per-class transition bindings `transition.<class>`: exec.pre × conditions (`command.class`, `command.state-changing`, `command.destructive`, `doctor.ok`, `doctor.red`, `tx.open`, `orient.receipt`) × action `refuse`/`allow` — read allows, write refuses on doctor.red, tx-requiring classes refuse unless doctor.ok ∧ tx.open. the transition table is a generated view of these bindings evaluated over every class × doctor × tx combination (`transitions.json`, generated, never hand-edited); shell veto consumes the generated bindings, explorer/toy panels render the generated view. equivalence with the prior hand table is tested over all 42 combinations. orient injection (`global.orient-inject`) remains the read-path binding: reads surface the prompt, state-changing commands without a receipt for this session are denied with the remedy in the envelope; reads in a fresh session get the injection, so a new agent instance is oriented by its first command either way.

the shell evaluates these bindings locally (go adapter mirroring the casu registry) because a casu cli round-trip exceeds the shell-cheap budget; `casu lifecycle exec-pre` exposes the identical decision protocol — same bindings, same envelope, exit 126 on deny — for external callers. one protocol, two evaluators, registry is the source.

## tx types

a tx type is a bundle, not a fourth registry. it declares: a set of bindings, and default conditions that apply to bindings in the bundle that do not name their own. session, task, feature-set, and prototype are tx types in this sense: session bundles summarize-on-close, task bundles commit-on-close, feature-set bundles push-on-close, and each bundle is inspectable as data.

tx types compose by union of bindings with explicit order; a type that needs behavior no binding expresses is missing a hook, condition, or action entry, and the fix is a registry entry, not type-level code. there is no tx-type registry with its own adapter kind: types are named bundles in the same declaration surface as bindings, validated by the same doctor pass.

## overlay and loosening

declarations resolve through three layers, highest precedence first: instance (this transaction, declared at open or amended in flight), property (the property the transaction touches), global (estate-wide core declarations).

tightening at a higher layer — adding a binding, adding a condition, raising a failure class — is silent and normal. loosening at a higher layer — removing a global or property binding, dropping a condition, lowering a failure class, widening a fallback predicate — is permitted only when visible: the loosening is recorded in the transaction at declaration time, named in the seal, and surfaced by doctor as an informational flag with the layer that loosened and the entry loosened. a loosening that cannot be recorded cannot be applied. global bindings marked non-loosenable refuse loosening at any lower layer, with the marking entry's documentation surfaced. the non-loosenable set is: doctor-red refusal for state-changing classes, orient receipt before state-changing transitions, and destructive verify-first. everything else is loosenable visibly. marking an entry non-loosenable is a ratification decision recorded with the entry; no layer marks its own bindings non-loosenable unilaterally, and unmarking passes the same ratification path.

## cost classes

every condition and action entry declares a cost class. two classes exist:

- shell-cheap: synchronous, bounded, local. evaluated inline at the hook point, including inside casu-shell before a command runs. a shell-cheap binding may refuse: refusal is a valid outcome only from this class, because only this class is present at the action point in time to refuse.
- daemon-async: queued to the casu daemon, evaluated after the hook point. a daemon-async binding cannot refuse; it records, flags, notifies, or repairs. a daemon-async failure surfaces through the errors queue and the next orient/doctor pass, never as a retroactive veto.

a binding's effective class is the more expensive of its conditions and its action. declaring a binding shell-cheap whose parts are not is a declaration-time error. the shell-cheap latency budget is provisionally 50ms per hook firing, declared in the hooks registry and overridable per hook. the provisional value exists to make violations recordable, not because it is known right: typical firing durations are observed through dogfooding before the budget is treated as settled, and the observed distribution (typical, tail, per-hook) is the evidence for revising it. a shell-cheap evaluation that exceeds its hook budget is recorded as a budget violation with its duration; repeated violations make the binding a demotion candidate that doctor proposes — demotion to daemon-async or property layer is a recorded decision through the promotion-gate path, never automatic, since a binding demoted silently stops refusing without anyone deciding that.

## promotion gate: local to global

bindings, conditions, and actions start local: instance or property layer, property namespace. promotion to global — core namespace, estate-wide layer — passes a gate, in order:

1. evidence: at least 10 recorded firings across at least 3 transactions, or across at least 2 properties, with outcomes, in the seal record. no firing history, no promotion. the threshold is the point at which doctor proposes a local entry for global; it is evidence for a proposal, not promotion itself.
2. extraction: freeform predicates extracted to named condition adapters; property-specific context generalized or declared as optional context fields.
3. tests: adapter tests published in the owning repo; a condition adapter ships with verdict fixtures, an action adapter with failure-class fixtures.
4. doctor: declaration validates against core grammar; namespace, cost class, and failure class declared; loosening behavior stated.
5. ratification: promotion to global is a named decision, recorded with the entry. doctor proposes candidates once the evidence threshold is met, and from fallback-predicate debt; ratification decides. doctor does not promote on its own.

demotion is symmetric: a global entry with no firings across a review window, or repeated budget violations, is proposed for demotion to property layer or removal, through the same recorded-decision path.

## surfacing and token cost

hooks and conditions surface no text by default. a hook is a point where interaction can occur; a condition is a predicate. neither is an announcement. hook firings and condition verdicts are recorded in the transaction record and the seal, silently.

actions may surface text, because actions do something: a refusal names its reason, a verification reports its result, a summary is the product. surfacing is an action property, declared in the action entry, not a side effect of a hook firing or a condition evaluating.

verbose mode announces hook firings and condition verdicts as they occur, for debugging lifecycle behavior. verbose is opt-in per session or transaction, never the default, and verbose output is not recorded as action surfacing.

constraints on action surfacing, because it costs tokens from the same budget the work itself needs:

- surfacing is once per action binding per transaction unless state changed since last surfacing; repeat firings record silently.
- surfaced text is the minimal form (rule + mechanism + exception), with a pointer to full documentation, never the full text inline by default.
- refusal surfaces the specific entry's documentation pointer and the one-line reason; elaboration is a follow-up lookup, not part of the refusal.
- the seal is structured data with hashes; rendering it for a reader is a separate, budgeted step.
- token spend is recorded for actions only, alongside duration, so an action that costs more context than the errors it prevents is visible in the same record as its firings, and is a demotion candidate on that evidence. hooks and conditions spend no tokens by default and carry no token metric outside verbose mode.

## contract

- close is a hook. no lifecycle point has machinery another point cannot use.
- three registries, all adapters, all namespaced; bindings connect them; tx types bundle bindings and default conditions. no fourth registry.
- condition namespaces `file.* git.* test.* endpoint.* time.* oz.* doctor.* tx.*` with declared params; composition `all`/`any`/`not` recorded as verdict tree; context handles (file/event/actor) read-only, content lazy.
- specific condition adapters preferred; freeform predicate fallback is full javascript with declared reads, sandboxed (no mutation, no undeclared external reads), declared as data, hashed in the seal, flagged as promotion debt on reuse.
- arbitrary action fallback `action.javascript`: declared reads + closed-vocabulary declared effects, result validated against declaration, hashed in seal, promotion debt on reuse; destructive/external effects require named adapter.
- action context carries hook and condition optionally; actions are well-defined without them.
- overlay instance > property > global; loosening visible in record, seal, and doctor, or refused. non-loosenable, marked by ratification: doctor-red refusal, orient receipt, destructive verify-first.
- shell-cheap may refuse; daemon-async may not. cost class is declared per entry and checked at declaration time. shell-cheap budget provisionally 50ms per hook firing, revised from dogfooded typical durations; violations recorded, doctor proposes demotion, never automatic.
- exec.pre veto: bound action returns allow or deny+reason+remedy; first deny wins, later bindings do not fire, command never executes (redirect targets untouched), structured envelope on stdout, exit 126, firing recorded. allow is silent. global veto bindings in order: orient-receipt, doctor-ok, destructive-verify, transition.<class> bindings; transition table generated from bindings.
- local-to-global promotion passes evidence, extraction, tests, doctor, ratification. doctor proposes at 10 firings across 3 transactions or 2 properties; ratification decides. no silent promotion, no silent demotion.
- hooks and conditions surface no text by default; actions may surface, declared in the action entry. verbose mode announces hook firings and condition verdicts, opt-in, never default. token spend is recorded for actions only.
- auto-repair is an ordinary action with a declared repair flag, verified-defect failures only, recorded, never destructive, never external.

- dynamic condition applicability: conditions are evaluated fresh at every hook firing, never bound or snapshotted at tx open; bindings consume the hook x condition cross product at firing time. a condition may declare applicability over context (git.* applicable only when a repo exists in context); inapplicable records applicable:false with verdict false, distinct from applicable-and-unmet. state created mid-session activates matching conditions/bindings automatically with no rebinding: git init inside a tx path makes git.* applicable and feature close bindings (git.auto-commit) operative at the next firing.
- git auto-add/commit: feature tx tracks touched files from exec.post file events; tx.close-requested binding feature.close-auto-commit runs action git.auto-commit, which adds tracked plus pending files in repo scope (tx.path subtree; files dirty at open excluded unless touched, shared-tree lanes not swept) and commits with tx title as subject and summary body, before close modules so git-push pushes the new commit. feature.close-clean then evaluates git.clean after. push discharge (feature.push-discharges) remains an optional exec.post binding.

## open calls

- hook inventory: core set now open, turn, exec.pre, exec.post, action-before, action-after, scope-touched, close-requested, seal, abort, stale, condition-transition; remaining question is whether property lifecycle points belong in core or register namespaced with promotion on second consumer.


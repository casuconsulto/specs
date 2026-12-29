# dashboard mcp usability

status: implemented 2026-12-29 (toolset 1.1.0, dashboard-grammar) except Patch trial + Joe provisioning, which remain the gate. original status: spec, implementation-ready for next phase. oz sequence
2026-12-29: spec mcp usability first, then build mcp builder/theme
tools + Patch trial on demo tenant. this spec does not start that
build or trial.

parent spec: `dashboard-grammar.md` (grammar, tenancy, tokens,
encryption, theme layer, provider registry). support store:
casu kb `dashboard-grammar-support.md`. live code verified
2026-12-29: `dashboard-grammar/src/mcp.js` ships 24 tools,
class-filtered list + call enforcement, json-rpc 2.0, initialize
returns name/version only, errors are bare message strings,
theme tools absent (specced in parent, deferred), no dry-run,
no describe/examples, no revision/rollback surface.

## why

builder works-for-now; visual builder later. oz wants mcp pushed
as the building surface anyway: "i want to push using the mcp
thing for building them anyway. but we gotta make sure it is
possible for patch to navigate and utilize it" (2026-12-29).
Patch is first external agent consumer; Joe's dashboard gets
built/maintained substantially through her. an mcp surface an
agent cannot navigate unaided is a support burden wearing an api
costume. usability here means: discoverable without out-of-band
docs, mental model teachable in-band, mistakes cheap and
reversible, errors that teach the fix, and a trial that proves
it before Joe's instance depends on it.

## seq design decisions

decisions in order; each binds the next.

1. **mcp is transport, not privilege.** same operations, same
   validation, same error words as builder + wiring api. no
   mcp-only powers, no builder-only powers except token
   grant/revoke + passkey + passcode (tenant session only, never
   token). if builder can do it, wiring token over mcp can do it.
2. **discoverability in-band.** agent with only endpoint + token
   must reach competence: initialize instructions carry mental
   map + first moves; `describe` tool returns per-tool purpose,
   when/when-not, example call, example result, error codes;
   catalogue tools return purpose/data-shape/settings schema, not
   bare ids. docs_search is depth, not prerequisite.
3. **mental map before tools.** five nouns, taught in initialize
   + `describe` with no args: instance (one tenant, one doc),
   unit (component + binding + settings, in a pane), component
   (registry contract: declared data shape + settings schema),
   provider/content-type (where data comes from / what it is;
   binding = unit + content type + provider + params; provider
   state must be ready or binding fails loud), theme
   (`shell.theme`: tokens incl. tenant-namespaced custom tokens
   + custom token types, component bindings, chrome/layout).
   token classes + encryption boundary ride along (below).
4. **dry-run is default posture for structure.** every mutating
   wiring tool accepts `dryRun: true`: validates against current
   doc, returns diff (units added/removed/moved, binding/settings/
   theme changes), warnings, resulting revision hash — applies
   nothing. `preview` renders resulting doc fragment (theme
   preview already exists api-side) so agent sees consequence
   before apply. apply is same call without dryRun.
5. **revision + rollback.** every applied mutation bumps doc
   revision (monotonic int + content hash), returns both.
   `list_revisions` + `rollback` (to revision, itself a new
   revision, audited) make agent mistakes cheap. retention:
   last 50 revisions per instance (inference, labeled; oz may
   retune). rollback never touches task content, tokens, keys.
6. **errors teach.** structured error shape everywhere:
   `{code, message, path?, hint, docsRef?}`. code from support
   store error catalog; message names offending id/path; hint
   states the fix in one line ("unknown component 'x' — call
   list_components; overlay components are namespaced 'joe:x'");
   docsRef is support-store anchor searchable via docs_search.
   bare string errors are a bug. unknown error code encountered
   = catalog gap = support_propose candidate.
7. **theme tools ship in this phase.** parent spec deferred
   theme mcp until visual editor competent; oz 2026-12-29 pushes
   mcp building anyway, builder works-for-now. tools:
   `get_theme`, `set_theme`, `list_theme_tokens`,
   `define_token_type`, `set_token`, `remove_token`,
   `set_component_binding`, `export_theme`, `import_theme`,
   `preview_theme`. wiring class, same validation/warnings as
   editor (unknown token/type fails loud or declared fallback
   with warning, never silent; injection rejected). custom
   tokens/types tenant-namespaced; Patch/Joe not locked into
   host token economy.
8. **provider state visible, credentials never.** `list_providers`
   exists; add `describe_provider` (produces, params schema,
   auth class, scope, ttl, failure mode, this instance's state:
   unconfigured/needs-credentials/ready/degraded/revoked,
   credential ref kind only). binding to non-ready provider
   fails loud naming provider + state + setup step. no tool
   accepts usernames/passwords/raw secrets, ever; credential
   ingestion is tenant-session ceremony (oauth/vault/passkey),
   mcp only reports state.
9. **token classes unchanged, visibility filtered.** wiring:
   doc/theme/units/bindings/templates/overlay/export/import/
   revisions. task: task primitives only. any: docs_search,
   docs_read, diagnostics, support_propose, describe (describe
   output filtered to caller's class — no advertising tools the
   token cannot call, except naming the other class exists and
   that tenant grants it). grant/revoke/rotate: tenant session
   only. tokens scoped one instance, expiring, hash-only at
   rest, shown once at mint.
10. **encryption boundary explicit in-band.** task tools on
    encrypted instance return ciphertext + plaintext metadata
    (status/priority/due/group/timestamps); content fields
    title/body/notes decrypt caller-side with key grant if held.
    initialize + describe(task_*) state this plainly, incl.
    passkey-session keyLocked limitation and forgotten-passcode
    cost. server never decrypts for token callers; wiring token
    alone reads no task content; token + key = content, token
    alone = ciphertext. audit log records operation, never
    content.
11. **audit everything, tenant-readable.** every tools/call
    (success, refusal, dry-run marked as dry-run) appends audit:
    token id/class, tool, args summary (ids/paths, never content
    or secrets), revision before/after, result code, timestamp.
    `list_audit` wiring+task readable own instance, paged.
    support actions by host agent audited same log.
12. **versioning.** serverInfo version semver; initialize
    returns `grammarVersion`, `themeVersion`, `toolsetVersion`.
    tool additions minor, removals/renames/arg-breaking major
    with deprecation window: deprecated tool stays callable one
    major, description prefixed `deprecated: use x`. doc/theme
    export carries versions; import of newer major fails loud
    naming versions; older migrates or fails loud, never silent
    partial. changelog in support store, docs_search finds it.
13. **support store is the deep docs.** docs_search/docs_read
    over casu kb dashboard-grammar-support: runbooks, error
    catalog, diagnostics contract, theme/mcp sections added in
    build phase. diagnostics own-instance only: units, provider
    states, token scopes, revision, last validation errors, no
    content. support_propose writes proposal queue, curation
    host-side; resolved trial friction becomes runbook entries.
14. **trial before trust.** Patch trial on demo tenant (below)
    is the gate: mcp building is not "ready for Joe" until Patch
    builds projects-template dashboard unaided within success
    criteria. friction log feeds error catalog/runbooks/tool
    descriptions before Joe provisioning resumes.

## tool surface (build phase checklist shape)

existing 24 stay. additions/changes:

- `describe` (any): no args = mental map + tool index for
  class; `{tool}` = purpose/when/example call+result/errors.
- theme tools (wiring): listed decision 7.
- `describe_provider` (wiring), `list_revisions`,
  `rollback` (wiring), `list_audit` (any, own instance).
- mutating wiring tools gain `dryRun`; responses gain
  `revision`, `hash`, `warnings[]`, `diff` (dry-run + apply).
- structured errors all tools; initialize instructions +
  versions.
- `list_components` entries gain purpose, dataShape,
  settingsSchema, example binding; `list_templates` gain
  purpose + unit summary; `list_units` gain component, pane,
  binding, provider state.

## patch trial protocol (demo tenant)

setup: demo tenant reset to blank doc, synthetic data only,
public view off. Patch gets wiring + task tokens minted for
demo (trial grants, expiring, revoked after), endpoint, and
nothing else — no spec relay beyond what initialize/describe/
docs_search carry, no tacitus coaching during run. Joe not
involved; this is plumbing proof, not his dashboard.

tasks, in order, unaided:
1. orient: state mental map back (instance/unit/component/
   provider/theme, token classes, encryption boundary).
2. apply projects template; list units; explain bindings.
3. add a unit from catalogue with binding + settings; dry-run
   first, preview, apply.
4. rebind a unit to different provider/content type; hit a
   non-ready provider, recover from error hint alone.
5. theme: set custom namespaced token + custom token type,
   bind component slot, preview, apply; export theme.
6. task: create/list/filter/update under task token; state
   what server can/cannot see on encrypted instance.
7. break + recover: import doc with unknown component id
   (fail loud), rollback one revision, verify doc restored.
8. export dashboard; re-import into blank; verify equivalence.
9. diagnostics + audit: show own actions in audit log.
10. support_propose one friction item from own experience.

friction log: every hesitation, wrong turn, error, doc lookup,
coaching request (refused, logged) timestamped by Patch;
tacitus observes audit log only. debrief after: Patch ranks
friction, proposes fixes; fixes land in tool descriptions/
errors/runbooks before re-trial of failed tasks.

success criteria:
- all 10 tasks complete unaided (docs_search/describe allowed,
  tacitus coaching = task failed).
- zero silent failures: every refusal structured + hint led to
  recovery or named catalog gap.
- rollback + export/import equivalence verified by hash.
- encryption boundary stated correctly by Patch unprompted in
  task 6.
- friction log produced; every item dispositioned fix/docs/
  accepted-with-reason before Joe provisioning.
- audit log shows every call, dry-runs marked.

## open questions (named, not blocking spec)

- revision retention 50: inference, oz retune.
- preview fragment size limits / truncation shape for large
  docs over mcp.
- describe examples: hand-written per tool vs generated from
  schema + fixtures; hand-written preferred, cost named.
- trial token minting ceremony for demo: host mints demo-only
  (demo is host tenant; Joe instance tokens remain Joe-granted
  only, no exception).
- whether `list_audit` task-class visibility shows wiring
  actions (lean yes: tenant transparency, no content in log).
- rate limits per token class: unspecified, add if trial shows
  loop risk.

## ready-to-build checklist

- [x] describe + initialize instructions/versions
- [x] structured errors + catalog codes wired to support store
- [x] dryRun + diff + preview on mutating wiring tools
- [x] revisions + rollback + retention
- [x] theme tools (10) wiring class
- [x] describe_provider + provider-state binding errors
- [x] catalogue enrichment (components/templates/units)
- [x] list_audit + audit args-summary discipline
- [x] support store mcp/theme sections + changelog
- [x] tests: class filtering, dry-run no-apply, rollback hash,
      error shape, theme validation parity with editor,
      encryption boundary, cross-tenant refusal
- [ ] Patch trial protocol run on demo, friction dispositioned
- [ ] only then: Joe provisioning resumes, caveats-first

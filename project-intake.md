# project intake interview

provenance: `spec-provenance/project-intake-provenance.md`.

status: proposed, 2026-12-23. first slice built same day (`casu intake` in casu); design beyond the originating direction is unratified inference until ratified at point of use.

provenance: [provenance/project-intake.provenance.md](provenance/project-intake.provenance.md)

## idea in one paragraph

before a new project is created, the agent runs a short structured interview and answers it to the best of its knowledge. unknowns are not guessed: they become questions for oz, delivered as an elicit session. the output is a placement recommendation with rationale — new property, feature of an existing property, tenant/module of an existing surface, or toy — so the shape decision happens before the repo/host/registry defaults make it by accident. default bias: feature of an existing property over a new property. a backend needing its own process is not by itself a boundary; data ownership and public surface are.

## questions

each answer is `{value, confidence: known|inferred|unknown, note?}`. unknown answers are the oz queue.

1. `what` — what is it, one paragraph.
2. `who` — who uses it (oz only, named other person, public, agents).
3. `belongs_to` — existing property whose data/domain this is, if any.
4. `data` — what data it owns vs borrows; whose records are these.
5. `surface` — public surface needed: none, page under existing host, own host, api only.
6. `backend` — backend needs: none/static, existing service, new process, scheduled job.
7. `auth` — auth: none, oz passcode, agent token, public accounts.
8. `mcp` — mcp surface: none, tools on existing module, own module.
9. `lifecycle` — lifecycle: toy/experiment, durable tool, product.

## placement rules (first slice, deterministic, rationale always printed)

- `belongs_to` named and data is that property's → **feature** of it, regardless of backend shape. backend process may still be separate code; public surface lives under the parent host.
- belongs to a surface that hosts tenants (infra panel, casu verb namespace, elicit/vault-style request tenants) → **tenant/module**.
- lifecycle toy/experiment and no owned durable data → **toy** tier.
- own data, own audience, own surface, durable → **new property**.
- unknowns that could flip the placement → recommendation is provisional, elicit session carries exactly those questions; no scaffold until answered or oz overrides.

## contract

- intake lives in the `casu new` flow, not as a standalone tool: `casu new <type> <name> --intake <answers.json> [--elicit]` runs the interview first and placement decides scaffold shape. feature/tenant placement refuses the new-property scaffold and names the parent; toy scaffolds at toys tier; provisional placement refuses real scaffold until unknowns are answered; no intake answers refuses real scaffold (dry-run warns).
- `casu intake questions|recommend [--file F|-] [--elicit]` exposes the same interview for agents filling answers before calling `casu new`. `--elicit` creates an elicit session for the unknowns (choice/note items, payload carries question id + provisional recommendation).
- answers are data, recorded with the recommendation; intake itself never deploys or creates repos.

## open calls

- where intake records live long-term (spec provenance, registry field, kb).
- whether `casu new` hard-gates on intake or warns.
- scoring vs rules when answers conflict.

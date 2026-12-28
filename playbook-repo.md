# playbook repo

status: spec, oz direction 2026-12-28. provenance: spec-provenance/playbook-repo-provenance.md

## purpose
standalone repo holding the code/direction playbook: working inventory of tactics, patterns, anti-patterns, direction semantics. calibration point for new and continuing development. git history is the change record; one current ruling per topic, superseded rulings only in history.

## home and shape
- overarching private repo, subrepo per information source; text-only corpus.
- private for recoverability, agent apparatus primarily.
- entries: direction semantics, code tactics, design patterns (house + common mapping), anti-patterns, ui component language pointer, decision tables.
- body = current ruling only. goal twin separate. provenance twin separate. views default body, interleave opt-in.

## entry format
house heading; common-name line + fit grade (exact/partial/stretch/none); divergence mandatory partial/stretch; exact may lead with common name. shadow/tell/exit. evidence. status: ratified (oz words + date in provenance twin) / observed / inferred (visibly marked everywhere, including surfacing output).

## surfacing
conventions verb mandatory in subagent briefs, default in main chat. partial common names surface short form with grade; stretch/none never surface common name. anti-pattern canon names in doctor/lint messages. verb source generated/vendored from playbook repo with commit stamp; doctor checks grade/divergence/short budget; three-way drift guard playbook/kb/AGENTS.

## history
supersede = replace body, commit naming superseded ruling. history adapter greps history for older rulings, explicit use only, never default retrieval. doctor flags duplicate/conflicting current rulings.

## promotion
ratified adjudication entries promote from ~/workspace/code-standards-playbook/adjudications.md + evidence lanes. candidate entries never surface until adjudicated. inferred entries kept, labeled, feedback via queue mechanism (api.casuconsulto.click + mcp surface, thumbs/note lighter weight).

## open
repo name/placement, discord feed evaluation at creation, sync mechanism detail, which kb entries migrate vs stay, submodule vs subtree.

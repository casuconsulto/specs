# casu-audit-module — provenance

spec: ../casu-audit-module.md. quotes and attribution live here, not
in the spec body (oz 2026-12-22 ruling).

## origin (2026-12-22)

formalized at oz's request.

oz, 2026-12-22 16:05 cst, verbatim: "I wanted to formalize the idea of the casu audit module. let individual . services habe their own audit providers that handle translating wherever data they need tk report on to a format that the casu audit module speaks. maybe also allow them to ship presentation logic for things that don't follow a generic presentation strategy"

typos read as: habe = have, tk = to, wherever = whatever (tacitus
reading, uncontested). everything in the spec beyond that quote —
entity shapes, vocabulary, seams, migration order — is tacitus
inference, unratified, until oz or a build slice ratifies it at point
of use. the shipped-presentation tiers formalize the quote's
"maybe also allow them to ship presentation logic for things that
don't follow a generic presentation strategy".

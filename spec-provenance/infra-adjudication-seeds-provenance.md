# infra adjudication seeds — provenance

source: code-standards playbook adjudication 2026-12-28, relayed to casu chat same day. full ruling record: ~/workspace/code-standards-playbook/adjudications.md (tiers 3-6).

oz verbatim, per seed:
1. "infra should be using a dispatch table to populate its side menu. that way whenever a new thing can be wired in, all it needs to do is implement the right methods, and be dropped into the infra codebase" (item 10)
2. "default, with a progress viewer element wired into infra. it can be a component that individual sections of infra use. plus there could also be just one overarching progress section that enumerates all active progress reports across infra" (item 20 u03)
3. "all of the bounds set for u06 should be somthing that is browsable and configurable in infra. all limits should be clearly documented and changeable in some sort of interface." (item 20 u06 amendment; item 15 limits rationale; item 21 circuit breaker narrow)
4. "with maybe a central error logging apparatus; la.logia is the prototype of it, but we could have a central error reporting apparatus with casuconsulto.click that all surfaces report to. la.logia is the local aspect of it, but casuconsulto.click needs its own log apparatus as well" (item 31a)
5. "i like the repo idea because it brings abut versioning. so we don't have to worry about keeping history of changes as we go along, we can just check prior commits to see older history if necessary." (item 29; entry format item 26, common-name surfacing item 27 resolution a, briefs item 25)
6. "uniform block i think. i want documentation to be treated as first class citizens" (item 23); "block-new. but i want to discuss this further as far as how the doctor implements this because if this sort of thing is just regular expressions, that's not maintainable and we should be using something that walks syntax trees, etc, if possible." (item 24)

tacitus framing in the seed body: current-state checks, shape sketches, open questions, cost guesses, sequencing evaluation — unratified.

batch 2, post-adjudication discussions 2026-12-28 (oz verbatim in adjudications.md):
7. history: "we should only ever have to have one ruling on anything at any given time, with previous rulings existing but being stored in the history... some adapter that could grep through the history and find older rulings"; "general practice within casu in general. ideally a private github repo... mostly meant as an apparatus for agents, not for humans"; "one overarching repo and then each different information source can be its own subrepo... basically only text"; item 18 revisit: "i think that's the shape. i assume provenance is carried in its own twin document too"
8. queue: "an adjudication candidate in the queue mechanism. we may need to extract the queue mechanism out to a mechanism that is provided by api.casuconsulto.click, and then build an mcp control surface for it as well. there can also be lighter weights too. like, the thumbs/note thing..."
9. infra dashboard: "we will probably have a dashboard clone landing in infra to track things in a similar manner to how dashboard tracks my life. just with views and components more geared towards infra information"
10. ux/ui: "all five." (anti-patterns); "standardize on a general design language that should always be followed first... registry of components that can be included by the server side renderer or a client side property... documentation service similar to a caps thing"; "estate-wide census first." then "then harvest from infra"

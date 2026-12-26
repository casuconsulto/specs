# wanderlust provenance

- direction, attribution, quotes, dictation readings, and incident narrative for `wanderlust.md` live here, not in the spec body.
- status of the design (proposed/ratified, what is inference) is stated in the spec status line; evidence for it accumulates here.

## origin

- 2026-12-09: oz stated the overarching open-source-life goal — everything he does gets a project attached, with a repo that does the thing and explains it so he can point at the repo instead of explaining; later, when money is going, each project also becomes a managed offering with free and paid tiers. same day he agreed the walking/timeline tracker goes first as the template, noting it was not built yet, which is the point: greenfield.
- 2026-12-09 scoping (walking tracker chat): trips distinguished by mode (walking vs bus), walking-leg duration/distance/speed, all walking telemetry; explicitly not goal-driven — telemetry base layer, patterns learned from data, goal layer separate later. apple health already syncs walking speed/steps/distance. google timeline is the trip/mode source; recurring takeout emailed to his muse mail address acceptable, no manual daily export. mainly for oz/tacitus but must speak provider language (fhir/healthkit-style), modular and exportable.
- 2026-12-09 evening: template sketch written (`~/workspace/goals/open-source-life-self-host-and-saas-pattern/files/open-source-life-template-sketch/`), delivered 2026-12-10. sketch queue after the template: cad/pems + lifelog, queue-in-a-box, email for people without phones, kinesys, gigglebitch, tunes/suno explorer, daily tech digest. open decisions then: repo name/home, takeout ingest timing, managed free-tier limit.
- 2026-12-10 ~01:34, "building unused ai projects" chat: oz reframed the motive — he builds things with ai he mostly does not use himself; the point may be other people finding them someday and being happy they are all free. personal use secondary.
- 2026-12-26 ~03:53: pending-work census in the open-source-life chat listed repo name/home as blocked on oz. oz replied "wanderlust", asked what "home" meant, was told the default under current rules is `casuconsulto/wanderlust`, and replied "go ahead" at 03:56 cst. that authorizes build, repo creation/push, registry enrollment, and preview deployment. it does not authorize a prod/canonical flip, public signup, stripe/billing, recurring takeout setup, mailbox access, or real health/location data anywhere public.

## semantics defaults (tacitus framing, encoded at build, amendable)

- leg is the atomic trip unit, grouped into journeys (sketch left trip definition open).
- timeline mode primary; motion/health evidence preserved, conflicts visible (sketch left disagreement open).
- raw speed always; moving speed only as a labeled estimate from sample evidence.
- import/manual cadence first; recurring takeout remains a later oz step.
- managed/saas is documented shape + limits only in slice 1; no public health-data signup invented.

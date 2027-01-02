# corebump — plain-language accuracy

parent project spec: `../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01. small human-readable variant only; layered redesign remains parked notes. awaiting work; unblocked.

dependencies: existing accuracy declarations. independent; blocks nothing.

- existing accuracy statements gain a human-readable variant: area,
  tier, what the tier means in plain language, what a player might
  notice, known failure, and evidence.
- layered audiences — core chooser, bug reporter, work queue — and
  the full consequence-line data design are preserved as notes for a
  later proposed spec. no major presentation redesign in this feature set;
  functionality comes first while the audience is still mostly oz.

## expectations

- parked work stays small: human-readable variant only, no presentation redesign.
- plain language never upgrades an accuracy claim.

## acceptance

- every rendered accuracy area can show its human-readable variant
  from the same source data as the technical declaration; no second
  hand-maintained copy.
- known failures cap the plain statement exactly as they cap the
  tier; plain language never upgrades a claim.

# corebump — plain-language accuracy

parent project spec: `../../../corebump.md`.
feature index: `index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: draft for oz review, 2027-01-01. not build authorization;
ratification of this discrete spec is.

dependencies: existing accuracy declarations. parked; no dependency blocks the other discrete specs in this feature set.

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

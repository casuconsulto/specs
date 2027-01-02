# corebump — plain-language accuracy

parent project spec: `../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done, parallel lane 2027-01-01. small human-readable variant only; layered redesign remains parked notes.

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

## acceptance evidence

- inventory: accuracy panel rendered technical id/effective label/evidence only; no plain variant, known failures unrendered. delta only.
- built `plainAccuracyVariant` in src/accuracy.js derived from same declaration data: area, effective tier, tier meaning gloss, player might notice, known failure, evidence, statement. attached as `plain` to every area in all six core declarations; shell accuracy panel renders plain statement. known failures cap plain tier at effective label, statement names cap and failures; plain never upgrades.
- tests: targeted accuracy 6/6 including all-declarations plain derivation/cap test; full suite 491/491; bundle and manifest checks pass after regeneration.
- corebump commit `372594e` pushed main (rebased over parallel speed lane).
- dev deployed, pill verified `◆ dev · corebump-unpbsp 372594e`, plain variant marker live; canonical placeholder untouched. deploy driver token-observed check still 404s (known placeholder defect); pill is live evidence.
- oz eyeball residue: plain wording quality in accuracy panel during real use.

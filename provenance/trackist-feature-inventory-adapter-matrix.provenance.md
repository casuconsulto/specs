# trackist feature inventory + adapter mapping matrix — provenance

spec: [../trackist-feature-inventory-adapter-matrix.md](../trackist-feature-inventory-adapter-matrix.md)
repo copy: `renoise-tracker/docs/feature-inventory-adapter-matrix.md`
(taskitus repo, branch trackist-themes), alongside
`docs/native-core-adapters.md`.

## direction

oz, 2026-12-24 00:21 cst, after the dec 23-24 batch
(instruments/pool/modality/columns/groups/selection/
inspector/save-back) and the fully orchestrated phonk loop
project: process everything done, document it, so adapter
work for module types knows which features trackist uses
that formats don't support and what has to be mapped.

## method

inventory verified against code at 7386195a (reader/writer/
interop, project-song converter, instrument-schema, meta,
model) and the stored song-json of phonk orchestra 01
(p-0496d71c5de2269f2b85) as conformance fixture. verdicts
labelled code-verified vs format-knowledge vs unverified;
real-renoise extension tolerance remains unverified.
terminology aligned to native-core-adapters (degradation
ladder, capability manifest, loss report); that spec's §1
state (dec 21) predates the batch and several of its
"not yet" claims are superseded by this inventory.

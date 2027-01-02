# corebump — reactive atlas machine feature index

parent project spec: `../../../../corebump.md`.
parent feature index: `../index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: all six discrete specs pending as of 2027-01-01. feature-set inside the devtools/input/reactive-atlas feature-set. discrete specs ratify and move to pending individually.

an llm exploration prosthesis for rapidly prototyping and exploring a video game world, building atlas knowledge from verified observation. analyzer is perception, reactive machine is hands and habits, field guide is working memory, atlas is verified map. screen verifies, never source of truth.

## discrete specs

1. `../../../done/devtools-input-and-reactive-atlas/reactive/machine-core.md`
   — pending, ratified 2027-01-01 sandbox refusal tests, blocked. growing script, hooks, priority, dual clock, budgets, sentinel.
2. `../../../done/devtools-input-and-reactive-atlas/reactive/callbacks.md` — done 2027-01-02, reverse callbacks, tiered payload, harness tools.
3. `../../../done/devtools-input-and-reactive-atlas/reactive/input-procedures-events.md` — raw sequences, hybrid timing, events, procedures.
4. `../../../done/devtools-input-and-reactive-atlas/reactive/field-guide.md` — done 2027-01-02 `874132c`; per-game/overarching guides, embeddings, sync-back.
5. `../../../done/devtools-input-and-reactive-atlas/reactive/thinking-watching.md` — done 2027-01-02, thinking degree, compressed thinking, watchable run.
6. `../../../done/devtools-input-and-reactive-atlas/reactive/hypothesis-promotion.md` — done 2027-01-02 `351694b`, attempt ledger, provisional claims, post-run promotion.
7. `../../../pending/devtools-input-and-reactive-atlas/reactive/spectator-feedback.md` — pending, ratified 2027-01-02. attempt 2027-01-02 partial corebump `8ab2522` 586/586; stays pending, live auth client registration blocker (oz web tap).

## dependency graph

```text
devtools + speed/keyboard + analyzer
  -> machine-core
       -> callbacks
       -> input-procedures-events
       -> field-guide (also callbacks)
            -> thinking-watching (also machine-core, callbacks)
            -> hypothesis-promotion (also machine-core, callbacks)
```

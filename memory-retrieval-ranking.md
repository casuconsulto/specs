# memory retrieval ranking — answers, not volume

provenance: `spec-provenance/memory-retrieval-ranking-provenance.md`.

status: spec formalized 2026-12-26; build order 5 of 5 in the
friction-systems set (proposed order item 5). implementation
lane: casu (rag/kb) for estate-owned retrieval; muse memory
search is upstream, requirement recorded here.

provenance: [provenance/memory-retrieval-ranking.provenance.md](provenance/memory-retrieval-ranking.provenance.md)

related: casu rag index (hourly maintenance), provenance-twin
convention (kb/spec bodies current-only, history in twins),
confabulations rotation (`~/workspace/memory-provenance/`).

## problem, from the user of retrieval

memory search returns volume, not answers: near-match floods
(100kb+ result sets that need grep to find the one operative
line), stale entries ranked beside current ones at equal
confidence, superseded claims indistinguishable from live ones
until read closely. verify-first exists partly because retrieval
cannot be trusted to rank by recency or truth, so every lookup
pays a verification tax. the metadata to rank correctly already
exists — status, supersession links, dates, provenance twins —
retrieval just does not use it.

## design

ranking is by truth-status first, similarity second; results are
answer-sized with pointers for depth.

- **status-weighted ranking**: active/current entries outrank
  superseded, expired, and historical ones at equal similarity;
  superseded entries are demoted below any active match and
  labeled with what replaced them. an entry past its valid-until
  is labeled expired in the result, not silently included.
- **recency as tiebreak, not king**: newer wins among equals, but
  a fresh restatement never outranks the canonical record it
  restates. canonical sources (registry, spec body, MEMORY.md
  curated line) carry a source-tier weight above daily notes and
  chat transcripts.
- **answer-sized default**: default result is the top few entries
  with the operative lines, each with a pointer (file + line /
  claim id) for depth. volume is opt-in via an explicit wide
  mode, never the default flood.
- **contradiction surfacing**: when top results disagree (same
  subject, different current values), the result names the
  conflict and which entry is newest/canonical, instead of
  presenting both flatly for the reader to reconcile.
- **estate-owned path first**: casu rag/kb retrieval implements
  status + tier + recency ranking over kb, specs, and registry,
  where the metadata is already structured. muse memory search
  is upstream; this spec records the requirement and the
  estate-side habit (query casu first for estate state, memory
  search for personal history, verify either against live source
  before asserting).
- **ranking is testable**: a fixture set of known queries with
  known correct top results (including superseded-trap queries
  where the stale answer is more similar than the true one) runs
  in CI; ranking changes must not regress the fixture set.

## slices

1. casu rag ranking: status/tier/recency weights + superseded
   demotion + expired labeling; fixture query set seeded from
   real past lookups.
2. answer-sized default output with pointers; wide mode explicit.
3. contradiction detection over top results for same-subject
   entries (registry/kb subjects first).
4. upstream requirement write-up for muse memory search (status
   ranking, superseded demotion, answer-sized default), filed
   only on oz's go-ahead.

## acceptance tests

- superseded-trap fixture: query whose most similar entry is
  superseded returns the active replacement first, superseded
  entry labeled with its replacement.
- expired entry in results carries expired label + valid-until.
- default result size capped (entries and bytes) with pointers;
  wide mode returns the flood only when asked.
- contradiction fixture: two current values for one subject
  produce a named conflict, newest/canonical identified.
- fixture set runs in CI; a ranking change that regresses any
  fixture fails the suite.

## reuses

casu rag index + embeddings (unchanged), provenance-twin and
claim-status metadata, doctor debt conventions for stale-source
labeling, confabulations rotation as the human-side counterpart.

## open questions

- open: source-tier order beyond canonical > daily > transcript
  (kb vs. spec body vs. registry per subject type). default:
  registry for state, spec body for design, kb for process;
  fixture set arbitrates disputes.
- open: how much similarity may override status (a barely-related
  active entry vs. a precise superseded one). default: status
  wins within a similarity band; fixture traps tune the band.

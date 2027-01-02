# dialect detector — phoneme inventory accent classifier

status: formalized 2027-01-02 from seq in 343-harness chat (oz ratified
item by item, tx tx-1c959c3d277d). origin: oz ipa-dictation play
2027-01-02 — could phoneme inventory of same phrase across speakers
programmatically determine dialect. oz: "can we build one... do a
different accent and have it guess what accent it most likely is based
off of the phonemes that get transcribed."

## ratified decisions

1. all three layers: (a) phrase set + rule-based feature classifier on
   ipa text, (b) speech accent archive (george mason, same-paragraph
   ipa transcriptions, ~3000 speakers) reference profiles,
   nearest-profile match, (c) audio-in route, phoneme transcription
   then classify. (oz: all of the above)
2. verdict granularity all: region verdict + ranked nearest
   cities/states, fine-grained only where reference data supports it,
   confidence + reference count shown so thin-data guesses label
   themselves. (oz: all of the above)
3. surfaces all: web page (read phrase set, dictate/paste ipa or
   record, verdict), chat-first (send ipa, tacitus runs classifier),
   casu verb. (oz: all of the above)

## design (tacitus, from seq)

- phrase set engineered for contrastive contexts, not pangram: cot/
  caught, pin/pen nasal, rhoticity contexts, t-flap/glottal, diphthong
  onsets, vowel-before-r, mary/marry/merry. archive paragraph included
  verbatim as one item so archive profiles align 1:1.
- features: phoneme n-grams over normalized ipa + targeted features
  (rhoticity rate, mergers detected, flap/glottal rates, vowel symbol
  distribution per lexical set). classifier = nearest centroid /
  profile distance with per-region reference counts; no ml training
  claim beyond profile matching.
- honesty: classifies the attempt/impression, verdict labeled as
  resemblance, confidence from distance margin + reference thickness.
  empty/thin regions say so.
- audio route: record in page -> phoneme transcription model/service
  (evaluate wav2vec2 phoneme / whisper-based; no new python unless
  ecosystem-forced with justification) -> same classifier. ipa-text
  route is v1 truth; audio route must not degrade it.
- data provenance: archive scrape respects site terms/robots, cached
  locally, attribution on page; no redistribution of archive audio.
- ui: mobile-first, protanomaly-safe, phrase set readable aloud,
  verdict + ranked list + feature evidence drill-down (which features
  drove it), history of attempts stored locally per user choice.

## acceptance (objective)

- archive profiles built with counts per region/city; coverage report.
- held-out archive speakers: region top-1 accuracy measured and
  reported as-is (no threshold invented post hoc; number published).
- synthetic fixtures: rhotic vs non-rhotic transcription of same phrase
  classify differently in expected direction; merger fixtures likewise.
- page live behind unified auth or public per oz call at build;
  ipa paste -> verdict end-to-end; chat route + casu verb return same
  verdict for same input (parity test).
- audio route: recorded phrase -> transcription shown -> verdict, or
  named blocker with evidence if model route infeasible in budget.

## guest mode (oz addition 2027-01-02 02:44 cst)

primary use: record other people saying the phrase set, place their
accent, show them what computers can do — not only oz doing accents.
guest flow: big readable phrase, one-tap record, verdict presented for
showing the person, shareable result card. consent plain on page:
recording processed for verdict, not stored/shared by default, explicit
opt-in to save an attempt; page states where audio goes for
transcription. acceptance: guest flow end-to-end.

## data expansion (oz 2027-01-02 03:02 cst)

accents in general, native or not. all sources: common voice
(accent-labeled audio -> phoneme model -> synthetic ipa profiles for
training), idea/british library dialect archives, speech accent
archive non-native set, guest opt-in corpus lowest priority. verdict
taxonomy expands to accent-of-origin where data supports; accuracy
re-measured held-out per source mix and published as-is. licensing/
consent per source honored, attribution kept.

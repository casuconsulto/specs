# stateful dictation — spec v0.1

status: draft for iteration. not a build plan yet. this document defines what the thing is, what it must do, and what is still undecided, so a prototype can be built against it later without re-litigating the idea.

## the problem is transcription, not dictation

most dictation software is a stenographer. it hears sounds, converts them to words, and writes every word down in order. it assumes:

- everything spoken was meant to become text
- everything spoken belongs in the order it was spoken
- nothing spoken refers to the text itself

all three assumptions are false in real use. people get distracted mid-sentence, react to the room, talk to themselves, restart a thought, and give instructions about the text while producing it. a straight transcript preserves all of that faithfully, which is exactly the problem. fidelity to the audio is not fidelity to the intent.

transcription and dictation are different jobs:

|  | transcription | dictation |
| --- | --- | --- |
| goal | a faithful record of what was said | the text the speaker meant to produce |
| asides | kept, they happened | dropped or set aside, they were not for the document |
| false starts | kept | replaced by the finished attempt |
| spoken commands | written out as words | executed as operations |
| corrections | both versions kept | only the final version kept |

current tools do the left column and call it the right one. stateful dictation is the attempt to actually do the right column.

## the core idea

stateful dictation keeps a model of intent, not just a record of sounds.

it tracks what the speaker is producing, what they were just saying, and what kind of speech act each part of the audio is, then it assembles output from the parts that were meant to be output. everything else is either executed as a command, held in a side log, or discarded by an explicit rule — never silently lost.

three layers make this work, and none of them works alone:

1. **classification** — sorting each segment of speech by what it is doing
2. **state** — the context the classification is judged against
3. **edit operations** — commands that act on recent output instead of becoming output

## the state model

classification without state is guessing. the system needs to know enough about the situation to tell a departure from the thread apart from the thread itself. the state has two timescales.

### state within a take

- **destination** — what this dictation is for, if known: a message, a note, a document, a process entry, free capture with no destination yet
- **current topic and thread** — what the content so far is about, in enough detail to notice when speech stops being about it
- **mode** — drafting, thinking aloud, or mixed (see the modes section below)
- **the utterance stack** — the recent segments, in order, with their classifications, so commands have something to act on
- **open structures** — an unfinished sentence, an unfinished list, a quote or parenthetical that has been opened and not closed
- **register and audience** — who the text is for, when that is known, because an aside to the room and a sentence to the audience can sound identical

### state across sessions

- **vocabulary and names** — words and names the speaker uses, learned from corrections and repetition, not only from a static dictionary
- **recurring people, projects, and places** — the entities the speaker talks about often enough that the system should expect them
- **correction history** — where the system guessed wrong before, so the same guess is not repeated
- **speaker habits** — how this speaker signals a restart, an aside, or a command, which varies by person and is learnable

state across sessions is what turns a generic cleaner into this speaker's dictation. it is also the part that must stay inspectable: the speaker should be able to see what the system thinks it knows and correct it.

## utterance classification

every segment of a take is classified before anything is assembled. the classes are:

- **content** — speech meant to become text. the default only when nothing else fits better.
- **aside** — speech addressed to the room, to another person, or to no one, that interrupts content without replacing it. content resumes after it.
- **reaction** — a short response to something perceived, not addressed to the document at all. the chair in the elevator is the canonical case.
- **self-talk** — speech that manages the speaker's own process: "okay, where was i", "let me think", "what's the word". it is about producing the text, not part of it.
- **command** — speech addressed to the system about the text: "scratch that", "new paragraph", "quote that", "spell that out". executed, never transcribed.
- **repair** — a restart, correction, or replacement of something just said: a false start, a wrong word replaced mid-sentence, a whole clause abandoned and redone.

classification signals, in rough order of reliability:

- direct address and phrasing — commands and self-talk have recognizable shapes
- continuity — whether the segment continues the current topic and thread or breaks from it
- what follows — a segment followed by a return to the thread was probably an aside; a segment followed by a redo of itself was probably a repair
- pause and prosody — asides and reactions are often set off by pauses, volume, or direction changes, where the audio carries them
- explicit markers — the speaker can always force a classification ("aside:", "note to self:", "literal:") and explicit markers override inference

when classification is uncertain, the segment is treated as content and flagged, not dropped. dropping is the irreversible move, so it requires the highest confidence.

## edit operations and scope resolution

a command is meaningless without a scope. "scratch that" has to resolve to something specific, and resolving it is the hardest part of the whole system.

### the utterance stack

the system keeps the current take as a stack of segments, each with boundaries a human would recognize: word, clause, sentence, thought, paragraph. a command operates on the stack. the stack is also what makes undo possible — an operation removes or changes segments, it does not erase them.

### core operations for v1

- **scratch that** — remove the scoped segment from the output and move it to the side log
- **restart** — "let me start that over", "no, what i mean is" — replace the scoped segment with what follows
- **insert / append** — "add this", "also" — place the following content at the stated point, defaulting to the end
- **format** — "new paragraph", "new line", "bullet list" — structural operations on the output
- **quote / literal** — mark the following (or scoped) segment as verbatim, exempt from cleanup
- **keep that** — rescue a segment the system would otherwise drop; pins an aside or reaction into the content

### how scope resolves

scope is resolved in this order, first match wins:

1. **explicit scope in the command** — "scratch that last sentence", "delete the part about the budget"
2. **the repair that follows** — if the speaker immediately redoes a segment, the command's scope is the segment being redone
3. **prosodic scope** — the segment since the last clear pause or restart boundary
4. **default scope** — the last complete thought, not the last word and not the whole take

the default matters most, because it is what fires when the speaker just says "scratch that" and keeps going. the working hypothesis for v1: speakers usually mean the last thought — the last clause or sentence that formed a complete unit — and the prototype should test that hypothesis against real takes rather than assume it.

ambiguous scope is never resolved by deleting more. if two scopes are plausible, the system takes the smaller one and flags the operation in the side log.

## why batch processing

this design depends on seeing the whole take before deciding anything.

streaming dictation commits as it goes. by the time a correction arrives, the false start is already on the page, and the correction itself gets transcribed as more text. a streaming system can patch, but it is always working against its own earlier commitments.

batch processing — record the full take, then process it — allows:

- **lookahead** — a segment can be classified by what comes after it, which is how humans resolve repairs and asides
- **revision** — the output is assembled once, from classified segments, so there is never a wrong version to patch
- **global consistency** — names, terms, and formatting can be resolved against the whole take, not guessed word by word

the reference case is dictation that records audio and processes it all at once on submission. that shape is not a limitation to work around; it is the enabling condition for everything in this spec.

the cost is latency: nothing appears until the take ends. that cost is accepted for v1. a hybrid — streaming preview, batch-authoritative output — is a later question, listed in the open questions.

## the side log and reversibility

the system will guess wrong. the design question is not how to prevent that entirely — it cannot be prevented — but how a wrong guess is discovered and undone.

every take produces two outputs:

- **the text** — the assembled content, with commands executed and repairs applied
- **the side log** — everything that was said but did not make the text, each entry with its classification, the rule or command that removed it, and its position in the original take

rules for the side log:

- nothing is deleted silently. if it was spoken and it is not in the text, it is in the side log.
- any side log entry can be restored to the text at its original position with one action.
- any executed command can be undone, restoring the segments it removed.
- the side log is per-take and travels with the text, not buried in a global history.
- a take can also be viewed as a straight transcript at any time. the raw record is never destroyed by processing it.

this is the trust mechanism for the whole product. a system that drops speech invisibly will be abandoned the first time it drops the wrong sentence. a system that shows its work can be corrected, and the corrections feed the across-session state.

## modes — thinking aloud vs drafting

the same speaker produces two very different kinds of speech, and treating them the same breaks both.

**drafting mode** — the speaker knows roughly what they want to say and is producing text. cleanup is light: repairs applied, commands executed, asides dropped, wording otherwise left alone.

**thinking mode** — the speaker is working something out by saying it. the speech is exploratory: circling, restating, contradicting, trailing off. the output the speaker wants is not a transcript of the thinking; it is the conclusion the thinking reached, or a faithful record clearly marked as process, depending on the destination.

mode is part of the state, set in three ways:

- explicitly, by the speaker ("thinking out loud here", or a mode toggle in the interface)
- by destination — a process entry defaults to thinking, a message to someone defaults to drafting
- by inference from the speech itself, with the inference shown and overridable

mode changes mid-take are normal and must be handled at segment level, not take level. a take can think for a minute and then draft the result, and the drafting part is the output while the thinking part is side log or process record.

the failure to avoid: summarizing thinking the speaker wanted kept verbatim, or transcribing drafting the speaker wanted cleaned. when mode is uncertain, keep more and flag it.

## personalization

cleanup quality depends on knowing this speaker's world.

- **names resolve from context, not just phonetics.** if the speaker works with someone named Markus, then "Markus" is the expected hearing every time, and a transcription that produces "Marcus" is wrong even though it sounds the same. the across-session vocabulary carries the expectation.
- **corrections are training signal.** when the speaker fixes a name, a term, or a classification, that fix is stored and applied in future takes.
- **the dictionary is inspectable.** the speaker can view and edit the learned vocabulary directly. personalization that cannot be inspected cannot be trusted or fixed.
- **personalization stays local to the speaker's data.** learned state is the speaker's own record, not a shared model input by default.

## worked examples

### example 1 — the aside (from real use)

spoken:

> dictation software should have some sense of state. that chair is baller as hell, it's freaking weird, it looks baller as hell. okay, sorry, i got distracted waiting for a thing to get in the elevator. but this also plays into my thing — dictation software should have some sense of state, that way everything that just happened there had nothing to do with what i'm saying and therefore it doesn't need to be transcribed.

straight transcript: all of it, in order, as one paragraph.

stateful output:

> dictation software should have some sense of state. everything that just happened there had nothing to do with what i'm saying, and it doesn't need to be transcribed.

side log: reaction ("that chair is baller as hell…"), self-talk / apology ("okay, sorry, i got distracted waiting for a thing to get in the elevator"), and the first, abandoned pass at the main point, superseded by the second pass.

note what the speaker did for the system: they named the aside as an aside ("that had nothing to do with what i'm saying"). the system should not require that narration, but when it is present it is decisive evidence.

### example 2 — scratch that

spoken:

> send the draft to Tracy on thursday — no wait, scratch that, send it friday after group.

straight transcript: "send the draft to Tracy on thursday no wait scratch that send it friday after group."

stateful output:

> send the draft to Tracy on friday, after group.

the command consumed the thursday version. the side log holds it, in case friday was the mistake.

### example 3 — thinking, then drafting

spoken:

> i don't know, the thing about the queue is — is it even the queue, or is it that nobody's watching it. like if the watcher dies silently then the queue looks fine and nothing moves. okay. so the actual point is: the watcher needs a heartbeat, and if the heartbeat stops, that has to be loud.

stateful output (drafting portion as text, thinking portion as process record):

> the watcher needs a heartbeat, and if the heartbeat stops, that has to be loud.

side log / process record: the full thinking pass, kept because the destination for this speaker's processing is a record — but kept separate from the drafted point, not interleaved with it.

## pipeline sketch

a v1 pipeline, in order. each stage is separable and testable on its own.

1. **capture** — record the full take as audio. no processing decisions during capture beyond level and length.
2. **transcribe** — speech to text with timestamps and, where available, pause and prosody markers. this stage is deliberately dumb; its job is accuracy, not judgment.
3. **segment** — split the transcript into utterance segments at sentence, pause, and restart boundaries.
4. **classify** — label each segment using the state model, the across-session vocabulary, and lookahead over the whole take.
5. **resolve edits** — execute commands against the utterance stack, resolving scope per the rules above.
6. **assemble** — build the output text from content segments, applying formatting operations and name / vocabulary resolution.
7. **emit** — produce the text, the side log, and the flagged-uncertain list together. update across-session state from any corrections the speaker makes.

stages 3–6 are where the product lives. stage 2 can be any competent transcription engine, including an existing one, and swapping it should not change the behavior defined by this spec.

## failure modes and guardrails

- **overreach** — dropping or rewriting content the speaker meant to keep. the worst failure, because it is silent in lesser designs. guardrails: high confidence required to drop, side log always, uncertain segments kept and flagged.
- **underreach** — cleaning so cautiously that the output is barely better than a transcript. guardrail: measure against real takes; if the side log is nearly empty on messy input, the classifier is too timid.
- **scope errors** — "scratch that" removing too much or too little. guardrails: smaller scope when ambiguous, every operation undoable, scope shown in the side log.
- **mode errors** — treating thinking as drafting or drafting as thinking. guardrails: mode shown per segment, explicit mode markers always win.
- **flattening the speaker's voice** — cleanup that drifts into rewriting: smoothing dialect, fixing grammar the speaker did not ask to fix, making process speech read like prose. guardrail: cleanup removes and rearranges, it does not rephrase. wording changes are limited to what a repair or command explicitly did.
- **confident wrong names** — personalization locking in an early mistake. guardrail: the learned vocabulary is inspectable and editable, and corrections outrank learned expectations.

the standing principle across all of these: **when in doubt, keep it and flag it.** a flagged extra sentence costs the speaker a glance. a silently dropped one costs trust in the whole system.

## scope for a first build

in scope for v1:

- batch processing of a single recorded take, single speaker
- classification into the six classes defined above
- the core edit operations: scratch that, restart, format, quote / literal, keep that
- text + side log + flagged list as the output, with restore and undo
- a learned vocabulary the speaker can inspect and edit
- drafting and thinking modes, set explicitly or by destination

out of scope for v1:

- real-time / streaming output
- multiple speakers or diarization
- controlling other applications by voice
- summarizing or rephrasing content beyond what repairs and commands specify
- speaker identification or anything involving other people's voices

## open questions

these need a decision before or during the prototype, roughly in the order they will bite:

1. **default scope for "scratch that"** — last thought is the hypothesis. test it against real dictated takes and see where it breaks.
2. **how the side log is presented** — inline collapsible, separate pane, or a second document. this decides whether people actually check it.
3. **confidence display** — are flagged segments marked in the text itself, listed separately, or both?
4. **mode switching** — spoken markers, an interface toggle, destination defaults, or all three. and what is the default when nobody sets anything?
5. **thinking mode output** — for process dictation, is the wanted output the conclusion only, the full process marked as process, or both as separate artifacts?
6. **hybrid streaming** — is a live rough preview worth building later, with the batch pass remaining authoritative?
7. **where state lives** — how much across-session state is stored, where, and how the speaker exports or deletes it.
8. **explicit marker vocabulary** — which spoken markers ("aside:", "literal:", "note to self:") ship in v1, and can the speaker define their own?
9. **evaluation** — what counts as a good cleanup. a small set of real takes with hand-marked ideal outputs would make every other decision measurable.

---

spec v0.1 — written to be argued with. the next step is either marking up the open questions or picking the evaluation takes, since those two things decide what a prototype has to prove.

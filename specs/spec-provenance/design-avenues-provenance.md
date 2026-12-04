# phase 2 design avenues — provenance

spec: `~/workspace/design-avenues/phase2-brief.md` (the "phase 2 rollout — shared brief")
companions: `~/workspace/design-avenues/` (avenue mockups A–D, hub-blend mockups, paradox-devices close-up),
`~/workspace/site-design/glitch-language-brief.md` (nov 26)
provenance written: 2026-12-04, by tacitus, from the surviving record
status: second in the series, same format as the daw pilot

## at a glance

- **this file is not a design spec. it is a rollout brief.** `phase2-brief.md` was written by tacitus on nov 25, 2026 at 09:27 cst (file mtime) for a coordinator subagent, twenty minutes after oz said "make the theme the theme across the whole site and not just the hub." it does not decide the design language — it codifies decisions already made that morning in the phase 1 hub build (nov 25, ~00:xx–01:51 cst) into tokens, chrome rules, a glitch engine, and a deploy procedure, so a delegate could reskin 11 properties without changing anything else.
- the design language the brief carries was itself superseded the next day. on nov 26 oz asked for the whole site's design to be reevaluated, rejected three new mockups ("none of them have any glitch vibe"), and approved direction 04 — a new synthesis built from his own glitch art — which rolled out to all 13 properties that evening. the brief's tokens (`--bg:#060806`, `--green:#41ff70`) are not direction 04's (`#050505`, `#00FF66`); its measured glitch engine is not direction 04's living glyph background; it has no per-property accents and no living-background toggle. the brief documents the nov 25 design, not the design that is live now.
- of 35 decision items traced here: **16 originated with oz, 17 with tacitus, 2 unattributable.** the split is nearly even — and that is the honest shape of this spec: oz set the direction, the volume, the scope, and the verdicts; tacitus built the mechanism (tokens, engine, chrome, deploy procedure) and wrote the brief. the two unknowns are the framing of the four avenues and the dark-first choice, both unattributed in the surviving record.
- **genesis (33 entries):** 8 de novo oz, 7 de novo tacitus, 3 seed + development, 4 delegated, 5 correction / overrule, 1 adopted, 3 discovery + diagnosis, 2 unknown. oz's specifying here shows up most as de novo directives and corrections — he picks, he rejects, he corrects the record against his own work — while tacitus's shows up as de novo mechanism-building inside a frame oz set.
- the sharpest single finding: oz's nov 26 rejection of the three mockups and his correction of the glitch-language brief (the "dot screen" is really an ascii overlay) are the moments where his own art became the spec's source of truth — the design stopped being tacitus's synthesis of terminal aesthetics and became a distillation of oz's work, by oz's verdict.

## method

same as the pilot: three separate attributions per item (idea / articulation / verdict), plus genesis (how it got to the point it was at), each with a confidence mark:

- **confirmed** — the record says so directly (quoted where it matters).
- **inferred** — the record points one way but doesn't state it outright; the inference is named.
- **unknown** — the surviving record doesn't say, and guessing would be fabrication.

genesis taxonomy: de novo, seed + development, collaborative, correction / overrule, delegated, adopted, builder chain, discovery + diagnosis, unknown.

evidence is cited as chat + date wherever possible. "main chat" means the main chat (370af9b8-de9e-4df9-aadd-4cf063e4336c). the nov 25–26 turns were not re-read turn-by-turn for this doc: the newest main-chat page is dec 4 and the nov 25 window is hundreds of turns back, past practical paging. the record used here is the daily memory logs (`~/memory/2026-11-25.md`, `~/memory/2026-11-26.md`), which were written from those turns and cite message ids and verbatim quotes, plus `~/MEMORY.md` and the files themselves. where an item rests only on a memory-log entry, that is stated.

one scope note: the brief is a delegate's instruction sheet, so a large share of its content is tacitus-originated mechanism (tokens, engine code, deploy steps) written inside a frame oz set. the idea tally counts those as tacitus items, and the assessment reads them that way — mechanism inside a delegated frame is not the same evidence as originating the direction, and the doc keeps them separate.

## 1. the design direction — nov 25 session

### 1.1 work the design out first, with visual mockups

- **idea: oz — confirmed.** `~/memory/2026-11-25.md`: "oz asked to work out the design first before building. four mockup avenues generated into `~/workspace/design-avenues/`."
- **articulation: tacitus** (the mockups themselves, generated nov 25 ~01:27 cst by file mtime).
- **genesis: de novo (oz)** — a fully-formed working directive: design before build, and show it visually.
- **verdict: adopted.** the mockups were built and the session proceeded from them.

### 1.2 the four avenues as the option set (A bbs/ansi terminal, B glitch broadcast, C technomancy grimoire, D recursive personal os)

- **idea: unknown.** the record says four avenue mockups were generated; it does not say who framed these four concepts. the media-generation jsons in `~/workspace/design-avenues/` are tool records, not prompts — they carry no attribution. plausibility (tacitus generated them) is not evidence.
- **genesis: unknown.**
- **articulation: tacitus — confirmed** (the files are tacitus's generated output).
- **verdict: adopted as the option set** — oz picked from them (1.3). one surviving note: tacitus had earlier recommended B-on-A, and oz's pick superseded that recommendation.

### 1.3 the blend pick — B as surface, D as structure, C as vibe/doctrine, A as citizen

- **idea: oz — confirmed.** `~/memory/2026-11-25.md`: "oz's pick (nov 25): B as the surface language + D as the structure + C as the vibe/doctrine. A bbs/terminal/ansi is a citizen of the language (terminal panels, ascii dividers, prompt lines), not the whole language."
- **articulation: tacitus** (the synthesis recorded in `~/MEMORY.md`).
- **genesis: correction / overrule.** tacitus's standing recommendation was B-on-A; oz replaced it with the B/D/C blend and demoted A to citizen. he didn't just select from the options — he overruled the assistant's recommended combination with his own.
- **verdict: adopted** — this is the direction phase 1 was built to, and the brief's tokens serve.

### 1.4 scope — the design language applies across the whole site; the 343 infinity engine keeps its own language

- **idea: oz — confirmed.** `~/memory/2026-11-25.md`: oz "said the design language applies across the entire site except the 343 infinity engine, which already has its own design language."
- **articulation: tacitus.**
- **genesis: de novo (oz)** — a fully-formed scope rule, stated once.
- **verdict: adopted** — and re-asserted by oz the next day (2.1) and honored in both rollouts (343 untouched both times).

### 1.5 the underlying theme and character — glitch / paradoxy / antinomy; brutalist bones + personal-os structure, glitch as primary language, esoteric / technomancy / retro-futuristic, bbs inspiration; visual absurdism, postmodern/minimalist lens, maximalist in structure

- **idea: oz — confirmed.** `~/MEMORY.md` carries this as oz's direction, headed "(oz, nov 25, 2026)": "brutalist bones + personal-os structure, but glitch is the primary language — esoteric / technomancy / retro-futuristic, bbs aesthetic inspiration. visual absurdism, postmodern/minimalist lens, maximalist in structure. underlying theme: glitch / paradoxy / antinomy."
- **articulation: tacitus** (the synthesis wording).
- **genesis: seed + development.** oz supplied the direction and the theme words; tacitus developed them into the recorded synthesis. the wording is tacitus's, the direction is oz's.
- **verdict: adopted** — and it is the frame the nov 26 reevaluation (section 2) was judged against: the mockups failed it.

### 1.6 volume — measured

- **idea: oz — confirmed.** `~/memory/2026-11-25.md`: "volume decision (oz, nov 25): measured — neither restrained nor full-bleed. occasional subtle flickering glitch / vhs / scanline effects throughout the page, low frequency so no epilepsy risk, not abundant, discoverable by someone spending meaningful time reading rather than scanning."
- **articulation: tacitus.**
- **genesis: de novo (oz)** — a fully-formed volume spec, including the reasoning (epilepsy risk) and the discoverability test (meaningful reading time, not scanning).
- **verdict: adopted** for phase 1 and the nov 25 rollout. **superseded nov 26** — the measured volume is exactly what oz faulted in the three nov 26 mockups ("their restraint/measured volume is the problem, not a detail to polish"). direction 04 keeps effects off body text but raises the background density far past measured.

### 1.7 dark-first; light as a faded-paper variant only via an explicit toggle

- **idea: unknown.** phase 1 was built dark-first and the brief states it ("dark is the unconditional default; the system preference never flips the page"), but the surviving record does not attribute the dark-first choice to a speaker. what the record does show is the failure mode: the first real-browser verification (nov 25, 01:41–01:43 cst) found the build loading light/cream "because the builder followed system preference," and tacitus fixed it so dark is the unconditional default with light only via the `◐ paper` toggle, persisted under `casuconsulto-theme` and applied before first paint.
- **genesis: unknown** for the choice itself. the fix is tacitus's, found by his own verification.
- **articulation: tacitus — confirmed** (brief text + phase 1 build).
- **verdict: adopted** — final verification nov 25 ~01:51 cst passed dark load on a light-system-preference browser, and dark-first survived into direction 04.

### 1.8 no google fonts; system stacks only

- **idea: oz — confirmed.** the rule exists because of oz's own repeated lived evidence: any space loading fonts.googleapis.com / fonts.gstatic.com opens and then immediately closes on his lenovo. recorded in `~/AGENTS.md` as oz's evidence ("he had seen several times") and in `~/MEMORY.md` as part of the nov 25 direction ("no google fonts links; all system stacks"). per the alignment record, his repeated lived evidence wins over theory.
- **articulation: tacitus** (the rule as written in the brief and the `font-family` stacks).
- **genesis: discovery + diagnosis.** oz found the bug by using the thing (repeatedly, on his machine); tacitus derived the rule from it. the rule is tacitus's formalization; the evidence that justifies it is entirely oz's.
- **verdict: adopted** — and enforced in both rollouts (zero font refs, curl-verified). the nov 26 direction 04 mockup itself loaded google fonts, and tacitus told oz to open it on his phone instead — the rule held even against tacitus's own mockup.

### 1.9 the token values themselves (`--bg:#060806`, `--green:#41ff70`, `--pink:#ff2e88`, `--cyan:#29e6ff`, etc.)

- **idea: tacitus — inferred.** the hex values were set in tacitus's phase 1 hub build and carried verbatim into the brief; no record shows oz picking a hex value. the inference is that the values are builder choices, not oz's — oz approved the built result, not the numbers.
- **articulation: tacitus — confirmed** (brief text).
- **genesis: de novo (tacitus) — inferred.** chosen in the build, adopted wholesale when oz approved phase 1.
- **verdict: adopted** for the nov 25 rollout. **superseded nov 26:** direction 04's palette is `#050505` / `#00ff66` / `#ff00c8` / `#00e5d0`, drawn from oz's art by the glitch-language brief (2.5), which explicitly corrects the nov 25 palette as "missing two-thirds of his actual color system."

### 1.10 the measured glitch engine (one ~480ms effect on one chrome element every 18–40s, never on body text, never hovered/focused/hidden, off under prefers-reduced-motion)

- **idea: tacitus — inferred.** the volume ("measured") is oz's (1.6); the mechanism — the 18–40s interval, the 480ms duration, the fx-rgb / fx-jitter / fx-band pool, the guards — is tacitus's phase 1 build. no record shows oz specifying a timing or an effect list.
- **articulation: tacitus — confirmed** (brief text, copy-the-code instruction).
- **genesis: seed + development.** oz's "measured" seed, developed by tacitus into the engine.
- **verdict: adopted** for the nov 25 rollout. **superseded nov 26:** direction 04 replaced it with the living glyph background (twinkle tiers, scan sweeps, vhs flash — see 2.8). the brief's engine is not what is live now.

### 1.11 paradox devices (recursion window, mirrored thesis/antithesis, card flip)

- **idea: tacitus — inferred.** the devices were part of tacitus's visual proposal (the hub-paradox-devices close-up mockup: "recursion window, mirrored thesis/antithesis, card flip status-vs-origin") and were built into phase 1 by tacitus. no record shows oz proposing a paradox device.
- **articulation: tacitus — confirmed.**
- **genesis: de novo (tacitus) — inferred.**
- **verdict: adopted** for the hub (phase 1). the brief's own rule — "paradox devices only where they fit naturally into a property. do not force them. most properties get none." — is tacitus's restraint on his own device, and it held: the rollout applied them to the hub, not across properties.

### 1.12 terminal citizenry chrome — cards as windows (title bar, status light), toolbar as taskbar, footer as log line, ascii dividers, `oz@casuconsulto:~$` prompt line

- **idea: tacitus — inferred.** A-as-citizen is oz's pick (1.3); the specific chrome — what a "citizen" looks like on the page — is tacitus's phase 1 build. the record attributes the citizen framing to oz and the chrome to the build.
- **articulation: tacitus — confirmed.**
- **genesis: seed + development.** oz's citizen seed, developed by tacitus into the chrome set.
- **verdict: adopted** (phase 1 verified live nov 25 ~01:51 cst, including the prompt line and dividers).

### 1.13 the theme toggle button ("◐ paper", aria label "theme: dark is the default")

- **idea: tacitus — inferred.** a build detail from the phase 1 fix round (nov 25, 01:46–01:48 cst): the toggle id `themeToggle`, the `casuconsulto-theme` key, the before-first-paint script. no record shows oz specifying a toggle.
- **articulation: tacitus — confirmed** (brief text).
- **genesis: de novo (tacitus) — inferred.**
- **verdict: adopted** — and it survived into direction 04 (the living-background toggle joined it; the paper toggle stayed).

### 1.14 the scanline field (static, very quiet, on every page)

- **idea: tacitus — inferred.** a build detail of phase 1, carried into the brief as a copy-the-rule instruction. no record shows oz asking for scanlines specifically; "vhs / scanline effects" appear in oz's volume spec (1.6) as an example of the effect class, not as this rule.
- **articulation: tacitus — confirmed.**
- **genesis: de novo (tacitus) — inferred.**
- **verdict: adopted.**

### 1.15 the reskin-only rule — no content, copy, links, data, or behavior changes

- **idea: tacitus — inferred.** the brief states it ("this is a reskin, not a rebuild") and the nov 25 rollout log records it as the rollout's character. oz's directive (1.19) was "make the theme the theme across the whole site" — a theme rollout implies reskin-only, but the rule as a stated constraint is tacitus's brief wording.
- **articulation: tacitus — confirmed.**
- **genesis: de novo (tacitus) — inferred.**
- **verdict: adopted** — the nov 25 rollout verified byte-identical content/data per property, and the nov 26 rollout carried the same rule ("design language only").

### 1.16 queue-viewer special rule — reskin only, no structure/layout/dom/api changes

- **idea: tacitus — inferred.** the brief's special rule, applying the faithful-port rule to the queue viewer. the parent rule — faithful recreation, no port shortcuts — is oz's (nov 23 and nov 25, per `~/AGENTS.md`), but the queue-viewer application in this brief is tacitus's.
- **articulation: tacitus — confirmed.**
- **genesis: de novo (tacitus) — inferred.**
- **verdict: adopted** — the nov 25 rollout log records the queue viewer reskinned with status colors re-based and nothing else changed.

### 1.17 the deploy procedure (clean temp dir named exactly the project, copy the project's file set + `.vercel/`, real vercel cli `--prod --scope ozmos`, curl-verify 200 + tokens + zero font refs)

- **idea: tacitus — inferred.** established tacitus practice by nov 25 (the hub deploy pattern), written into the brief as procedure. no record shows oz specifying deploy mechanics.
- **articulation: tacitus — confirmed.**
- **genesis: de novo (tacitus) — inferred.**
- **verdict: adopted** — the procedure was followed in both rollouts; the nov 26 rollout report cites the same checks (200 + direction markers + byte-match).

### 1.18 the missing-linkage procedure (link lyrics-database; create suno-explorer and gigglebitch source dirs from artifacts, link, never copy `.harness/`; stop and report stuck if link fails)

- **idea: tacitus — confirmed.** tacitus found the three missing linkages while preparing the rollout; the brief's procedure (including the stop rule) is his. the nov 25 rollout log confirms the work happened as written (all three linked, `.env.local` oidc tokens excluded from deploy copies).
- **articulation: tacitus — confirmed** (brief text).
- **genesis: discovery + diagnosis.** found by tacitus in the course of the work; the fix (link, don't create new projects) is his.
- **verdict: adopted** — the links were made and the deploys went through them.

### 1.19 the phase 2 rollout directive itself (nov 25, 09:25 cst)

- **idea: oz — confirmed.** oz's words, main chat nov 25: "don't forget to, you know, make the theme the theme across the whole site and not just the hub."
- **articulation: tacitus** (the brief that carried it out).
- **genesis: de novo (oz)** — a fully-formed directive, stated once, acted on within minutes (brief written 09:27 cst).
- **verdict: adopted and executed** — run via a coordinator subagent; all 11 properties reskinned, deployed, and curl-verified by 09:42 cst; browser-verified live the same morning.

### 1.20 the brief as a document

- **idea: tacitus — confirmed.** the brief is tacitus's instrument for delegating the rollout: tokens, chrome rules, engine code, deploy procedure, per-property notes, report-back format. file mtime nov 25 09:27 cst (15:27 utc), two minutes after oz's directive.
- **articulation: tacitus — confirmed.**
- **genesis: delegated.** oz's directive (1.19) → tacitus's brief → coordinator's execution. the brief is the delegation artifact itself.
- **verdict: adopted** — the coordinator executed from it, and the rollout report follows its report-back format.

## 2. the nov 26 supersession — direction 04

the brief's design language lived for about a day. everything in this section happened in the main chat on nov 26, and it matters for the evaluation because it is where oz's specifying is most visible in this spec: rejection, reference correction, and approval, all in his own words, all against tacitus's work.

### 2.1 reevaluation scope — the whole site, not just the living wiki explorer

- **idea: oz — confirmed.** `~/memory/2026-11-26.md`: "oz clarified: when he said reevaluate the design, he meant the whole site (casuconsulto.click), not just the living wiki explorer — the wiki needs it too, but the reevaluation is site-wide."
- **articulation: tacitus.**
- **genesis: de novo (oz)** — a scope clarification, stated once.
- **verdict: adopted** — the reevaluation proceeded site-wide.

### 2.2 three whole-site mockups (343-drift, terminal-native, broadcast-interference)

- **idea: tacitus — confirmed.** tacitus built all three (hub homepage + one wiki-explorer property view each, same tokens, live site untouched) after oz picked "mock up all three" from tacitus's offered options.
- **articulation: tacitus.**
- **genesis: delegated.** oz chose the approach (mock up all three rather than one); tacitus framed and built the three directions.
- **verdict: rejected by oz** (2.3).

### 2.3 the rejection — "none of them have any glitch vibe"

- **idea: oz — confirmed.** oz's verdict, main chat nov 26, sent in upside-down text: "ɯǝɥʇ oʇ ǝqıʌ ɥɔʇılƃ ʎuɐ ǝʌɐɥ ǝsǝɥʇ ɟo ǝuou" ("none of these have any glitch vibe"). `~/memory/2026-11-26.md`: "the mockups missed on the core ask; their restraint/measured volume is the problem, not a detail to polish."
- **articulation: tacitus** (the log entry).
- **genesis: correction / overrule.** oz overruled tacitus's three directions at once — and, by implication, the measured volume (1.6) they were built to.
- **verdict: adopted as the verdict** — no rework of the three was attempted; the work pivoted to the glitch-language brief instead.

### 2.4 reference guidance — instagram as reference, then the drive correction

two statements, one item each:

- **2.4a instagram informs, not plasters — idea: oz — confirmed.** oz's words, main chat nov 26: "instagram glitch work can give you a reference point but i'm not trying to just have you plaster it all over the place. more like let it inform the visual aesthetic." **genesis: de novo (oz).**
- **2.4b the whole collection is in drive — idea: oz — confirmed.** oz's correction, main chat nov 26: "you don't need to go through my instagram. my entire glitch art collection is in my google drive lmao." **genesis: correction / overrule** — oz correcting tacitus's in-progress instagram study (11 posts from @ozmos.343 already viewed) and redirecting the source.

- **articulation: tacitus** (both recorded in the log). **verdict: adopted** — the instagram study was completed before the correction landed, then the drive archive (ozmos.343-glitchart-archive.zip, 271 images, 290 posts, 2016 to now) became the real reference.

### 2.5 the glitch-language brief (`~/workspace/site-design/glitch-language-brief.md`)

- **idea: tacitus — confirmed.** the study and the brief are tacitus's work: 11 instagram posts viewed directly, the drive archive checked, the plates sampled (14 plates, 02–34), findings distilled (neon trio co-equal on true black; ascii overlay as base layer; pixel sorting; faces dissolving into noise; density 80–100% graded; the plates as a second, lighter register). **source: oz's own art** — the brief distills oz's work; it does not invent the language.
- **articulation: tacitus — confirmed.**
- **genesis: adopted.** the language was taken from oz's archive, not originated in the session. (adopted here means sourced from outside the conversation — in this case from oz's own prior work, not a third party.)
- **verdict: adopted by oz** — oz reviewed it and said it "looks pretty good" (main chat nov 26, ~16:0x cst; quote in `~/memory/2026-11-26.md`: "yeah, the glitch language understanding looks pretty good i think uh").

### 2.6 the ascii-overlay correction — the "dot screen" is really an ascii overlay

- **idea: oz — confirmed.** `~/memory/2026-11-26.md`: "oz clarified: what looks like a dot screen in his art is usually an ascii overlay computed on the colors of the image beneath it (glitché ascii filter), faded with a photoshop-style layer blend — overlay or one of the light ones. the primary aesthetic motif is ascii character collage. a dot / pixel-grid / pixel-field filter does exist and he uses it, but it is secondary; the dot appearance is often just the glyphs collapsing at small scale."
- **articulation: tacitus** (the brief was edited in five places to record it).
- **genesis: correction / overrule.** oz correcting tacitus's brief framing (technique 1 had the dot screen as the constant). this is the single most consequential correction in this spec: it changed the base texture of direction 04 from dots to glyphs.
- **verdict: adopted** — the brief was corrected, and the direction 04 mockup's dot grid was swapped for a real glyph overlay per oz's "ya" (2.8).

### 2.7 direction 04 — oz picked "one new direction first"; tacitus built it

- **2.7a the pick — idea: oz — confirmed.** oz tapped "one new direction first" on the options widget, over revising all three mockups from the brief (`~/memory/2026-11-26.md`, nov 26 ~16:1x cst).
- **2.7b the build — idea: tacitus — confirmed.** slug `site-design-new-direction`, "direction 04": one direction folding all three earlier mockups, built from the glitch-language brief — full-frame halftone/ascii dot screen at low opacity over true black #050505, neon trio #00ff66 / #ff00c8 / #00e5d0 co-equal, headings as glitched objects, single-color rooms, faded-pole reader surface, plates in their second register.
- **articulation: tacitus.**
- **genesis: delegated** (one entry for pick + build). oz chose the approach; tacitus built the mockup from the brief.
- **verdict: adopted** — oz approved it ("its good do eet") and ordered the rollout (2.9). caveat recorded at the time: the hero portrait was ai-generated in the brief's style, captioned with its 0xdeadc0ffee lineage — not one of oz's pieces — and the mockup loaded google fonts, so oz was told to open it on his phone.

### 2.8 the living background — oz's "still super plain" spec, twinkle tiers, readability pass

- **2.8a the living-background spec — idea: oz — confirmed.** oz's words, main chat nov 26: "i feel like the background is still super plain like i don't want you to necessarily plaster a bunch of glitchy wallpapers but something more than just a single solid color like i was thinking a sort of what the original idea i like subtle glitch motifs throughout in the background you could have scan lines and vhs glitches and little pockets of things briefly and suddenly animating so it's like a pulsing living background maybe have it responsive to user input or something i don't know." **genesis: de novo (oz)** — a fully-formed spec with examples, a constraint (not wallpaper), and an open question (responsive to input?).
- **2.8b the readability pass — idea: oz — confirmed.** oz's feedback that reading text over the glyph field was possible but distracting; tacitus built the pass (panes less transparent, glyph field locally muted behind text, ~1/5 fill probability and ~1/3 alpha in content zones, re-tracked on scroll). oz confirmed it is calm enough: "yes" plus a 👍 reaction. **genesis: correction / overrule** — oz correcting the built result against use.
- the glyph twinkle tiers between them (constant ambient twinkling, scan sweep every ~7–14s, matrix-style column every ~9–20s, vhs flash every ~55–105s) were built "per oz's follow-up spec" (`~/memory/2026-11-26.md`); the tier timings are tacitus's build detail inside oz's spec. oz's verdict on the living background at that stage: "pretty good."
- **articulation: tacitus. verdict: adopted.**

### 2.9 direction 04 approval and rollout order — "its good do eet", "all properties at once", "fire ze missiles!"

- **idea: oz — confirmed.** `~/memory/2026-11-26.md`: "oz approved the mockup ('its good do eet') and, asked hub-first vs all-at-once, picked 'all properties at once', then 'fire ze missiles!'"
- **articulation: tacitus.**
- **genesis: de novo (oz)** — three directives in sequence: approval, scope, go.
- **verdict: adopted and executed** — rollout delegated to a coordinator with hard rules (2.10); 12 of 13 properties deployed and http-verified by 2026-11-27t01:35z; all 13 browser-verified live nov 26, 19:35–19:37 cst.

### 2.10 the direction 04 rollout hard rules

- **idea: tacitus — inferred.** the rules as formulated for the coordinator: design language only (no feature/copy/data/count changes; hub wiki count 2,099 vs 2,033 explicitly not fixed — separate open item), 343 keeps its own language, no google fonts risk taken blindly, deploys via the real vercel cli from clean temp dirs. the 343 rule restates oz's scope decision (1.4); the rest is tacitus's formulation of the rollout constraints.
- **articulation: tacitus — confirmed.**
- **genesis: delegated.** oz's go-ahead (2.9) + constraints → tacitus's rules → coordinator's execution.
- **verdict: adopted** — the rollout followed them (343 deliberately untouched; wiki count left alone; zero font refs).

## 3. build verification fixes — nov 25 rollout (not spec decisions, recorded for completeness)

two fixes found by tacitus's own browser verification during the nov 25 phase 2 rollout. they are build corrections, not design decisions, and are counted as items only so the tally doesn't hide them.

### 3.1 the display-font stack failure

- first browser verification (nov 25, 09:32–09:35 cst) found large display headings on 7 sites rendering as generic proportional bold sans, not the condensed display face. root cause: the shared `--font-display` token named faces absent on linux. tacitus hardened the stack (added helveticaneue-condensedbold, dejavu sans condensed, noto sans condensed — noto verified present via fc-list), redeployed, and re-verified condensed on all 7 sites (09:40–09:42 cst).
- **idea: tacitus — confirmed. genesis: discovery + diagnosis** (found by verification, cause found by reading the stack). **verdict: adopted.**

### 3.2 the journal green-on-green label regression

- the same verification found the journal's "scan transcription" label as a solid green bar with invisible text — a reskin regression: a compat `:root` alias `--accent-ink:var(--green)` overrode the theme's on-accent ink. tacitus removed the alias, switched the two standalone text uses to `var(--green)`, redeployed; the essays reader had the identical alias (invisible `::selection` text) and was fixed the same way. the hub itself still carried the old display stack and got the hardened token too.
- **idea: tacitus — confirmed. genesis: discovery + diagnosis. verdict: adopted.**

## 4. tallies

### 4a. idea column (35 items)

| origin | count | items |
|---|---|---|
| oz | 16 | design-first directive (1.1), blend pick (1.3), scope whole-site-except-343 (1.4), theme/character synthesis (1.5), volume measured (1.6), no-google-fonts rule (1.8), phase 2 rollout directive (1.19), reevaluation scope (2.1), mockup rejection (2.3), instagram guidance (2.4a), drive correction (2.4b), ascii-overlay correction (2.6), "one new direction first" pick (2.7a), living-background spec (2.8a), readability feedback (2.8b), direction 04 approval + rollout order (2.9) |
| tacitus | 17 | token values (1.9), glitch engine mechanism (1.10), paradox devices (1.11), terminal chrome specifics (1.12), theme toggle (1.13), scanline field (1.14), reskin-only rule (1.15), queue-viewer special rule (1.16), deploy procedure (1.17), missing-linkage procedure (1.18), the brief itself (1.20), three mockup directions (2.2), glitch-language brief distillation (2.5), direction 04 build (2.7b), rollout hard rules (2.10), font-stack fix (3.1), journal label fix (3.2) |
| unknown | 2 | four avenues as option set (1.2), dark-first choice (1.7) |
| external | 0 | no third-party source is a decision origin here. oz's own glitch art is the source for 2.5, but it is oz's work, not an external origin — it sits behind a tacitus idea item, noted in 2.5. |

notes on the count: the near-even split (16 / 17) is the shape of a brief, not of a brainstorm — oz's 16 are almost all directives, picks, and corrections; tacitus's 17 are almost all mechanism built inside a frame oz set. the two unknowns are both framing choices from the nov 25 session where the surviving record (daily memory logs, not turn-by-turn chat) doesn't name a speaker. unlike the daw pilot, there is no compacted-session hole at the center of this spec: the nov 25–26 design work is documented in the daily logs with verbatim quotes, so the unknown column is small — but it is small because the logs are good, not because every turn was re-read (see method).

### 4b. genesis column (33 entries)

entries, not items — 2.7's pick + build count as one entry here, and section 3's two fixes as one entry. the entry count is what the genesis tally measures; the item count (35) is what the idea tally measures.

| genesis | count | entries |
|---|---|---|
| de novo (oz) | 8 | design-first (1.1), scope (1.4), volume measured (1.6), rollout directive (1.19), reevaluation scope (2.1), instagram guidance (2.4a), living-background spec (2.8a), direction 04 approval + order (2.9) |
| de novo (tacitus) | 7 | token values (1.9), paradox devices (1.11), theme toggle (1.13), scanline field (1.14), reskin-only rule (1.15), queue-viewer rule (1.16), deploy procedure (1.17) |
| seed + development | 3 | theme synthesis (1.5), glitch engine (1.10), terminal chrome (1.12) |
| delegated | 4 | the brief itself (1.20), three mockups (2.2), direction 04 pick + build (2.7), rollout hard rules (2.10) |
| correction / overrule | 5 | blend pick over B-on-A (1.3), mockup rejection (2.3), drive correction (2.4b), ascii-overlay correction (2.6), readability pass (2.8b) |
| adopted | 1 | glitch-language brief from oz's archive (2.5) |
| builder chain | 0 | no builder layer in this spec — the coordinator executed the brief; the mockups were built by tacitus directly |
| discovery + diagnosis | 3 | no-fonts rule from oz's lenovo bug (1.8), missing-linkage procedure (1.18), verification fixes (3.1 + 3.2) |
| unknown | 2 | four avenues framing (1.2), dark-first choice (1.7) |

what the genesis tally adds to the idea tally: oz's 16 idea-items break down into 8 de novo directives, 5 corrections/overrules, and 3 seeds he handed off for development (the seed + development entries), plus his verdict authority over the delegated builds. the pattern: oz specifies here mostly by *directive* and by *correction*, barely at all by delegation of open questions (contrast the daw spec, where delegation was a major mode). tacitus's 17 break down into 7 de novo mechanism choices, 3 seed-developments, 4 delegations he ran, and 3 discoveries — mechanism-building inside oz's frame is his dominant mode in this spec.

## 5. what the record shows about oz's specifying (preliminary)

this is preliminary — one spec, not the full set. what the surviving record actually shows:

**where oz specifies clearly, in his own words:** the blend pick (B surface / D structure / C vibe / A citizen), the whole-site scope with the 343 exception, the measured volume with its reasoning, the rollout directive, the living-background spec, the approval-plus-go sequence. these are short, plain, decisive, and in every case the work followed them. he also specifies by *refusal* — "none of them have any glitch vibe," "don't plaster it all over the place" — which rules a design space closed as firmly as opening one.

**where oz specifies by correction against his own work:** the two nov 26 corrections are the strongest evidence in this spec. the drive correction ("my entire glitch art collection is in my google drive lmao") redirected the source of truth mid-study, and the ascii-overlay correction rewrote the brief's central technique claim from his own knowledge of how his pieces are made (glitché ascii filter, overlay blend). in both cases he corrected tacitus against a source only he holds — his archive and his process. that is specifying by evaluation where the evaluation standard is his own body of work.

**where the record is thinnest:** the nov 25 session's framing — who conceived the four avenues, who chose dark-first — is unattributed, and the token hex values are tacitus's builder choices adopted wholesale when oz approved the built result. oz approved a *rendered page*, not a token list; the tally counts that honestly as tacitus mechanism, not oz specifying.

**the supersession is the finding:** the nov 25 design was approved, rolled out, and browser-verified — and then reevaluated and substantially replaced the next day, by oz's verdict, because it didn't have the glitch vibe his own work has. a spec that gets built, verified, and then overruled by its own author within 24 hours is not a failure of specifying; it is specifying working as iteration. the evaluation should count the nov 26 rejection as evidence of oz's capacity to judge a built result against his own aesthetic, not as a mark against the nov 25 picks.

**the unconfirmed item:** there is no direct equivalent of the daw spec's unconfirmed tacitus proposal here — but there is a near one: the direction 04 mockup's google-fonts load, which tacitus flagged to oz rather than fixing, telling him to open it on his phone. oz never answered whether to strip the fonts for lenovo safety; the live direction 04 rollout shipped with zero font refs anyway, so the question dissolved rather than being decided.

## 6. sources

- spec (rollout brief): `~/workspace/design-avenues/phase2-brief.md` (mtime nov 25, 2026 09:27 cst)
- avenue + blend mockups: `~/workspace/design-avenues/` (avenue webps, mtime nov 25 ~01:27 cst; blend webps ~01:32 cst)
- glitch-language brief: `~/workspace/site-design/glitch-language-brief.md` (nov 26; instagram section + drive/plates section + archive section)
- `~/MEMORY.md` (hub design direction entry, oz nov 25; phase 2 rollout entries nov 25–26)
- `~/memory/2026-11-25.md` (design avenues + phase 1 sections; phase 2 rollout 09:25–09:42 cst section, with verbatim oz quotes and message-id citations in the extracted claims)
- `~/memory/2026-11-26.md` (reevaluation, mockup rejection, glitch-language brief approval, direction 04 build, living-background iterations, direction 04 rollout + browser verification 19:35–19:37 cst)
- `~/AGENTS.md` (google fonts lenovo bug; faithful-recreation rule, oz nov 23/25)
- main chat (370af9b8-de9e-4df9-aadd-4cf063e4336c): newest page read dec 4 to confirm the nov 25–26 window is not practically pageable; turn-by-turn re-read not done — the daily logs above are the surviving record for those turns
- avenue media-generation jsons checked: tool records only, no prompt/attribution content (avenue framing stays unknown, 1.2)

## 7. open items for oz

1. is this format right for a file that turns out to be a rollout brief, not a design spec — with the design decisions traced to the session and the brief treated as the delegation artifact? and does the "not a spec" finding change how this file should be counted in the master doc?
2. the two unknowns (1.2, 1.7): do you remember who framed the four avenues, and who first said dark-first? anything you remember changes the tally.
3. the nov 26 question that dissolved: the direction 04 mockup loaded google fonts and you were told to open it on your phone — do you want the mockup stripped for lenovo safety, or leave it (live site already ships zero font refs)?
4. the wiki count mismatch the rollout deliberately left alone (hub card 2,099 vs explorer 2,033) is still open — separate item, noted here because both rollouts carried it as "not fixed."

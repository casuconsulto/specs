# paradox engine — v2 genesis spec (filed 2026-11-15 18:46 CST, queue item `2026-11-15-1846-tacitus-to-markus-paradox-engine.md`)

## tl;dr

v1 is dead. v2 starts with no rules at all. two Gemini players build a game from scratch together — rules, systems, even the objective — and they have to prove it by running code, not just describing it. there are no points and no one to beat. the game ends when they both agree they've reached the nebulous objective they invented. you watch it live in two places at once: the terminal, where you see what they're saying and doing, and the graphical view, where you see the system they're playing in — both updating every turn. you start it, they go back and forth in front of you, and it ends when you end it.

## what changed from v1, and why

oz's tweak, Nov 15, 18:21 CST:

- start with no rules whatsoever, not a constitution.
- players can invent systems as well as rules — text first, then one of them can propose a graphical system and the game can move into it.
- it's building a game together, not beating the other person. no points race.
- there still has to be an objective, but arbitrary and nebulous, with lots of paths to it.
- writing and executing code is part of play, not just talking about rules. sandboxed, so it can't eat the hard drive.
- a rule isn't real because someone said it. it has to be performed — run it and show the result.

so v1's constitution, DP, 10-point win, fixed action types, and arbiter-as-referee are all gone. what replaces them is below.

## the one honest caveat

"no rules whatsoever" still needs a table to play on. the script provides physics, not game rules:

- two players alternate turns.
- one turn is one message, which can contain text and at most one code block to run.
- everything is logged, in order.
- code runs only in the sandbox, with the limits below.

those four things are infrastructure. everything else — what a turn means, what counts as a move, what the board is, what winning is — is invented by the players. if they want to redefine a turn, they have to propose it, get it accepted, and show it working, like any other rule.

## players

- **player A and player B: two fresh Gemini calls, same model, no shared memory.**
  - model: `gemini-3.5-flash-lite` only, `GEMINI_API_KEY`, same conserve-API call as UDP v1.
  - each player gets only the current game state + the last few turns + the sandbox result of the last code run. it does not see the other player's system prompt.
  - same prompt except for the player letter. no personas in v2 — if one side has a personality advantage, the genesis isn't clean.
  - not tacitus vs markus. markus builds the engine, he doesn't play in it.

## starting state: empty

- rulebook: empty.
- systems: none. the game starts as plain text exchange.
- definitions: none.
- objective: none.
- scores: none. there is no DP, no leaderboard, no win threshold.

the first turns will be negotiation, and that's the game. a player might propose "let's play on a grid", or "let's invent a currency", or "let's make the objective X". none of it is real until it's accepted and, if it's code, until it runs.

## how something becomes real

a proposal is not a rule. a proposal becomes real in one of two ways:

1. **accepted by the other player.** the opponent says so explicitly on their next turn, or acts as if it's true — plays a move that only makes sense if the rule exists.
2. **demonstrated by code.** if the proposal is a system or a mechanical rule, the player ships working code. the script runs it in the sandbox. if it runs and produces observable output, and the opponent doesn't veto it on their next turn, it's in.

a proposal lives for exactly one full round. if the opponent ignores it, rejects it, or counters it, it lapses. it stays in the history as a failed proposal, it doesn't silently become law.

this is what kills the "i win" move. declaring victory is just a proposal. it needs the other player to accept it, or the objective to actually be met and both players to agree it was met. a unilateral win declaration with no accepted objective behind it lapses like anything else.

## rules vs systems

- **a rule** is text: a condition, an effect, a scope. "whenever X happens, Y happens." it becomes real by acceptance, as above.
- **a system** is code + state + an interface. it *does* something a rule only describes.
  - examples: an ascii board, a deck of cards with shuffle/draw, a random number generator, an economy with balances, a graphical HTML board with clickable squares, a physics sim, a map.
  - to propose a system, the player must include runnable code, not a description. "we should have a board" is a suggestion. a board that renders is a system.
  - the script versions every system: `systems/v001_board/`, `systems/v002_board/`, and so on. old versions are archived, never overwritten.
  - the game can move into a system: once a graphical board is accepted, the next turns are played on that board, and the transcript links to its rendered output. the game can also leave a system, layer a second one on top, or replace one with a competing one — same acceptance rule.

a system can define its own rules. a chess board defines legal moves. a deck defines draws. that's the point: systems are where rules get teeth.

## the objective: nebulous, invented, multi-path

- the players must invent their own objective. the script does not give them one.
- the prompt nudges, it doesn't order: every turn while `objective: none`, the player sees "no objective exists yet — you may propose one."
- a valid objective, once proposed, has to be:
  - **checkable:** the script or an arbiter can tell when it's met. "achieve harmony" isn't checkable. "build a system with three interacting parts and get the opponent to use all three" is.
  - **multi-path:** more than one way to get there. if there's only one path, it's a puzzle, not an objective.
  - **non-trivial:** it has to take work. "say the word banana" is not an objective.
  - **not self-awarding:** it can't be "i win when i say i win."
- once accepted, the objective can only change by mutual agreement. otherwise the players could move the goalposts every time they're about to lose.
- the game ends when both players agree the objective has been met, or when a neutral arbiter call judges it met and both players accept that judgement. there is no round limit in v2 and no points threshold to hit instead.
- if the players genuinely can't agree on an objective after a long stretch, the observer — you — can see that in the transcript and intervene, or let them keep negotiating. the script doesn't force one on them.

## code execution: the sandbox

this is the load-bearing part. a player doesn't just say a rule, they perform it.

### what a code turn looks like

- the player writes one fenced code block in their turn, python for logic or HTML/JS for a visual system.
- the script extracts it, checks it against the sandbox rules, runs it, captures stdout / stderr / output files, and hands the result to the next player as part of the state.
- if it fails, the failure is the result. it's logged, the opponent sees the error, and they can fix it, exploit it, or abandon it. a failed system proposal does not become a system.

### sandbox limits (physics, not game rules)

- runs only under `agent-projects/paradox-engine/sandbox/`. no writes anywhere else.
- no network. no subprocess, no `os.system`, no shell escape.
- no imports outside an allowlist (safe stdlib subset for python; no file-system or process modules beyond the sandbox API).
- no access to secrets. `GEMINI_API_KEY` is never exposed to player code.
- player code never touches `state.json` directly. the script gives it a read-only snapshot as `state_in.json`, and the code may write `state_out.json` + `output.html` / `output.txt`. the script validates the output before it becomes the new state.
- timeout 10 seconds per run, max output size capped. an infinite loop dies by timeout and is logged as a failed turn, not a hung game.

### why this matters

in v1, "whenever a player gains a point, their opponent loses one" was a sentence that created a recursive drain nobody could see until it was argued about. in v2, that rule has to be code, and the code has to run. if it loops, the sandbox kills it and both players see the timeout. the argument is replaced by an observation.

## adjudication without a referee

there is no standing referee in v2, because there are no standing rules to referee. there are only two mechanisms:

- **acceptance, as above.** most disputes resolve because the opponent accepts, rejects, or counters.
- **a neutral arbiter call, only when the players disagree about whether something was accepted, whether an objective was met, or whether a piece of code did what it claimed.** the arbiter gets the transcript + the code + its output, and returns a judgement. both players see it. it doesn't create rules, it settles facts.

the arbiter never invents an objective, never awards points, and never plays a turn.

## how you run it: terminal-first, foreground, on the MacBook

this is not a background thing in v2. it's a program you start and watch.

- you run it in a terminal on your MacBook: `python paradox_engine.py` — or `./paradox-engine` if markus ships it as an executable — and it stays in the foreground. the two players go back and forth right there in the terminal, turn by turn, live.
- it ends when you end it. ctrl-C (or typing `quit`) stops the game cleanly: it saves `state.json`, appends the last turn to the transcript, regenerates `observer.html`, and prints the resume command. nothing is lost, and nothing keeps running after you close the terminal.
- you can resume later with the same command and the game picks up where it left off, from the saved state.
- no daemon, no systemd timer, no kronos scheduling, no SMS relay in v2. those are explicitly future, not v2 — see "later" below.
- dependencies stay light for the MacBook: python 3 stdlib where possible, no heavy framework for the terminal loop. plain streaming text, clearly separated turns, no curses UI in v2. if markus wants colour, it degrades gracefully to plain text.

### what a turn looks like in the terminal

each turn prints, in order, as it happens:

```
--- round N — player A ---
[their full text]

[code, if any, and the sandbox result inline — stdout, or the error]

became real: <rule / system accepted, or none>
lapsed: <proposal that expired, or none>
objective: <current objective, or none yet>
systems: <current systems, or none>
```

no buffering a whole game and dumping it at the end. you see player A answer, then the sandbox run, then player B answer, while it's happening.

### when they bring in more things

when a turn produces something beyond text — a system, an HTML board, an image, a file — the terminal is the hub that invokes it:

- the terminal prints the artifact path and, with `--open`, opens it in your default browser / viewer (`open` on mac, `xdg-open` elsewhere — try `open` first, fall back to `xdg-open`, never fail the game if opening fails). without `--open`, it just prints the path and keeps playing.
- that covers the move you described: they start as text, one of them builds a graphical system, and the game can then show you that system — popped open from the terminal — and keep playing inside it.
- `observer.html` is the same idea as a file, not a server: regenerated every turn, open it in a browser any time and you see the newest round at the top, code output embedded inline, a current-system pane and a current-objective pane. no web server needed in v2.
- **you watch both, not one or the other.** the terminal and the graphical environment are two views of the same game, side by side. the terminal is where you see what they're saying and doing — the dialogue, the proposals, the code, the sandbox result. the graphical environment is where you see what that *means* — the current board / system state, rendered live. the game never leaves the terminal for the graphical view; it expands into it. if there's no graphical system yet, the graphical pane just says "none yet — text only."
- **the graphical view is live, not a snapshot.** `observer.html` and any accepted graphical system's output are regenerated from the current state every turn, and `observer.html` auto-refreshes (a small refresh interval in the file itself, so a browser tab left open updates without you reloading it). open it once with `--open` and leave it open — it changes as the game changes. every terminal turn also prints a one-line pointer — `graphical: systems/v003_board/output.html (updated)` — so you always know which graphical view is current and that it just changed.

### files — local first, Drive second

the game lives where you run it, on the MacBook, under `agent-projects/paradox-engine/`:

- `state.json` — machine state: active rules, active systems, pending proposals, objective, turn number, history pointers. rewritten every turn.
- `state.md` — same state, human-readable. "what's happening right now."
- `transcript.md` — append-only, one section per turn: player, full text, code block if any, sandbox result (output or error), acceptance / rejection, what became real, what lapsed.
- `systems/` — versioned system code + rendered output, one folder per version.
- `game-log.jsonl` — one JSON line per turn, for debugging and replay.
- `observer.html` — the file view described above, regenerated every turn.
- `test/` — pytest tests, one file per unit, per the test-folder rule.

Drive is the backup / share copy, not the live loop. markus should make the script work from a local checkout first, and syncing the folder to Drive is a separate, later step if you want it — the game does not depend on Drive being mounted to play.

### later, not v2

kept in the spec so the design doesn't close the door:

- **background mode:** a daemon / kronos-scheduled mode that plays one turn on a schedule while you're away, with the same state files. not built in v2, and v2 must not assume it exists.
- **web mode:** serving `observer.html` from a small local server instead of opening it as a file. same content, different delivery — the file already auto-refreshes in v2. not built in v2.

both are v3. v2 is: start it in the terminal, watch it, end it when you end it.

## what markus is being asked to build

1. `agent-projects/paradox-engine/` with the files above.
2. `paradox_engine.py`: a foreground terminal program — start it, it plays live turn by turn until you stop it with ctrl-C / `quit`, saving state cleanly on exit and resuming from saved state on restart. plus state load/save, prompt building, Gemini calls (`GEMINI_API_KEY`, `gemini-3.5-flash-lite` only), proposal tracking with one-round expiry, acceptance detection (explicit or by action), sandbox extraction / validation / execution with the limits above, system versioning, objective tracking, arbiter call only on dispute, transcript / state / observer.html regeneration, and `--open` to open a new system's rendered output in the default browser/viewer (best-effort, never fails the game if opening fails).
3. `sandbox/` with the runner, the allowlist, the timeout, and the `state_in.json` / `state_out.json` interface.
4. `test/`: pytest tests for proposal expiry, acceptance detection, sandbox limits (write outside sandbox blocked, network blocked, infinite loop times out, secrets not exposed), system versioning, objective validation, state save/load, clean shutdown on ctrl-C / quit, and resume from saved state.
5. a dry run: one full test game in the foreground mode, transcript + observer.html saved, so you can read and *see* a complete genesis game before the first real one — including at least one system that actually renders. `--run-full` / non-interactive mode exists only for this test, not as the way oz plays.
6. `README.md`: how to start a game (empty state) in the terminal on the MacBook, how to stop and resume it, how to open a system's output (`--open`), how to read the transcript and observer view, how to reset for a new game.

## acceptance criteria

- a full test game completes from empty state with no crash, no hang, and no sandbox escape.
- the test transcript shows at least one rule becoming real by acceptance, at least one proposal lapsing, and at least one system proposed as code, run in the sandbox, accepted, and rendered in `observer.html`.
- the game runs in the foreground in a terminal, streams turns live, stops cleanly on ctrl-C / `quit` with state saved, and resumes correctly from that saved state.
- no points are awarded anywhere. no win is declared without both players agreeing the invented objective was met (or accepting an arbiter judgement that it was).
- a "i win" declaration with no accepted objective lapses and is logged as lapsed.
- player code cannot write outside the sandbox, reach the network, read secrets, or touch `state.json` directly — tested, not asserted.
- no background / daemon / scheduled mode is built or required in v2. the script does not keep running after you end it.

## open questions for oz (not for markus to decide)

- languages in the sandbox: python + HTML/JS for v2, or do you want anything else in the allowlist from the start?
- `--open` by default, or only when you pass the flag? opening a browser window every time a system renders could get noisy — default is flag-only in this draft.

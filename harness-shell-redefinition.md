# harness shell redefinition — self-building chat harness

status: definitions formalized 2027-01-02 from seq in 343-harness chat
(oz ratified item by item). trigger: oz screenshot 2027-01-02 02:48 cst —
sent two messages, both invisible, two empty agent bubbles remained empty,
"approval undefined not in fold", office-floor demo trees idle/provider
unknown. oz: "it looks like it could be cool but it does absolutely
fucking nothing... sequence through everything from scratch... set down
base definitions... reapproach from there." not rebuild-from-scratch
mandate; definitions first, build up from them.

## definition (oz, 2027-01-02)

base thing like antigravity: chat harness with a model, agent allowed
to build new components into the harness and extend it — representing
its work visually, pulling data, custom elements, whole thing as a
game. chat harness that can build itself. send task / watch it work /
approve / get results is a big part; controlling how you watch it work
and how it presents its work is a huge part. mission control too.
presentation layer is first-class citizen, built from within the
system, not bolted on (contrast: progress layer built onto muse chat).
gemini cli widgets/wizards built in the moment to get input then
dismissed — same concept, graphical. component registry same idea:
components with a function and a visual representation. oz noted this
is important to him, thought put into it.

## ratified decisions

1. core loop: self-building chat harness (above). chat-first.
2. component lifecycle: ephemeral first, promote to registry on oz
   approval.
3. component contract: all tiers — display+input; declared tool/api
   calls with approval gates; full code components sandboxed iframe
   with declared capabilities. declared capabilities + approval gates
   are the trust boundary.
4. floor before components: chat that actually shows messages +
   streamed replies; approvals if they come cleanly. office floor
   waits until real.
5. state model: events stored, snapshots derived, ui can time-travel.
   empty vs unavailable vs error distinct in every surface; a fold
   miss renders as named error with event evidence, never empty bubble.
6. orchestration: root agent spawns child trees; flat sessions also
   possible; chat-first, trees as component not chrome.
7. visual stage: mockups first, 2-3 shell layouts for oz to steer
   before build. mockups are sketches, labeled, never shipped as thing.

## acceptance shape (per slice, objective)

- floor slice: send message -> visible immediately; streamed reply
  renders tokens; reload replays from events identical; approval card
  approve/deny round-trips or approvals explicitly absent, never
  "undefined not in fold"; empty-agent-bubble regression test.
- component slice: agent emits ephemeral component mid-task, renders,
  collects input, dismisses; promotion flow to registry on approval;
  capability declaration enforced (undeclared call refused, test).
- tree component: real child tree state, provider/model named, no demo
  data in prod surface.

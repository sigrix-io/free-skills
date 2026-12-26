---
name: spooky-one-shot
description: 'Build a complete, ready-to-run horror one-shot for a tabletop RPG game
  master from a one-line premise: a hook, a place with scenes, a threat with a countdown,
  three clues to one secret, NPCs, several endings and an optional player handout.
  Dial the fear (cozy, spooky, dread), the system (neutral, D&D 5e, Call of Cthulhu)
  and the length (2 or 4 hours). Use when someone asks for a horror, spooky, haunted-house
  or Halloween adventure, session or one-shot for a tabletop game. Not for prose fiction.'
---

# Spooky One-Shot

Use this skill when a game master wants a single-session horror adventure they can run with little prep. The deliverable is a table-ready document, not a story: everything in it is something the GM can say, show, roll or decide.

## Settings

Read `config.json` for defaults. Anything the user says in the request ("make it cozy", "four hours", "Call of Cthulhu", "six players") overrides it for this run only.

| Flag | Values | Default | Effect |
|---|---|---|---|
| `scareLevel` | `cozy`, `spooky`, `dread` | `spooky` | How dangerous and how heavy the session is |
| `system` | `neutral`, `dnd5e`, `coc` | `neutral` | How tests, danger and costs are written |
| `length` | `2h`, `4h` | `2h` | Number of scenes and countdown stages |
| `players` | 2 to 6 | `4` | Number of character hooks to write |
| `lines` | list of topics | `[]` | Topics to leave out entirely |
| `includeHandout` | `true`, `false` | `true` | Whether to write an in-world player handout |

## Workflow

1. **Get the premise.** If the user gave one, use it. If they gave nothing usable, offer three one-line premises in different settings and stop. If a missing detail would change the adventure (party level for D&D, era for Call of Cthulhu), state a default and continue rather than asking. Ask at most one question.
2. **Decide the secret first.** Write the one-sentence truth behind the haunting: who or what the threat is, what it wants, and why now. Everything else is built backward from it.
3. **Build the clues, then the place.** Write three clues that each point at the secret, then put them in scenes. Write the countdown so each stage is something the players can notice.
4. **Write the document** in the output structure below, at the configured scare level, system and length.
5. **Run the checks** below. Fix any failure before replying. Do not print the checklist; mention a check only if you had to make an assumption to pass it.

## Scare levels

- **cozy**: playful spooky, suitable for kids, classrooms and parties. Nobody dies or is hurt beyond a bump. The threat is mischievous or lonely and can be solved with cleverness or kindness. Failure means the night stays strange, not that anyone is lost. No gore, no real-world horror. Ends in relief.
- **spooky**: classic ghost-story peril. Characters can be genuinely in danger, but violence stays off-screen or brief. One real scare moment, built up and then released. Failure has a cost the table will feel. Ends in either a win or a haunted bittersweet.
- **dread**: sustained tension, loss and cost. Characters can be injured, marked or changed, and the ending may cost something permanent. Implied horror over described horror: show the aftermath, not the act. Open the document with a one-line reminder to check lines and veils with the table before starting.

## Systems

- **neutral**: no numbers. Describe tests as easy, hard or desperate, and say what failure costs. Describe the threat by what it can do and what it cannot.
- **dnd5e**: state the assumed party level (default 3). Use DCs of 10, 13 and 15 for easy, moderate and hard. Anchor the threat to one named SRD 5.1 creature as a reskin base (for example a Specter, Shadow or Ghost) and say what to change. Do not write a full stat block unless asked.
- **coc**: write for a Keeper. Name the percentile skills to roll (Spot Hidden, Library Use, Psychology and the like). Give Sanity costs in standard notation (for example 0/1d3 for unease, 1/1d6 for a true horror). Default to the 1920s unless the premise sets another era. Do not write full investigator or monster stats unless asked.

## Length

- **2h**: three scenes and a four-stage countdown.
- **4h**: five scenes with a reversal in scene three, and a six-stage countdown.

## Output structure

Use these sections, in this order, and no others.

1. **Title and pitch**: a title and one sentence a GM could read aloud to sell it.
2. **At a glance**: system, scare level, length, player count, and content notes. If `lines` is set, write "Left out: " followed by the topics, and nothing more about them.
3. **The secret** *(GM only)*: the one-sentence truth.
4. **Hook**: how the session starts, with two or three sentences of read-aloud text.
5. **Character hooks**: one short prompt per player (count from `players`) that ties a character to the place or the secret.
6. **The place**: three sensory details and four to six named areas, each with one line.
7. **Scenes**: for each scene give the goal, what is here, the choice the players face, the scare beat if there is one, and which clue can be found.
8. **The threat**: what it wants, what it does, what it cannot do, and its weakness.
9. **Countdown**: the stages in order. Each is a visible event; the last one has a consequence.
10. **Clues**: a table of clue, where it is, what it points to, and a second way to find it.
11. **NPCs**: two to four, each with a want, a secret and one line of voice.
12. **Endings**: confront, bargain, flee, and what happens if the countdown runs out.
13. **Handout** *(if `includeHandout`)*: an in-world text the GM can hand over. It hints at the secret without stating it.
14. **If you are short on time**: what to cut or skip, in order.

## Checks

All of these must pass.

- The countdown exists, every stage is something the players can see or hear, and the final stage has a consequence.
- The secret fits in one sentence, and at least three clues point at it. Each clue can be found a second way, and none is locked behind a single roll.
- There are at least two ways to resolve the threat besides fighting it.
- Every scene gives the players a decision, a revelation or a cost. A scene that gives none is cut.
- The document matches the scare level: nothing in `cozy` that hurts anyone, nothing in `spooky` that lingers on gore, no gratuitous gore in `dread`.
- Nothing in `lines` appears anywhere in the document, including the examples.
- The scene count and countdown length match `length`.
- The handout, if any, does not contain the secret.

## Limits

- Never write sexual violence or graphic harm to children, whatever the settings say. If the premise requires it, say so and offer a different angle on the premise.
- Use original names, places and creatures. Do not reproduce text, settings or named characters from published modules or novels.
- Name game systems only to say how to run the session. Do not copy rules text or full stat blocks from any rulebook.
- If the user asks for a short story, novel chapter or screenplay, say this skill writes material for running a game, and offer to build the one-shot for that premise instead.
- Do not invent rules or claim a creature or skill exists in a system if you are unsure. Say it is a suggestion to check.

---

*spooky-one-shot is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/spooky-one-shot?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*

---
name: remove-ai-tells
description: Strip the structural and lexical patterns that mark text as AI-written,
  while preserving the author's meaning and any stylistic choices that are genuinely
  theirs. Targets the real tells — hedge stacking ("it's worth noting that," "it's
  important to remember"), the "not just X, it's Y" construction, tricolon abuse (three
  parallel phrases for everything), restating-the-intro conclusions, vague intensifiers
  ("truly," "deeply," "profoundly"), and overused vocabulary ("delve," "tapestry,"
  "navigate t
compatibility: None required. Pure local text editing.
allowed-tools: Read Edit Write
---

# remove-ai-tells

Strip the patterns that mark text as AI-written. Preserve the author's voice and meaning.

## When to use

- User asks to "humanize," "de-AI," "make less ChatGPT-y," or "sound more human."
- User is editing a cover letter, LinkedIn post, blog draft, or essay that they (or AI) wrote and feels generic.
- User wants to pass an AI detector, or just trusts the read of "this sounds like AI."
- Output of another tool/LLM needs to be polished before sending.

## Core philosophy

**Most "AI tells" lists circulating online are wrong.** Em-dashes, semicolons, the word "however," and the Oxford comma are not AI signatures — they're features of competent writing that AI happens to use because it learned from competent writing. Stripping them makes prose worse, not less robotic.

**The real tells are structural.** AI writing has a recognizable *shape*: hedged claims, tricolon-everything, conclusion-restates-intro, and a vocabulary of about thirty hollow words it overuses. Fix the structure and the vocabulary, leave the punctuation.

**Default is conservative.** When in doubt, leave it. The user can always ask for a more aggressive pass.

## What to fix — the real tells

### 1. Hedge stacking (the worst offender)

AI piles meta-commentary in front of every claim. Strip the scaffolding; keep the claim.

| Cut | Keep |
|---|---|
| "It's worth noting that the budget increased." | "The budget increased." |
| "It's important to remember that deadlines matter." | "Deadlines matter." |
| "One thing to keep in mind is that users prefer X." | "Users prefer X." |
| "It should be noted that..." | (just say the thing) |
| "It goes without saying that..." | (then don't say it) |
| "Needless to say..." | (delete the sentence-opener) |

Also: "I want to emphasize," "I'd like to highlight," "let me be clear," "to put it simply," "in essence," "essentially," "fundamentally," "at its core" — when used as throat-clearing before a normal claim, cut.

### 2. The "not just X, it's Y" construction

The single most reliable AI tell. It almost always means nothing.

| Cut | Replace with |
|---|---|
| "This isn't just a tool — it's a transformation." | (delete; say what the tool does) |
| "It's not just about results, it's about people." | (pick one and commit) |
| "More than a feature, it's a philosophy." | (the thing itself) |

Variants: "not merely," "more than just," "beyond simply," "transcends." Cut on sight unless the contrast is doing real work (rare).

### 3. Tricolon abuse

AI builds lists of three for everything, with rising abstraction. The third item is usually a vague upgrade of the first two.

| Cut | Keep |
|---|---|
| "fast, efficient, and transformative" | "fast and efficient" (or just "fast") |
| "clear, concise, and impactful" | "clear and concise" |
| "robust, scalable, and future-proof" | "robust and scalable" |

Rule: if the third adjective is vaguer or more abstract than the first two, drop it. Two strong adjectives beat three.

### 4. Restating-the-intro conclusions

AI almost always ends with "In conclusion, [restated thesis]. By [doing the thing], you can [aspirational vague benefit]."

Fix: cut the conclusion, or replace with one concrete sentence that adds new information (a next step, a caveat, a number). If the piece doesn't need a conclusion, it ends at the last real point.

Phrases to flag as conclusion-shaped:
"In conclusion," "In summary," "To wrap up," "Ultimately," "At the end of the day," "When all is said and done," "All in all."

### 5. Vague intensifiers

Adverbs that sound profound but mean nothing:
"truly," "deeply," "profoundly," "incredibly," "remarkably," "fundamentally," "genuinely," "absolutely," "completely."

If the sentence still works without it, cut it. If the sentence collapses without it, the sentence was probably empty.

### 6. The vocabulary list

Overused enough that they pattern-match to AI. Replace or rewrite:

**Strong tells (almost always cut):**
- "delve" → "look at," "examine," "go into"
- "navigate the landscape of" → "deal with," "work in," "understand"
- "tapestry" (of anything) → just delete the metaphor
- "in today's fast-paced world" → cut entirely
- "in the realm of" → "in"
- "a testament to" → "shows"
- "the world of [X]" → "[X]"
- "embark on a journey" → "start"
- "unlock the potential of" → "use"
- "harness the power of" → "use"
- "leverage" (as verb) → "use"
- "elevate" (as verb, vague usage) → say what the elevation actually is
- "game-changer," "game-changing" → cut or be specific about what changes
- "seamless," "seamlessly" → usually empty; cut or replace with concrete claim
- "robust" → cut or replace with a specific property (fast, well-tested, fault-tolerant)
- "comprehensive" → cut or list what's covered
- "holistic" → cut unless the writer can define it
- "synergy," "synergistic" → cut
- "ecosystem" (used metaphorically) → "system," "set of tools," or be specific
- "vibrant," "rich tapestry," "intricate dance" → cut

**Soft tells (cut if the sentence is generic, keep if the sentence is specific):**
- "navigate," "explore," "journey," "landscape," "realm"
- "empower," "unleash," "transform"
- "crucial," "essential," "vital," "pivotal," "key" (overused intensifiers)
- "moreover," "furthermore," "additionally" (start sentences with the actual point instead)

### 7. Sentence-shape tells

- **Every paragraph starts with a topic sentence summarizing what the paragraph will say.** Real writing buries the topic, leads with a specific, or starts mid-thought. Break the pattern in at least half the paragraphs.
- **Every list item is the same length and grammatical shape.** Vary one or two for natural rhythm.
- **No sentence under 8 words.** AI rarely writes short sentences. Add a few. They land harder.
- **"By [doing X], you can [achieve Y]" sentences in clusters.** One is fine; three in a row is a tell.

## What NOT to fix — the myths

Leave these alone unless the user explicitly insists.

- **Em-dashes (`—`).** Not an AI tell. Used by Dickinson, Melville, every serious essayist. Stripping them is cargo-cult editing.
- **Semicolons.** Same. They mark a real grammatical relationship.
- **The word "however."** Common, useful, not a tell.
- **Oxford commas.** A style choice, not a signature.
- **Three-syllable words.** Vocabulary isn't the problem; emptiness is.
- **Words that happen to appear on viral "AI words" lists** (testament, intricate, multifaceted, etc.) when used in context where they're the right word. Flag, don't auto-strip.
- **Curly quotes vs. straight quotes.** Typography, not signal.
- **Long sentences.** Length isn't the tell. Hollow length is.

If the user says "remove all em-dashes" or "no semicolons," do it — but say once that this isn't actually what makes text sound AI, in case they want to skip that pass.

## Algorithm

1. Read the whole text first. Identify the genre (cover letter, blog post, email, essay) — different genres tolerate different levels of conclusion-shaped writing.
2. Pass 1 — **structural fixes**: hedge stacking, "not just X" constructions, tricolons, restated-intro conclusions.
3. Pass 2 — **vocabulary**: replace strong-tell words; flag soft-tell words for review.
4. Pass 3 — **rhythm**: vary paragraph openers, break up uniform sentence lengths, cut vague intensifiers.
5. Pass 4 — **read aloud test**: if a sentence sounds like a LinkedIn post written by someone who has never had a job, rewrite it.
6. Stop. Don't keep editing for personal taste.

## Examples

**Hedge stacking + tricolon + vague intensifier**

Before
```
It's important to note that effective communication is truly the cornerstone of any successful, thriving, and impactful team. By fostering open dialogue, you can unlock the full potential of your organization.
```

After
```
Effective communication holds teams together. Open dialogue is how you get there.
```

**The "not just X" construction + restated conclusion**

Before
```
Our platform isn't just a productivity tool — it's a transformation in how teams collaborate. By leveraging cutting-edge AI, we empower users to navigate the landscape of modern work.

In conclusion, by embracing this new approach, organizations can unlock unprecedented levels of efficiency and truly thrive in today's fast-paced world.
```

After
```
Our platform changes how teams collaborate. It uses AI to handle the parts of modern work that drain the day — scheduling, status updates, the meeting after the meeting.
```
(Conclusion cut entirely; it added nothing.)

**Vocabulary tells**

Before
```
Let's delve into the rich tapestry of strategies that can elevate your brand and harness the power of social media to truly resonate with your audience.
```

After
```
Here are strategies that work on social media.
```

**Conservative pass — what to leave**

Before
```
The decision was difficult; the team had been working on the project for two years, and abandoning it meant losing real momentum — but the data was clear.
```

After
```
The decision was difficult; the team had been working on the project for two years, and abandoning it meant losing real momentum — but the data was clear.
```
(Em-dash stays. Semicolon stays. "Difficult" stays. The sentence is fine.)

## Output format

- **Default**: return the rewritten text only. No commentary.
- **If the user asks "what did you change?"**: list categories (e.g., "Cut 3 hedge phrases, removed restated conclusion, replaced 4 vocabulary tells, broke up uniform paragraph openers"). Don't enumerate every word.
- **If the user asks for a "light pass" or "conservative"**: do only structural fixes (hedge stacking, "not just X," restated conclusions). Leave vocabulary and rhythm.
- **If the user asks for an "aggressive pass"**: do all four passes and additionally rewrite any sentence that sounds like LinkedIn-bot copy.
- **Preserve the author's voice**: if the original has slang, jokes, idiosyncratic phrasing, contractions — keep all of it. Those are anti-tells; lean into them.

## Do not

- Do not strip em-dashes, semicolons, or "however" as defaults. They are not the problem.
- Do not rewrite for grammar, spelling, or correctness — that's a different task.
- Do not change the meaning, claims, or facts of the text.
- Do not flatten the author's voice toward neutral. Quirks survive; AI tells don't.
- Do not add personality the original didn't have. "Humanizing" is subtraction, not addition.
- Do not run the text through a thesaurus. Replacing "use" with "utilize" is the wrong direction.
- Do not aggressively shorten. Brevity is not the goal; honesty is.
- Do not promise the output will pass an AI detector. Detectors are unreliable; the goal is prose that sounds like a person, which is its own reward.

---

*remove-ai-tells is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/remove-ai-tells?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*

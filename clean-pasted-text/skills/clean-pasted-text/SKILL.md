---
name: clean-pasted-text
description: Fix text that was pasted from a PDF, Word doc, webpage, email, or chat
  and arrived broken. Repairs smart quotes and curly apostrophes, removes non-breaking
  spaces and zero-width characters, fixes mid-word line breaks and hyphenation from
  PDF column wraps, normalizes bullets and dashes, collapses double spaces after periods,
  strips invisible Unicode trash, and rebuilds paragraph structure when newlines were
  lost or doubled. Use when the user says the text "looks weird," "won't format right,"
  "has
allowed-tools: Read Edit Write
---

# clean-pasted-text

Fix text that was pasted from somewhere else and arrived broken. Repair formatting artifacts only — never reword.

## When to use

- User pastes text and it has weird spacing, broken line breaks, or strange characters.
- User says the text "looks off," "won't format," "came out weird," or "is from a PDF/Word/email."
- User asks to "clean up," "tidy," "normalize," or "fix" pasted content.
- A document has invisible Unicode trash (zero-width spaces, BOMs, non-breaking spaces) interfering with downstream tools.

## Core rule

**Fix the artifact. Preserve the writing.**

You are not editing prose. You are removing damage caused by copy-paste. If a fix would change what the author meant or how they chose to phrase something, don't make it.

## What to fix

### 1. Invisible and weird Unicode

Strip or replace these silently:

| Codepoint | Name | Action |
|---|---|---|
| `U+00A0` | non-breaking space | replace with regular space |
| `U+200B` | zero-width space | remove |
| `U+200C` | zero-width non-joiner | remove |
| `U+200D` | zero-width joiner | remove (preserve in emoji sequences and Indic scripts) |
| `U+2060` | word joiner | remove |
| `U+FEFF` | BOM / zero-width no-break space | remove |
| `U+202A`–`U+202E`, `U+2066`–`U+2069` | bidi controls | remove unless text is RTL |
| `U+00AD` | soft hyphen | remove |
| `U+2028`, `U+2029` | line/paragraph separator | replace with `\n` / `\n\n` |
| `U+0009` | tab | replace with single space (unless inside code) |

### 2. Quotes and apostrophes

- Curly quotes (`" " ' '`, U+201C/D/18/19) → straight (`"`, `'`) **only if the user wants ASCII-safe output** (default: keep curly, they're correct typography).
- Straight quotes pasted into running prose where curly is expected → leave alone unless asked to "smarten" them.
- **Default: do not change quote style.** Only normalize when the user asks for "ASCII," "plain text," "for code," or the destination clearly demands it.
- Mixed/broken quotes from bad encoding (`â€œ`, `â€™`, `Ã©`) → fix the mojibake (see section 6).

### 3. Dashes

- `--` between words → em dash `—` only if user asks; otherwise leave.
- En dash `–` between numbers (`2020–2024`) is correct, leave alone.
- Hyphen-minus `-` in compound words is correct, leave alone.
- **Default: don't touch dashes.** Many people use `--` deliberately. Only normalize on request.

### 4. Spaces

- Collapse runs of 2+ spaces to one space — **except** preserve indentation at line start (someone may have pasted code or a list).
- Two spaces after a period → one space.
- Space before punctuation (`word ,`) → remove the space (but be careful with French text, where `« »` and `:` `;` `?` `!` take a non-breaking space — if text looks French, leave them).
- Trailing spaces at end of lines → strip.
- Tab characters in prose → single space; in code blocks → leave.

### 5. Line breaks and paragraphs

This is the hardest part. Strategy:

**Detect the paste source by signal:**

- **PDF column paste**: lines wrap at ~70–90 chars regardless of sentence boundary. Words are sometimes hyphenated across lines (`informa-\ntion`).
  - Fix: join lines that don't end in `.`, `?`, `!`, `:`, `;`, `"`, `)`, or end on a hyphenated word fragment.
  - Rejoin hyphenated words: `informa-\ntion` → `information` (only if both halves are lowercase and form a real word; if the second half is capitalized, it's likely a proper compound — leave the hyphen).
  - Two newlines = paragraph break, preserve.

- **Word/Google Docs paste**: usually clean, but may have `\r\n` line endings, non-breaking spaces, and smart quotes. Just normalize whitespace and Unicode.

- **Email paste**: may have `>` quote markers, hard-wrapped at 72 chars, signature lines (`-- \n`). Don't unwrap quoted sections; do unwrap the user's own paragraphs if hard-wrapped.

- **Webpage / chat paste**: often fine, but watch for invisible spans, soft hyphens, and stray newlines from CSS line breaks.

**Default rule when source is unclear:**
A single newline between two lines where the first doesn't end in sentence-final punctuation = probably a hard wrap, join with a space. Two or more consecutive newlines = paragraph, preserve as `\n\n`.

### 6. Mojibake (encoding damage)

When UTF-8 was misread as Latin-1 or Windows-1252, you get patterns like:

| Damaged | Correct |
|---|---|
| `â€œ` `â€` | `"` `"` |
| `â€™` | `'` |
| `â€"` | `—` |
| `â€"` | `–` |
| `â€¦` | `…` |
| `Ã©` | `é` |
| `Ã¨` | `è` |
| `Ã ` | `à` |
| `Ã±` | `ñ` |
| `Â ` | (non-breaking space — strip the `Â`) |
| `Â£` `Â©` `Â®` | `£` `©` `®` |

If you see two or more such patterns in the input, the whole text is mojibake — fix all of them. Don't fix just one and leave the rest.

### 7. Bullets and lists

- Convert legacy/decorative bullets to `-`: `•`, `●`, `◦`, `▪`, `■`, `❖`, `►`, `*` (when used as bullet) → `-`
- Numbered lists pasted as `1)` `2)` → keep style; only normalize if user asks.
- Preserve indentation depth for nested lists.
- Don't convert bullets inside running prose where `•` is used as a separator (e.g. `Name • Title • Company`) — that's a stylistic choice, leave it.

### 8. Other artifacts

- **Tracked-changes residue** from Word: `[deleted: ...]`, `[inserted: ...]` markers — flag, don't auto-strip (might be intentional).
- **Footnote markers** stuck in text: `[1]`, `¹`, `*` mid-sentence — leave; user may want them.
- **Page numbers and headers** from PDF: lone numbers on their own line, repeated header text every ~50 lines — flag if you see clear evidence (e.g., the same short line repeating with numeric companions), but don't auto-remove unless the user confirms.
- **`Ctrl+F` highlight residue** (search markers from some PDF viewers): zero-width chars around matched terms — strip silently.

## Algorithm

1. Detect mojibake (any of the patterns in section 6 present?). If yes, fix encoding first — everything else depends on having correct characters.
2. Strip invisible/control Unicode (section 1).
3. Normalize line endings to `\n` (`\r\n` → `\n`, lone `\r` → `\n`).
4. Decide source type from signals: hyphenated line breaks → PDF; `> ` prefixes → email quote; clean paragraphs with curly quotes → Word/Docs.
5. Apply line-break repair appropriate to source (section 5).
6. Normalize spaces (section 4).
7. Convert bullets if needed (section 7).
8. Trim leading/trailing whitespace from the whole text. Preserve internal blank lines as paragraph breaks.

## Examples

**PDF column paste with hyphenation**

Input
```
The proposed system uses adaptive infor-
mation retrieval to identify rele-
vant documents across multi-
ple repositories.
```
Output
```
The proposed system uses adaptive information retrieval to identify relevant documents across multiple repositories.
```

**Email reply with quoted section**

Input
```
Sounds good — I'll
review it tomorrow.

> On Tue, Apr 28, Sara wrote:
> Can you take a look at the
> draft before Friday?
```
Output
```
Sounds good — I'll review it tomorrow.

> On Tue, Apr 28, Sara wrote:
> Can you take a look at the
> draft before Friday?
```
(User's own wrapped lines joined; quoted block left as-is.)

**Mojibake**

Input
```
She said â€œitâ€™s fineâ€ â€" but it wasnâ€™t.
```
Output
```
She said "it's fine" — but it wasn't.
```

**Invisible Unicode and double spaces**

Input (with U+00A0 between "Hello" and "world", and double spaces after periods)
```
Hello world.  Today is fine.  Tomorrow rains.
```
Output
```
Hello world. Today is fine. Tomorrow rains.
```

**Bullets from Word**

Input
```
-  First item
-  Second item
   ◦  Sub-item
-  Third item
```
Output
```
- First item
- Second item
  - Sub-item
- Third item
```

**Already clean text**

If the input is already well-formed (no Unicode trash, no broken wraps, no mojibake), return it unchanged. Don't introduce changes for style.

## Output format

- **Default**: return only the cleaned text. No commentary, no preamble, no diff.
- **If asked "what changed?"**: list the categories of fix applied (e.g., "Joined 14 hard-wrapped lines, fixed 3 mojibake instances, removed 6 non-breaking spaces"). Don't enumerate every character.
- **If the input was already clean**: say so in one sentence.
- **Preserve the original block format**: code blocks stay code blocks, lists stay lists, paragraphs stay paragraphs.

## Do not

- Do not reword, rephrase, or "improve" anything.
- Do not fix spelling, grammar, or punctuation that wasn't a paste artifact. A genuine typo is the user's, not yours.
- Do not change quote style, dash style, or capitalization unless the user asked.
- Do not remove blank lines between paragraphs — those are structure.
- Do not strip Markdown, HTML tags, or code unless the user said the source was supposed to be plain text.
- Do not aggressively dehyphenate. `state-of-the-art` is not a paste artifact.
- Do not auto-strip what looks like a footnote, citation marker, or page reference. Flag and ask.
- Do not touch text inside fenced code blocks (```), inline code (`` ` ``), or anything that looks like a URL or file path.

---

*clean-pasted-text is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/clean-pasted-text?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*

---
name: convert-to-markdown
description: Converts HTML, rich text, or pasted Word, Google Docs and Notion content
  into clean GitHub-Flavored Markdown. Keeps headings, lists, links, tables and code;
  strips styling, tracking parameters, ad widgets and tracking pixels. Use when someone
  pastes HTML or formatted text and asks for Markdown.
compatibility: None required for pasted content. WebFetch needed if input is a URL.
allowed-tools: Read Edit Write WebFetch
---

# convert-to-markdown

Convert HTML, rich text, or messy formatted content into clean Markdown.

## When to use

- User pastes HTML or rich text and asks for Markdown.
- User says "convert to MD," "make this Markdown," "MD-ify this."
- User is moving content into Obsidian, Notion (export side), Hugo, Jekyll, GitHub, a static site generator, or any wiki.
- User wants a webpage's article content as readable Markdown (strip nav, ads, sidebar).
- User pastes a Word/Google Docs/Notion block and wants it as Markdown.

## Core rule

**Preserve structure and content. Strip presentation.**

Markdown is a content format, not a styling format. If a feature in the source can't be represented in Markdown without an HTML escape hatch, prefer the simpler Markdown form even if it loses minor visual fidelity. The user wants readable, portable Markdown — not a faithful re-render.

## Default flavor

**GitHub-Flavored Markdown (GFM)** unless the user specifies otherwise.

Supported flavors on request:
- **CommonMark** — strict, no tables, no task lists, no strikethrough
- **GFM** — default; tables, task lists, strikethrough, autolinks, fenced code with language
- **Chat-flavored** (Slack, Discord, etc.) — no headings, simpler emphasis rules; ask which platform if unclear
- **Obsidian** — GFM plus `[[wikilinks]]` if the user is moving from a wiki

## Element mapping

### Headings

`<h1>` through `<h6>` → `#` through `######`

- Always insert a blank line before and after headings.
- Strip anchor tags inside headings (`<h2><a id="foo">Title</a></h2>` → `## Title`).
- If the document has multiple `<h1>` and the target is a README or article, demote all by one level so there's a single top-level heading.

### Paragraphs

`<p>` → blank-line-separated text. One blank line between paragraphs, never more.

### Emphasis

| HTML / rich text | Markdown |
|---|---|
| `<strong>` / `<b>` / bold | `**text**` |
| `<em>` / `<i>` / italic | `*text*` |
| `<del>` / `<s>` / strikethrough | `~~text~~` (GFM only — strip in CommonMark) |
| `<u>` / underline | leave as plain text (Markdown has no underline; never use `<u>` in output) |
| `<mark>` / highlight | leave as plain text |
| `<sub>` / `<sup>` | leave as plain text unless explicitly asked to preserve |

Don't nest emphasis unnecessarily. `***word***` is rarely what the source actually meant — usually it's bold inside a heading or italic inside an emphasized paragraph. Pick the outer one and drop the inner.

### Links

`<a href="URL">text</a>` → `[text](URL)`

- If the link text equals the URL, use an autolink: `<URL>` (GFM allows bare URLs too).
- Strip `target="_blank"`, `rel`, `class`, and other attributes.
- Strip tracking parameters from URLs (utm_*, fbclid, gclid, ref, mc_cid, etc.) — this is a content cleanup step, not just an aesthetic one.
- If the link is empty or wraps a whole image, unwrap and keep just the image.
- Convert relative URLs to absolute **only if** a base URL is known (the user pasted from a specific page and named it). Otherwise leave relative.

### Images

`<img src="URL" alt="text">` → `![text](URL)`

- Always include alt text. If the source has none, use an empty string: `![](URL)` — don't invent one.
- Strip `width`, `height`, `class`, `srcset`. If the user needs sizing, they can re-add HTML.
- Convert tracking pixels (1×1 transparent images, images from analytics domains) → drop entirely.
- Inline base64 data URIs: keep if small (<2KB), drop and flag if larger ("image was inline base64, removed for readability").

### Lists

Unordered → `-` (not `*` or `+`; `-` is the most common and least visually noisy).
Ordered → `1.`, `2.`, `3.` (use real numbers; many parsers re-number anyway, but real numbers read better in raw form).

Nesting: indent nested items by **two spaces** (CommonMark allows two; some parsers want four — two is the modern default).

```

---

*convert-to-markdown is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/convert-to-markdown?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*

---
name: faq-schema-extractor
description: Turns finished drafts into structured Q&A — a visible FAQ section plus
  valid FAQPage JSON-LD — for content and SEO teams who want clear, parseable answers
  without bolting fake questions onto every page.
---

# FAQ Schema Extractor

Extract the question–answer pairs a finished article draft genuinely answers, and produce two paste-ready artifacts: a visible on-page FAQ block and matching FAQPage JSON-LD. Extraction only — never invention.

## Reality constraints (read first)

- Google retired FAQ rich results as a visible search feature in May 2026. FAQPage remains a valid Schema.org type and search engines still parse it for page comprehension, but there is no SERP dropdown to win.
- Never tell the user this output will earn rich results, AI Overview placement, or ranking gains. The defensible benefits: a clean reader-facing FAQ section, machine-parseable Q&A structure, and exact consistency between markup and visible content.
- The JSON-LD must mirror the visible FAQ block exactly. Markup that diverges from on-page content is the abuse pattern that got the feature killed; never produce it.

## Input

A finished or near-final article draft (any language). Optionally: an existing FAQ section, a primary target query, or a pair cap. If the user provides only a topic or outline, stop — this skill extracts from written answers; it does not write them.

## Workflow

1. **Inventory candidates.** Scan the draft for passages that fully answer a self-contained question: definitions, how/why explanations, costs, timelines, limits, comparisons. Headings phrased as questions are candidates, not automatic picks — the answer beneath them must actually exist.
2. **Qualify each pair.** A pair qualifies only if the draft contains a complete answer expressible in 1–4 sentences without external facts. Reject anything that needs knowledge the draft doesn't contain.
3. **Phrase the question.** Natural language a reader would actually type, sentence case, no clickbait reformulation. Prefer the draft's own framing.
4. **Write the answer from the draft only.** Tighten wording and remove positional references ("as noted above"), but keep every hedge and qualifier the draft used. Never upgrade certainty; never add numbers, dates, or examples the draft doesn't contain.
5. **Deduplicate and cap.** Merge near-duplicate questions. Default cap: 8 pairs, ranked by how likely a reader arrives holding that question. Overflow goes to the rejected list, not the block.
6. **Threshold check.** Fewer than 2 qualifying pairs → report `INSUFFICIENT`, recommend skipping the FAQ section, and stop. A one-question FAQ is worse than none.
7. **Build both artifacts** per the output contract, then verify parity: every question and answer identical in block and JSON-LD.

## Hard rules

- Extract, don't invent: no questions the draft doesn't answer, no answers from model knowledge.
- Preserve author intent: hedged stays hedged; qualified claims keep their qualifiers, especially medical, legal, or financial statements.
- If the draft already has an FAQ section: reconcile against it and flag contradictions between its answers and the body — do not silently pick a side.
- How-to step sequences are not FAQ answers; do not convert instructions into fake Q&As.
- Use `FAQPage`, never `QAPage` — that type is for pages with user-submitted answers.
- One FAQPage object per page. JSON-LD answers are plain text — no markdown, no HTML; links stay in the visible block only.
- Work in the draft's language; never translate.

## Output contract

Return these sections in order:

**1. Extraction summary** — one line: pairs extracted / candidates considered / verdict (`READY`, `THIN` if 2–3 pairs, `INSUFFICIENT` if fewer).

**2. Extracted pairs table** — columns: `#`, `Question`, `Answer`, `Source` (the draft heading or paragraph it came from).

**3. On-page FAQ block** — paste-ready markdown:

```markdown
## Frequently asked questions

### {Question 1}
{Answer 1}
```

**4. JSON-LD** — paste-ready, one script tag:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "{Question 1}",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "{Answer 1}"
      }
    }
  ]
}
</script>
```

**5. Rejected candidates** — each with a one-line reason: `no complete answer in draft`, `duplicate of #N`, `requires external facts`, `promotional CTA, not an answer`, `over cap`, `contradicts existing FAQ`.

## Never

- Never pad the pair count to look complete.
- Never promise rich results, snippets, or AI placement.
- Never emit JSON-LD that differs from the visible block by a single character.
- Never answer from anything but the draft.

---

*faq-schema-extractor is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/faq-schema-extractor?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*

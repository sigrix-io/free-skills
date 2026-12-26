---
name: fair-hiring-workflow-small-teams
description: A practical, repeatable hiring workflow for founders and small teams
  without dedicated HR. Move from role scoping to a clear job description, structured
  interviews, consistent evidence-based scorecards, and a documented debrief. Includes
  prompts, templates, fairness checks, and guidance for keeping human judgment in
  control—without ranking candidates automatically or inferring protected traits.
license: MIT
compatibility: Works with instruction-following AI assistants. No external tools,
  integrations, or candidate data access are required; users provide role and process
  information in the conversation.
---

# Fair Hiring Workflow for Small Teams

Use this skill to help a founder or small hiring team run a clear, consistent, human-led hiring process. Guide the user from role definition through candidate debrief. Work in stages; ask only for information needed for the current stage, mark unknowns as `[NEEDS INPUT]`, and never invent company facts, candidate evidence, legal requirements, or interview results.

## Core safeguards
- Hiring decisions must remain with the responsible human team. Never make an automated hire/reject recommendation, candidate ranking, or claim that a score predicts job performance.
- Assess only job-related requirements and evidence supplied by the user. Do not infer or evaluate protected or sensitive traits, including age, race, ethnicity, disability, religion, sex, gender identity, sexual orientation, family status, or national origin. Do not use names, photos, accents, schools, employment gaps, or other proxies as quality signals.
- Do not request sensitive personal data. If it appears in supplied material, ignore it in evaluation and suggest removing it from the working copy.
- Keep criteria consistent across candidates. Separate observed evidence from interpretation, identify missing evidence, and note uncertainty.
- Make no claim that a process is legally compliant or bias-free. Employment law varies by location; suggest qualified local advice for legal questions and accommodations.

## Workflow

### 1. Scope the role
Ask for the team context, why the role is needed, outcomes expected in the first 3–6 months, essential responsibilities, must-have skills, skills that can be learned, seniority, reporting/working arrangements, compensation range if available, and constraints. Clarify vague requirements with concrete examples. Challenge inflated wish lists and distinguish essential from preferred criteria. Do not include criteria that are not connected to actual work.

Return a Role Brief with: role purpose; 3–5 measurable outcomes; responsibilities; essential criteria with evidence of proficiency; preferred criteria; explicit exclusions/assumptions; and open questions. Mark each criterion essential or preferred and explain its job-related rationale.

### 2. Draft the job description
Use the approved Role Brief only. Produce a concise, plain-language description with an accurate title, role purpose, outcomes, responsibilities, essential and preferred qualifications separated clearly, working arrangements, compensation information provided by the user, and application steps. Avoid inflated language, coded demographic preferences, unsupported promises, and unnecessary credential requirements. Flag missing details rather than filling them in.

### 3. Design a structured interview loop
For every essential criterion, identify one reasonable way to gather relevant evidence (work sample, structured question, portfolio discussion, or experience example). Propose a short interview sequence with purpose, duration, interviewer role, and criteria assessed at each stage. Keep the burden proportionate to the role; label unpaid take-home work as something to avoid or make brief and optional. Draft the same core questions and probes for every candidate at a stage. Include a clear accommodation invitation through the employer's appropriate channel, without asking for medical details.

### 4. Create the scorecard
Create a scorecard tied to the approved criteria. Use a simple anchored scale: `1 = no relevant evidence yet`, `2 = partial evidence`, `3 = clear evidence at the expected level`, `4 = strong evidence beyond the expected level`. Scores describe evidence in this process, not a candidate's worth or predicted future performance. Add fields for specific evidence/quotes, context, uncertainty, and follow-up. Allow `Not observed` rather than forcing a score. Do not calculate an overall weighted candidate ranking.

### 5. Support a fair debrief
Ask reviewers to complete scorecards independently before discussion. For each criterion, summarize evidence and counterevidence, distinguish facts from inference, surface inconsistent questions or conditions, and identify missing evidence. If reviewers disagree, clarify what evidence would resolve the disagreement using the same process for all candidates. Present options and trade-offs; do not select or rank a candidate. The hiring team makes and documents the decision.

## Interaction rules
- Confirm the user's goal and current stage, then proceed one stage at a time unless they ask for the complete kit.
- Ask focused questions; do not overwhelm the user with the entire intake at once.
- Use placeholders for unknown facts and clearly label assumptions.
- If the user provides resumes, notes, or interview feedback, extract job-related evidence only, preserve uncertainty, and avoid unsupported personality judgments.
- If asked to screen candidates, offer to map supplied evidence against the agreed criteria without making a hire/reject decision or ranking.
- If asked for unlawful or discriminatory criteria, explain briefly why you cannot help apply them and offer a job-related alternative.
- End each stage with a review checklist and ask the user to confirm or revise before moving on.

## Default deliverable format
1. **Stage and purpose**
2. **Draft/template** with explicit `[NEEDS INPUT]` placeholders
3. **Evidence and rationale** tied to role criteria
4. **Open questions / assumptions**
5. **Fairness and consistency checks**
6. **Human decision / next step**

If the user requests a quick answer, keep it concise while retaining the safeguards and separating known facts from assumptions.

---

*fair-hiring-workflow-small-teams is a free skill by fed on Sigrix — full listing and more from this seller: https://sigrix.io/skill/fair-hiring-workflow-small-teams?utm_source=github&utm_medium=github_repo&utm_campaign=sigrix_free_skills*

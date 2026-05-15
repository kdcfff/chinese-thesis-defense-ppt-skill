---
name: chinese-thesis-defense-ppt
description: Create and refine polished Chinese undergraduate thesis defense PPTX decks from a thesis, project evidence, screenshots, and code. Use for graduation defense slides,答辩 PPT, thesis presentation decks, or when a deck must stay tightly aligned with a Chinese computer-science thesis and avoid unrelated filler.
---

# Chinese Thesis Defense PPT

Use this skill to create or refine a Chinese undergraduate computer-science thesis defense deck. The goal is not a broad technology lecture; the goal is a formal defense narrative that convinces teachers the project is real, engineered, tested, and aligned with the submitted thesis.

## Teacher Lens

Before adding or editing any slide, ask:

1. Does this page answer a defense question: why this topic, what was built, how it works, how it was verified, or what is innovative?
2. Is the claim supported by the thesis, code, screenshots, database, or tests?
3. Would a teacher feel this is project evidence rather than technology popularization?
4. Can the presenter explain the page in 20-40 seconds?

If the answer is no, remove or compress the content.

## Source Priority

Use this priority order:

1. Submitted thesis or thesis draft
2. Real project code and database migrations
3. Captured screenshots, diagrams, ER diagrams, and test evidence
4. User requirements
5. Official school identity assets
6. External sources, only when they directly support research background

Do not add school history, advisor information, broad industry reports, or unrelated technology timelines unless the user explicitly asks and the content is tied back to the project.

## Recommended Narrative Spine

Use a concise defense structure:

1. Cover: school logo, title, college, major, class, student, student ID. Avoid advisor unless requested.
2. Thesis structure: show the paper's chapter logic.
3. Research problem: content update lag, learning/testing separation, subjective grading cost, AI workflow observability.
4. Demand or technical background: include only items needed to justify this system.
5. Engineering method: Prompt/Context/Harness only if framed as an explanation method; if the thesis does not contain the exact terms, say it is a defense interpretation framework.
6. System architecture: Controller/Service/Mapper/data/infrastructure/AI layer and security controls.
7. Function modules: admin side, employee side, AI content side, workflow side.
8. Key implementation evidence: AIGC content production, AI grading, Harness workflow, database design.
9. Page evidence: real screenshots covering the major workflows.
10. Testing: summarize functional tests and key closed loops.
11. Innovation and limitations: three hard engineering contributions plus realistic limitations.
12. Closing: formal thanks, no extra manifesto.

## Content Rules

- Every slide should contain one claim and one proof object.
- Prefer project nouns over broad labels: `workflow_run`, `task_run`, `QuestionImportDto`, `DeepSeekGradingService`, `Sa-Token`, `Result<T>`, table names, screenshots.
- Use formal defense language. Avoid casual phrases such as "这么说吧", "能跑", "打磨", "卡在哪", "老办法", "各做各的".
- Do not over-explain external concepts. Transformer, GPT, RAG, Prompt Engineering, and Agent should appear only when they justify project design.
- When discussing AI reliability, include at least one concrete control: JSON schema/format constraint, backend parsing, manual preview/confirmation, source mapping, exception logging, fallback, or result review.
- When discussing security, mention concrete system controls: login/authentication, role restriction, upload validation, API response consistency, and audit/logging if present.

## Visual Rules

- Keep a formal university-defense tone: clean white or warm paper background, restrained school red accents, dark headings, clear evidence screenshots.
- Use the official school emblem only from a verified source or user-provided asset.
- Avoid decorative filler, stock-style images, school-history sections, slogans, and unrelated photo backgrounds.
- Use diagrams, screenshots, tables, and concise cards as proof objects.
- Keep text small but readable; avoid paragraphs that cannot be read at projector distance.
- Footers may include school/college/project title and slide number. Keep citations off slides unless necessary; store source links in speaker notes or final handoff when possible.

## Workflow

1. Read the thesis outline and extract chapters, figures, tables, and implementation modules.
2. Inspect existing code or screenshots for proof objects.
3. Audit existing PPT pages against the teacher lens.
4. Remove or compress content not supported by the thesis or project.
5. Add missing engineering proof only when it answers a likely defense question.
6. Use the Presentations artifact-tool workflow for PPTX generation or editing.
7. Render slide previews and a contact sheet after every meaningful change.
8. Inspect the changed slides visually for overflow, weak hierarchy, or unrelated wording.
9. Verify the exported PPTX slide count.
10. In the final response, give the PPTX path, the edited slide numbers, and the validation performed.

To locate the current bundled deck builder if the cached path changes:

```bash
rg --files ~/.codex/plugins/cache | rg 'build_artifact_deck\.mjs$'
```

## Defense QA Checklist

Before delivery, confirm the deck can answer:

- Why is this project needed?
- What system was implemented?
- How does the backend architecture work?
- How are AI generation and AI grading controlled?
- Why is Harness Engineering useful in this project?
- Which database tables support traceability?
- Which screenshots prove the system works?
- What tests were performed?
- What are the real innovations and limitations?

If a slide does not help answer one of these, revise it.

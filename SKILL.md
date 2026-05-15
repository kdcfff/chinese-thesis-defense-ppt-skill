---
name: chinese-thesis-defense-ppt
description: Generate and refine polished Chinese undergraduate thesis defense PPTX decks with artifact-tool presentation code, rendered previews, thesis/code evidence extraction, and strict defense-content standards. Use for graduation defense slides,答辩 PPT, thesis presentation decks, or when a deck must be technically grounded, editable, visually verified, and aligned with a Chinese computer-science thesis.
---

# Chinese Thesis Defense PPT

Use this skill to create or refine a Chinese undergraduate computer-science thesis defense deck. The deck must be generated as an editable PPTX, backed by rendered previews, and grounded in thesis/code evidence. The goal is not a broad technology lecture; the goal is a formal defense narrative that proves the project is real, engineered, tested, and aligned with the submitted thesis.

## Generation Technology

Prefer the Presentations artifact-tool workflow for production decks:

- Write each slide as a separate presentation module, usually `slide-01.mjs`, `slide-02.mjs`, etc.
- Keep shared colors, assets, and helper functions in a small `src/common.mjs`.
- Use editable shapes and text for titles, labels, tables, process steps, and callouts.
- Use images only for evidence objects such as screenshots, architecture diagrams, ER diagrams, flowcharts, school emblems, and rendered figures.
- Export a real `.pptx`, not a screenshot-only deck.
- Render PNG previews and a contact sheet after every meaningful edit.
- Verify slide count from the generated PPTX package before delivery.

If the cached builder path changes, locate it with:

```bash
rg --files ~/.codex/plugins/cache | rg 'build_artifact_deck\.mjs$'
```

Typical build pattern:

```bash
PYTHON=/path/to/python node /path/to/build_artifact_deck.mjs \
  --slides-dir /absolute/path/slides \
  --out /absolute/path/output/defense.pptx \
  --preview-dir /absolute/path/previews \
  --layout-dir /absolute/path/layout \
  --contact-sheet /absolute/path/previews/contact-sheet.png \
  --workspace /absolute/path/workspace \
  --slide-count <n>
```

## Evidence Extraction Standard

Before writing slides, extract and map evidence:

- Thesis: chapter structure, section titles, figures, tables, abstract claims, testing chapter, conclusion/innovation points.
- Code: controllers, services, entities, mapper XML, migrations, configuration, auth/security code, AI service wrappers, workflow persistence.
- Database: core tables, ER diagram, workflow tables, relation between content, questions, exams, records, and logs.
- Screenshots: real UI pages for question bank, AI generation, paper creation, online exam, AI grading, workflow run, workflow task logs.
- Assets: official school emblem or user-provided identity assets with provenance.

Every technical claim on a slide should map to at least one of those evidence sources.

## Teacher Lens

Before adding or editing any slide, ask:

1. Does this page answer a defense question: why this topic, what was built, how it works, how it was verified, or what is innovative?
2. Is the claim supported by the thesis, code, screenshots, database, or tests?
3. Would a teacher feel this is project evidence rather than technology popularization?
4. Can the presenter explain the page in 20-40 seconds?

If the answer is no, remove or compress the content.

## Defense Content Standard

Use these standards when deciding what belongs in the deck:

- A background page must explain why this project is needed, not teach a general technology history.
- A technology page must connect concepts to implemented modules, tables, classes, screenshots, or workflows.
- A system page must show architecture, data flow, or security controls rather than generic framework introductions.
- An AI page must explain reliability controls: structured output, backend parsing, preview confirmation, source mapping, exception handling, fallback, and logs.
- A testing page must show closed-loop validation, not only page screenshots.
- An innovation page must summarize engineering contributions, not marketing claims.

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

## Slide Engineering Standards

Apply these technical generation rules:

- Use stable slide dimensions and fixed coordinates; avoid layouts that resize unpredictably.
- Keep text blocks short. Prefer 1 headline, 1 subtitle, 1 proof object, and 3-6 supporting points.
- For process pages, use deterministic step boxes, arrows, and trace labels.
- For comparison pages, use native table-like shapes rather than pasting spreadsheet screenshots.
- For screenshots, crop to the meaningful UI region and frame them consistently.
- For architecture pages, use layer labels and concrete component names, not only broad boxes.
- Keep footers consistent: school/college/project title plus slide number.
- Avoid putting references, URLs, or long citations on main slides unless required by the user.

## Content Rules

- Every slide should contain one claim and one proof object.
- Prefer project nouns over broad labels: `workflow_run`, `task_run`, `QuestionImportDto`, `DeepSeekGradingService`, `Sa-Token`, `Result<T>`, table names, screenshots.
- Use formal defense language. Avoid casual phrases such as "这么说吧", "能跑", "打磨", "卡在哪", "老办法", "各做各的".
- Do not over-explain external concepts. Transformer, GPT, RAG, Prompt Engineering, and Agent should appear only when they justify implemented project design.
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
3. Build an evidence map: slide claim -> thesis/code/screenshot/table support.
4. Audit existing PPT pages against the teacher lens and defense content standard.
5. Remove or compress content not supported by the thesis or project.
6. Add missing engineering proof only when it answers a likely defense question.
7. Use the Presentations artifact-tool workflow for PPTX generation or editing.
8. Render slide previews and a contact sheet after every meaningful change.
9. Inspect the changed slides visually for overflow, weak hierarchy, unrelated wording, and missing proof.
10. Verify the exported PPTX slide count.
11. In the final response, give the PPTX path, edited slide numbers, validation performed, and any remaining risk.

## Validation Standard

Before final delivery:

- Confirm every expected slide module exists.
- Build without errors.
- Generate individual PNG previews.
- Generate a contact sheet.
- Inspect changed slides visually.
- Verify the PPTX contains the expected number of `ppt/slides/slide*.xml` files.
- Confirm no slide contains unrelated filler such as school history, broad industry lecture text, or unsupported technical claims.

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

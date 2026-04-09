# Obsidian Research Wiki Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first working version of the research-oriented Obsidian vault, including schema rules, vault skeleton, views, templates, and custom skill definitions.

**Architecture:** Use the approved design doc as the source of truth. Keep official Obsidian skills as the low-level capability layer and implement only four orchestration skills for the research workflow. Build the vault in layers: schema first, then structure/templates, then operational views, then custom skills.

**Tech Stack:** Markdown, YAML, Obsidian `.base`, JSON Canvas, Codex skills

---

## File Map

- Create: `AGENTS.md`
- Create: `index.md`
- Create: `log.md`
- Create: `raw/.gitkeep`
- Create: `raw/papers/.gitkeep`
- Create: `raw/web/.gitkeep`
- Create: `raw/transcripts/.gitkeep`
- Create: `raw/data/.gitkeep`
- Create: `raw/assets/.gitkeep`
- Create: `topics/.gitkeep`
- Create: `sources/.gitkeep`
- Create: `analyses/.gitkeep`
- Create: `concepts/.gitkeep`
- Create: `views/topics.base`
- Create: `views/sources.base`
- Create: `views/review.base`
- Create: `views/open-questions.base`
- Create: `canvases/topic-maps/.gitkeep`
- Create: `canvases/argument-maps/.gitkeep`
- Create: `maintenance/lint-reports/.gitkeep`
- Create: `templates/topic-template.md`
- Create: `templates/source-template.md`
- Create: `templates/analysis-template.md`
- Create: `.codex/skills/obsidian-research-bootstrap/SKILL.md`
- Create: `.codex/skills/obsidian-research-ingest/SKILL.md`
- Create: `.codex/skills/obsidian-research-distill/SKILL.md`
- Create: `.codex/skills/obsidian-research-maintain/SKILL.md`

### Task 1: Write The Schema Contract

**Files:**
- Create: `AGENTS.md`
- Modify: `docs/2026-04-09-obsidian-research-wiki-design.md`

- [ ] **Step 1: Write the schema document content for `AGENTS.md`**

```md
# Obsidian Research Wiki Agent Rules

## Purpose

This vault is a research-oriented, topic-centric wiki maintained by an LLM agent.

## Layer Rules

- `raw/` is immutable input.
- `topics/` is the main synthesis layer.
- `sources/` stores source-specific notes.
- `analyses/` stores question-driven synthesis artifacts.
- `concepts/` is optional and should remain sparse.

## Ingest Rules

1. Detect the source type first.
2. Use `defuddle` for article URLs.
3. Create or update the source note before editing topic notes.
4. Update `index.md` when discoverability changes.
5. Insert a new entry at the top of `log.md`.

## Query Rules

1. Read `index.md` or relevant `.base` views first.
2. Prefer topic notes for first-pass synthesis.
3. Persist durable outputs into `analyses/`.
4. Insert durable query or analysis events at the top of `log.md`.

## Conflict Rules

- Do not silently overwrite prior conclusions.
- Record unresolved conflicts in the target topic note.

## Tooling Rules

- Use official skills as the capability layer.
- Use custom research skills only for orchestration.
```

- [ ] **Step 2: Run a quick sanity read on the design doc and AGENTS contract**

Run: `sed -n '1,220p' docs/2026-04-09-obsidian-research-wiki-design.md`
Expected: The design doc still matches the AGENTS rules and explicitly calls for reverse-ordered `log.md`.

- [ ] **Step 3: Write the minimal `AGENTS.md` file**

```md
# Obsidian Research Wiki Agent Rules

## Purpose

This vault is a research-oriented, topic-centric wiki maintained by an LLM agent.

## Structure

- `raw/` contains immutable source material.
- `topics/` contains maintained synthesis pages.
- `sources/` contains per-source interpretation pages.
- `analyses/` contains durable question-driven synthesis.
- `concepts/` is optional and created sparingly.
- `views/` contains operational `.base` files.
- `canvases/` contains topic and argument maps.
- `maintenance/` contains lint reports and maintenance artifacts.

## Ingest Workflow

1. Identify source type.
2. Use `defuddle` for article URLs.
3. Create or update `sources/<slug>.md`.
4. Update one or more `topics/*.md`.
5. Update `index.md` if navigation changes.
6. Insert a new entry at the top of `log.md`.

## Query Workflow

1. Read `index.md` or relevant `.base` views first.
2. Read the relevant topic pages.
3. Read supporting source pages only as needed.
4. Persist durable results into `analyses/*.md`.
5. Insert significant query and analysis actions at the top of `log.md`.

## Maintenance Workflow

1. Scan for structural and content issues.
2. Write reports to `maintenance/lint-reports/`.
3. Auto-fix only low-risk issues.
4. Insert a new maintenance entry at the top of `log.md`.

## Conflict Handling

- Never silently replace an older conclusion with a newer one.
- Record tensions explicitly in the affected topic page.

## Tooling

- Use `obsidian-markdown` for note authoring.
- Use `obsidian-bases` for operational views.
- Use `json-canvas` for topic and argument maps.
- Use `obsidian-cli` when Obsidian is open.
- Fall back to direct file edits when Obsidian is not open.
```

- [ ] **Step 4: Verify the schema file exists and contains the expected sections**

Run: `rg -n "^## " AGENTS.md`
Expected: Matches `Purpose`, `Structure`, `Ingest Workflow`, `Query Workflow`, `Maintenance Workflow`, `Conflict Handling`, and `Tooling`.

- [ ] **Step 5: Commit**

```bash
git add AGENTS.md docs/2026-04-09-obsidian-research-wiki-design.md
git commit -m "docs: add research wiki agent schema"
```

### Task 2: Scaffold The Vault Structure And Core Entry Files

**Files:**
- Create: `index.md`
- Create: `log.md`
- Create: `raw/.gitkeep`
- Create: `raw/papers/.gitkeep`
- Create: `raw/web/.gitkeep`
- Create: `raw/transcripts/.gitkeep`
- Create: `raw/data/.gitkeep`
- Create: `raw/assets/.gitkeep`
- Create: `topics/.gitkeep`
- Create: `sources/.gitkeep`
- Create: `analyses/.gitkeep`
- Create: `concepts/.gitkeep`
- Create: `canvases/topic-maps/.gitkeep`
- Create: `canvases/argument-maps/.gitkeep`
- Create: `maintenance/lint-reports/.gitkeep`

- [ ] **Step 1: Write the entry file content**

```md
<!-- index.md -->
# Research Wiki Index

## Topics

## Recent Analyses

## Key Source Collections

## Operational Views

- [[views/topics.base]]
- [[views/sources.base]]
- [[views/review.base]]
- [[views/open-questions.base]]
```

```md
<!-- log.md -->
# Research Wiki Log

Newest entries go at the top of this file.
```

- [ ] **Step 2: Create the folder skeleton and placeholder files**

Run: `mkdir -p raw/papers raw/web raw/transcripts raw/data raw/assets topics sources analyses concepts canvases/topic-maps canvases/argument-maps maintenance/lint-reports`
Expected: All target directories exist.

- [ ] **Step 3: Write minimal `index.md` and `log.md`**

```md
# Research Wiki Index

## Topics

## Recent Analyses

## Key Source Collections

## Operational Views

- [[views/topics.base]]
- [[views/sources.base]]
- [[views/review.base]]
- [[views/open-questions.base]]
```

```md
# Research Wiki Log

Newest entries go at the top of this file.
```

- [ ] **Step 4: Verify the structure**

Run: `find raw topics sources analyses concepts views canvases maintenance -maxdepth 2 | sort`
Expected: Shows the expected folder tree, including `canvases/topic-maps` and `maintenance/lint-reports`.

- [ ] **Step 5: Commit**

```bash
git add index.md log.md raw topics sources analyses concepts canvases maintenance
git commit -m "chore: scaffold research wiki structure"
```

### Task 3: Add Templates For Topic, Source, And Analysis Notes

**Files:**
- Create: `templates/topic-template.md`
- Create: `templates/source-template.md`
- Create: `templates/analysis-template.md`

- [ ] **Step 1: Write the template content**

```md
---
type: topic
title: <Topic Title>
status: active
updated: YYYY-MM-DD
source_count: 0
open_questions_count: 0
tags:
  - topic
---

# <Topic Title>

## Summary

## Key Questions

- 
- 

## Current Synthesis

## Evidence Added

## Tensions / Contradictions

## Related Concepts

## Related Sources

## Related Analyses
```
```
---
type: source
title: <Source Title>
source_kind: paper
created: YYYY-MM-DD
authors:
  -
url:
raw_path:
topics:
  -
tags:
  - source
---

# <Source Title>

## Summary

## Key Claims

- 
- 

## Useful Evidence

## Relevance to Topics

## Caveats

## Related Topics
```
```
---
type: analysis
title: <Analysis Title>
created: YYYY-MM-DD
updated: YYYY-MM-DD
topics:
  -
tags:
  - analysis
---

# <Analysis Title>

## Question

## Short Answer

## Reasoning

## Source Basis

- 

## Implications

## Follow-up Questions

- 
```

- [ ] **Step 2: Create the template files with the approved structure**

```md
<!-- templates/topic-template.md -->
---
type: topic
title: <Topic Title>
status: active
updated: YYYY-MM-DD
source_count: 0
open_questions_count: 0
tags:
  - topic
---

# <Topic Title>

## Summary

## Key Questions

- 
- 

## Current Synthesis

## Evidence Added

## Tensions / Contradictions

## Related Concepts

## Related Sources

## Related Analyses
```

```md
<!-- templates/source-template.md -->
---
type: source
title: <Source Title>
source_kind: paper
created: YYYY-MM-DD
authors:
  -
url:
raw_path:
topics:
  -
tags:
  - source
---

# <Source Title>

## Summary

## Key Claims

- 
- 

## Useful Evidence

## Relevance to Topics

## Caveats

## Related Topics
```

```md
<!-- templates/analysis-template.md -->
---
type: analysis
title: <Analysis Title>
created: YYYY-MM-DD
updated: YYYY-MM-DD
topics:
  -
tags:
  - analysis
---

# <Analysis Title>

## Question

## Short Answer

## Reasoning

## Source Basis

- 

## Implications

## Follow-up Questions

- 
```

- [ ] **Step 3: Verify the templates render as valid markdown with frontmatter**

Run: `rg -n "^type:|^title:|^# |^## " templates/*.md`
Expected: Each template has frontmatter keys and section headings.

- [ ] **Step 4: Commit**

```bash
git add templates
git commit -m "docs: add research wiki note templates"
```

### Task 4: Add Operational `.base` Views

**Files:**
- Create: `views/topics.base`
- Create: `views/sources.base`
- Create: `views/review.base`
- Create: `views/open-questions.base`

- [ ] **Step 1: Write the `topics.base` file**

```yaml
filters: 'type == "topic"'
properties:
  title:
    displayName: "Title"
  status:
    displayName: "Status"
  updated:
    displayName: "Updated"
  source_count:
    displayName: "Sources"
  open_questions_count:
    displayName: "Open Questions"
views:
  - type: table
    name: "Topics"
    order:
      - title
      - status
      - updated
      - source_count
      - open_questions_count
```

- [ ] **Step 2: Write the remaining `.base` files**

```yaml
# views/sources.base
filters: 'type == "source"'
properties:
  title:
    displayName: "Title"
  source_kind:
    displayName: "Kind"
  created:
    displayName: "Created"
  topics:
    displayName: "Topics"
views:
  - type: table
    name: "Sources"
    order:
      - title
      - source_kind
      - created
      - topics
```

```yaml
# views/review.base
filters:
  or:
    - 'status != "stable"'
    - 'needs_review == true'
properties:
  title:
    displayName: "Title"
  status:
    displayName: "Status"
  updated:
    displayName: "Updated"
  needs_review:
    displayName: "Needs Review"
views:
  - type: table
    name: "Review Queue"
    order:
      - title
      - status
      - updated
      - needs_review
```

```yaml
# views/open-questions.base
filters: 'open_questions_count > 0'
properties:
  title:
    displayName: "Title"
  open_questions_count:
    displayName: "Open Questions"
  updated:
    displayName: "Updated"
views:
  - type: table
    name: "Open Questions"
    order:
      - title
      - open_questions_count
      - updated
```

- [ ] **Step 3: Verify the YAML is structurally valid**

Run: `sed -n '1,200p' views/topics.base views/sources.base views/review.base views/open-questions.base`
Expected: Four valid YAML documents with `filters`, `properties`, and `views`.

- [ ] **Step 4: Commit**

```bash
git add views
git commit -m "feat: add research wiki base views"
```

### Task 5: Define The Four Custom Research Skills

**Files:**
- Create: `.codex/skills/obsidian-research-bootstrap/SKILL.md`
- Create: `.codex/skills/obsidian-research-ingest/SKILL.md`
- Create: `.codex/skills/obsidian-research-distill/SKILL.md`
- Create: `.codex/skills/obsidian-research-maintain/SKILL.md`

- [ ] **Step 1: Write the frontmatter and orchestration instructions for the bootstrap skill**

```md
---
name: obsidian-research-bootstrap
description: Initialize a research-oriented Obsidian vault with schema rules, folder structure, templates, base views, and starter canvases. Use when setting up or rebuilding the vault foundation.
---

# Obsidian Research Bootstrap

Use this skill to create the initial vault structure for the research wiki.

## Responsibilities

- create the required folders
- create `AGENTS.md`, `index.md`, and `log.md`
- create note templates
- create starter `.base` files
- create starter canvas folders

## Dependencies

- Use `obsidian-markdown` for note files.
- Use `obsidian-bases` for `.base` files.
- Use `json-canvas` for starter canvases when needed.
```

- [ ] **Step 2: Write the remaining skill files**

```md
---
name: obsidian-research-ingest
description: Process one new research source into the Obsidian research wiki, update source and topic notes, refresh navigation artifacts, and log changes. Use for papers, web articles, transcripts, and data sources.
---

# Obsidian Research Ingest

## Workflow

1. Detect the source type.
2. Use `defuddle` for article URLs.
3. Create or update the source note.
4. Update one or more topic notes.
5. Update `index.md` if discoverability changes.
6. Insert the newest entry at the top of `log.md`.
```

```md
---
name: obsidian-research-distill
description: Answer research questions from the maintained wiki and persist durable outputs into analysis notes and argument maps when valuable.
---

# Obsidian Research Distill

## Workflow

1. Read `index.md` or relevant `.base` views first.
2. Read the related topic notes.
3. Read source notes only as needed.
4. Write durable outputs to `analyses/*.md`.
5. Insert important actions at the top of `log.md`.
```

```md
---
name: obsidian-research-maintain
description: Lint and maintain the Obsidian research wiki by surfacing stale claims, broken structure, unresolved conflicts, and review queues.
---

# Obsidian Research Maintain

## Workflow

1. Check structure and content health.
2. Write reports to `maintenance/lint-reports/`.
3. Auto-fix low-risk issues only.
4. Insert the newest maintenance entry at the top of `log.md`.
```

- [ ] **Step 3: Verify that the skill metadata is discoverable**

Run: `rg -n "^name: |^description:" .codex/skills/obsidian-research-*/SKILL.md`
Expected: Each of the four skill files includes both `name` and `description`.

- [ ] **Step 4: Commit**

```bash
git add .codex/skills/obsidian-research-*
git commit -m "feat: add research wiki orchestration skills"
```

### Task 6: Final Validation Pass

**Files:**
- Modify: `AGENTS.md`
- Modify: `index.md`
- Modify: `log.md`
- Modify: `views/*.base`
- Modify: `templates/*.md`
- Modify: `.codex/skills/obsidian-research-*/SKILL.md`

- [ ] **Step 1: Verify the full file set exists**

Run: `find AGENTS.md index.md log.md raw topics sources analyses concepts views templates canvases maintenance .codex/skills -maxdepth 3 | sort`
Expected: Includes the vault skeleton, templates, views, and four custom research skills.

- [ ] **Step 2: Verify reverse-log wording and base references**

Run: `rg -n "top of `log.md`|Newest entries go at the top|views/topics.base|views/sources.base" AGENTS.md index.md .codex/skills/obsidian-research-*/SKILL.md`
Expected: Confirms the reverse-ordered log rule and the operational navigation files.

- [ ] **Step 3: Verify the skill set against the design doc**

Run: `rg -n "obsidian-research-bootstrap|obsidian-research-ingest|obsidian-research-distill|obsidian-research-maintain" docs/2026-04-09-obsidian-research-wiki-design.md AGENTS.md .codex/skills/obsidian-research-*/SKILL.md`
Expected: All four custom skills appear in the design doc, schema file, and skill definitions.

- [ ] **Step 4: Commit the integrated foundation**

```bash
git add AGENTS.md index.md log.md raw topics sources analyses concepts views templates canvases maintenance .codex/skills/obsidian-research-* docs/superpowers/plans/2026-04-09-obsidian-research-wiki-implementation-plan.md
git commit -m "feat: bootstrap obsidian research wiki foundation"
```

## Self-Review

### Spec Coverage

- Schema rules: covered by Task 1.
- Vault structure and entry files: covered by Task 2.
- Note templates: covered by Task 3.
- Official-skill-aligned operational views: covered by Task 4.
- Four orchestration skills: covered by Task 5.
- End-to-end verification: covered by Task 6.

### Placeholder Scan

- No `TODO` or `TBD` placeholders remain in executable tasks.
- Template placeholders remain only inside note templates where they are intentionally part of the output format.

### Type Consistency

- The custom skills match the approved design names exactly.
- `log.md` behavior is consistently defined as reverse-ordered.
- `views/*.base` naming matches the design doc and `index.md` links.

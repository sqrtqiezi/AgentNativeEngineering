---
name: obsidian-research-ingest
description: Use when adding a new paper, web article, transcript, or dataset to the research wiki and the source must be integrated into source notes, topic notes, and the audit log.
---

# Obsidian Research Ingest

Integrate one new source into the maintained research wiki.

## Workflow

1. Detect the source type.
2. Use `defuddle` for article URLs.
3. Extract core metadata: title, date, authors, URL, raw path, and candidate topics.
4. Create or update `sources/<slug>.md` using `obsidian-markdown`.
5. Update one or more `topics/*.md` with new evidence, caveats, and tensions.
6. Create `concepts/*.md` only if the concept clearly spans multiple topics.
7. Update `index.md` only if discoverability changes.
8. Insert the newest entry at the top of `log.md`.

## Use Official Skills

- Use `defuddle` for standard web pages.
- Use `obsidian-markdown` for `sources/*.md`, `topics/*.md`, `index.md`, and `log.md`.
- Use `obsidian-cli` when Obsidian is open and note search or property updates are easier in-app.

## Output Checklist

- A source note exists or was updated.
- At least one topic note was reviewed and updated when warranted.
- Conflicts were marked explicitly instead of silently replacing prior conclusions.
- The log contains a new top entry describing what changed.

## Avoid

- Do not modify files under `raw/`.
- Do not create a new topic note when an existing topic page can absorb the change.
- Do not summarize a source without linking it back into the topic structure.

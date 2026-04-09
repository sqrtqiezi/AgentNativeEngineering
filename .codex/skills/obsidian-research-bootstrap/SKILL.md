---
name: obsidian-research-bootstrap
description: Use when setting up or rebuilding a research-oriented Obsidian vault, especially when the schema, folder layout, templates, or operational views do not exist yet.
---

# Obsidian Research Bootstrap

Create the initial vault foundation for the research wiki.

## Scope

- Create the required folder structure.
- Create `AGENTS.md`, `index.md`, and `log.md`.
- Create note templates under `templates/`.
- Create starter `.base` files under `views/`.
- Create canvas folders under `canvases/`.

## Dependencies

- Use `obsidian-markdown` for all markdown note files.
- Use `obsidian-bases` for `.base` files.
- Use `json-canvas` only when starter canvases are explicitly needed.

## Workflow

1. Read `AGENTS.md` if it exists. If it does not, create it first.
2. Create the agreed vault directories without overwriting existing research content.
3. Create or update `index.md` as the human-readable entry page.
4. Create or update `log.md` and preserve the rule that newest entries belong at the top.
5. Create or update the three note templates.
6. Create the operational `.base` views.
7. Create canvas folders and optional starter canvases only if they improve navigation.

## Output Checklist

- `AGENTS.md` exists and matches the current schema.
- `index.md` links to the operational views.
- `log.md` states the reverse-chronological rule.
- `templates/` contains topic, source, and analysis templates.
- `views/` contains the operational `.base` files.

## Avoid

- Do not ingest actual research sources.
- Do not create many placeholder notes in `topics/`, `sources/`, or `analyses/`.
- Do not overwrite existing notes just to normalize wording.

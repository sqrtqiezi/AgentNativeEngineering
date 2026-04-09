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

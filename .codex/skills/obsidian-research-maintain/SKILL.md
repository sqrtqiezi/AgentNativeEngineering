---
name: obsidian-research-maintain
description: Use when the research wiki needs a maintenance pass to surface stale claims, orphan pages, unresolved conflicts, broken structure, or review queues.
---

# Obsidian Research Maintain

Run a maintenance pass on the wiki without changing core meaning unless the fix is low risk.

## Workflow

1. Check structure and content health.
2. Use `.base` views to surface review queues where possible.
3. Write reports to `maintenance/lint-reports/`.
4. Auto-fix low-risk issues only.
5. Insert the newest maintenance entry at the top of `log.md`.

## Maintenance Checks

- orphan pages
- duplicated topics
- stale claims
- missing backlinks from source to topic or topic to analysis
- unresolved contradictions that are not explicitly marked
- topics with open questions but no recent source activity

## Use Official Skills

- Use `obsidian-bases` for review and queue-style views.
- Use `obsidian-markdown` for maintenance edits and reports.
- Use `obsidian-cli` when Obsidian is open and in-app inspection is useful.

## Output Checklist

- A maintenance report exists under `maintenance/lint-reports/` when the pass is substantive.
- Safe structural fixes were applied when obvious.
- High-risk or semantic issues were flagged instead of silently rewritten.
- The newest maintenance event is inserted at the top of `log.md`.

## Avoid

- Do not rewrite topic conclusions just to make pages look cleaner.
- Do not collapse genuine disagreements between sources.
- Do not treat a missing concept page as a problem unless the concept recurs broadly.

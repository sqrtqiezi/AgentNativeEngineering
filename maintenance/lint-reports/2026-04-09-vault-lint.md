# Vault Lint Report

Date: 2026-04-09
Scope: initial maintenance pass across topics, sources, views, templates, and navigation files

## Findings

### 1. Review queue properties were not aligned with note frontmatter

Severity: medium

`views/review.base` depended on `needs_review`, but current topic pages and templates did not define that property. The design doc also called out `conflict_count`, but the review view did not surface it. This made the review queue less reliable than intended.

Action taken:

- Added `conflict_count` and `needs_review` to `templates/topic-template.md`
- Added `updated` and `needs_review` to `templates/source-template.md`
- Added `needs_review` to `templates/analysis-template.md`
- Added `conflict_count` and `needs_review` to current topic notes
- Updated `views/review.base` to filter by `conflict_count > 0` or `needs_review == true`

### 2. No analysis notes exist yet

Severity: low

The vault has active topics and open questions but no `analyses/*.md` pages yet. This is not a structural error, but it means the `distill` workflow has not been exercised.

Action taken:

- No automatic change. This should be tested in a future `distill` pass.

### 3. Concept layer remains untested

Severity: low

The current ingest samples were absorbed into topic pages without needing `concepts/*.md`. This is acceptable, but the threshold for creating concept pages is still only documented, not yet validated through usage.

Action taken:

- No automatic change. This should be revisited after more diverse ingest runs.

## Current State

- Source ingest chain has been exercised with local markdown and live web fetch.
- Topic-centric merging has been exercised across multiple sources.
- Reverse-ordered `log.md` is functioning as intended.
- Review queue structure is now better aligned with note properties.

## Recommended Next Checks

- Run a first real `distill` pass to create one durable analysis page.
- Open the `.base` files in Obsidian and confirm the review queue renders as expected.
- After 3 to 5 more ingests, reassess whether repeated concepts justify `concepts/*.md`.

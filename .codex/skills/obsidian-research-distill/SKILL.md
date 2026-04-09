---
name: obsidian-research-distill
description: Use when answering a research question from the existing wiki and the result may deserve to be preserved as an analysis note or argument map.
---

# Obsidian Research Distill

Turn question-driven synthesis into durable wiki artifacts when it is worth keeping.

## Workflow

1. Read `index.md` or relevant `.base` views first.
2. Read the related topic notes.
3. Read source notes only as needed.
4. Answer the question with explicit grounding in the maintained wiki.
5. Decide whether the output has durable value.
6. If yes, write or update `analyses/*.md`.
7. Link the analysis back to the related topic notes.
8. Create an argument map with `json-canvas` only when the reasoning structure itself is valuable.
9. Insert important actions at the top of `log.md`.

## Use Official Skills

- Use `obsidian-markdown` for analysis notes and backlinks.
- Use `obsidian-bases` or `index.md` for first-pass navigation.
- Use `obsidian-cli` when Obsidian is open and it helps with discovery.
- Use `json-canvas` for argument maps, not for routine answers.

## Durable Output Heuristics

Persist the result when it is:

- a reusable comparison
- a synthesis across multiple sources
- a resolution or framing of an ongoing tension
- a topic-level snapshot likely to matter again

## Avoid

- Do not create an analysis page for every routine answer.
- Do not start from raw files when topic pages already contain the needed synthesis.
- Do not write an argument map unless the visual structure adds value.

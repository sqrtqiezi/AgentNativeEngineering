---
type: source
title: Obsidian Research Wiki Design
source_kind: design-doc
created: 2026-04-09
authors:
  - njin
url:
raw_path: raw/web/obsidian-research-wiki-design.md
topics:
  - llm-maintained-research-wikis
tags:
  - source
  - design
  - obsidian
  - research
---

# Obsidian Research Wiki Design

## Summary

这是一份针对当前仓库的实例化设计文档。它把 `llm-wiki.md` 中的抽象模式落实成具体的 Obsidian 研究型 vault 结构，明确了目录分层、官方 skills 的角色、4 个自定义 orchestration skills，以及 `log.md` 倒序、`.base` 视图和 canvas 的使用策略。

## Key Claims

- 官方 Obsidian skills 应作为能力底座，自定义 skills 只负责研究流程编排。
- 研究型 vault 最合适的组织方式是“topic 为中心，source 和 analysis 为辅助”。
- `index.md` 应作为人类入口页，而 `.base` 视图应承担日常运营导航。
- 自动直接改库是可接受的，但必须以 `log.md` 和明确 schema 规则来维持可审计性。

## Useful Evidence

- 文档为 `raw/`、`topics/`、`sources/`、`analyses/`、`views/`、`canvases/` 给出了明确结构。
- 文档把 `obsidian-markdown`、`obsidian-bases`、`json-canvas`、`obsidian-cli`、`defuddle` 定义为官方底层能力。
- 文档将自定义 skill 收敛为 bootstrap、ingest、distill、maintain 四类。

## Relevance to Topics

这份来源把 [[llm-maintained-research-wikis]] 从概念模式推进到当前仓库的可执行规范，因此它补充的是“如何实例化”，而不是“为什么这样做”。

## Caveats

- 这是当前仓库的设计产物，本身带有实现偏好，不能直接视为通用标准。
- 它依赖当前目录下已安装的官方 skills 和现有工作流约束。
- 其中不少规则仍需要通过真实 ingest、query、maintain 的循环继续修正。

## Related Topics

- [[llm-maintained-research-wikis]]

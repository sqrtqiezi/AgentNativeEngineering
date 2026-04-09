---
type: topic
title: LLM Maintained Research Wikis
status: active
updated: 2026-04-09
source_count: 2
open_questions_count: 3
conflict_count: 3
needs_review: true
tags:
  - topic
  - wiki
  - research
  - llm
---

# LLM Maintained Research Wikis

## Summary

这一主题关注如何让 LLM 持续维护一个面向研究的 Obsidian wiki，使知识随 ingest 和 query 不断累积，而不是每次问题都回到原始资料重新检索与拼装。

## Key Questions

- 在多来源研究环境中，topic page 与 concept page 的拆分边界应该如何保持稳定？
- 当主题页数量增长后，`index.md`、`.base` 视图和全文搜索之间应该如何分工？
- 哪些 query 结果应强制沉淀为 `analyses/`，哪些只保留在对话中？

## Current Synthesis

当前最稳定的框架是三层结构：

- `raw/` 存放不可变来源。
- `topics/`、`sources/`、`analyses/` 组成可维护的 wiki 层。
- `AGENTS.md` 之类的 schema 文件约束 ingest、query、maintain 的行为。

与传统 RAG 相比，这种模式的关键收益不是“更会检索”，而是“把过去的理解保留在可编辑的中间层中”。因此，真正重要的是持续维护交叉引用、冲突标记、主题综合与日志审计。

在当前仓库的实例化版本里，这个框架又进一步收紧为：

- 官方 skills 负责 Obsidian 原生能力。
- 自定义 skills 只负责研究流程 orchestration。
- `.base` 视图承担运营导航，`index.md` 退到人类入口页。

## Evidence Added

- [[llm-wiki]] 提出了原始资料、wiki、schema 三层结构。
- [[llm-wiki]] 将 ingest、query、lint 定义为知识库演化的核心操作。
- [[llm-wiki]] 强调高价值 query 结果应回写到 wiki，避免分析结果消失在聊天记录中。
- [[obsidian-research-wiki-design]] 将抽象模式收敛为当前仓库的目录、模板、视图和 skill 分层。
- [[obsidian-research-wiki-design]] 明确了官方 skills 与自定义 skills 的职责边界。

## Tensions / Contradictions

- 原始设计倾向于 append-only 的 `log.md`，而当前仓库采用倒序日志以优化人工审阅体验。
- 原始设计强调 `index.md` 作为导航中心；当前仓库则额外引入 `.base` 视图作为运营导航层。
- 当前实例化设计强调 topic-centric 结构，但 concept page 的创建阈值还需要通过更多 ingest 样本验证。

## Related Concepts

- [[agent-legibility]]

## Related Sources

- [[llm-wiki]]
- [[obsidian-research-wiki-design]]

## Related Analyses

- [[from-research-wikis-to-harness-engineering]]

---
type: source
title: LLM Wiki
source_kind: web
created: 2026-04-09
authors:
  - unknown
url:
raw_path: raw/web/llm-wiki.md
topics:
  - llm-maintained-research-wikis
tags:
  - source
  - wiki
  - llm
---

# LLM Wiki

## Summary

这是一份关于“LLM 持续维护个人或团队知识库”的模式说明文档。它主张在 `raw sources` 与用户查询之间建立一层持久 wiki，让 LLM 在每次 ingest 时把新材料真正编译进 wiki，而不是每次查询都重新做一次 RAG 式拼装。

## Key Claims

- 知识库不应只在查询时临时检索，而应通过 ingest 持续累积成结构化 wiki。
- 原始资料、wiki、schema 三层分离，是让 LLM 稳定维护知识库的核心架构。
- ingest、query、lint 是维持研究型 wiki 长期价值的三条基础操作链路。
- `index.md` 与 `log.md` 可以在中等规模下替代复杂的检索基础设施，先支撑导航与审计。

## Useful Evidence

- 文档明确区分了 `raw sources`、`wiki`、`schema` 三层，并强调 `raw` 只读、wiki 可写。
- 文档把“好答案回写到 wiki”视为 query 流程的一部分，而不是聊天副产物。
- 文档提出通过 lint 检查孤儿页、过时结论、缺失交叉引用与未覆盖概念。

## Relevance to Topics

这份来源直接支撑 [[llm-maintained-research-wikis]]，因为它定义了研究型 wiki 的目标结构、关键工作流和最低可行导航层。

## Caveats

- 这是观念性设计文档，不是实现规范。
- 它默认用户会根据自己的领域进一步实例化目录、模板与技能体系。
- 原文中的 `log.md` 是 append-only 设计；当前仓库已根据审阅需求改成倒序展示。

## Related Topics

- [[llm-maintained-research-wikis]]

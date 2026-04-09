---
type: analysis
title: From Research Wikis To Harness Engineering
created: 2026-04-09
updated: 2026-04-09
topics:
  - llm-maintained-research-wikis
  - harness-engineering
needs_review: false
tags:
  - analysis
  - synthesis
  - agents
---

# From Research Wikis To Harness Engineering

## Question

研究型 LLM wiki 与 harness engineering 之间的共同结构是什么，它们为什么看起来像同一个问题在两个层面的展开？

## Short Answer

两者的共同核心不是“让模型更聪明”，而是“把环境变成 [[agent-legibility|agent-legible]]、可执行、可审计的系统”。研究型 wiki 解决的是知识维护环境，harness engineering 解决的是软件工程环境，但它们都依赖同一组原则：稳定入口、分层知识、机械化约束、持续反馈、以及把高价值结果沉淀回系统本身。

## Reasoning

[[llm-wiki]] 把问题定义为：不要在每次查询时重新从原始资料拼答案，而要建立一个持久 wiki，让 ingest、query、lint 的结果不断积累。这里真正起作用的不是检索，而是一个能被 agent 长期维护的中间层。

[[obsidian-research-wiki-design]] 进一步说明，要让这个中间层在真实仓库中运作，需要把抽象模式收紧成具体结构：`raw/` 只读、`topics/` 为主综合层、`sources/` 与 `analyses/` 为辅助层、`AGENTS.md` 负责规则、`index.md` 和 `.base` 负责导航、`log.md` 负责审计。

[[openai-harness-engineering]] 讨论的软件工程环境，本质上在做相同的事，只是对象从“知识”换成了“代码和工程过程”。它把 `AGENTS.md` 视为入口，把 `docs/` 视为 system of record，把 UI、日志、metrics、trace、lint、执行计划和 review 机制都做成 agent 可访问的反馈系统，这正是在提高 [[agent-legibility]]。

因此，两者可以看成同一个模式的两个实例：

- 研究型 wiki：为知识工作设计 harness
- harness engineering：为软件工程设计 harness

共同原则至少包括：

- 入口应短而稳定，详细知识应按层次展开，而不是堆成一个巨大的说明书。
- 原始输入与可维护的中间层必须分离，否则 agent 无法稳定累积理解。
- 约束应尽量机械化，这样 agent 能高速运行而不至于快速漂移。
- 高价值产物不能停留在聊天或一次性执行中，必须回写到 repo 内部。
- 审计链必须存在，否则自动修改会迅速失去可控性。

这也解释了为什么研究型 wiki 和 harness engineering 会自然汇合：当 agent 成为主要执行者时，不论对象是知识库还是代码库，人类真正设计的都是“agent 工作的环境”。

## Source Basis

- [[llm-wiki]]
- [[obsidian-research-wiki-design]]
- [[openai-harness-engineering]]

## Implications

- 当前仓库不应把 research wiki 和 engineering harness 视为两套互不相干的体系。
- 后续新增 skills、views、lint 和 analyses 时，可以统一按“让 agent 可读、可验证、可恢复”这一标准评估。
- `maintain` 链路的价值会越来越高，因为它负责持续修正这个环境，而不仅仅是修正文案。
- `agent-legibility` 可以作为一个显式概念来跟踪，而不必每次都分散写在 topic 或 source 的表述里。

## Follow-up Questions

- 哪些仓库规则应该从文档升级为可执行 lint？
- 什么时候应该引入 `concepts/`，把跨 topic 的共性模式显式化？
- `.base`、analysis pages 和未来可能加入的 search 工具，应该如何分工？

---
type: source
title: Harness Engineering
source_kind: web
created: 2026-04-09
authors:
  - Ryan Lopopolo
url: https://openai.com/index/harness-engineering/
raw_path: raw/web/openai-harness-engineering.md
topics:
  - harness-engineering
tags:
  - source
  - openai
  - agentic-engineering
  - harness
---

# Harness Engineering

## Summary

这篇 OpenAI 文章总结了一个内部实验：团队在五个月内用 Codex 构建并交付一个几乎完全由 agent 生成代码的软件产品。文章的核心不是“模型会写代码”，而是“工程团队如何通过环境设计、文档体系、可观测性、架构约束和反馈回路，让 agent 能长期、可靠地完成软件工程工作”。

## Key Claims

- 在 agent-first 的工程环境里，人类的主要工作会从手写代码转向设计环境、定义意图、编码反馈回路。
- 对 agent 来说，仓库内可访问、可验证、可交叉引用的文档和规则，比一份巨大的指令手册更有效。
- 架构约束、lint、结构测试和 taste invariants 对 agent 不是负担，而是吞吐和一致性的放大器。
- UI、日志、指标、trace、review 流程和执行计划都应尽量变成 agent 可直接读取和操作的系统部分。

## Useful Evidence

- 文中描述了一个几乎由 Codex 生成全部代码的产品，包括应用逻辑、测试、CI、文档与内部工具。
- 文章强调将 `AGENTS.md` 视为目录入口，而把 `docs/` 作为真正的 system of record。
- 文章给出了 agent-legible 仓库的关键支柱：可观测性接入、repository-local knowledge、机械化架构约束、短生命周期 PR 与持续垃圾回收。

## Relevance to Topics

这份来源直接支撑 [[harness-engineering]]，因为它提供了“如何为 agent 设计工程执行环境”的一手案例，包括 legibility、feedback loops、autonomy 和 repository knowledge 的具体做法。

## Caveats

- 文章描述的是 OpenAI 内部团队与特定仓库约束下的实践，不能直接外推到所有团队。
- 文章更偏经验总结，不是严格实验报告。
- 多项结论依赖高质量模型、定制工具链和仓库规范，这些前提并不总是现成存在。

## Related Topics

- [[harness-engineering]]

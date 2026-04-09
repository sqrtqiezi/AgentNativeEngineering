---
type: topic
title: Harness Engineering
status: active
updated: 2026-04-09
source_count: 1
open_questions_count: 4
conflict_count: 3
needs_review: true
tags:
  - topic
  - engineering
  - agents
  - harness
---

# Harness Engineering

## Summary

这一主题关注如何为 coding agents 设计一个“可执行、可验证、可维护”的软件工程环境。重点不在单次 prompt 的好坏，而在于仓库结构、文档系统、架构约束、可观测性、审查机制和恢复回路是否足以支撑 agent 长时间稳定工作。

## Key Questions

- 哪些工程约束必须被机械化，哪些应保留为高自由度的指导？
- `AGENTS.md`、`docs/`、execution plans 和 skills 应该如何分层，才能既节省上下文又保持可发现性？
- 对 agent 来说，什么程度的 UI、日志、trace、metrics 暴露才算“足够 legible”？
- 在高吞吐 agent 环境里，merge gate、review 和修复节奏应该如何重新设计？

## Current Synthesis

当前最清晰的模式是把软件工程问题重写为“环境设计问题”：

- 人类负责定义任务、约束、反馈回路和优先级。
- agent 负责在这些边界内执行实现、测试、修复和文档维护。
- 仓库本身必须成为可供 agent 导航和验证的 system of record。

因此，好的 harness engineering 不是依赖一份超长 prompt，而是把关键信息编码进 repo：短而稳定的入口文件、结构化 docs、机械化 lint、agent 能访问的可观测性，以及可持续的 cleanup 机制。

## Evidence Added

- [[openai-harness-engineering]] 描述了一个几乎完全由 Codex 生成代码的产品开发过程。
- [[openai-harness-engineering]] 强调 `AGENTS.md` 应充当目录入口，而不是巨大手册。
- [[openai-harness-engineering]] 展示了通过 CDP、日志、metrics、traces 和 worktree 隔离提升 agent legibility 的方法。
- [[openai-harness-engineering]] 说明了架构约束和 custom lint 在 agent-first 开发中的倍增作用。

## Tensions / Contradictions

- 更高吞吐要求更弱的阻塞式 merge gate，但这会把系统稳定性更多地转嫁给后续修复速度与观测能力。
- 仓库越为 agent 优化，可读性可能越偏离传统的人类风格；两者的平衡仍需长期验证。
- “把更多上下文塞进 repo”有助于 agent legibility，但也会提高文档维护成本和过时风险。

## Related Concepts

- [[agent-legibility]]

## Related Sources

- [[openai-harness-engineering]]

## Related Analyses

- [[from-research-wikis-to-harness-engineering]]

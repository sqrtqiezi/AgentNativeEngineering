---
type: concept
title: Agent Legibility
status: active
updated: 2026-04-09
tags:
  - concept
  - agents
  - legibility
---

# Agent Legibility

## Summary

`agent-legibility` 指的是一个环境对 agent 来说是否足够可读、可导航、可验证、可操作。它不等于“信息很多”，而是指关键信息是否以 agent 能发现、理解和执行的形式存在于上下文或仓库里。

## Why It Matters

当 agent 成为主要执行者时，任何不在 repo 中、不可查询、不可验证或不可交叉引用的知识，都等于不存在。提高 `agent-legibility` 能减少 agent 对临时提示词的依赖，让输出更稳定，也让后续运行可以复用之前沉淀的结构。

## Signals

- 入口文件短而稳定，例如 `AGENTS.md`
- 深层文档被分层组织，而不是堆成单一巨型说明
- UI、日志、指标、trace 或审查信息可以被 agent 直接访问
- 架构约束和 taste invariants 被编码成 lint、测试或其他机械化检查
- 高价值结果会回写到 repo，而不是停留在聊天里

## In This Vault

在当前仓库中，`agent-legibility` 主要体现在：

- `raw/`、`topics/`、`sources/`、`analyses/` 的分层
- `AGENTS.md` 作为 schema 入口
- `.base` 视图作为运营导航层
- `log.md` 和 maintenance reports 作为审计与恢复线索

## Related Topics

- [[llm-maintained-research-wikis]]
- [[harness-engineering]]

## Related Analyses

- [[from-research-wikis-to-harness-engineering]]

## Related Sources

- [[openai-harness-engineering]]
- [[obsidian-research-wiki-design]]

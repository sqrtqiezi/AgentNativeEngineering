---
title: Obsidian 研究型 Wiki 设计
date: 2026-04-09
status: draft
tags:
  - obsidian
  - research
  - skills
---

# Obsidian 研究型 Wiki 设计

## 目标

设计一个面向研究的 Obsidian 仓库，将 wiki 视为构建在原始资料之上的、由 LLM 持续维护的持久化知识层。

本设计基于 `llm-wiki.md`，并结合当前仓库 `.codex/skills/` 下已经存在的官方 skills 做了修订。

## 设计原则

1. 仓库以研究主题为中心，而不是以来源文件为中心。
2. 原始资料是不可变输入。
3. wiki 是持续维护的综合层，而不是临时检索缓存。
4. Agent 可以直接修改 wiki，但每次操作都必须留下可审计的痕迹。
5. 官方 Obsidian skills 负责底层能力，自定义 skills 只负责研究流程编排。

## 三层结构

### 原始资料层

位于 `raw/`。这些文件是事实来源，Agent 只能读取，不能重写。

建议子目录：

```text
raw/
├── papers/
├── web/
├── transcripts/
├── data/
└── assets/
```

### Wiki 层

位于面向主题的目录中。这一层是持续维护的综合知识层。

```text
topics/
sources/
analyses/
concepts/
```

### Schema 层

行为约束写在 `AGENTS.md` 中。它定义：

- 目录职责
- 页面类型
- 命名规则
- ingest/query/maintain 工作流
- 冲突处理规则
- 日志要求

## 推荐仓库结构

```text
/
├── AGENTS.md
├── index.md
├── log.md
├── raw/
│   ├── papers/
│   ├── web/
│   ├── transcripts/
│   ├── data/
│   └── assets/
├── topics/
├── sources/
├── analyses/
├── concepts/
├── views/
│   ├── topics.base
│   ├── sources.base
│   ├── review.base
│   └── open-questions.base
├── canvases/
│   ├── topic-maps/
│   └── argument-maps/
└── maintenance/
    └── lint-reports/
```

## 官方 Skills 的角色

`.codex/skills` 下的官方 skills 应被视为基础设施能力，而不是被自定义工作流 skill 重复实现。

### `obsidian-markdown`

用于：

- 所有 Obsidian Markdown 笔记的创建与编辑
- frontmatter 与 properties 规范
- wikilink 与 embed
- callout 与笔记结构

凡是编写 `topics/*.md`、`sources/*.md`、`analyses/*.md`、`index.md`、`log.md` 时，都应优先使用这一底层能力约束。

### `obsidian-bases`

用于：

- 仓库内动态数据库视图
- 审查看板
- 来源与主题表格
- open question 跟踪

这会直接改变设计：`index.md` 仍然有价值，但日常操作导航应逐步转移到 `views/` 下的 `.base` 文件。

### `json-canvas`

用于：

- 主题地图
- 论证地图
- 研究全景图

Canvas 应被视为一等研究产物，而不是可有可无的附加物。

### `obsidian-cli`

用于：

- 与运行中的 Obsidian vault 交互
- 搜索笔记
- 创建笔记
- 修改 properties
- 在 Obsidian 打开时验证渲染结果

如果 Obsidian 没有打开，流程必须能平稳回退到直接文件编辑。

### `defuddle`

用于：

- 从文章 URL 中提取干净的 Markdown 正文
- 降低网页来源的 token 消耗
- 在 ingest 前规范化网页内容

它只适用于标准网页，不适用于 PDF、本地 Markdown 文件或强依赖 JavaScript 的复杂应用界面。

## 修订后的 Skill 架构

不要再设计一堆重复 Obsidian 底层能力的自定义 skills。更合理的做法是使用少量自定义 skill 来编排官方 skills。

### 1. `obsidian-research-bootstrap`

用途：

- 初始化研究型 vault
- 创建目录骨架
- 创建核心 Markdown 模板
- 创建初始 `.base` 视图
- 创建起始 `.canvas` 模板
- 起草第一版 `AGENTS.md`

主要依赖：

- `obsidian-markdown`
- `obsidian-bases`
- `json-canvas`

### 2. `obsidian-research-ingest`

用途：

- 一次处理一个新来源
- 创建或更新 source note
- 将新发现分发到 topic pages
- 仅在复用价值足够时创建 concept notes
- 更新 `index.md`
- 追加 `log.md`
- 必要时更新相关 `.base` 和 `.canvas`

主要依赖：

- URL 来源用 `defuddle`
- 笔记写作用 `obsidian-markdown`
- Obsidian 正在运行时优先用 `obsidian-cli`

这个 skill 吸收了之前单独的 `source-intake` 设想。intake 仍然存在，但它是 ingest 内部的一个步骤，不再单独作为顶层流程 skill。

### 3. `obsidian-research-distill`

用途：

- 回答基于已有 wiki 的研究问题
- 跨 topic pages 与 source pages 做综合分析
- 将高价值回答沉淀到 `analyses/*.md`
- 将 analysis 回链到相关 topic pages
- 当推理结构重要时生成 argument map

主要依赖：

- `obsidian-markdown`
- `obsidian-cli`
- `json-canvas`

### 4. `obsidian-research-maintain`

用途：

- 对仓库做结构和内容 lint
- 识别陈旧结论、孤儿页、重复主题、缺失链接
- 暴露 open questions 与未标注冲突
- 输出维护报告
- 在低风险情况下自动修复

主要依赖：

- `obsidian-bases`
- `obsidian-cli`
- `obsidian-markdown`

## 工作流设计

### Ingest 工作流

1. 识别来源类型。
2. 如果来源是 URL，先用 `defuddle` 抽取干净 Markdown 到 `raw/web/`。
3. 读取来源并提取核心元信息。
4. 创建或更新 `sources/<source-slug>.md`。
5. 判断哪些 topic pages 需要更新。
6. 将新证据合并到一个或多个 `topics/*.md`。
7. 只有当某个概念跨主题反复出现且有稳定复用价值时，才创建 concept page。
8. 更新 `index.md`。
9. 将新的审计条目插入 `log.md` 顶部，使日志保持倒序。
10. 如果新来源实质性改变了主题结构或审查面，再更新相关 canvas 或 base view。

### Query 与 Distill 工作流

1. 优先读取 `index.md` 或相关 base views。
2. 读取相关 topic pages。
3. 仅在需要时再读取 supporting source pages 与已有 analyses。
4. 基于 wiki 输出有明确依据的回答。
5. 如果回答具有长期价值，则写入 `analyses/<analysis-slug>.md`。
6. 将 analysis 回链到受影响的 topic pages。
7. 将新的日志条目插入 `log.md` 顶部。

### Maintenance 工作流

1. 扫描结构问题。
2. 扫描内容漂移或未标注冲突。
3. 生成类似 `maintenance/lint-reports/YYYY-MM-DD-vault-lint.md` 的报告。
4. 对低风险问题直接修复。
5. 将本次维护记录插入 `log.md` 顶部。

## 导航策略

### `index.md`

保留 `index.md` 作为简洁的人类入口页面，用于展示：

- 当前主要研究主题
- 重要的近期分析
- 核心来源集合
- 指向主要 review 视图的入口

随着仓库增长，它不应继续承担唯一运营导航中心的职责。

### `.base` 视图

将 Bases 用作实时导航与审查界面。

#### `views/topics.base`

建议 properties：

- `title`
- `status`
- `updated`
- `source_count`
- `open_questions_count`
- `conflict_count`
- `needs_review`

建议用途：

- 查看各 topic 覆盖情况
- 按新鲜度排序
- 找出内容不足的主题
- 结合 review 状态查看哪些 topic 既重要又存在张力或待审问题

#### `views/sources.base`

建议 properties：

- `title`
- `source_kind`
- `created`
- `updated`
- `topics`
- `raw_path`
- `needs_review`

建议用途：

- 按来源类型筛选
- 审查近期 ingest 历史
- 找出某个 topic 关联的所有来源
- 追溯某条 source note 对应的原始归档文件

#### `views/review.base`

建议 properties：

- `title`
- `status`
- `updated`
- `conflict_count`
- `needs_review`

建议用途：

- 识别不稳定或过时区域
- 为维护工作排优先级

当前已验证的低风险做法是将 review queue 过滤为：

- `conflict_count > 0`
- `needs_review == true`

#### `views/open-questions.base`

建议用途：

- 集中暴露未解决问题
- 为后续研究选题排序

## Canvas 策略

### Topic Maps

对重要主题各维护一张 canvas，在视觉结构确实能提高理解时启用。

建议节点类别：

- topic 总览
- 子主题
- 关键来源
- 核心概念
- 未解决张力点

### Argument Maps

对高价值 analysis 创建论证图，尤其在推理结构本身值得长期复用时。

建议节点类别：

- 核心命题
- 支持证据
- 反证或限制
- open questions
- 影响与外推

## 页面模板

### Topic Page Template

模板中的尖括号内容表示创建页面时需要替换的占位符。

```md
---
type: topic
title: <Topic Title>
status: active
updated: YYYY-MM-DD
source_count: 0
open_questions_count: 0
conflict_count: 0
needs_review: false
tags:
  - topic
---

# <Topic Title>

## Summary

Current high-level synthesis for this topic.

## Key Questions

- 
- 

## Current Synthesis

Current stable understanding, framework, or working model.

## Evidence Added

Incremental evidence collected from source notes.

## Tensions / Contradictions

Conflicts, unresolved debates, and incompatible findings.

## Related Concepts

- [[concept-name]]

## Related Sources

- [[source-name]]

## Related Analyses

- [[analysis-name]]
```

### Source Page Template

```md
---
type: source
title: <Source Title>
source_kind: paper
created: YYYY-MM-DD
updated: YYYY-MM-DD
authors:
  - 
url:
raw_path:
topics:
  - 
needs_review: false
tags:
  - source
---

# <Source Title>

## Summary

Short summary of the source.

## Key Claims

- 
- 

## Useful Evidence

- 

## Relevance to Topics

How this source changes or supports topic pages.

## Caveats

Method limits, scope limits, sampling issues, or credibility concerns.

## Related Topics

- [[topic-name]]
```

### Analysis Page Template

```md
---
type: analysis
title: <Analysis Title>
created: YYYY-MM-DD
updated: YYYY-MM-DD
topics:
  - 
needs_review: false
tags:
  - analysis
---

# <Analysis Title>

## Question

What question this analysis answers.

## Short Answer

Brief conclusion.

## Reasoning

Integrated reasoning across sources and topic pages.

## Source Basis

- [[source-a]]
- [[source-b]]

## Implications

How this changes understanding of the topic.

## Follow-up Questions

- 
```

### Concept Page Template

当某个模式跨多个 topic、source 或 analysis 反复出现，并且值得被单独引用时，应将其提升为 concept page。

```md
---
type: concept
title: <Concept Title>
status: active
updated: YYYY-MM-DD
tags:
  - concept
---

# <Concept Title>

## Summary

该概念的简明定义。

## Why It Matters

为什么这个概念值得被单独跟踪。

## Signals

- 
- 

## In This Vault

这个概念在当前仓库中的具体体现。

## Related Topics

- [[topic-name]]

## Related Analyses

- [[analysis-name]]

## Related Sources

- [[source-name]]
```

## 日志设计

系统允许自动直接修改 wiki，但必须保证所有变更都可审计。

### `log.md`

`log.md` 应按时间倒序排列，最新记录放在最上面。

每条日志应尽量简洁且可解析。

示例：

```md
## [2026-04-09 14:20] ingest | Attention Is All You Need

- Added [[sources/attention-is-all-you-need]]
- Updated [[topics/transformer-architecture]]
- Updated [[topics/sequence-modeling]]
- Updated [[index]]
- Change type: new evidence
```

建议事件类型：

- `ingest`
- `query`
- `analysis`
- `lint`
- `schema`

建议将 `log.md` 视为面向人类审阅的倒序时间线。如果后续需要更强的机器可解析审计能力，可以额外增加一个正序 append-only 的 `logs/events.jsonl`，专门服务脚本和自动化工具。

## `AGENTS.md` 必须定义的内容

`AGENTS.md` 至少应明确以下规则。

### 作用范围

这是一个面向研究、以主题为中心的 wiki。

### 层级规则

- `raw/` 是不可变输入
- `topics/` 是主综合层
- `sources/` 保存来源级解读
- `analyses/` 保存高价值问题驱动的综合分析
- `concepts/` 是可选层，并应保持稀疏

### 命名规则

- 使用稳定 slug
- 避免同义词造成重复页面
- 优先更新已有 topic，而不是创建近似重复页

### Ingest 规则

- 必须先识别来源类型
- URL 来源应优先使用 `defuddle`
- 必须先创建 source note，再更新 topic
- 每次 ingest 都必须将新记录插入 `log.md` 顶部
- 只要影响可发现性，就应同步更新 `index.md`

### Query 规则

- 优先读取运营导航层
- 第一轮综合优先依赖 topic pages，而不是 raw sources
- 有长期价值的回答必须沉淀到 `analyses/`
- 与 query 或 analysis 相关的重要操作也应写入 `log.md` 顶部

### Conflict 规则

- 不允许静默覆盖旧结论
- 必须显式标记 tension
- 当证据未收敛时，保留不确定性

### Maintenance 规则

- 定期执行结构 lint 与内容 lint
- 用 Bases 暴露 review 队列
- 仅自动修复低风险问题，不应擅自改变核心含义
- 每次维护操作都应写入 `log.md` 顶部

### Tooling 规则

- 写笔记时使用 `obsidian-markdown`
- 做运营视图时使用 `obsidian-bases`
- 做 topic / argument map 时使用 `json-canvas`
- Obsidian 已打开时优先使用 `obsidian-cli`
- Obsidian 未打开时回退到直接文件编辑

## 最终建议

采用两层 skill 策略：

1. 官方 skills 提供 Obsidian 原生能力。
2. 自定义 skills 负责研究流程编排。

推荐的自定义 skill 集：

- `obsidian-research-bootstrap`
- `obsidian-research-ingest`
- `obsidian-research-distill`
- `obsidian-research-maintain`

这样结构更小、更可组合，也更符合仓库中已经具备的官方能力边界。

## 下一步

在这份设计获批后，下一步实现顺序应为：

1. 编写 `AGENTS.md`
2. 搭建 vault 目录骨架
3. 创建初始 `.base` 文件
4. 创建笔记模板
5. 按上述约定实现 4 个自定义 skills

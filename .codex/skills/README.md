# Obsidian Research Skills Pack

这是一套面向 Obsidian 研究型知识库的 skills 包。

它分成两层：

- 官方能力层
  - `obsidian-markdown`
  - `obsidian-bases`
  - `json-canvas`
  - `obsidian-cli`
  - `defuddle`
- 研究流程层
  - `obsidian-research-bootstrap`
  - `obsidian-research-ingest`
  - `obsidian-research-distill`
  - `obsidian-research-maintain`

## 目录结构

```text
.codex/skills/
├── README.md
├── obsidian-research-bootstrap/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── obsidian-research-ingest/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── obsidian-research-distill/
│   ├── SKILL.md
│   └── agents/openai.yaml
└── obsidian-research-maintain/
    ├── SKILL.md
    └── agents/openai.yaml
```

## 每个 Skill 的用途

### `obsidian-research-bootstrap`

用于初始化或重建研究型 vault 基础结构：

- `AGENTS.md`
- `index.md`
- `log.md`
- `templates/`
- `views/`
- `canvases/`

### `obsidian-research-ingest`

用于把新来源接入知识库：

- URL 抓取到 `raw/web/`
- source note 落到 `sources/`
- 主题更新到 `topics/`
- 必要时创建 `concepts/`
- 更新 `index.md`
- 在 `log.md` 顶部写入日志

### `obsidian-research-distill`

用于把一次高价值问题回答沉淀为长期资产：

- 读取 `index.md`、`.base`、topic pages
- 生成 `analyses/*.md`
- 回链到相关 topics
- 必要时生成 argument map

### `obsidian-research-maintain`

用于定期健康检查与低风险修补：

- 检查 orphan pages、冲突、陈旧结论、缺失回链
- 写入 `maintenance/lint-reports/`
- 更新 review 相关元数据
- 在 `log.md` 顶部记录维护事件

## 推荐使用顺序

首次建立仓库：

1. `obsidian-research-bootstrap`
2. `obsidian-research-ingest`
3. `obsidian-research-maintain`
4. `obsidian-research-distill`

日常使用：

1. 新资料进入时，用 `obsidian-research-ingest`
2. 需要做综合回答时，用 `obsidian-research-distill`
3. 定期清理和检查时，用 `obsidian-research-maintain`

## 依赖的官方 Skills

这套 skills 包假设以下官方 skills 已可用：

- `obsidian-markdown`
- `obsidian-bases`
- `json-canvas`
- `obsidian-cli`
- `defuddle`

如果这些官方 skills 缺失，自定义 skills 仍可作为流程参考，但部分链路会退化：

- 缺少 `defuddle` 时，URL 抽取链路不完整
- 缺少 `obsidian-bases` 时，`.base` 视图无法按预期维护
- 缺少 `obsidian-cli` 时，只能依赖文件级编辑，无法直接借助运行中的 Obsidian

## 已验证的链路

当前仓库已经真实跑过：

- `ingest`
  - 本地 markdown 来源
  - 真实网页 URL 来源
- `maintain`
  - lint report
  - 低风险结构修补
- `distill`
  - 跨 topic analysis
- `concept extraction`
  - 从多个 topics 和 analysis 中抽取 `agent-legibility`

## 关键约定

- `raw/` 只读，不回写
- `log.md` 必须倒序，最新记录插入顶部
- `topics/` 是主综合层
- `sources/`、`analyses/`、`concepts/` 是辅助层
- 高价值结果要回写到 repo，而不是留在聊天里

## 入口文件

如需理解整套设计，优先读这些文件：

- `/home/njin/AgentNativeEngineering/AGENTS.md`
- `/home/njin/AgentNativeEngineering/docs/2026-04-09-obsidian-research-wiki-design.md`
- `/home/njin/AgentNativeEngineering/index.md`

## 迁移到其他 Obsidian 仓库

如果要把这套 skills 包迁移到另一个 Obsidian 仓库，最小步骤如下。

### 1. 复制 skills 包

至少复制这些目录：

```text
.codex/skills/obsidian-research-bootstrap/
.codex/skills/obsidian-research-ingest/
.codex/skills/obsidian-research-distill/
.codex/skills/obsidian-research-maintain/
```

如果目标仓库里没有官方 Obsidian skills，也需要一并提供这些能力：

```text
.codex/skills/obsidian-markdown/
.codex/skills/obsidian-bases/
.codex/skills/json-canvas/
.codex/skills/obsidian-cli/
.codex/skills/defuddle/
```

### 2. 初始化目标仓库骨架

在目标仓库中至少准备这些路径：

```text
AGENTS.md
index.md
log.md
raw/
topics/
sources/
analyses/
concepts/
views/
templates/
canvases/
maintenance/lint-reports/
```

如果目标仓库还没有结构，优先运行 `obsidian-research-bootstrap` 来初始化。

### 3. 同步关键约定

迁移时不要只复制 skill 文件，还要同步这些核心约定：

- `log.md` 倒序，最新记录插入顶部
- `raw/` 只读
- `topics/` 是主综合层
- `sources/`、`analyses/`、`concepts/` 是辅助层
- 高价值结果需要回写到 repo，而不是停留在聊天中

### 4. 检查目标仓库是否满足依赖

至少检查：

- 是否存在 `.codex/skills/` 并能被当前 agent 发现
- 是否可用 `defuddle`
- 是否需要运行中的 Obsidian 和 `obsidian-cli`
- 是否希望启用 `.base` 视图和 `.canvas` 文件

如果目标环境没有 `defuddle`，网页 URL ingest 链路会退化为手动抓取正文。

### 5. 推荐的首次验证顺序

迁移完成后，建议按这个顺序做一次最小验证：

1. 运行 `obsidian-research-bootstrap`
2. ingest 一篇本地 markdown 来源
3. ingest 一篇真实网页 URL 来源
4. 运行一次 `obsidian-research-maintain`
5. 运行一次 `obsidian-research-distill`
6. 如果出现跨 topic 共性，再创建第一个 concept note

### 6. 最小复制命令示例

如果两个仓库都在同一台机器上，可以直接复制：

```bash
cp -R /path/to/source-repo/.codex/skills/obsidian-research-* /path/to/target-repo/.codex/skills/
```

如果目标仓库尚未存在 `.codex/skills/`，先创建目录：

```bash
mkdir -p /path/to/target-repo/.codex/skills
```

### 7. 迁移后的第一批人工检查

迁移后建议人工检查以下内容是否与目标仓库匹配：

- topic 命名风格
- source 类型枚举
- `views/*.base` 是否引用了目标仓库实际存在的 frontmatter
- `AGENTS.md` 是否仍然符合目标领域
- concept 的创建阈值是否需要调整

如果目标仓库不是研究型专题库，而是团队 wiki、项目仓库或个人笔记库，应优先修改 `AGENTS.md` 和模板，再开始 ingest。

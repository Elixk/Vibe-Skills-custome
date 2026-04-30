# Vibe-Skills custom fork 管理、分类与生产工作流总览

Updated: 2026-04-29

## 这份文档现在是什么

这个文件是当前 `custom` fork 的根目录中文总览入口，基于：

- 上游基线：`Vibe-Skills 3.1.0`
- 当前分支：`custom`
- 当前策略：保留 upstream 3.1.x 的 runtime / router / install / check / version-governance 基线，只叠加个人 custom layer

它不再沿用旧 `3.0.0` 的项目快照写法，也不再在根目录维护一份冗长的全技能静态清单。现在它承担四个作用：

1. 说明当前 fork 的定位；
2. 总结目前所有 skill 的类别与用途；
3. 规划当前可以规范化落地的初步生产工作流；
4. 给出按领域采用和使用的方式。

## 当前 fork 的核心定位

### 1. 这是一个个人维护的 custom fork

目标不是回写官方，而是：

- 让你自己长期可用；
- 方便继续接收 upstream 新版本；
- 把个人定制尽量放在可审计、可迁移的增量层里。

### 2. 当前 custom layer 已经迁完四波

已迁移内容包括：

- 核心自用技能
- 学术 / 论文工作流
- Obsidian / Zotero 知识库工作流
- 开发者工作流增强

当前更准确的状态文档见：

- [docs/custom-fork-current-state.md](./docs/custom-fork-current-state.md)
- [docs/custom-migration-inventory.md](./docs/custom-migration-inventory.md)
- [docs/custom-migration-verification.md](./docs/custom-migration-verification.md)

### 3. 管理 skill 和安装 skill 是两件不同的事

#### 仓库维护面

决定这个 fork 里“有哪些 skill、能不能被 canonical router 命中”的核心面是：

- `bundled/skills`
- `config/pack-manifest.json`
- `config/skill-keyword-index.json`
- `config/skill-routing-rules.json`
- `config/skills-lock.json`
- `config/capability-catalog.json`

#### 宿主安装面

决定你在本机哪个 AI 客户端里能不能实际调用 `vibe` 的，是宿主安装路径和 host lane。

当前公开宿主仍是：

- `codex`
- `claude-code`
- `cursor`
- `windsurf`
- `openclaw`
- `opencode`

## 目前所有 skill 的类别与用途总图

下面不是逐个 skill 罗列，而是按“能力族”总结当前 skill 平面。这样更适合长期维护和按领域采用。

| 类别 | 主要用途 | 代表 skill / 能力面 | 典型产物 |
| --- | --- | --- | --- |
| 受治理运行时与编排 | 冻结需求、生成计划、分阶段执行、验证和清理 | `vibe`、`brainstorming`、`writing-plans`、`systematic-debugging`、`verification-before-completion` | requirement、plan、execution proof、cleanup receipt |
| 通用软件工程 | 编码、重构、调试、代码评审、测试、CI 修复 | `code-review*`、`gh-fix-ci`、`git-workflow`、`verification-loop`、`hook-development` | 代码变更、测试结果、review fix、提交说明 |
| 前端 / 设计 / Web 体验 | 页面构建、交互实现、设计落地、UI 评估、Web 验证 | `figma`、`figma-implement-design`、`playwright`、`ui-ux-pro-max`、`webapp-testing` | 页面、组件、交互检查、截图验证 |
| AI / ML / 数据科学 | 模型训练、评估、实验分析、算法实现 | `senior-ml-engineer`、`transformers`、`pytorch-lightning`、`algorithm-engineer-dualstack`、`results-analysis` | 训练脚本、实验报告、算法方案、分析结论 |
| 科研 / 文献 / 论文生产 | 检索论文、写作、投稿、回复审稿、验引、图表 | `arxiv-translator`、`research-ideation`、`ml-paper-writing`、`citation-verification`、`review-response`、`publication-chart-skill` | 文献综述、论文草稿、回复信、图表、引用检查 |
| 数据分析与可视化 | 清洗数据、EDA、统计分析、可视化输出 | `exploratory-data-analysis`、`statistical-analysis`、`matplotlib`、`plotly`、`seaborn` | 分析报告、图表、统计结论 |
| 文档 / Office / 多媒体 | 处理 PDF、PPT、DOCX、表格，以及图像/截图/视频类内容 | `docx`、`pdf`、`pptx`、`spreadsheet`、`imagegen`、`screenshot`、`video-studio` | 文档、演示文稿、截图、图片、视频素材 |
| 知识库与项目记忆 | 项目日志、研究日志、知识网络、Zotero / Obsidian 协同 | `obsidian-project-memory`、`obsidian-research-log`、`obsidian-synthesis-map`、`zotero-obsidian-bridge` | 项目记忆库、研究日志、知识图谱、笔记结构 |
| 检索 / 搜索 / 提示资产 | 深度检索、Prompt 资产复用、资料定位 | `prompt-library`、`ai-search-hub`、`research-lookup`、`documentation-lookup`、`openai-docs` | prompt 资产、检索结果、资料引用、FAQ 入口 |
| 部署 / 宿主 / MCP / 集成 | 安装、升级、宿主接入、工具/MCP 对接、插件结构 | `skill-installer`、`mcp-builder`、`plugin-structure`、安装与 adapter 面 | 安装状态、接入脚本、配置面、集成说明 |
| 垂直领域专业能力 | 生物信息、金融、实验室平台、量子、工程模拟等 | `scanpy`、`biopython`、`fred-economic-data`、`qiskit`、`simpy` 等 | 领域分析结果、实验流程、专业计算输出 |
| 执行强化与流程纪律 | 强制推进、强化节奏、子模式切换、流程治理辅助 | `pua` 体系、`p7/p9/p10`、`yes`、`mama`、`pro` | 高强度执行、策略拆解、管理节奏、过程控制 |

## 当前最适合“规范初步生产”的能力域

从当前 3.1.0 基线加上你已经迁入的 custom layer 来看，下面四个域已经最适合作为“初步生产体系”来规范使用。

### 1. 软件研发交付域

适合：

- 日常编码、重构、修 bug
- Web 页面与交互验证
- Git 工作流与验证闭环
- Hook / 脚本 / workflow 辅助开发

这个域的优势在于：治理闭环清楚，验证方式明确，宿主适配最成熟，尤其在 `codex` lane 下最好用。

### 2. 科研与论文生产域

适合：

- 文献筛选与翻译
- 研究构思与实验结果分析
- 论文初稿、图表、引用核查、审稿回复

这个域是当前 custom fork 最有个性化价值的部分之一，已经不是通用 upstream 能完全替代的层。

### 3. 知识库与项目记忆域

适合：

- 长周期项目记录
- 研究日志、实验日志、知识图谱
- Obsidian / Zotero 一体化沉淀

这个域让任务不是“一次性完成”，而是变成可持续积累的工程和研究资产。

### 4. Skill 维护与体系扩展域

适合：

- 自己继续新增 skill
- 调整路由、关键词、候选 pack
- 做 route smoke 和回归保护

这部分决定你这个 fork 能不能持续演进，而不是每次都重新从旧版本搬东西。

## 可以规范化落地的初步生产工作流

这里的“生产工作流”不是指企业 ERP，而是指目前已经可以被规范使用、重复执行、可验证交付的体系化 workflow。

### 工作流 1：通用软件研发交付流

适用领域：

- 后端开发
- 前端 / Web 应用
- 脚本工具
- 仓库维护

推荐路径：

1. 使用 `$vibe` / `/vibe` 进入受治理 runtime
2. 冻结 requirement 和 plan
3. 根据任务自动或显式引入：
   - 工程 skill
   - 前端 / 测试 skill
   - Git / verification skill
4. 实施后做验证、回归和清理
5. 在 `logs/tasks/` 留任务日志

典型组合：

- `vibe` + `git-workflow` + `verification-loop`
- Web 任务再叠加 `ui-ux-pro-max` 或 `webapp-testing`
- 需要强推进时再加 `pua` 体系

典型产物：

- requirement / plan
- 代码改动
- 测试或 smoke 证据
- 任务日志

### 工作流 2：科研到论文交付流

适用领域：

- 文献调研
- 算法实验
- 论文写作
- 投稿与回复审稿

推荐路径：

1. 用 `vibe` 冻结研究目标和交付物
2. 用检索/文献 skill 做资料进入
3. 用实验分析 / 图表 / 论文写作 skill 形成正文
4. 用引用核查、self-review、review-response 做后处理
5. 将结果沉淀到知识库或任务日志

典型组合：

- `vibe` + `ai-search-hub` / `arxiv-translator`
- `results-analysis` + `publication-chart-skill`
- `ml-paper-writing` + `citation-verification` + `paper-self-review`

典型产物：

- 文献摘要
- 实验结论
- 图表
- 论文草稿
- 引用核查结果
- 回复审稿文本

### 工作流 3：知识库与项目记忆沉淀流

适用领域：

- 长周期项目
- 研究项目
- 多轮开发任务
- 个人知识系统建设

推荐路径：

1. 在任务开始时确定是否需要长期记忆沉淀
2. 执行阶段按项目、研究、实验、文献四类日志分别记录
3. 用 Obsidian skill 做结构化整理、链接和 synthesize
4. 必要时与 Zotero 工作流联动
5. 在后续任务里复用已有上下文，而不是重新说明背景

典型组合：

- `vibe` + `obsidian-project-memory`
- `obsidian-research-log` / `obsidian-experiment-log`
- `obsidian-synthesis-map` + `zotero-obsidian-bridge`

典型产物：

- 项目记忆库
- 研究日志
- 实验记录
- 知识链接图

### 工作流 4：Skill 维护与接入流

适用领域：

- 新增 custom skill
- 路由调优
- 接入第三方 skill
- 为新领域准备基础设施

推荐路径：

1. 先判断该 skill 是否值得迁或新建
2. 将 skill 放到 `bundled/skills/<skill-id>/`
3. 接入 `pack-manifest`、`keyword-index`、`routing-rules`
4. 重建 `skills-lock.json`
5. 跑 JSON parse、脚本 smoke、route smoke、回归保护
6. 更新迁移文档和任务日志

典型组合：

- `vibe`
- `custom-skill-onboarding-and-verification-guide`
- `skill-routing-and-complex-skill-integration-guide-zh`
- 需要脚手架时再用 `skill-creator`

典型产物：

- 新 skill 目录
- 路由配置
- 验证记录
- 迁移清单和任务日志

## 当前推荐的标准使用方式

### 统一入口

公开入口仍然只建议：

- `vibe`
- `vibe-upgrade`

对用户来说，`$vibe`、`/vibe`、agent 内部触发 `vibe` 都应理解成同一个 governed runtime，而不是不同系统。

### 最小输入模板

如果你想让系统更稳定，任务描述里最好明确这五件事：

1. 目标是什么
2. 最终交付物是什么
3. 范围在哪里
4. 约束是什么
5. 怎样算完成

例如：

```text
请基于这个仓库修复前端回归，最终交付可运行页面和验证结果，范围只限 dashboard 模块，不要动安装脚本，完成标准是 smoke test 通过。$vibe
```

### 按领域触发的写法

#### 软件研发

```text
请先冻结需求并拆执行计划，然后修改这个模块并完成验证。$vibe
```

#### 科研 / 论文

```text
请围绕这个课题做文献筛选、实验结果分析，并产出论文草稿结构。$vibe
```

#### 知识库沉淀

```text
请把这个项目当前状态整理成 Obsidian 项目记忆、研究日志和后续待办。$vibe
```

#### Skill 扩展

```text
请以当前 3.1.0 custom fork 为基线，新增这个 skill，接入路由并完成验证记录。$vibe
```

### 什么时候显式点名 specialist

如果任务已经非常明确，或者你想限制执行范围，可以在 `vibe` 之外显式提 specialist 名称，例如：

- `$vibe` + `webapp-testing`
- `$vibe` + `citation-verification`
- `$vibe` + `obsidian-project-memory`

原则是：

- `vibe` 仍拥有 runtime authority
- specialist 只是在冻结 requirement / plan 后作为有边界的执行单元加入
- 不再新开第二个 requirement 或第二套 plan

## 建议采用领域

### 强推荐先采用

- 软件研发与仓库维护
- 科研写作与实验分析
- Obsidian / Zotero 知识沉淀
- Skill 维护与扩展

### 可逐步扩展采用

- 前端体验设计
- 数据分析与可视化
- 文档 / Office / 演示文稿工作流
- 垂直领域专业分析

### 暂不建议一开始就重度依赖

- 你还没有明确宿主边界、安装路径和验证流程时
- 你希望把所有领域都一次性塞进同一套 prompt 时
- 你还没有建立任务日志和验证习惯时

## 领域 -> 推荐 workflow -> 推荐 specialist 组合速查表

这一节的目标很直接：给你一张能实际拿来显式调用的组合表。

使用原则：

- 统一由 `$vibe` / `/vibe` 负责 governed runtime；
- specialist 作为有边界的执行单元加入，不替代 `vibe`；
- 当任务目标已经很明确时，显式点名 specialist 可以减少路由漂移；
- specialist 组合不求越多越好，而求和交付物最匹配。

### 推荐组合矩阵

| 领域 | 推荐 workflow | 推荐 specialist 组合 | 适合的明确交付物 |
| --- | --- | --- | --- |
| 仓库维护 / 通用开发 | 通用软件研发交付流 | `vibe` + `git-workflow` + `verification-loop` | 代码改动、验证结果、任务日志 |
| 前端页面实现 | 通用软件研发交付流 | `vibe` + `ui-ux-pro-max` + `webapp-testing` | 页面、交互、截图/测试证据 |
| 设计稿到实现 | 前端交付流 | `vibe` + `figma-implement-design` + `ui-ux-pro-max` + `webapp-testing` | 还原页面、交互实现、回归验证 |
| Hook / 开发辅助脚本 | 通用软件研发交付流 | `vibe` + `hook-development` + `verification-loop` + `git-workflow` | hook、脚本、语法检查、回归记录 |
| Python / 环境 / 包管理 | 通用软件研发交付流 | `vibe` + `uv-package-manager` + `verification-loop` | 依赖调整、环境脚本、验证输出 |
| 算法研发 / 复现 | 科研到论文交付流 或 软件研发交付流 | `vibe` + `algorithm-engineer-dualstack` + `results-analysis` | 算法实现、消融分析、实验结论 |
| 文献检索与快速翻译 | 科研到论文交付流 | `vibe` + `ai-search-hub` + `arxiv-translator` | 论文候选、摘要、中文理解稿 |
| 论文初稿生产 | 科研到论文交付流 | `vibe` + `ml-paper-writing` + `citation-verification` + `paper-self-review` | 论文大纲、正文草稿、引用核查、自审意见 |
| 实验结果到图表 / 报告 | 科研到论文交付流 | `vibe` + `results-analysis` + `publication-chart-skill` + `results-report` | 结果分析、图表、报告段落 |
| 回复审稿 / 投稿后处理 | 科研到论文交付流 | `vibe` + `review-response` + `paper-self-review` + `citation-verification` | 回复审稿信、修改说明、引用复核 |
| 研究构思 / 课题探索 | 科研到论文交付流 | `vibe` + `research-ideation` + `ai-search-hub` + `prompt-library` | 研究问题、方向比较、prompt 资产 |
| 项目记忆沉淀 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-project-memory` + `obsidian-project-lifecycle` | 项目记忆、阶段状态、后续待办 |
| 研究日志沉淀 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-research-log` + `obsidian-literature-workflow` | 研究日志、文献记录、阅读结构 |
| 实验日志沉淀 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-experiment-log` + `results-analysis` | 实验记录、参数与结论归档 |
| 知识图谱 / 主题归纳 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-synthesis-map` + `obsidian-link-graph` + `zotero-obsidian-bridge` | 主题地图、链接关系、文献桥接 |
| Prompt / 检索资产整理 | 知识沉淀流 或 skill 维护流 | `vibe` + `prompt-library` + `ai-search-hub` | prompt 资产库、检索模板、资料入口 |
| 新增 custom skill | Skill 维护与接入流 | `vibe` + `skill-creator` + `git-workflow` + `verification-loop` | skill 目录、路由接入、验证记录 |
| skill 路由调优 / 迁移 | Skill 维护与接入流 | `vibe` + `git-workflow` + `verification-loop` + 目标领域 specialist | 配置改动、route smoke、回归证据 |

### 如何选组合

#### 1. 先按交付物选，不要先按 skill 名字选

如果你要的是：

- 页面与交互：优先 `ui-ux-pro-max` / `webapp-testing`
- 论文草稿：优先 `ml-paper-writing` / `citation-verification`
- 项目记忆：优先 `obsidian-project-memory`
- 路由接入：优先 `skill-creator` / `verification-loop`

#### 2. 同一轮尽量只点 2 到 4 个 specialist

太多 specialist 会让执行面变宽，降低计划收敛速度。多数场景建议：

- 1 个 runtime：`vibe`
- 1 到 3 个 specialist

#### 3. 让组合覆盖完整链条

一个好组合通常同时覆盖：

- 生产：写、做、实现
- 验证：测、审、核查
- 沉淀：日志、文档、记忆

例如论文流里，`ml-paper-writing` 负责生产，`citation-verification` 和 `paper-self-review` 负责验证。

## 显式调用模板

下面这些写法可以直接复制后改需求。

### 软件研发

```text
请基于当前仓库冻结需求、拆执行计划，完成这个模块的改动，并用 git 工作流和验证闭环收口。$vibe git-workflow verification-loop
```

### 前端页面实现

```text
请基于现有页面实现这个新界面，兼顾交互细节，并做 Web 侧验证。$vibe ui-ux-pro-max webapp-testing
```

### 设计稿到实现

```text
请根据设计稿拆解实现路径，完成页面落地，并做交互与回归验证。$vibe figma-implement-design ui-ux-pro-max webapp-testing
```

### 算法研发 / 复现

```text
请基于这个任务先冻结需求和实验目标，再完成算法实现与结果分析。$vibe algorithm-engineer-dualstack results-analysis
```

### 文献检索与翻译

```text
请围绕这个研究问题先检索关键论文，再做快速翻译和整理。$vibe ai-search-hub arxiv-translator
```

### 论文初稿

```text
请围绕当前研究结果产出论文初稿结构、正文草稿，并做引用核查和自审。$vibe ml-paper-writing citation-verification paper-self-review
```

### 实验结果到图表 / 报告

```text
请把这些实验结果整理成分析结论、图表和可写入论文的结果段落。$vibe results-analysis publication-chart-skill results-report
```

### 回复审稿

```text
请基于审稿意见生成回复草稿，并检查引用与自洽性。$vibe review-response paper-self-review citation-verification
```

### 项目记忆沉淀

```text
请把这个项目当前状态沉淀成可持续维护的项目记忆和后续阶段计划。$vibe obsidian-project-memory obsidian-project-lifecycle
```

### 研究日志沉淀

```text
请把今天的研究推进整理成研究日志，并把文献工作流一并串起来。$vibe obsidian-research-log obsidian-literature-workflow
```

### 知识图谱与文献桥接

```text
请把这批主题、笔记和文献整理成可导航的知识图谱。$vibe obsidian-synthesis-map obsidian-link-graph zotero-obsidian-bridge
```

### 新增 custom skill

```text
请以当前 3.1.0 custom fork 为基线，新建这个 skill，完成路由接入、验证和记录。$vibe skill-creator git-workflow verification-loop
```

## 组合使用边界

- `vibe` 负责 requirement、plan、execution、cleanup 的治理闭环。
- specialist 负责在特定子问题上给出更强的执行能力。
- 如果组合里有多个 specialist，优先让它们围绕同一个交付物收敛，而不是各自开题。
- 不要把显式组合写成第二套 runtime；仍然只有一个 governed 入口。

## 按目标产物反推组合速查表

如果你不是从“领域”出发，而是从“这次到底要交付什么”出发，下面这张表更直接。

核心原则：

- 先锁定最终产物；
- 再选最短 workflow；
- 最后补足生产、验证、沉淀这三类 specialist；
- 默认仍由 `vibe` 承担 requirement / plan / execution / cleanup 的治理闭环。

### 产物 -> 推荐组合矩阵

| 目标产物 | 推荐 workflow | 推荐 specialist 组合 | 说明 |
| --- | --- | --- | --- |
| 代码改动 + 验证结果 | 通用软件研发交付流 | `vibe` + `git-workflow` + `verification-loop` | 默认开发闭环，适合大多数仓库改动 |
| 前端页面 / 新界面 | 通用软件研发交付流 | `vibe` + `ui-ux-pro-max` + `webapp-testing` | 同时覆盖实现与 Web 侧验证 |
| 设计稿还原页面 | 前端交付流 | `vibe` + `figma-implement-design` + `ui-ux-pro-max` + `webapp-testing` | 适合从 Figma 或设计说明落地 |
| hook / 脚本 / 自动化小工具 | 通用软件研发交付流 | `vibe` + `hook-development` + `verification-loop` + `git-workflow` | 适合需要脚本语法和回归闭环的任务 |
| Python 环境 / 依赖方案 | 通用软件研发交付流 | `vibe` + `uv-package-manager` + `verification-loop` | 适合依赖调整、环境修复、包管理方案 |
| 算法实现 + 实验结论 | 科研到论文交付流 | `vibe` + `algorithm-engineer-dualstack` + `results-analysis` | 适合复现、消融、算法实验推进 |
| 文献候选列表 + 摘要 | 科研到论文交付流 | `vibe` + `ai-search-hub` + `arxiv-translator` | 适合课题冷启动与资料进入 |
| 论文大纲 + 正文草稿 | 科研到论文交付流 | `vibe` + `ml-paper-writing` + `paper-self-review` | 先产出结构和正文，再做内部校读 |
| 论文草稿 + 引用核查 | 科研到论文交付流 | `vibe` + `ml-paper-writing` + `citation-verification` + `paper-self-review` | 适合进入较正式提交前的稿件状态 |
| 实验图表 + 结果段落 | 科研到论文交付流 | `vibe` + `results-analysis` + `publication-chart-skill` + `results-report` | 适合从 raw result 到 paper-ready 段落 |
| 回复审稿信 + 修改说明 | 科研到论文交付流 | `vibe` + `review-response` + `paper-self-review` + `citation-verification` | 适合 revision 阶段 |
| 研究方向比较 / 课题构思 | 科研到论文交付流 | `vibe` + `research-ideation` + `ai-search-hub` + `prompt-library` | 适合开题、选题、方向比较 |
| 项目记忆库 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-project-memory` + `obsidian-project-lifecycle` | 适合项目状态、阶段计划、长期维护 |
| 研究日志 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-research-log` + `obsidian-literature-workflow` | 适合持续研究推进 |
| 实验记录 / 实验日志 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-experiment-log` + `results-analysis` | 适合记录实验参数、过程和结论 |
| 知识图谱 / 主题地图 | 知识库与项目记忆沉淀流 | `vibe` + `obsidian-synthesis-map` + `obsidian-link-graph` + `zotero-obsidian-bridge` | 适合主题组织与文献桥接 |
| prompt 资产库 / 检索模板 | 知识沉淀流 或 skill 维护流 | `vibe` + `prompt-library` + `ai-search-hub` | 适合复用 prompt 与检索套路 |
| 新 skill 目录 + 路由接入 + 验证记录 | Skill 维护与接入流 | `vibe` + `skill-creator` + `git-workflow` + `verification-loop` | 适合新增自用 skill |
| 路由调优 + 回归验证 | Skill 维护与接入流 | `vibe` + `verification-loop` + `git-workflow` + 目标领域 specialist | 适合调整 pack、keyword、routing rule |

### 如何用这张表

#### 1. 一次只盯一个主产物

如果这轮任务主要产出是：

- 页面：按页面组合走
- 论文草稿：按论文组合走
- 项目记忆：按记忆组合走
- 新 skill：按 skill 接入组合走

不要在同一条 prompt 里同时要求“写论文 + 做前端 + 整知识库”，除非你明确要一个 XL 级多波次任务。

#### 2. 产物组合要覆盖三个面

一个稳定组合最好覆盖：

- 生产：谁负责做出来
- 验证：谁负责测 / 审 / 核对
- 沉淀：谁负责记住或落盘

例如：

- 论文草稿：`ml-paper-writing` 生产，`citation-verification` / `paper-self-review` 验证
- 页面交付：`ui-ux-pro-max` 生产，`webapp-testing` 验证
- 新 skill：`skill-creator` 生产，`verification-loop` 验证，`git-workflow` 收口

#### 3. specialist 数量仍然要克制

最常见的合理形态仍是：

- `vibe`
- 2 到 4 个 specialist

超过这个数量，除非你明确希望它是一个大任务编排，不然通常会让执行面变得松散。

## 按目标产物的显式调用模板

### 要代码改动 + 验证结果

```text
请基于当前仓库冻结需求、拆执行计划，完成代码改动并给出验证结果。$vibe git-workflow verification-loop
```

### 要前端页面 / 新界面

```text
请实现这个页面并完成交互与 Web 验证，最终交付页面和验证证据。$vibe ui-ux-pro-max webapp-testing
```

### 要设计稿还原页面

```text
请根据设计稿完成页面落地，并用 Web 验证收口。$vibe figma-implement-design ui-ux-pro-max webapp-testing
```

### 要 hook / 自动化脚本

```text
请完成这个 hook 或自动化脚本，并给出必要的验证结果。$vibe hook-development verification-loop git-workflow
```

### 要算法实现 + 实验结论

```text
请围绕这个算法任务完成实现、实验分析和结论整理。$vibe algorithm-engineer-dualstack results-analysis
```

### 要论文候选列表 + 摘要

```text
请先检索这个方向的关键论文，并整理摘要和中文理解。$vibe ai-search-hub arxiv-translator
```

### 要论文大纲 + 正文草稿

```text
请围绕当前研究结果产出论文大纲和正文草稿，并做一次自审。$vibe ml-paper-writing paper-self-review
```

### 要论文草稿 + 引用核查

```text
请产出论文草稿，并完成引用核查和自审。$vibe ml-paper-writing citation-verification paper-self-review
```

### 要实验图表 + 结果段落

```text
请把这些实验结果整理成图表、分析结论和可写入论文的结果段落。$vibe results-analysis publication-chart-skill results-report
```

### 要回复审稿信

```text
请基于审稿意见生成回复草稿，并检查引用和自洽性。$vibe review-response paper-self-review citation-verification
```

### 要项目记忆库

```text
请把这个项目当前状态沉淀成项目记忆、阶段状态和后续待办。$vibe obsidian-project-memory obsidian-project-lifecycle
```

### 要研究日志

```text
请把今天的研究推进整理成研究日志，并串起相关文献记录。$vibe obsidian-research-log obsidian-literature-workflow
```

### 要实验日志

```text
请把这次实验过程、参数和结论沉淀成结构化实验记录。$vibe obsidian-experiment-log results-analysis
```

### 要知识图谱 / 主题地图

```text
请把这些主题、笔记和文献整理成可导航的知识图谱。$vibe obsidian-synthesis-map obsidian-link-graph zotero-obsidian-bridge
```

### 要新 skill 目录 + 路由接入 + 验证记录

```text
请以当前 3.1.0 custom fork 为基线，新建这个 skill，接入路由并完成验证和记录。$vibe skill-creator git-workflow verification-loop
```

### 要路由调优 + 回归验证

```text
请调整这个 skill 的路由命中策略，并给出回归验证结果。$vibe verification-loop git-workflow <目标领域 specialist>
```

## 当前安装判断口径

不要再用旧文档里的模糊“安装成功”说法。现在至少分开判断：

- `installed locally`
- `vibe host-ready`
- `mcp native auto-provision attempted`
- 每个 MCP 的 `host-visible readiness`
- `online-ready`

`$vibe` 或 `/vibe` 只代表 governed runtime 入口可用，不等于插件、provider、MCP、在线增强能力全部完成。

## 当前宿主侧的实际边界

### Codex

- 当前最强的 governed lane 仍是 `codex`
- 如果目标是让当前 Codex 直接发现 `$vibe`，默认目标根必须是实际 `~/.codex`
- `Codex Desktop` 没有单独 host id，仍沿用 `codex` lane

### Cursor

- 当前仍是 `preview-guidance path`
- 不应把 Cursor 写成与 `codex` 同级的 fully governed closure
- 默认目标根是实际 `~/.cursor`

### 其他宿主

- `claude-code`：supported install/use path with bounded managed closure
- `windsurf`：runtime-core path
- `openclaw`：preview runtime-core adapter path
- `opencode`：preview-guidance adapter path

## 当前 skill 管理建议

如果你继续维护这个 fork，建议遵守这条最小闭环：

1. skill 落在 `bundled/skills/<skill-id>/`
2. 接入 `pack-manifest`、`keyword-index`、`routing-rules`
3. 重建 `skills-lock.json`
4. 跑 JSON parse、脚本 smoke、route smoke、回归 prompt
5. 写 `logs/tasks/` 任务日志

不要再把旧 3.0.0 的“复制目录即完成”当作接入标准。

## 当前推荐阅读入口

### 如果你要理解这个 fork 现在处于什么状态

先看：

0. [全部Skill分类与用途总表.md](./全部Skill分类与用途总表.md)

1. [docs/custom-fork-current-state.md](./docs/custom-fork-current-state.md)
2. [docs/custom-migration-inventory.md](./docs/custom-migration-inventory.md)
3. [docs/custom-migration-verification.md](./docs/custom-migration-verification.md)

### 如果你要安装或更新

先看：

1. [docs/skills-management-and-installation-guide-zh.md](./docs/skills-management-and-installation-guide-zh.md)
2. [docs/install/one-click-install-release-copy.md](./docs/install/one-click-install-release-copy.md)
3. [docs/install/recommended-full-path.md](./docs/install/recommended-full-path.md)
4. [docs/cold-start-install-paths.md](./docs/cold-start-install-paths.md)

### 如果你要看宿主专用说明

- Cursor： [docs/install/cursor-smart-installation-guide-zh.md](./docs/install/cursor-smart-installation-guide-zh.md)
- Codex CLI： [docs/install/codex-cli-smart-installation-guide-zh.md](./docs/install/codex-cli-smart-installation-guide-zh.md)
- Codex 桌面版： [docs/install/codex-desktop-smart-installation-guide-zh.md](./docs/install/codex-desktop-smart-installation-guide-zh.md)

### 如果你要继续新增 / 迁移 / 验证 skill

先看：

- [docs/custom-skill-onboarding-and-verification-guide.md](./docs/custom-skill-onboarding-and-verification-guide.md)
- [docs/skill-routing-and-complex-skill-integration-guide-zh.md](./docs/skill-routing-and-complex-skill-integration-guide-zh.md)
- [docs/install/custom-workflow-onboarding.md](./docs/install/custom-workflow-onboarding.md)

## 不应该继续沿用的旧口径

- 根目录维护一份过时的全技能长清单
- 把 repo 维护面和宿主安装面混写
- 把 `Codex Desktop` 写成单独 host
- 把 `Cursor` preview 路径描述成 fully closed lane
- 把宿主目录的 `skills/custom` 接入方式误写成 repo 主维护方式
- 在安装文档里要求用户贴 API key、provider URL、模型名

## 当前文档分工

为避免以后继续堆一份“大而全但很快过期”的根文档，当前建议分工如下：

- 根目录这个文件：入口总览 + 分类体系 + 生产工作流
- 全部Skill分类与用途总表.md：全量 skill 分类与用途台账
- `docs/custom-fork-current-state.md`：当前分支状态
- `docs/custom-migration-*`：迁移清单与验证记录
- `docs/skills-management-and-installation-guide-zh.md`：安装与管理总览
- `docs/skill-routing-and-complex-skill-integration-guide-zh.md`：智能路由与复杂 skill 接入
- `docs/install/*smart-installation-guide-zh.md`：宿主专页
- `docs/custom-skill-onboarding-and-verification-guide.md`：仓库维护者接入指南

## 下一步建议

当前最合理的后续动作是：

1. 审查 cumulative diff
2. 决定文档波次和 skill 迁移波次如何切 commit
3. 提交并 push `custom`
4. 以后接收 upstream 版本时，继续保留这种“upstream 基线 + custom 增量层”的维护方式





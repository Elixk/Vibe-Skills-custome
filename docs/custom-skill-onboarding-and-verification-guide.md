# Custom Skill Onboarding And Verification Guide

Updated: 2026-04-29

## 适用范围

这份指南只面向“维护这个 3.1.0 custom fork 的仓库作者”。

它不描述宿主安装目录下的 `skills/custom` / `config/custom-workflows.json` 接入方式。那是安装后用户侧的 custom workflow 接入路径，见：

- [`docs/install/custom-workflow-onboarding.md`](./install/custom-workflow-onboarding.md)

本指南描述的是仓库层维护：把一个 skill 作为 fork 的一部分放进 [`bundled/skills`](./../bundled/skills)，并让 canonical router 能正确命中它。

## 目标结果

一个新 skill 在这个 fork 里算“接入完成”，至少要同时满足：

1. 结构存在：有主入口 `SKILL.md`，必要资源目录齐全；
2. 路由准入：已进入 `pack-manifest` + `keyword-index` + `routing-rules`；
3. 锁文件更新：`skills-lock.json` 已重建；
4. 验证通过：至少有脚本/结构检查和 route smoke test；
5. 记录落盘：有任务日志，必要时更新迁移文档。

## 先判断要不要迁

不是旧 3.0.0 里的东西都应该搬过来。先问 3 个问题：

1. 3.1.0 里是否已经有明显等价或更好的官方 skill？
2. 这个 skill 是否真的是你长期会用的个人工作流？
3. 它会不会抢走已有官方 skill 的泛化路由？

如果第 1 条是“是”，通常不要直接搬；如果第 2 条是“否”，通常不值得维护；如果第 3 条风险高，先做候选清单和 route review，再迁。

## 目录落地

新 skill 一律落在：

- [`bundled/skills/<skill-id>/`](./../bundled/skills)

最低结构：

```text
bundled/skills/<skill-id>/
└── SKILL.md
```

常见增强结构：

```text
bundled/skills/<skill-id>/
├── SKILL.md
├── scripts/
├── references/
├── examples/
├── assets/
└── requirements.txt
```

规则：

- `SKILL.md` 是主入口；
- 有可执行脚本时优先保留 `scripts/`；
- 领域说明、上游说明、范式说明放 `references/`；
- 需要额外依赖时补 `requirements.txt`；
- 不要为了“看起来完整”补无意义 README。

## 路由接入面

这个 fork 里，repo-maintainer 级 skill 准入主要改这 4 个文件：

1. [`config/pack-manifest.json`](./../config/pack-manifest.json)
2. [`config/skill-keyword-index.json`](./../config/skill-keyword-index.json)
3. [`config/skill-routing-rules.json`](./../config/skill-routing-rules.json)
4. [`config/skills-lock.json`](./../config/skills-lock.json)

按需再改：

- [`config/capability-catalog.json`](./../config/capability-catalog.json)：当你希望能力目录显式暴露这个 skill 或补能力说明时

### 1. `pack-manifest.json`

这里定义 pack、候选 skill、默认 task 候选、priority 和 trigger 语义。

维护要点：

- 先判断复用现有 pack 还是新建 pack；
- 如果是很明确的独立工作流，可以新建 `community-*` pack；
- `priority` 要保守，避免抢走官方 skill；
- `skill_candidates` 里只放当前 fork 真实存在的 skill id。

### 2. `skill-keyword-index.json`

这里补用户真实会说出来的关键词。

维护要点：

- 中英文都可以加，但优先加真实检索词；
- 关键词要能区分该 skill 与相邻 skill；
- 不要把过于泛化的词堆进去，例如只写 `paper`、`test`、`design`。

### 3. `skill-routing-rules.json`

这里决定 task 允许范围、正负关键词、canonical 任务归属等。

维护要点：

- `positive_keywords` 只放真正提高命中质量的词；
- `negative_keywords` 用来挡住明显误命中的邻近领域；
- 如果 skill 容易吞掉官方泛化 skill，要先加负例保护；
- `task_allow` 要按实际使用场景收窄，不要一上来全开。

### 4. `skills-lock.json`

这是树级快照，不是手工维护文档。每次新增或删除 skill 后都要重建。

本仓库当前使用的重建脚本：

```powershell
pwsh -NoProfile -File .\scripts\verify\vibe-generate-skills-lock.ps1
```

## 推荐接入流程

### 步骤 1：镜像 skill

把上游或旧 3.0.0 中确认保留的 skill 放入 `bundled/skills/<skill-id>/`。

### 步骤 2：做最小结构检查

检查点：

- `SKILL.md` 存在；
- 关键 `scripts/`、`references/`、`examples/` 没丢；
- 如果有 Python/Bash 入口，文件编码和 shebang/语法至少可读。

### 步骤 3：接 pack admission

更新 `pack-manifest.json`，决定：

- 新建 pack 还是复用 pack；
- 该 skill 属于哪个任务面；
- 是否要放进某个官方 pack 的候选集，作为二级候选而不是新 owner。

### 步骤 4：补关键词和路由规则

同步更新：

- `skill-keyword-index.json`
- `skill-routing-rules.json`

做这一步时，至少准备：

- 1 条正例 prompt
- 1 条邻近冲突 prompt
- 1 条回归 prompt（证明官方 skill 没被抢）

### 步骤 5：重建锁文件

运行：

```powershell
pwsh -NoProfile -File .\scripts\verify\vibe-generate-skills-lock.ps1
```

### 步骤 6：执行验证

最少做 4 类验证。

#### A. JSON 解析

```powershell
$files=@(
  'config\pack-manifest.json',
  'config\skill-keyword-index.json',
  'config\skill-routing-rules.json',
  'config\skills-lock.json'
)
foreach ($f in $files) {
  $null = Get-Content -LiteralPath $f -Raw | ConvertFrom-Json
  Write-Output ("PASS`t" + $f)
}
```

#### B. 脚本 / 结构 smoke

常见例子：

```powershell
py -3 bundled\skills\<skill-id>\scripts\tool.py --help
```

如果是 shell 脚本：

```powershell
bash -n bundled\skills\<skill-id>\scripts\example.sh
```

如果是 Python 但不方便真跑，可先做语法检查：

```powershell
py -3 -m py_compile bundled\skills\<skill-id>\scripts\tool.py
```

#### C. route smoke test

本仓库当前常用命令形式：

```powershell
$env:PYTHONPATH = "$PWD\apps\vgo-cli\src"
py -3 -m vgo_cli.main route --repo-root "$PWD" --prompt "<测试 prompt>" --task-type coding --host-id codex
```

检查重点：

- `selected.skill` 是否命中预期；
- `selected.pack` 是否在你的设计范围内；
- 邻近 prompt 是否仍然命中官方 skill。

#### D. 回归检查

至少补一个“不能被你这个 skill 抢走”的例子。

例如：

- 学术 skill 不能抢通用 `peer-review` / `citation-management`；
- Obsidian skill 不能抢 `results-analysis`；
- `webapp-testing` 不能抢通用 `playwright`。

## 文档与记录

每完成一轮接入，至少做两件事：

1. 在 [`logs/tasks/`](./../logs/tasks) 新增任务日志；
2. 如果这是这个 fork 的长期 custom layer 变更，更新：
   - [custom-migration-inventory.md](./custom-migration-inventory.md)
   - [custom-migration-verification.md](./custom-migration-verification.md)

任务日志必须满足 [`AGENTS.md`](./../AGENTS.md) 的最小字段要求。

## 何时需要新建 pack，而不是只补候选

更适合新建 pack 的情况：

- 这个 skill 是非常明确的独立工作流；
- 旧 3.0.0 里没有稳定可复用的官方 owner；
- 你需要单独控制 priority、trigger 和 candidate 集。

更适合只补进现有候选集的情况：

- 它只是某个官方大类 skill 的更窄分支；
- 你希望默认 owner 仍保持官方 pack；
- 只需要在少数 prompt 上让 custom skill 获得命中机会。

## 常见错误

### 1. 复制目录后不接路由

结果是：文件存在，但不会被 canonical router 命中。

### 2. pack 里挂了不存在的 skill id

结果是：路由候选表面看起来存在，实际确认或回归时会出现空候选或失真候选。

### 3. 关键词写得太泛

结果是：skill 抢走本来应该命中官方 skill 的 prompt。

### 4. 只跑 `--help`，不做 route test

结果是：脚本可运行，但 skill 依然不可调用。

### 5. 更新了技能，不重建 `skills-lock.json`

结果是：树快照与实际 skill 集不一致。

## 这份指南与旧 3.0.0 文档的关系

旧文档里有价值的部分主要保留了两类：

1. “目录可见不等于可调用”的路由观念；
2. “新增 skill 必须有结构、准入、验证、记录”的验收标准。

已经废弃的部分主要是：

- 以 `config/custom-workflows.json` / `config/custom-skills.json` 作为 repo-maintainer 主接入面的说法；
- 把 3.0.0 的安装路径、宿主配置方式，直接套到 3.1.0 custom fork 上的做法；
- 只登记文档、不做 route smoke test 的接入口径。

## 最后检查清单

在你说“这个 skill 已经接入完成”之前，至少确认：

- skill 目录已经落到 `bundled/skills/<skill-id>/`
- `pack-manifest.json` 已更新
- `skill-keyword-index.json` 已更新
- `skill-routing-rules.json` 已更新
- `skills-lock.json` 已重建
- JSON 解析通过
- 至少 1 条脚本/结构 smoke 通过
- 至少 1 条 route smoke test 命中正确
- 至少 1 条回归 prompt 未被抢路由
- 任务日志已写

# Skill 智能调用与复杂 Skill 接入指南（3.1.0 custom fork）

Updated: 2026-04-29

## 这份文档回答什么

这份文档只回答两件事：

1. 当前 3.1.0 custom fork 是怎样让 skill 进入智能路由的；
2. 像 `pua`、`obsidian-*`、`webapp-testing` 这种带子结构或复杂工作流的 skill，怎样才算真正接入成功。

它是仓库维护视角，不是宿主安装后的 `skills/custom` 用户接入说明。宿主侧 custom workflow 见：

- [install/custom-workflow-onboarding.md](./install/custom-workflow-onboarding.md)

## 当前 router 的基本事实

### 1. 不是“目录里有 skill 就会被调”

在这个 fork 里，`bundled/skills/<skill-id>/SKILL.md` 只是结构存在证明，不是可调用性证明。

一个 skill 要被 canonical router 命中，至少还要进入这些受管面：

- [`config/pack-manifest.json`](./../config/pack-manifest.json)
- [`config/skill-keyword-index.json`](./../config/skill-keyword-index.json)
- [`config/skill-routing-rules.json`](./../config/skill-routing-rules.json)
- [`config/skills-lock.json`](./../config/skills-lock.json)

### 2. route authority 仍然在 canonical router

custom fork 允许你补 skill、补候选、补 pack，但不允许你再造第二套路由权威。

因此：

- 显式用户点名 skill 优先；
- canonical `vibe` 和官方既有 owner 优先级要保留；
- custom skill 最常见的做法是“进入候选池”或“新建受限 pack”，不是抢走所有相邻任务。

### 3. 复杂 skill 仍然以 `SKILL.md` 为主入口

即使 skill 目录下面还有：

- `scripts/`
- `references/`
- `skills/`
- `hooks/`
- `commands/`
- `agents/`

真正被 router 命中的主入口仍然是顶层 `SKILL.md`。其他目录只是执行增强面。

## 当前 custom fork 的接入闭环

一个新 skill 在这个 fork 里算“接入完成”，至少要同时满足 5 件事：

1. 结构存在：`bundled/skills/<skill-id>/SKILL.md` 已落地；
2. 路由准入：已进入 `pack-manifest`、`keyword-index`、`routing-rules`；
3. 锁文件刷新：`skills-lock.json` 已重建；
4. 行为验证：脚本 smoke test 和 route smoke test 通过；
5. 记录落盘：`logs/tasks/` 有任务日志，必要时更新 custom migration 文档。

## 三层接入验收

### A. 结构验收

最低要求：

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

判断标准：

- 顶层 `SKILL.md` 是真实入口，不是空壳；
- 关键脚本和参考资源没有丢；
- 文件编码和语法至少可读。

### B. 路由验收

最小改动面通常是：

1. `config/pack-manifest.json`
2. `config/skill-keyword-index.json`
3. `config/skill-routing-rules.json`
4. `config/skills-lock.json`

按需补：

- `config/capability-catalog.json`

维护重点：

- `pack-manifest` 决定 pack、候选集、priority、owner 关系；
- `skill-keyword-index` 决定 prompt 里哪些关键词能召回 skill；
- `skill-routing-rules` 决定正例、负例、allow 范围、回归保护；
- `skills-lock` 只是快照，必须重建，不应手工编故事。

### C. 运行验收

至少需要三类验证：

1. JSON parse
2. 脚本 / 结构 smoke
3. route smoke + 邻近回归

当前仓库里常用命令：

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

```powershell
pwsh -NoProfile -File .\scripts\verify\vibe-generate-skills-lock.ps1
```

```powershell
$env:PYTHONPATH = "$PWD\apps\vgo-cli\src"
py -3 -m vgo_cli.main route --repo-root "$PWD" --prompt "<测试 prompt>" --task-type coding --host-id codex
```

## 复杂 skill 什么时候该新建 pack

更适合新建 `community-*` pack 的情况：

- 这是明确独立工作流，不只是官方 skill 的窄分支；
- 你需要单独控制 `priority`、`task_allow`、`skill_candidates`；
- 旧 3.0.0 里只有 keyword/rule，没有现成 3.1.0 owner 可复用。

更适合补进现有 pack 候选集的情况：

- 它只是官方大类的一条更窄分支；
- 你希望默认 owner 仍是官方 pack；
- 只是想在少数 prompt 上给 custom skill 一个机会。

## 从前四波迁移总结出的经验

### 1. 能复用官方 owner 时，优先复用

例如学术与出版类 skill，不少更适合作为官方 scholarly / literature pack 的候选，而不是重建整套路由 owner。

### 2. 真正独立的工作流可以单独建 pack

例如：

- `community-daily-paper-generator`
- `community-webapp-testing`

这类场景在旧 3.0.0 中只有局部配置，迁到 3.1.0 时更适合补成完整受管入口。

### 3. 一定要做“不能抢谁”的回归

当前已有实际回归保护经验：

- `algorithm-engineer-dualstack` 不能轻易抢纯 `matlab`
- `citation-verification` 不能抢泛化 `citation-management`
- `review-response` 不能抢泛化 `peer-review`
- `webapp-testing` 不能抢通用 `playwright`
- `hook-development` 不能抢 `plugin-structure` 或 `skill-creator`
- Obsidian 路由不能反过来吞 `results-analysis`

## 推荐接入顺序

1. 先镜像 skill 目录到 `bundled/skills/<skill-id>/`
2. 做最小结构检查
3. 决定复用现有 pack 还是新建 pack
4. 更新 `skill-keyword-index.json`
5. 更新 `skill-routing-rules.json`
6. 重建 `skills-lock.json`
7. 跑 route smoke 和回归 prompt
8. 写任务日志并更新 migration 文档

## 常见错误

### 1. 复制目录后不接路由

结果：文件在，但 router 永远不会选中它。

### 2. 关键词写得过泛

结果：新 skill 抢走已有官方 skill，尤其容易发生在 `paper`、`review`、`test`、`design` 这类泛词。

### 3. 新建 pack 但候选里塞了不存在的 skill id

结果：manifest 看起来有条目，但路由行为和维护意图会脱节。

### 4. 更新了路由配置但没重建 `skills-lock.json`

结果：仓库快照和真实结构不一致，后续验证、审查和迁移记录都会变脏。

### 5. 把宿主自定义接入方式误当成 repo 维护方式

用户侧 `skills/custom` + `config/custom-workflows.json` 是安装后的宿主接入路径，不是这个 custom fork 的主接入方式。

## 文档落点

这份文档回答“仓库里怎么接 skill”。如果你还需要对应文档：

- 当前整体状态： [custom-fork-current-state.md](./custom-fork-current-state.md)
- 仓库维护闭环： [custom-skill-onboarding-and-verification-guide.md](./custom-skill-onboarding-and-verification-guide.md)
- 安装管理总览： [skills-management-and-installation-guide-zh.md](./skills-management-and-installation-guide-zh.md)
- 宿主侧 custom workflow： [install/custom-workflow-onboarding.md](./install/custom-workflow-onboarding.md)

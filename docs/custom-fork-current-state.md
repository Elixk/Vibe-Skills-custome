# Custom Fork Current State

Updated: 2026-04-29

## 这份文档的用途

这是一份给仓库维护者自己看的快照，不是运行时真相面，也不是安装说明。它只回答三件事：

1. 当前 `custom` 分支基于什么上游；
2. 已经迁入了哪些本地定制；
3. 下一步维护这个 fork 时应该看哪些文件、做哪些检查。

## 当前基线

- 上游基线：`Vibe-Skills 3.1.0`
- 当前工作分支：`custom`
- 维护目标：保留 upstream 3.1.x 的 runtime/router/install/check/version-governance 基线，只叠加个人 custom layer
- 旧来源：`D:\user\landx\Desktop\AI\tools\skills\Vibe-Skills-3.0.0`

## 已完成的迁移波次

### 第一波：核心自用技能

已迁入 7 个技能：

- `algorithm-engineer-dualstack`
- `ai-search-hub`
- `arxiv-translator`
- `prompt-library`
- `pua`
- `ssh-skill`
- `ui-ux-pro-max`

### 第二波：学术/论文工作流

已迁入 12 个技能：

- `research-ideation`
- `daily-paper-generator`
- `results-analysis`
- `results-report`
- `publication-chart-skill`
- `ml-paper-writing`
- `citation-verification`
- `paper-self-review`
- `review-response`
- `post-acceptance`
- `latex-conference-template-organizer`
- `writing-anti-ai`

### 第三波：Obsidian / Zotero 知识库工作流

已迁入 12 个技能：

- `obsidian-project-memory`
- `obsidian-project-bootstrap`
- `obsidian-project-lifecycle`
- `obsidian-research-log`
- `obsidian-experiment-log`
- `obsidian-literature-workflow`
- `obsidian-synthesis-map`
- `obsidian-link-graph`
- `obsidian-markdown`
- `obsidian-cli`
- `obsidian-bases`
- `zotero-obsidian-bridge`

### 第四波：开发者工作流

已迁入 5 个技能：

- `git-workflow`
- `uv-package-manager`
- `verification-loop`
- `hook-development`
- `webapp-testing`

## 当前 custom layer 主要落点

### 技能目录

所有新增技能都放在：

- [`bundled/skills`](./../bundled/skills)

### 路由与索引配置

本 fork 的 skill 可调用性由以下文件共同决定：

- [`config/pack-manifest.json`](./../config/pack-manifest.json)
- [`config/skill-keyword-index.json`](./../config/skill-keyword-index.json)
- [`config/skill-routing-rules.json`](./../config/skill-routing-rules.json)
- [`config/skills-lock.json`](./../config/skills-lock.json)
- [`config/capability-catalog.json`](./../config/capability-catalog.json)

### 现有迁移记录

- [custom-migration-inventory.md](./custom-migration-inventory.md)
- [custom-migration-verification.md](./custom-migration-verification.md)
- [`logs/tasks/`](./../logs/tasks)

## 当前分支状态

- 这不是一个干净 checkout；前四波迁移与文档波次目前都还在本地改动中。
- 当前 custom layer 是“增量叠加”，不是重新改写 3.1.0 runtime。
- `skills-lock.json` 在第四波迁移后记录的 `skill_count` 是 `379`。
- 文档波次对应的 `/vibe` 运行时已经生成 governance artifacts，但文档内容最终由仓库维护面手工补齐，不以 runtime 自动产物为准。

## 什么不应该改

除非你明确在做 runtime rebase，否则不要动这些面：

- 根 `SKILL.md`
- install / check 脚本
- runtime / router 内核脚本和包
- `config/version-governance.json`
- 其他 3.1.x 治理契约文件

## 维护时先看哪里

如果你要快速理解当前 fork，按这个顺序看：

1. [custom-migration-inventory.md](./custom-migration-inventory.md)
2. [custom-migration-verification.md](./custom-migration-verification.md)
3. [custom-skill-onboarding-and-verification-guide.md](./custom-skill-onboarding-and-verification-guide.md)
4. `logs/tasks/` 下最近几次迁移日志
5. 当前 `git status`

## 下一步建议

当前最合理的维护顺序是：

1. 审查 cumulative diff；
2. 决定是否还要补最后一批低优先级 skill；
3. 将迁移波次和文档波次整理成清晰的 commit；
4. push 到 `custom`；
5. 以后接收 upstream 时，优先保留这个 custom layer 的增量结构，不回退到 3.0.0 的旧治理方式。

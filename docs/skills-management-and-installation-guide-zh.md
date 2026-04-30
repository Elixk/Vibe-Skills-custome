# Skills 管理和安装指南（3.1.0 custom fork）

Updated: 2026-04-29

## 适用范围

这份文档面向两个场景：

1. 你想快速知道这个 `custom` fork 现在是什么状态；
2. 你想在宿主里安装、更新、检查 Vibe-Skills 3.1.0，并理解哪些内容已经被本地 custom layer 改动。

它不是 runtime 真相面，也不是路由算法合同。更细的维护说明见：

- [custom-fork-current-state.md](./custom-fork-current-state.md)
- [custom-skill-onboarding-and-verification-guide.md](./custom-skill-onboarding-and-verification-guide.md)
- [skill-routing-and-complex-skill-integration-guide-zh.md](./skill-routing-and-complex-skill-integration-guide-zh.md)

## 当前基线

- 上游基线：`Vibe-Skills 3.1.0`
- 当前工作分支：`custom`
- 维护策略：保留 upstream 3.1.x 的 runtime / router / install / check / version-governance 基线，只叠加个人 custom layer
- 当前 custom layer 已迁移四波 skill，`skills-lock.json` 当前记录 `skill_count = 379`

## 当前 custom layer 包含什么

当前自定义层不是单一 patch，而是四波迁移结果：

1. 核心自用技能：`algorithm-engineer-dualstack`、`ai-search-hub`、`arxiv-translator`、`prompt-library`、`pua`、`ssh-skill`、`ui-ux-pro-max`
2. 学术/论文工作流：`research-ideation`、`daily-paper-generator`、`results-analysis`、`results-report`、`publication-chart-skill`、`ml-paper-writing`、`citation-verification`、`paper-self-review`、`review-response`、`post-acceptance`、`latex-conference-template-organizer`、`writing-anti-ai`
3. Obsidian / Zotero：`obsidian-project-memory`、`obsidian-project-bootstrap`、`obsidian-project-lifecycle`、`obsidian-research-log`、`obsidian-experiment-log`、`obsidian-literature-workflow`、`obsidian-synthesis-map`、`obsidian-link-graph`、`obsidian-markdown`、`obsidian-cli`、`obsidian-bases`、`zotero-obsidian-bridge`
4. 开发者工作流：`git-workflow`、`uv-package-manager`、`verification-loop`、`hook-development`、`webapp-testing`

详细清单和验证记录见：

- [custom-migration-inventory.md](./custom-migration-inventory.md)
- [custom-migration-verification.md](./custom-migration-verification.md)

## 先分清两种“安装/管理”

### 1. 仓库维护面

这是你当前在 `custom` fork 里做的事。核心落点是：

- `bundled/skills`
- `config/pack-manifest.json`
- `config/skill-keyword-index.json`
- `config/skill-routing-rules.json`
- `config/skills-lock.json`
- `config/capability-catalog.json`

这条路径决定“这个 fork 包含哪些 skill，以及 canonical router 会不会命中它们”。

### 2. 宿主安装面

这是把仓库里的 Vibe-Skills 安装到某个 AI 客户端宿主里。当前公开宿主仍是：

- `codex`
- `claude-code`
- `cursor`
- `windsurf`
- `openclaw`
- `opencode`

你这轮额外关心的宿主文档在：

- [install/cursor-smart-installation-guide-zh.md](./install/cursor-smart-installation-guide-zh.md)
- [install/codex-cli-smart-installation-guide-zh.md](./install/codex-cli-smart-installation-guide-zh.md)
- [install/codex-desktop-smart-installation-guide-zh.md](./install/codex-desktop-smart-installation-guide-zh.md)

## 当前建议的安装方式

3.1.0 基线下，普通用户仍优先走仓库既有安装入口，而不是手改目录：

- 提示词安装入口：[`docs/install/one-click-install-release-copy.md`](./install/one-click-install-release-copy.md)
- 命令安装入口：[`docs/install/recommended-full-path.md`](./install/recommended-full-path.md)
- 冷启动宿主路径：[`docs/cold-start-install-paths.md`](./cold-start-install-paths.md)

如果你只是自己用，并且主要在 Codex / Cursor 里跑，建议遵守两个原则：

1. 默认把安装目标落到真实宿主根目录；
2. custom fork 的 repo 维护面和宿主安装面分开，不要在宿主目录里手改 upstream runtime 文件来代替 repo 维护。

## 宿主选择建议

### Codex CLI

- 当前最强的 governed lane 仍是 `codex`
- 如果目标是安装后当前 Codex 直接发现 `$vibe`，默认目标根是实际 `~/.codex`
- Windows 下通常先设 `CODEX_HOME=%USERPROFILE%\.codex`，再跑 `install/check` 或 `one-shot-setup/check`

详细步骤见 [install/codex-cli-smart-installation-guide-zh.md](./install/codex-cli-smart-installation-guide-zh.md)。

### Codex Desktop

- 当前 repo 没有单独的 `codex-desktop` host id
- 桌面版文档必须沿用 `codex` lane，不应虚构独立安装器
- 重点是让桌面端实际读取的 `~/.codex` 与当前安装目标一致

详细步骤见 [install/codex-desktop-smart-installation-guide-zh.md](./install/codex-desktop-smart-installation-guide-zh.md)。

### Cursor

- 当前仍是 preview-guidance path
- 不应把 Cursor 说成与 `codex` 同等闭环
- 默认目标根是实际 `~/.cursor`
- 不覆盖真实 `~/.cursor/settings.json`

详细步骤见 [install/cursor-smart-installation-guide-zh.md](./install/cursor-smart-installation-guide-zh.md)。

## 安装后的“成功”要怎么判断

不要只看 `$vibe` 能不能被喊出来。至少分开判断：

- `installed locally`
- `vibe host-ready`
- `mcp native auto-provision attempted`
- 每个 MCP 的 `host-visible readiness`
- `online-ready`

`$vibe` 或 `/vibe` 只代表 governed runtime 入口可用，不等于 MCP、provider、凭据、插件或在线增强能力都已经完成。

## 如果你要继续新增 skill

从 3.1.0 custom fork 的维护角度，新增 skill 的最小闭环是：

1. 放入 `bundled/skills/<skill-id>/SKILL.md`
2. 更新 `pack-manifest`、`keyword-index`、`routing-rules`
3. 重建 `skills-lock.json`
4. 跑 JSON parse、脚本 smoke、route smoke、回归 prompt
5. 写 `logs/tasks/` 任务日志

完整维护说明见 [custom-skill-onboarding-and-verification-guide.md](./custom-skill-onboarding-and-verification-guide.md)。

## 建议阅读顺序

如果你是仓库维护者，建议按这个顺序看：

1. [custom-fork-current-state.md](./custom-fork-current-state.md)
2. [custom-migration-inventory.md](./custom-migration-inventory.md)
3. [custom-migration-verification.md](./custom-migration-verification.md)
4. [custom-skill-onboarding-and-verification-guide.md](./custom-skill-onboarding-and-verification-guide.md)
5. [skill-routing-and-complex-skill-integration-guide-zh.md](./skill-routing-and-complex-skill-integration-guide-zh.md)

如果你是安装/使用者，建议按这个顺序看：

1. [install/one-click-install-release-copy.md](./install/one-click-install-release-copy.md)
2. [install/recommended-full-path.md](./install/recommended-full-path.md)
3. [install/codex-cli-smart-installation-guide-zh.md](./install/codex-cli-smart-installation-guide-zh.md) 或 [install/cursor-smart-installation-guide-zh.md](./install/cursor-smart-installation-guide-zh.md)
4. [install/configuration-guide.md](./install/configuration-guide.md)

## 不应该做的事

- 不要把旧 3.0.0 的 runtime / router / install 说明原样套回 3.1.0
- 不要把宿主目录里的 `skills/custom` 接入方式误写成 repo 维护主路径
- 不要把 Codex Desktop 写成独立 host id
- 不要把 Cursor 的 preview-guidance 路径描述成 fully governed closure
- 不要在安装文档里要求用户把 API key、provider URL、模型名贴进聊天

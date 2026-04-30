# Cursor 智能安装指南（3.1.0 custom fork）

Updated: 2026-04-29

## 适用范围

这份文档只描述当前 `custom` fork 基于 `Vibe-Skills 3.1.0` 的 Cursor 安装口径。

当前 Cursor 仍是：

- host id：`cursor`
- 默认目标根：真实 `~/.cursor`（Windows 对应 `%USERPROFILE%\.cursor`）
- 当前支持级别：`preview-guidance path`

这意味着：

- 可以安装 runtime payload 并做 check；
- 不能把它写成和 `codex` 同等级的 strongest governed closure；
- 不应宣称会自动接管真实 `~/.cursor/settings.json`、provider、插件或宿主原生 MCP 面。

## 你应该什么时候用这份文档

- 你主要在 Cursor 里用 Vibe-Skills；
- 你想把当前 custom fork 的 skill 层一起带进去；
- 你需要知道安装完后哪些算完成，哪些仍是 Cursor 宿主自己管理。

## 推荐安装方式

优先走仓库已有 one-shot + check 路径：

### Windows PowerShell

```powershell
$env:CURSOR_HOME="$HOME\.cursor"
pwsh -File .\scripts\bootstrap\one-shot-setup.ps1 -HostId cursor -Profile full
pwsh -File .\check.ps1 -HostId cursor -Profile full -Deep
```

### macOS / Linux Bash

```bash
CURSOR_HOME="$HOME/.cursor" bash ./scripts/bootstrap/one-shot-setup.sh --host cursor --profile full
CURSOR_HOME="$HOME/.cursor" bash ./check.sh --host cursor --profile full --deep
```

如果你只想装轻量治理框架，把 `full` 改成 `minimal`。

## 安装前先确认什么

1. 你当前要安装的是 Cursor，而不是 Codex / Claude Code。
2. 目标根默认应是 Cursor 真实宿主根目录，而不是 repo 内随便一个目录。
3. 你接受当前是 preview-guidance path，不把它误当 fully closed host integration。
4. 你本机满足：
   - Python 3.10+
   - PowerShell 7（完整 governed verification 推荐）

## 安装后应该看到什么

最基本的 truth-first 结果应分开报告：

- `installed locally`
- `vibe host-ready`
- `mcp native auto-provision attempted`
- 每个 MCP 的 `host-visible readiness`
- `online-ready`

你应把结果理解成：

- repo payload 已经落到 Cursor 目标根；
- `$vibe` 或对应宿主 skill 入口是否可见，需要结合宿主侧实际行为判断；
- 在线增强、provider、插件与原生 MCP 面不是这份文档承诺自动完成的范围。

## 当前 custom fork 会一起带来什么

如果你从当前 `custom` 分支安装，带进去的不只是 upstream 3.1.0 公共 skill，还包含当前已迁移的 custom layer，例如：

- 学术写作与结果分析
- Obsidian / Zotero 工作流
- `git-workflow`、`uv-package-manager`、`verification-loop`、`hook-development`、`webapp-testing`

这部分来自仓库维护面，而不是 Cursor 宿主自己发现的外部目录。参考：

- [../custom-fork-current-state.md](../custom-fork-current-state.md)
- [../custom-migration-inventory.md](../custom-migration-inventory.md)

## Cursor 下不要误报的几件事

### 1. 不要把 preview path 说成 strongest governed lane

当前 strongest governed lane 仍是 `codex`。

### 2. 不要把 sidecar 或模板当成宿主原生配置完成

即使 repo 写入了 `.vibeskills/*`、模板文件或示例配置，也不能单独算作 Cursor 宿主原生 MCP / provider 面完成。

### 3. 不要要求用户在安装聊天里贴密钥

公开安装流程暂时不要求用户提供 API key、provider URL 或模型名。缺少这些配置时，应如实报告 `online-ready` 未就绪或未验证，而不是伪装成功。

## 建议的安装后检查

### A. 仓库检查命令已通过

```powershell
pwsh -File .\check.ps1 -HostId cursor -Profile full -Deep
```

### B. 宿主里实际确认 `vibe` / `vibe-upgrade` 可见性

这一层需要结合 Cursor 当前真实行为确认，不能只靠 repo 模板推断。

### C. 如果只想增加你自己的 workflow

不要改 repo 里的 canonical 路由文件。安装后用户侧新增 workflow，走：

- `skills/custom/<workflow-id>/SKILL.md`
- `config/custom-workflows.json`

详见 [custom-workflow-onboarding.md](./custom-workflow-onboarding.md)。

## 排错建议

### 安装后看不到 `vibe`

先检查：

1. 目标根是不是实际 `~/.cursor`
2. `check --deep` 是否通过
3. 你看到的是 repo payload 已安装，还是宿主侧实际入口已经暴露

### 误以为 custom fork 没带进去

先看安装来源是不是当前 `custom` 分支，而不是 upstream 原仓库或别的 tag。

### 以为 online-ready 等于安装完成

不是。安装完成只代表本地 payload 和基础入口到位；在线增强能力仍要看宿主和本机配置。

## 相关文档

- [README.md](./README.md)
- [recommended-full-path.md](./recommended-full-path.md)
- [configuration-guide.md](./configuration-guide.md)
- [../skills-management-and-installation-guide-zh.md](../skills-management-and-installation-guide-zh.md)

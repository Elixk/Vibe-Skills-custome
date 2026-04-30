# Codex CLI 智能安装指南（3.1.0 custom fork）

Updated: 2026-04-29

## 适用范围

这份文档面向通过 Codex CLI 使用 Vibe-Skills 的场景。

当前 3.1.0 基线下：

- host id：`codex`
- 默认目标根：真实 `~/.codex`（Windows 对应 `%USERPROFILE%\.codex`）
- 当前口径：`strongest governed lane`

如果你的目标是安装后当前 Codex 直接发现 `$vibe`，默认目标根就应是实际 `~/.codex`，不要先落到 `~/.vibeskills/targets/codex` 再希望当前 CLI 自动认到它。

## 推荐安装方式

### Windows PowerShell

```powershell
$env:CODEX_HOME="$HOME\.codex"
pwsh -File .\scripts\bootstrap\one-shot-setup.ps1 -HostId codex -Profile full
pwsh -File .\check.ps1 -HostId codex -Profile full -Deep
```

### macOS / Linux Bash

```bash
CODEX_HOME="$HOME/.codex" bash ./scripts/bootstrap/one-shot-setup.sh --host codex --profile full
CODEX_HOME="$HOME/.codex" bash ./check.sh --host codex --profile full --deep
```

如果你只想先装治理框架，把 `full` 改成 `minimal`。

## 为什么默认建议真实 `~/.codex`

因为当前 repo 文档和安装规则已经明确：

- `codex` 是默认推荐路径；
- 如果目标是让当前 Codex 直接发现 `$vibe`，默认必须落到真实宿主根；
- `~/.vibeskills/targets/codex` 只适合显式隔离安装，或你已经明确把当前 Codex 指到那个目录。

## 安装后应该分开报告什么

最少要分开看这 5 件事：

- `installed locally`
- `vibe host-ready`
- `mcp native auto-provision attempted`
- 每个 MCP 的 `host-visible readiness`
- `online-ready`

这几个状态不等价。尤其是：

- `$vibe` 可见不等于 MCP 已完成；
- MCP 已尝试不等于宿主原生配置面已就绪；
- 本地安装成功也不等于在线增强能力已完成。

## 当前 custom fork 会一起安装什么

如果你从当前 fork 安装，除了 upstream 3.1.0 skill，还会一起带上已经迁入的 custom layer，包括：

- 论文与学术工作流
- Obsidian / Zotero 工作流
- 开发者工作流增强

当前状态说明见：

- [../custom-fork-current-state.md](../custom-fork-current-state.md)
- [../custom-migration-inventory.md](../custom-migration-inventory.md)

## 安装前后要守住的边界

### 1. 不要把 repo 安装和宿主在线配置混在一起

Codex 的登录态、provider、插件、MCP 信任仍由 Codex 侧维护。

### 2. 不要在公开安装里要求用户贴密钥

公开流程不要求用户在聊天里提交 API key、provider URL、模型名。没有这些配置时，只能如实写 `online-ready` 未就绪或未验证。

### 3. 不要把隔离安装写成默认路径

除非你明确要隔离，默认就应该是实际 `~/.codex`。

## 常见安装模式

### 模式 A：我只想当前 Codex 立刻能用

- 目标根：真实 `~/.codex`
- profile：优先 `full`
- 验证：安装后跑 `check --deep`，再在 Codex 里确认 `$vibe`

### 模式 B：我想隔离测试 custom fork

- 目标根：显式指定到隔离目录，例如 `~/.vibeskills/targets/codex`
- 前提：你知道当前 Codex 不会默认从真实 `~/.codex` 之外自动发现 skill
- 这更适合验证，不适合默认日常使用

### 模式 C：我只要轻量框架

- profile：`minimal`
- 这适合先获得基础 governed runtime，不强求全量 skill

## 安装后建议检查

### A. 基础检查

```powershell
pwsh -File .\check.ps1 -HostId codex -Profile full -Deep
```

### B. 入口检查

确认当前 Codex 是否能发现：

- `vibe`
- `vibe-upgrade`

### C. custom layer 检查

如果你关心当前 fork 自己迁的 skill，安装后可以做针对性 prompt smoke test，而不是只看文件是否复制。

## 排错建议

### 安装成功但 `$vibe` 不可见

先查：

1. `CODEX_HOME` 是不是设到了真实 `~/.codex`
2. 你是否其实装到了隔离目录
3. `check --deep` 是否通过

### `$vibe` 可见，但你以为所有在线能力都完成了

不是。`$vibe` 只说明 governed runtime 入口可用，不能代表 provider、插件、MCP 全部配置好了。

### 你担心 custom 迁移没被带进去

先确认安装来源确实是当前 `custom` 分支，而不是 upstream tag 或旧 3.0.0 快照。

## 相关文档

- [recommended-full-path.md](./recommended-full-path.md)
- [configuration-guide.md](./configuration-guide.md)
- [../skills-management-and-installation-guide-zh.md](../skills-management-and-installation-guide-zh.md)
- [../custom-fork-current-state.md](../custom-fork-current-state.md)

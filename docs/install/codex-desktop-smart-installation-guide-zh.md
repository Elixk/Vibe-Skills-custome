# Codex 桌面版智能安装指南（3.1.0 custom fork）

Updated: 2026-04-29

## 先说结论

当前仓库没有独立的 `codex-desktop` host id。

因此，Codex 桌面版文档必须沿用：

- host id：`codex`
- 默认目标根：真实 `~/.codex`
- 安装命令：和 Codex CLI 同一条 `codex` lane

这份文档的价值不在于给你一套新命令，而在于避免两个常见错误：

1. 把桌面版写成一个不存在的独立 host；
2. 把安装进某个隔离目录误当成桌面版一定能直接发现。

## 什么时候看这份文档

- 你主要从 Codex Desktop 使用 skills；
- 你想让桌面版直接发现当前 custom fork 安装出来的 `vibe`；
- 你需要确认桌面端和 CLI 端共用的 `~/.codex` 语义有没有跑偏。

## 安装命令

Codex Desktop 仍用 `codex` lane 的安装命令。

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

## 为什么桌面版更要坚持真实 `~/.codex`

因为桌面端最容易出现“你以为装好了，其实装在桌面端没看的目录里”。

当前 3.1.0 文档基线已经明确：

- 如果目标是让当前 Codex 直接发现 `$vibe`，默认目标根必须是实际 `~/.codex`；
- 只有显式隔离安装时才改用 `~/.vibeskills/targets/codex`；
- 隔离目录适合测试，不适合作为桌面端默认文档口径。

## 桌面版安装后应该核对什么

### 1. 仓库层检查已通过

```powershell
pwsh -File .\check.ps1 -HostId codex -Profile full -Deep
```

### 2. 桌面版实际读取的是同一个 `~/.codex`

这是桌面版和 CLI 共用 `codex` lane 时最关键的事实检查。

### 3. 桌面端能否实际发现 `vibe`

应在宿主里实际确认，而不是只根据 repo 侧文件存在推断。

## 桌面版不要误解的几件事

### 1. 没有独立 host id

你不能写成：

- `--host codex-desktop`
- `-HostId codex-desktop`

当前仓库支持的公开 host 仍是：`codex`、`claude-code`、`cursor`、`windsurf`、`openclaw`、`opencode`。

### 2. `$vibe` 可见不等于全部完成

仍然要分开报告：

- `installed locally`
- `vibe host-ready`
- `mcp native auto-provision attempted`
- 每个 MCP 的 `host-visible readiness`
- `online-ready`

### 3. 不要把桌面版入口问题误判成 custom fork skill 没装进去

如果当前 fork 已按 `codex` lane 安装到真实 `~/.codex`，但桌面端仍看不到入口，先排查宿主实际读取路径和宿主可见性问题，不要直接回退到“仓库没迁成功”的结论。

## 当前 custom fork 会提供什么

桌面版如果读取的就是当前安装目标，那它看到的 skill 平面也会包含当前 `custom` 分支已迁入的四波内容，而不只是 upstream 3.1.0 原始集合。

状态参考：

- [../custom-fork-current-state.md](../custom-fork-current-state.md)
- [../custom-migration-inventory.md](../custom-migration-inventory.md)

## 建议的桌面版排错顺序

1. 确认安装来源是当前 `custom` 分支
2. 确认安装目标是实际 `~/.codex`
3. 运行 `check --deep`
4. 在桌面版里确认 `vibe` / `vibe-upgrade` 可见
5. 再去判断是宿主可见性问题，还是 custom layer 行为问题

## 何时才用隔离目录

只有两种情况适合：

1. 你明确在做隔离验证；
2. 你已经知道当前桌面端被配置成读取那个隔离目录。

否则，桌面版默认文档不应把隔离目录当主路径。

## 相关文档

- [codex-cli-smart-installation-guide-zh.md](./codex-cli-smart-installation-guide-zh.md)
- [recommended-full-path.md](./recommended-full-path.md)
- [configuration-guide.md](./configuration-guide.md)
- [../skills-management-and-installation-guide-zh.md](../skills-management-and-installation-guide-zh.md)

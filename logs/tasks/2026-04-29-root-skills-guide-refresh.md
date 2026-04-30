# Task Log: root-skills-guide-refresh

## Meta
- Date: 2026-04-29
- Agent / Tool: Codex
- Trigger: User requested updating `skills管理和安装指南.md` in the custom fork based on the current 3.1.0 + custom-layer foundation

## What Was Done
- Rewrote the root-level `skills管理和安装指南.md`
- Converted it from an outdated `Vibe-Skills-3.0.0` snapshot into a current-entry overview for the `custom` fork
- Redirected detailed topics to the new 3.1.0-based docs already created under `docs/`

## How It Was Done
- Read the existing root file and confirmed it still described the old 3.0.0 structure and static skill inventory
- Reframed the root file as a navigation and status entrypoint instead of maintaining another stale all-in-one longform copy
- Kept the updated content aligned with the current migration docs and host-install docs

## Files Changed
- skills管理和安装指南.md (modified)
- logs/tasks/2026-04-29-root-skills-guide-refresh.md (created)

## Verification
- Confirmed the updated root file exists and is readable
- Confirmed referenced target docs exist:
  - `docs/custom-fork-current-state.md`
  - `docs/custom-migration-inventory.md`
  - `docs/custom-migration-verification.md`
  - `docs/skills-management-and-installation-guide-zh.md`
  - `docs/skill-routing-and-complex-skill-integration-guide-zh.md`
  - `docs/install/cursor-smart-installation-guide-zh.md`
  - `docs/install/codex-cli-smart-installation-guide-zh.md`
  - `docs/install/codex-desktop-smart-installation-guide-zh.md`
- Verified the text preserves the current host boundary that Codex Desktop uses the `codex` lane rather than a separate host id

## Residual Risk / Known Gaps
- This is a documentation-only change; it does not alter runtime or install behavior
- No automated Markdown link checker was run; verification was done by file-path existence checks and direct inspection

## Next Steps
- Decide whether the root doc update should be committed with the larger Chinese docs refresh wave or as a separate documentation commit
- Continue normal cumulative diff review before commit

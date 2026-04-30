# Project Agent Convention

This repository is a personal fork of Vibe-Skills. Keep upstream 3.1.x runtime files as the baseline and place local changes in auditable custom layers.

## Language

- Default to Simplified Chinese unless the user requests another language.

## Scope Rules

- Do not overwrite root `SKILL.md`, install/check scripts, runtime/router internals, or version-governance files unless the user explicitly asks for a runtime rebase.
- Prefer additive bundled skills, routing entries, capability docs, and task logs for local customization.
- Preserve unrelated user changes. Do not use destructive git or filesystem operations without explicit confirmation.

## Task Logging

Every completed work round must write a concise task log before claiming completion.

Path pattern:

```
logs/tasks/YYYY-MM-DD-<topic>.md
```

Minimum fields:

```markdown
# Task Log: <topic>

## Meta
- Date: YYYY-MM-DD
- Agent / Tool: Codex
- Trigger: <user request or /vibe run id>

## What Was Done
- <deliverables>

## How It Was Done
- <approach and key trade-offs>

## Files Changed
- <created / modified / deleted files>

## Verification
- <commands and results>

## Residual Risk / Known Gaps
- <remaining risk>

## Next Steps
- <follow-up>
```

When `/vibe` generates `docs/requirements/`, `docs/plans/`, and `outputs/runtime/vibe-sessions/`, the task log should reference those artifacts rather than duplicating them.

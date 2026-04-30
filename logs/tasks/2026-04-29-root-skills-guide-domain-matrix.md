# Task Log: root-skills-guide-domain-matrix

## Meta
- Date: 2026-04-29
- Agent / Tool: Codex
- Trigger: User requested adding a `domain -> recommended workflow -> recommended specialist combination` section to the root Chinese guide for explicit invocation under `$vibe`

## What Was Done
- Expanded `skills管理和安装指南.md` with a domain-to-workflow-to-specialist matrix
- Added concrete specialist bundles for explicit calling across engineering, research, knowledge-base, and skill-maintenance scenarios
- Added copyable explicit prompt templates for the most common combinations

## How It Was Done
- Reused the previously added capability-family and workflow structure as the base taxonomy
- Converted the abstract workflow model into concrete bundle recommendations that match the current custom fork strengths
- Kept `vibe` as runtime authority and framed specialists as bounded dispatch units rather than a second runtime

## Files Changed
- skills管理和安装指南.md (modified)
- logs/tasks/2026-04-29-root-skills-guide-domain-matrix.md (created)

## Verification
- Confirmed the updated root guide exists and includes the new matrix and template sections
- Confirmed referenced supporting docs still exist
- Preserved the governed rule that `vibe` remains the single runtime authority while specialists are explicit bounded additions

## Residual Risk / Known Gaps
- The matrix is a practical shortlist, not an exhaustive recommendation for every skill in the repository
- No automated Markdown link checker was run; verification was done by direct file inspection and path checks

## Next Steps
- Review whether any additional domain bundles should be promoted into first-class recommended recipes
- Consider extracting the prompt-template portion into a dedicated quick-reference page later if the root guide grows too large

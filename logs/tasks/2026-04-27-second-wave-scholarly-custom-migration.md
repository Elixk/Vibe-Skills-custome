# Task Log: second wave scholarly custom migration

## Meta
- Date: 2026-04-27
- Agent / Tool: Codex
- Trigger: User asked to continue according to the planned next migration stage.

## What Was Done
- Migrated the second-wave scholarly/academic workflow layer into the 3.1.0 `custom` fork.
- Added 12 skills: `research-ideation`, `daily-paper-generator`, `results-analysis`, `results-report`, `publication-chart-skill`, `ml-paper-writing`, `citation-verification`, `paper-self-review`, `review-response`, `post-acceptance`, `latex-conference-template-organizer`, `writing-anti-ai`.
- Merged old 3.0.0 scholar route packs and added a new `community-daily-paper-generator` pack because the old tree had keyword/rule entries but no pack entry for that skill.
- Added bridge candidates to official `science-literature-citations` and `scholarly-publishing-workflow` packs to resolve explicit custom-skill routing conflicts without changing official defaults.
- Regenerated `config/skills-lock.json`.
- Updated migration inventory and verification documentation.

## How It Was Done
- Copied selected skill directories from the old 3.0.0 source tree, excluding generated Python bytecode.
- Preserved 3.1.0 runtime/router/install/check/version-governance surfaces.
- Used additive route packs and candidate additions instead of replacing official packs.
- Kept Obsidian/Zotero and developer-tool workflow skills deferred for separate conflict review.

## Files Changed
- `bundled/skills/citation-verification/`
- `bundled/skills/daily-paper-generator/`
- `bundled/skills/latex-conference-template-organizer/`
- `bundled/skills/ml-paper-writing/`
- `bundled/skills/paper-self-review/`
- `bundled/skills/post-acceptance/`
- `bundled/skills/publication-chart-skill/`
- `bundled/skills/research-ideation/`
- `bundled/skills/results-analysis/`
- `bundled/skills/results-report/`
- `bundled/skills/review-response/`
- `bundled/skills/writing-anti-ai/`
- `config/pack-manifest.json`
- `config/skill-keyword-index.json`
- `config/skill-routing-rules.json`
- `config/skills-lock.json`
- `docs/custom-migration-inventory.md`
- `docs/custom-migration-verification.md`
- `logs/tasks/2026-04-27-second-wave-scholarly-custom-migration.md`

## Verification
- JSON parse passed for modified config files plus `config/version-governance.json`.
- `skills-lock.json` reports `skill_count = 362` and includes all twelve second-wave skills.
- Route smoke tests passed for all twelve second-wave skills.
- Official route regression checks passed for generic `peer-review`, `citation-management`, and `scholarly-publishing` prompts.
- `publication-chart-skill/scripts/ensure_publication_tooling.py --help` passed.
- `citation-verification/scripts/verify-citations.py --help` passed.
- `py_compile` passed for second-wave Python scripts using an external pycache prefix.

## Residual Risk / Known Gaps
- `daily-paper-generator/scripts/arxiv_search.py --help` cannot run in the current environment without `feedparser`.
- `citation-verification/scripts/format-checker.py` cannot run in the current environment without `bibtexparser`.
- Config JSON diff remains large because prior structured rewrites changed formatting. Semantic checks and route smoke tests passed.
- Obsidian/Zotero and developer-tool old-only skills remain deferred.

## Next Steps
- Review the full custom branch diff.
- Decide whether the third wave should be Obsidian/Zotero personal knowledge base workflows or developer-tool workflow helpers.
- Commit and push once the current migrated scope is accepted.

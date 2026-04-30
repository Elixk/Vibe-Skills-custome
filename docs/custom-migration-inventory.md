# Custom Fork Migration Inventory

Date: 2026-04-27
Baseline: `custom` branch on Vibe-Skills 3.1.0
Source: local customized 3.0.0 directory `D:\user\landx\Desktop\AI\tools\skills\Vibe-Skills-3.0.0`
Governed run: `20260427T140829Z-70c117cd`

## Migrated In This Pass

| Skill | Source | Reason | Config Surface |
|---|---|---|---|
| `algorithm-engineer-dualstack` | local `算法skill.md` mirror | High personal value for algorithm engineering, MATLAB/Python dual-stack, experiment design | pack, keyword index, routing rules, skills lock |
| `ai-search-hub` | `minsight-ai-info/AI-Search-Hub` mirror | Self-use multi-platform search/browser automation workflow | pack, keyword index, routing rules, skills lock |
| `arxiv-translator` | `Leey21/arxiv-translator` mirror | Specific arXiv-to-Chinese-PDF workflow not replaced by generic scientific-writing skills | pack, keyword index, routing rules, skills lock |
| `prompt-library` | first-party local prompt asset surface | Keeps prompt collections as repo assets instead of many one-off skills | pack, keyword index, routing rules, capability catalog, skills lock |
| `pua` | `tanweai/pua` mirror | Personal high-agency mode and sub-skill bundle | pack, keyword index, routing rules, skills lock |
| `ssh-skill` | `badseal/ssh-skill` mirror | Remote server / SSH operational workflow | pack, keyword index, routing rules, skills lock |
| `ui-ux-pro-max` | `nextlevelbuilder/ui-ux-pro-max-skill` mirror | Design/UI execution support with local data and scripts | pack, keyword index, routing rules, skills lock |

## Deferred From 3.0.0 Custom Layer

The 3.0.0 tree contains additional old-only community skills such as `daily-paper-generator`, `ml-paper-writing`, `paper-self-review`, `research-ideation`, `results-analysis`, `results-report`, `review-response`, and several Obsidian/Anthropic utility skills. They are intentionally not migrated in this pass because 3.1.0 already ships broader scientific writing, literature, publishing, research, and document skill surfaces. These can be re-added later as a second wave after route-conflict review.

## Protected 3.1.0 Baseline

This migration intentionally did not replace:

- root `SKILL.md`
- `install.ps1`, `install.sh`, `check` surfaces
- runtime/router packages and scripts
- `config/version-governance.json`
- runtime governance policy files
- generated runtime outputs except the new `/vibe` run artifacts created for this migration

## Verification Expectations

- All JSON files parse with UTF-8/UTF-8-BOM tolerance.
- `skills-lock.json` reflects the new bundled skill tree.
- Representative route smoke tests should select the newly migrated skills for direct trigger prompts.
- `science-matlab-octave` includes `algorithm-engineer-dualstack` as an additional candidate to resolve MATLAB+algorithm dual-stack conflicts without changing the pure MATLAB default.
- Final state should remain an additive custom layer on top of upstream 3.1.0.

## Second-Wave Scholarly Workflow Migration

Date: 2026-04-27

Migrated as the scholarly/academic custom layer:

| Skill | Reason | Config Surface |
|---|---|---|
| `research-ideation` | Research startup, 5W1H, gap analysis, topic framing | pack, keyword index, routing rules, skills lock |
| `daily-paper-generator` | Personal daily paper discovery and EEG/BCI reading workflow | custom daily pack, keyword index, routing rules, skills lock |
| `results-analysis` | Strict experimental/statistical analysis before writing | pack, keyword index, routing rules, skills lock |
| `results-report` | Decision-oriented post-experiment reports | pack, keyword index, routing rules, skills lock |
| `publication-chart-skill` | Publication-grade figures/tables and LaTeX table workflow | pack, keyword index, routing rules, skills lock |
| `ml-paper-writing` | ML/AI paper drafting and conference writing workflow | pack, keyword index, routing rules, skills lock |
| `citation-verification` | Citation and reference audit support | pack, keyword index, routing rules, skills lock |
| `paper-self-review` | Submission quality checklist and self-review | pack, keyword index, routing rules, skills lock |
| `review-response` | Rebuttal and reviewer response workflow | pack plus peer-review candidate, keyword index, routing rules, skills lock |
| `post-acceptance` | Camera-ready, poster, talk, and promotion workflow | pack, keyword index, routing rules, skills lock |
| `latex-conference-template-organizer` | Overleaf/conference template cleanup | pack, keyword index, routing rules, skills lock |
| `writing-anti-ai` | Humanize/anti-AI writing pass for academic prose | pack, keyword index, routing rules, skills lock |

Deferred after this wave: Obsidian/Zotero personal knowledge base skills and developer-tool workflow skills. Those should be reviewed separately because they overlap with 3.1.0 document, memory, plugin, verification, and Playwright surfaces.

## Third-Wave Obsidian Knowledge Base Migration

Date: 2026-04-27

Migrated as the personal knowledge-base layer:

| Skill | Reason | Config Surface |
|---|---|---|
| `obsidian-project-memory` | Filesystem-first project memory and vault synchronization | pack, keyword index, routing rules, skills lock |
| `obsidian-project-bootstrap` | Initialize project vault structure | pack, keyword index, routing rules, skills lock |
| `obsidian-project-lifecycle` | Archive/purge lifecycle operations for project notes | pack, keyword index, routing rules, skills lock |
| `obsidian-research-log` | Daily research logs and project progress notes | pack, keyword index, routing rules, skills lock |
| `obsidian-experiment-log` | Experiment/run logging into Obsidian | pack, keyword index, routing rules, skills lock |
| `obsidian-literature-workflow` | Literature notes, paper workflow, canvas/graph support | pack, keyword index, routing rules, skills lock |
| `obsidian-synthesis-map` | Synthesis notes and MOC-style summary maps | pack, keyword index, routing rules, skills lock |
| `obsidian-link-graph` | Wikilink repair and graph-oriented navigation | pack, keyword index, routing rules, skills lock |
| `obsidian-markdown` | Obsidian-flavored Markdown authoring | pack, keyword index, routing rules, skills lock |
| `obsidian-cli` | CLI-driven vault operations and plugin/theme dev integration | pack, keyword index, routing rules, skills lock |
| `obsidian-bases` | `.base` views and formula-driven vault tables | pack, keyword index, routing rules, skills lock |
| `zotero-obsidian-bridge` | Zotero-to-Obsidian literature bridge | dedicated bridge pack, keyword index, routing rules, skills lock |

This wave stays intentionally separate from academic analysis/writing packs so explicit knowledge-base prompts route into the vault workflow instead of paper-writing or results-analysis flows.

## Fourth-Wave Developer Workflow Migration

Date: 2026-04-29
Governed run: `20260429T033021Z-b5ab766a`

Migrated as the developer workflow layer:

| Skill | Reason | Config Surface |
|---|---|---|
| `git-workflow` | Personal Git branching, Conventional Commits, and merge workflow guidance | pack, keyword index, routing rules, skills lock |
| `uv-package-manager` | Preferred Python dependency and environment workflow based on `uv` | pack, keyword index, routing rules, skills lock |
| `verification-loop` | Evidence-first verification loop for repeated validate/fix passes | pack, keyword index, routing rules, skills lock |
| `hook-development` | Hook authoring and validation workflow for plugin/session/git hooks | pack, keyword index, routing rules, skills lock |
| `webapp-testing` | Local webapp Playwright toolkit with `with_server.py` helper | dedicated pack, keyword index, routing rules, skills lock |

Notes for this wave:

- Reused the old `community-claude-scholar-engineering-workflow` and `community-claude-scholar-skill-ops` admissions only after narrowing them to skills that actually exist in the 3.1.0 custom fork.
- Added a new `community-webapp-testing` pack because old 3.0.0 carried the skill directory but did not have a pack/routing admission to mirror directly.
- Preserved the protected baseline boundary: no runtime, router, install/check, or version-governance overwrite.

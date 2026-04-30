# 全部Skill分类与用途总表

Updated: 2026-04-29

## 这份表的用途

这是一份根目录总表，用于对当前 `custom` fork 中可见的全部 skill 做全量分类与用途摘要。它和 `skills管理和安装指南.md` 的关系是：

- `skills管理和安装指南.md`：总览、workflow、领域组合、产物组合
- `全部Skill分类与用途总表.md`：逐个 skill 的分类台账

## 统计口径

- 统计来源：仓库根 `SKILL.md` + `bundled/skills/**/SKILL.md`
- 去重方式：按 `name:` 字段做 skill id 去重；对重复 id 选择一个 canonical path
- 当前唯一 skill id 总数：`389`
- 其中进入 `pack-manifest` 路由面的 skill 数：`309`
- 标记为当前 personal custom layer 已迁移的 skill 数：`36`
- `skills-lock.json` 的 `skill_count=379` 是目录快照计数，不等于可枚举 skill id 总数；本表额外覆盖了根 `vibe` 和 bundle 内子 skill

## 重复id处理说明

以下重复 id 已按 canonical path 归一：`docx`、`pua`、`pymc-bayesian-modeling`、`skill-creator`。

## 分类计数

| 一级分类 | Skill数 |
| --- | ---: |
| 受治理运行时与编排 | 27 |
| 通用软件工程 | 39 |
| 前端/设计/Web体验 | 14 |
| AIOS角色系列 | 12 |
| AI/ML/数据科学 | 49 |
| 科研/文献/论文生产 | 65 |
| 数据分析与可视化 | 3 |
| 知识库与项目记忆 | 15 |
| 检索/搜索/Prompt资产 | 14 |
| 文档/Office/多媒体 | 21 |
| 部署/宿主/MCP/集成 | 17 |
| Skill维护与体系扩展 | 2 |
| 垂直领域专业能力 | 78 |
| 金融与经济 | 7 |
| 执行强化与流程纪律 | 11 |
| 未归档/路径级 | 15 |

## 全量分类总表

字段说明：

- `一级分类`：面向长期维护的主分类
- `二级分组`：通常对应 primary pack 或 bundle family
- `路由面`：`pack-manifest` 表示已进入 canonical 路由候选；`path-only` 表示仓库内存在 SKILL，但不一定是主路由候选
- `Custom层`：`yes` 表示这次 personal custom fork 已显式迁入或维护的本地定制 skill

### 受治理运行时与编排

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `autonomous-builder` | `orchestration-core` | Full-stack software development agent for design, implementation, testing, and deployment. Use when... | `pack-manifest` | `no` |
| `brainstorming` | `orchestration-core` | You MUST use this before any creative work - creating features, building components, adding function... | `pack-manifest` | `no` |
| `cancel-ralph` | `orchestration-core` | Codex-compatible cancel command for Ralph loop state, preserving the original command name. | `pack-manifest` | `no` |
| `claude-skills` | `orchestration-core` | Claude Skills meta-skill: extract domain material (docs/APIs/code/specs) into a reusable Skill (SKIL... | `pack-manifest` | `no` |
| `context-fundamentals` | `orchestration-core` | This skill should be used when the user asks to understand context, explain context windows, design... | `pack-manifest` | `no` |
| `context-hunter` | `orchestration-core` | Discover codebase patterns, conventions, and unwritten rules before making changes. Use when impleme... | `pack-manifest` | `no` |
| `create-plan` | `orchestration-core` | Create a concise plan. Use when a user explicitly asks for a plan related to a coding task. | `pack-manifest` | `no` |
| `dialectic` | `orchestration-core` | Minimal compatibility wrapper for vibe Dialectic Mode (multi-perspective design analysis). | `pack-manifest` | `no` |
| `hive-mind-advanced` | `orchestration-core` | Advanced Hive Mind collective intelligence system for queen-led multi-agent coordination with consen... | `pack-manifest` | `no` |
| `local-vco-roles` | `orchestration-core` | Codex-local role pack for dialectic multi-agent reviews, designed to be compatible with the local vi... | `pack-manifest` | `no` |
| `planning-with-files` | `orchestration-core` | Implements Manus-style file-based planning for complex tasks. Creates task_plan.md, findings.md, and... | `pack-manifest` | `no` |
| `ralph-loop` | `orchestration-core` | Codex-compatible Ralph loop runner with dual engines (compat local state loop + optional open-ralph-... | `pack-manifest` | `no` |
| `spec-kit-vibe-compat` | `orchestration-core` | Compatibility router for /speckit.* workflows into /vibe-first Codex execution. | `pack-manifest` | `no` |
| `speckit-analyze` | `orchestration-core` | Perform cross-artifact consistency analysis across spec.md, plan.md, | `pack-manifest` | `no` |
| `speckit-checklist` | `orchestration-core` | Generate custom quality checklists for validating requirements completeness | `pack-manifest` | `no` |
| `speckit-clarify` | `orchestration-core` | Structured clarification workflow for underspecified requirements. Use | `pack-manifest` | `no` |
| `speckit-constitution` | `orchestration-core` | Create or update project governing principles and development guidelines. | `pack-manifest` | `no` |
| `speckit-implement` | `orchestration-core` | Execute all tasks from the task breakdown to build the feature. Use after | `pack-manifest` | `no` |
| `speckit-plan` | `orchestration-core` | Generate technical implementation plans from feature specifications. | `pack-manifest` | `no` |
| `speckit-specify` | `orchestration-core` | Create or update feature specifications from natural language descriptions. | `pack-manifest` | `no` |
| `speckit-tasks` | `orchestration-core` | Break down implementation plans into actionable task lists. Use after | `pack-manifest` | `no` |
| `speckit-taskstoissues` | `orchestration-core` | Convert tasks from tasks.md into GitHub issues. Use after task breakdown | `pack-manifest` | `no` |
| `subagent-driven-development` | `orchestration-core` | Use when executing implementation plans with independent tasks in the current session | `pack-manifest` | `no` |
| `superclaude-framework-compat` | `orchestration-core` | Codex compatibility layer for SuperClaude /sc:* commands with vibe-adapted routing. | `pack-manifest` | `no` |
| `think-harder` | `orchestration-core` | 4-phase structured analysis wrapper for vibe pre-routing (compatible with claude-code-settings think... | `pack-manifest` | `no` |
| `vibe` | `orchestration-core` | Vibe Code Orchestrator (VCO) is a governed runtime entry that freezes requirements, plans XL-first e... | `pack-manifest` | `no` |
| `writing-plans` | `orchestration-core` | Use when you have a spec or requirements for a multi-step task, before touching code | `pack-manifest` | `no` |

### 通用软件工程

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `build-error-resolver` | `code-quality` | Compatibility alias for build-specific error resolution. Use this when VCO routes to build-error-res... | `pack-manifest` | `no` |
| `code-review` | `code-quality` | Code review assistance with linting, style checking, and best practices | `pack-manifest` | `no` |
| `code-review-excellence` | `code-quality` | Master effective code review practices to provide constructive feedback, catch bugs early, and foste... | `pack-manifest` | `no` |
| `code-reviewer` | `code-quality` | Comprehensive code review skill for TypeScript, JavaScript, Python, Swift, Kotlin, Go. Includes auto... | `pack-manifest` | `no` |
| `commit-with-reflection` | `heuristic-engineering` | Git提交与调试反思报告生成技能。用于分析开发过程中的错误、调试步骤和解决方案,生成结构化的中文反思报告,并创建包含报告引用的Git提交。显式请求词:反思提交、智能提交、生成调试报告、commit w... | `path-only` | `no` |
| `data-quality-frameworks` | `heuristic-engineering` | Implement data quality validation with Great Expectations, dbt tests, and data contracts. Use when b... | `path-only` | `no` |
| `debugging-strategies` | `code-quality` | Master systematic debugging techniques, profiling tools, and root cause analysis to efficiently trac... | `pack-manifest` | `no` |
| `denario` | `heuristic-engineering` | Multiagent AI system for scientific research assistance that automates research workflows from data... | `path-only` | `no` |
| `deslop` | `code-quality` | Remove AI-generated code slop from a branch. Use when cleaning up AI-generated code, removing unnece... | `pack-manifest` | `no` |
| `detecting-data-anomalies` | `heuristic-engineering` | Investigate outliers, rare events, spikes, and suspicious records in datasets. Use as an explicit an... | `path-only` | `no` |
| `detecting-performance-regressions` | `heuristic-engineering` | Compare current benchmark results against historical baselines to spot performance regressions. Use... | `path-only` | `no` |
| `digital-brain` | `heuristic-engineering` | This skill should be used when the user asks to write a post, check my voice, look up contact, prepa... | `path-only` | `no` |
| `Error Resolver` | `heuristic-engineering` | Systematic error diagnosis and resolution using first-principle analysis. Use when encountering any... | `path-only` | `no` |
| `evals-context` | `heuristic-engineering` | Provides context about the Roo Code evals system structure in this monorepo. Use when tasks mention... | `path-only` | `no` |
| `generating-test-reports` | `code-quality` | Generate structured test reports with pass/fail rollups, coverage summaries, and test artifacts. Use... | `pack-manifest` | `no` |
| `get-available-resources` | `heuristic-engineering` | This skill should be used at the start of any computationally intensive scientific task to detect an... | `path-only` | `no` |
| `git-workflow` | `community-claude-scholar-engineering-workflow` | This skill should be used when the user asks to create git commit, manage branches, follow git workf... | `pack-manifest` | `yes` |
| `metric-calculator` | `heuristic-engineering` | Compute well-defined metrics from existing formulas, datasets, or test outputs. Use as an explicit/m... | `path-only` | `no` |
| `pyhealth` | `heuristic-engineering` | Comprehensive healthcare AI toolkit for developing, testing, and deploying machine learning models w... | `path-only` | `no` |
| `receiving-code-review` | `code-quality` | Use when receiving code review feedback, before implementing suggestions, especially if feedback see... | `pack-manifest` | `no` |
| `requesting-code-review` | `code-quality` | Use when completing tasks, implementing major features, or before merging to verify work meets requi... | `pack-manifest` | `no` |
| `reviewing-code` | `code-quality` | Compatibility alias for legacy reviewing-code routes. Delegate to the canonical local `code-reviewer... | `pack-manifest` | `no` |
| `scikit-bio` | `heuristic-engineering` | Biological data toolkit. Sequence analysis, alignments, phylogenetic trees, diversity metrics (alpha... | `path-only` | `no` |
| `scikit-survival` | `heuristic-engineering` | Comprehensive toolkit for survival analysis and time-to-event modeling in Python using scikit-surviv... | `path-only` | `no` |
| `security-reviewer` | `code-quality` | Security review wrapper for vibe review flow. Detects OWASP-style risks, secret leaks, auth flaws, a... | `pack-manifest` | `no` |
| `senior-data-scientist` | `heuristic-engineering` | World-class data science skill for statistical modeling, experimentation, causal inference, and adva... | `path-only` | `no` |
| `splitting-datasets` | `heuristic-engineering` | Split datasets into training, validation, and test partitions with the right stratification and temp... | `path-only` | `no` |
| `statistics-math` | `heuristic-engineering` | Statistics, probability, linear algebra, and mathematical foundations for data science | `path-only` | `no` |
| `systematic-debugging` | `code-quality` | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes | `pack-manifest` | `no` |
| `tdd-guide` | `code-quality` | Test-driven development wrapper for vibe coding flow. Enforces RED -> GREEN -> REFACTOR and >=80% co... | `pack-manifest` | `no` |
| `tensorboard` | `heuristic-engineering` | Visualize training metrics, debug models with histograms, compare experiments, visualize model graph... | `path-only` | `no` |
| `uspto-database` | `heuristic-engineering` | Access USPTO APIs for patent/trademark searches, examination history (PEDS), assignments, citations,... | `pack-manifest` | `no` |
| `uv-package-manager` | `community-claude-scholar-engineering-workflow` | Master the uv package manager for fast Python dependency management, virtual environments, and moder... | `pack-manifest` | `yes` |
| `Verification & Quality Assurance` | `heuristic-engineering` | Comprehensive truth scoring, code quality verification, and automatic rollback system with 0.95 accu... | `path-only` | `no` |
| `verification-before-completion` | `code-quality` | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - req... | `pack-manifest` | `no` |
| `verification-loop` | `community-claude-scholar-engineering-workflow` | This skill should be used when the user asks to verify code, run verification, check quality, valida... | `pack-manifest` | `yes` |
| `vibe-upgrade` | `heuristic-engineering` | Upgrade the local Vibe-Skills installation to the latest official default-branch state. | `path-only` | `no` |
| `visualization-best-practices` | `heuristic-engineering` | Review chart choice, labeling, accessibility, and storytelling quality for existing visualizations.... | `path-only` | `no` |
| `windows-hook-debugging` | `code-quality` | Windows环境下Claude Code插件Hook执行错误的诊断与修复。当遇到hook error、cannot execute binary file、.sh regex误匹配、WSL/Git... | `pack-manifest` | `no` |

### 前端/设计/Web体验

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `adaptyv` | `heuristic-ui-web` | Cloud laboratory platform for automated protein testing and validation. Use when designing proteins... | `path-only` | `no` |
| `coding-tutor` | `heuristic-ui-web` | Personalized coding tutorials that build on your existing knowledge and use your actual codebase for... | `path-only` | `no` |
| `cs-foundations` | `heuristic-ui-web` | Master discrete mathematics, logic, formal proofs, and computational thinking. Build the mathematica... | `path-only` | `no` |
| `data-artist` | `heuristic-ui-web` | Create beautiful data visualizations with mathematical elegance, color theory, and narrative design... | `path-only` | `no` |
| `dnanexus-integration` | `heuristic-ui-web` | DNAnexus cloud genomics platform. Build apps/applets, manage data (upload/download), dxpy Python SDK... | `path-only` | `no` |
| `math-tools` | `heuristic-ui-web` | Deterministic mathematical computation using SymPy. Use for ANY math operation requiring exact/verif... | `path-only` | `no` |
| `providing-performance-optimization-advice` | `heuristic-ui-web` | Produce a prioritized performance-optimization roadmap across frontend, backend, and infrastructure.... | `path-only` | `no` |
| `sparse-autoencoder-training` | `heuristic-ui-web` | Provides guidance for training and analyzing Sparse Autoencoders (SAEs) using SAELens to decompose n... | `path-only` | `no` |
| `ui-ux-pro-max` | `community-uiux-design` | UI/UX design intelligence for web and mobile. Includes 50+ styles, 161 color palettes, 57 font pairi... | `pack-manifest` | `yes` |
| `unsloth` | `heuristic-ui-web` | Expert guidance for fast fine-tuning with Unsloth - 2-5x faster training, 50-80% less memory, LoRA/Q... | `path-only` | `no` |
| `vibe-how-do-we-do` | `heuristic-ui-web` | Design the approach and execution plan by entering the canonical vibe runtime with a planning-first... | `path-only` | `no` |
| `vibe-what-do-i-want` | `heuristic-ui-web` | Clarify intent and freeze requirements by entering the canonical vibe runtime with a discovery-first... | `path-only` | `no` |
| `vscode-release-notes-writer` | `heuristic-ui-web` | Guidelines for writing and reviewing Insiders and Stable release notes for Visual Studio Code. | `path-only` | `no` |
| `webapp-testing` | `community-webapp-testing` | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying... | `pack-manifest` | `yes` |

### AIOS角色系列

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `aios-analyst` | `aios-core` | Business Analyst (Atlas). Use for market research, competitive analysis, user research, brainstormin... | `pack-manifest` | `no` |
| `aios-architect` | `aios-core` | Architect (Aria). Use for system architecture (fullstack, backend, frontend, infrastructure), techno... | `pack-manifest` | `no` |
| `aios-data-engineer` | `aios-core` | Database Architect & Operations Engineer (Dara). Use for database design, schema architecture, Supab... | `pack-manifest` | `no` |
| `aios-dev` | `aios-core` | Full Stack Developer (Dex). Use for code implementation, debugging, refactoring, and development bes... | `pack-manifest` | `no` |
| `aios-devops` | `aios-core` | GitHub Repository Manager & DevOps Specialist (Gage). Use for repository operations, version managem... | `pack-manifest` | `no` |
| `aios-master` | `aios-core` | AIOS Master Orchestrator & Framework Developer (Orion). Use when you need comprehensive expertise ac... | `pack-manifest` | `no` |
| `aios-pm` | `aios-core` | Product Manager (Morgan). Use for PRD creation (greenfield and brownfield), epic creation and manage... | `pack-manifest` | `no` |
| `aios-po` | `aios-core` | Product Owner (Pax). Use for backlog management, story refinement, acceptance criteria, sprint plann... | `pack-manifest` | `no` |
| `aios-qa` | `aios-core` | Test Architect & Quality Advisor (Quinn). Use for comprehensive test architecture review, quality ga... | `pack-manifest` | `no` |
| `aios-sm` | `aios-core` | Scrum Master (River). Use for user story creation from PRD, story validation and completeness checki... | `pack-manifest` | `no` |
| `aios-squad-creator` | `aios-core` | Squad Creator (Craft). Use to create, validate, publish and manage squads | `pack-manifest` | `no` |
| `aios-ux-design-expert` | `aios-core` | UX/UI Designer & Design System Architect (Uma). Complete design workflow - user research, wireframes... | `pack-manifest` | `no` |

### AI/ML/数据科学

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `aeon` | `data-ml` | This skill should be used for time series machine learning tasks including classification, regressio... | `pack-manifest` | `no` |
| `anomaly-detector` | `data-ml` | Detect outliers, spikes, rare events, and abnormal records in tabular or time-series data. Use when... | `pack-manifest` | `no` |
| `confusion-matrix-generator` | `data-ml` | Inspect classifier errors with confusion matrices after predictions already exist. Use for per-class... | `pack-manifest` | `no` |
| `correlation-analyzer` | `data-ml` | Screen pairwise relationships, collinearity, and simple associations in tabular data. Use when the g... | `pack-manifest` | `no` |
| `creating-data-visualizations` | `data-ml` | Create analytical charts and plots from existing data. Use for exploratory or reporting visuals such... | `pack-manifest` | `no` |
| `data-exploration-visualization` | `data-ml` | 自动化数据探索和可视化工具，提供从数据加载到专业报告生成的完整EDA解决方案。支持多种图表类型、智能数据诊断、建模评估和HTML报告生成。适用于医疗、金融、电商等领域的数据分析项目。 | `pack-manifest` | `no` |
| `data-normalization-tool` | `data-ml` | Scale and normalize numeric features for model-ready pipelines. Use for z-score, min-max, robust sca... | `pack-manifest` | `no` |
| `data-quality-checker` | `data-ml` | Validate dataset completeness and basic correctness before downstream analysis. Use for nulls, dupli... | `pack-manifest` | `no` |
| `data-storytelling` | `heuristic-data` | Transform data into compelling narratives using visualization, context, and persuasive structure. Us... | `path-only` | `no` |
| `datavis` | `heuristic-data` | Comprehensive data visualization toolkit for creating beautiful, mathematically elegant visualizatio... | `path-only` | `no` |
| `documentation-lookup` | `ai-llm` | This skill should be used when the user asks about libraries, frameworks, API references, or needs c... | `pack-manifest` | `no` |
| `embedding-strategies` | `ai-llm` | Select and optimize embedding models for semantic search and RAG applications. Use when choosing emb... | `pack-manifest` | `no` |
| `engineering-features-for-machine-learning` | `data-ml` | Create, encode, transform, and select features before model fitting. Use when the user needs feature... | `pack-manifest` | `no` |
| `evaluating-code-models` | `ai-llm` | Evaluates code generation models across HumanEval, MBPP, MultiPL-E, and 15+ benchmarks with pass@k m... | `pack-manifest` | `no` |
| `evaluating-llms-harness` | `ai-llm` | Evaluates LLMs across 60+ academic benchmarks (MMLU, HumanEval, GSM8K, TruthfulQA, HellaSwag). Use w... | `pack-manifest` | `no` |
| `evaluating-machine-learning-models` | `data-ml` | Evaluate trained machine learning models with the right metrics and comparison logic. Use for benchm... | `pack-manifest` | `no` |
| `exploratory-data-analysis` | `data-ml` | Perform comprehensive exploratory data analysis on scientific data files across 200+ file formats. T... | `pack-manifest` | `no` |
| `feature-importance-analyzer` | `data-ml` | Explain which features drive a trained model's predictions. Use after a model exists and you need ra... | `pack-manifest` | `no` |
| `lamindb` | `heuristic-data` | This skill should be used when working with LaminDB, an open-source data framework for biology that... | `path-only` | `no` |
| `LQF_Machine_Learning_Expert_Guide` | `data-ml` | LQF Machine Learning Expert Guide - Routed skill for ML/Statistical Modeling with Critical Discussio... | `pack-manifest` | `no` |
| `math-model-selector` | `community-algorithm-engineering` | Routes problems to appropriate mathematical frameworks using expert heuristics | `pack-manifest` | `no` |
| `ml-data-leakage-guard` | `data-ml` | Detects and prevents data leakage in machine learning and mathematical modeling. Use after ML tasks... | `pack-manifest` | `no` |
| `ml-pipeline-workflow` | `data-ml` | Build end-to-end MLOps pipelines from data preparation through model training, validation, and produ... | `pack-manifest` | `no` |
| `neurokit2` | `heuristic-data` | Comprehensive biosignal processing toolkit for analyzing physiological data including ECG, EEG, EDA,... | `path-only` | `no` |
| `nowait-reasoning-optimizer` | `ai-llm` | Implements the NOWAIT technique for efficient reasoning in R1-style LLMs. Use when optimizing infere... | `pack-manifest` | `no` |
| `openai-docs` | `ai-llm` | Use when the user asks how to build with OpenAI products or APIs and needs up-to-date official docum... | `pack-manifest` | `no` |
| `openai-knowledge` | `ai-llm` | Compatibility alias for OpenAI platform documentation guidance. Delegate to the canonical local `ope... | `pack-manifest` | `no` |
| `polars` | `science-zarr-polars` | Fast in-memory DataFrame library for datasets that fit in RAM. Use when pandas is too slow but data... | `pack-manifest` | `no` |
| `preprocessing-data-with-automated-pipelines` | `data-ml` | Design and implement repeatable preprocessing pipelines for cleaning, encoding, transforming, and va... | `pack-manifest` | `no` |
| `prompt-lookup` | `ai-llm` | Activates when the user asks about AI prompts, needs prompt templates, wants to search for prompts,... | `pack-manifest` | `no` |
| `pyopenms` | `heuristic-data` | Python interface to OpenMS for mass spectrometry data analysis. Use for LC-MS/MS proteomics and meta... | `path-only` | `no` |
| `regression-analysis-helper` | `data-ml` | Build and diagnose regression analyses for continuous targets or effect estimation. Use for coeffici... | `pack-manifest` | `no` |
| `running-clustering-algorithms` | `data-ml` | Segment data with clustering algorithms such as K-means, DBSCAN, or hierarchical clustering. Use for... | `pack-manifest` | `no` |
| `scikit-learn` | `data-ml` | Machine learning in Python with scikit-learn. Use when working with supervised learning (classificat... | `pack-manifest` | `no` |
| `senior-ml-engineer` | `community-algorithm-engineering` | World-class ML engineering skill for productionizing ML models, MLOps, and building scalable ML syst... | `pack-manifest` | `no` |
| `shap` | `data-ml` | Model interpretability and explainability using SHAP (SHapley Additive exPlanations). Use this skill... | `pack-manifest` | `no` |
| `similarity-search-patterns` | `ai-llm` | Implement efficient similarity search with vector databases. Use when building semantic search, impl... | `pack-manifest` | `no` |
| `stable-baselines3` | `ml-stable-baselines3` | Production-ready reinforcement learning algorithms (PPO, SAC, DQN, TD3, DDPG, A2C) with scikit-learn... | `pack-manifest` | `no` |
| `statistical-analysis` | `data-ml` | Statistical analysis toolkit. Hypothesis tests (t-test, ANOVA, chi-square), regression, correlation,... | `pack-manifest` | `no` |
| `statsmodels` | `data-ml` | Statistical modeling toolkit. OLS, GLM, logistic, ARIMA, time series, hypothesis tests, diagnostics,... | `pack-manifest` | `no` |
| `timesfm-forecasting` | `science-timesfm-forecasting` | > | `pack-manifest` | `no` |
| `torch_geometric` | `ml-torch-geometric` | Compatibility alias for the underscore PyG skill name. Delegate to the canonical local `torch-geomet... | `pack-manifest` | `no` |
| `torch-geometric` | `ml-torch-geometric` | Graph Neural Networks (PyG). Node/graph classification, link prediction, GCN, GAT, GraphSAGE, hetero... | `pack-manifest` | `no` |
| `training-machine-learning-models` | `data-ml` | Train and tune machine learning models from prepared data to usable artifacts. Use when the task own... | `pack-manifest` | `no` |
| `transformer-lens-interpretability` | `ai-llm` | Provides guidance for mechanistic interpretability research using TransformerLens to inspect and man... | `pack-manifest` | `no` |
| `transformers` | `ai-llm` | This skill should be used when working with pre-trained transformer models for natural language proc... | `pack-manifest` | `no` |
| `umap-learn` | `data-ml` | UMAP dimensionality reduction. Fast nonlinear manifold learning for 2D/3D visualization, clustering... | `pack-manifest` | `no` |
| `vaex` | `science-zarr-polars` | Use this skill for processing and analyzing large tabular datasets (billions of rows) that exceed av... | `pack-manifest` | `no` |
| `zarr-python` | `science-zarr-polars` | Chunked N-D arrays for cloud storage. Compressed arrays, parallel I/O, S3/GCS integration, NumPy/Das... | `pack-manifest` | `no` |

### 科研/文献/论文生产

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `architecture-patterns` | `research-design` | Implement proven backend architecture patterns including Clean Architecture, Hexagonal Architecture,... | `pack-manifest` | `no` |
| `arxiv-translator` | `community-arxiv-translation` | 将 arXiv 论文自动翻译为中文 PDF。触发后按本 skill 四步顺序直接执行，勿长篇规划。用户提供论文标题或 arXiv ID、说「翻译论文」「我想读中文版」等时立即使用。支持多篇论文处理。无... | `pack-manifest` | `yes` |
| `bgpt-paper-search` | `science-literature-citations` | Search scientific papers and retrieve structured experimental data extracted from full-text studies... | `pack-manifest` | `no` |
| `biorxiv-database` | `science-literature-citations` | Efficient database search tool for bioRxiv preprint server. Use this skill when searching for life s... | `pack-manifest` | `no` |
| `citation-management` | `science-literature-citations` | Comprehensive citation management for academic research. Search Google Scholar and PubMed for papers... | `pack-manifest` | `no` |
| `citation-verification` | `science-literature-citations` | This skill provides reference guidance for citation verification in academic writing. Use when the u... | `pack-manifest` | `yes` |
| `comprehensive-research-agent` | `research-design` | Ensure thorough validation, error recovery, and transparent reasoning in research tasks with multipl... | `pack-manifest` | `no` |
| `daily-paper-generator` | `community-daily-paper-generator` | Use when the user asks to generate daily paper, search arXiv for EEG papers, find EEG decoding paper... | `pack-manifest` | `yes` |
| `designing-experiments` | `research-design` | Selects the appropriate quasi-experimental method (DiD, ITS, SC) based on data structure and researc... | `pack-manifest` | `no` |
| `document-skills` | `science-communication-slides` | Umbrella skill for document workflows (PDF/DOCX/XLSX/PPTX). Dispatches to the most specific document... | `pack-manifest` | `no` |
| `experiment-failure-analysis` | `research-design` | Systematically analyze experiment failures and optimization setbacks to identify root causes and def... | `pack-manifest` | `no` |
| `figma` | `research-design` | Use the Figma MCP server to fetch design context, screenshots, variables, and assets from Figma, and... | `pack-manifest` | `no` |
| `figma-implement-design` | `research-design` | Translate Figma nodes into production-ready code with 1:1 visual fidelity using the Figma MCP workfl... | `pack-manifest` | `no` |
| `generate-image` | `science-communication-slides` | Generate or edit images using AI models (FLUX, Nano Banana 2). Use for general-purpose image generat... | `pack-manifest` | `no` |
| `hypogenic` | `research-design` | Automated hypothesis generation and testing using large language models. Use this skill when generat... | `pack-manifest` | `no` |
| `hypothesis-generation` | `research-design` | Structured hypothesis formulation from observations. Use when you have experimental observations or... | `pack-manifest` | `no` |
| `hypothesis-testing` | `research-design` | Property-based testing with Hypothesis for discovering edge cases and validating invariants. Use whe... | `pack-manifest` | `no` |
| `infographics` | `science-communication-slides` | Create professional infographics using Nano Banana Pro AI with smart iterative refinement. Uses Gemi... | `pack-manifest` | `no` |
| `latex-conference-template-organizer` | `scholarly-publishing-workflow` | Organize messy conference LaTeX template .zip files into clean Overleaf-ready structure. Use when th... | `pack-manifest` | `yes` |
| `latex-posters` | `scholarly-publishing-workflow` | Create professional research posters in LaTeX using beamerposter, tikzposter, or baposter. Support f... | `pack-manifest` | `no` |
| `latex-submission-pipeline` | `scholarly-publishing-workflow` | LaTeX submission pipeline: templates, local build (latexmk), bibliography (bibtex/biber), lint (chkt... | `pack-manifest` | `no` |
| `literature-matrix` | `research-design` | Systematic research idea discovery through paper combination matrix. Use when finding research ideas... | `pack-manifest` | `no` |
| `literature-review` | `science-literature-citations` | Conduct comprehensive, systematic literature reviews using multiple academic databases (PubMed, arXi... | `pack-manifest` | `no` |
| `manuscript-as-code` | `scholarly-publishing-workflow` | Treat manuscripts as software: version control, reproducible builds, figure pipelines, CI, and struc... | `pack-manifest` | `no` |
| `markdown-mermaid-writing` | `science-communication-slides` | > | `pack-manifest` | `no` |
| `markitdown` | `science-communication-slides` | Convert files and office documents to Markdown. Supports PDF, DOCX, PPTX, XLSX, images (with OCR), a... | `pack-manifest` | `no` |
| `ml-paper-writing` | `community-claude-scholar-paper-writing` | Write publication-ready ML/AI papers for NeurIPS, ICML, ICLR, ACL, AAAI, COLM. Use when drafting pap... | `pack-manifest` | `yes` |
| `open-notebook` | `science-literature-citations` | Self-hosted, open-source alternative to Google NotebookLM for AI-powered research and document analy... | `pack-manifest` | `no` |
| `openalex-database` | `science-literature-citations` | Query and analyze scholarly literature using the OpenAlex database. This skill should be used when s... | `pack-manifest` | `no` |
| `paper-2-web` | `science-literature-citations` | This skill should be used when converting academic papers into promotional and presentation formats... | `pack-manifest` | `no` |
| `paper-self-review` | `community-claude-scholar-paper-writing` | This skill should be used when the user asks to review paper quality, check paper completeness, vali... | `pack-manifest` | `yes` |
| `peer-review` | `science-literature-citations` | Structured manuscript/grant review with checklist-based evaluation. Use when writing formal peer rev... | `pack-manifest` | `no` |
| `performing-causal-analysis` | `research-design` | Fits causal models, estimates impacts, and plots results using CausalPy. Use when performing analysi... | `pack-manifest` | `no` |
| `performing-regression-analysis` | `research-design` | Build and diagnose regression models when the main question is regression itself. Use for model spec... | `pack-manifest` | `no` |
| `post-acceptance` | `community-claude-scholar-paper-writing` | This skill should be used when the user asks to prepare conference presentation, create presentation... | `pack-manifest` | `yes` |
| `pptx-posters` | `science-communication-slides` | Create research posters using HTML/CSS that can be exported to PDF or PPTX. Use this skill ONLY when... | `pack-manifest` | `no` |
| `property-based-testing` | `research-design` | Property-based testing with fast-check (TypeScript/JavaScript) and Hypothesis (Python). Generate tes... | `pack-manifest` | `no` |
| `publication-chart-skill` | `community-claude-scholar-experiment-analysis` | This skill should be used when the user asks for a publication-quality scientific figure or table, w... | `pack-manifest` | `yes` |
| `pubmed-database` | `science-literature-citations` | Direct REST API access to PubMed. Advanced Boolean/MeSH queries, E-utilities API, batch processing,... | `pack-manifest` | `no` |
| `pyzotero` | `science-literature-citations` | Interact with Zotero reference management libraries using the pyzotero Python client. Retrieve, crea... | `pack-manifest` | `no` |
| `report-generator` | `research-design` | 高级报告生成专家，支持多格式输出、数据可视化和交互式报告生成。 | `pack-manifest` | `no` |
| `research-grants` | `research-design` | Write competitive research proposals for NSF, NIH, DOE, DARPA, and Taiwan NSTC. Agency-specific form... | `pack-manifest` | `no` |
| `research-ideation` | `community-claude-scholar-research-ideation` | This skill should be used when the user asks to brainstorm research ideas, use 5W1H framework, ident... | `pack-manifest` | `yes` |
| `research-lookup` | `research-design` | Look up current research information using Perplexity's Sonar Pro Search or Sonar Reasoning Pro mode... | `pack-manifest` | `no` |
| `results-analysis` | `community-claude-scholar-experiment-analysis` | This skill should be used when the user asks to analyze experimental results, run strict statistical... | `pack-manifest` | `yes` |
| `results-report` | `community-claude-scholar-experiment-analysis` | This skill should be used when the user asks to write an experiment report, summarize experimental r... | `pack-manifest` | `yes` |
| `review-response` | `science-peer-review` | Systematic review response workflow from comment analysis to professional rebuttal writing. Use when... | `pack-manifest` | `yes` |
| `scholar-evaluation` | `science-literature-citations` | Systematically evaluate scholarly work using the ScholarEval framework, providing structured assessm... | `pack-manifest` | `no` |
| `scholarly-publishing` | `scholarly-publishing-workflow` | End-to-end scholarly publishing workflow: manuscript → figures → LaTeX/Word → submission → revision/... | `pack-manifest` | `no` |
| `scientific-brainstorming` | `research-design` | Research ideation partner. Generate hypotheses, explore interdisciplinary connections, challenge ass... | `pack-manifest` | `no` |
| `scientific-critical-thinking` | `science-literature-citations` | Evaluate scientific claims and evidence quality. Use for assessing experimental design validity, ide... | `pack-manifest` | `no` |
| `scientific-data-preprocessing` | `research-design` | ⚠️ CRITICAL USER EXPERIENCE-BASED SKILL - ALWAYS CONSULT BEFORE DATA PREPROCESSING ⚠️ Prevents catas... | `pack-manifest` | `no` |
| `scientific-reporting` | `science-reporting` | Write research/technical reports with strong structure + figure standards. Supports Markdown/HTML/PD... | `pack-manifest` | `no` |
| `scientific-schematics` | `scholarly-publishing-workflow` | Create publication-quality scientific diagrams using Nano Banana Pro AI with smart iterative refinem... | `pack-manifest` | `no` |
| `scientific-slides` | `science-communication-slides` | Build slide decks and presentations for research talks. Use this for making PowerPoint slides, confe... | `pack-manifest` | `no` |
| `scientific-visualization` | `scholarly-publishing-workflow` | Create publication figures with matplotlib/seaborn/plotly. Multi-panel layouts, error bars, signific... | `pack-manifest` | `no` |
| `scientific-writing` | `scholarly-publishing-workflow` | Core skill for the deep research and writing tool. Write scientific manuscripts in full paragraphs (... | `pack-manifest` | `no` |
| `skill-creator` | `research-design` | Guide for creating effective skills. This skill should be used when users want to create a new skill... | `pack-manifest` | `no` |
| `skill-lookup` | `research-design` | Activates when the user asks about Agent Skills, wants to find reusable AI capabilities, needs to in... | `pack-manifest` | `no` |
| `slides-as-code` | `science-communication-slides` | Build research slides with text-first source (Slidev/Marp/Reveal/Quarto) and reproducible export (PD... | `pack-manifest` | `no` |
| `structured-content-storage` | `research-design` | Enforces structured, highly documented storage for code and data projects. Use when working on machi... | `pack-manifest` | `no` |
| `submission-checklist` | `scholarly-publishing-workflow` | Stage-based submission checklists for papers/reports: pre-submission, submission, revision/rebuttal,... | `pack-manifest` | `no` |
| `ux-researcher-designer` | `research-design` | UX research and design toolkit for Senior UX Designer/Researcher including data-driven persona gener... | `pack-manifest` | `no` |
| `venue-templates` | `scholarly-publishing-workflow` | Access comprehensive LaTeX templates, formatting requirements, and submission guidelines for major s... | `pack-manifest` | `no` |
| `writing-anti-ai` | `community-claude-scholar-paper-writing` | This skill should be used when the user asks to remove AI writing patterns, humanize this text, make... | `pack-manifest` | `yes` |

### 数据分析与可视化

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `matplotlib` | `science-figures-visualization` | Foundational plotting library. Create line plots, scatter, bar, histograms, heatmaps, 3D, subplots,... | `pack-manifest` | `no` |
| `plotly` | `science-figures-visualization` | Interactive scientific and statistical data visualization library for Python. Use when creating char... | `pack-manifest` | `no` |
| `seaborn` | `science-figures-visualization` | Statistical visualization. Scatter, box, violin, heatmaps, pair plots, regression, correlation matri... | `pack-manifest` | `no` |

### 知识库与项目记忆

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `dask` | `heuristic-knowledge` | Parallel/distributed computing. Scale pandas/NumPy beyond memory, parallel DataFrames/Arrays, multi-... | `path-only` | `no` |
| `G2 Legend Expert` | `heuristic-knowledge` | Expert skill for G2 legend development - provides comprehensive knowledge about legend rendering imp... | `path-only` | `no` |
| `knowledge-steward` | `heuristic-knowledge` | AI工作经验知识库管理。适用于用户明确要求'保存到Obsidian'、'记录这个'、'save this insight'、'memo this'、'capture this'等知识沉淀场景。将对话中... | `path-only` | `no` |
| `obsidian-bases` | `community-claude-scholar-obsidian-project-memory` | Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when... | `pack-manifest` | `yes` |
| `obsidian-cli` | `community-claude-scholar-obsidian-project-memory` | Interact with Obsidian vaults using the Obsidian CLI to read, create, search, and manage notes, task... | `pack-manifest` | `yes` |
| `obsidian-experiment-log` | `community-claude-scholar-obsidian-project-memory` | Use this skill when the user discusses experiment design, ablations, training runs, evaluation, base... | `pack-manifest` | `yes` |
| `obsidian-link-graph` | `community-claude-scholar-obsidian-project-memory` | Use this skill when the user wants to repair or strengthen Obsidian wikilinks among existing canonic... | `pack-manifest` | `yes` |
| `obsidian-literature-workflow` | `community-claude-scholar-obsidian-project-memory` | Use this skill when the user keeps paper notes inside an Obsidian project knowledge base and wants f... | `pack-manifest` | `yes` |
| `obsidian-markdown` | `community-claude-scholar-obsidian-project-memory` | Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other O... | `pack-manifest` | `yes` |
| `obsidian-project-bootstrap` | `community-claude-scholar-obsidian-project-memory` | This skill should be used when the user asks to start a new research project, import an existing cod... | `pack-manifest` | `yes` |
| `obsidian-project-lifecycle` | `community-claude-scholar-obsidian-project-memory` | Use this skill when the user wants to detach, archive, purge, or otherwise change the lifecycle stat... | `pack-manifest` | `yes` |
| `obsidian-project-memory` | `community-claude-scholar-obsidian-project-memory` | This skill should be used when the user asks to maintain an Obsidian knowledge base for a research p... | `pack-manifest` | `yes` |
| `obsidian-research-log` | `community-claude-scholar-obsidian-project-memory` | Use this skill when the user is discussing daily research work, TODOs, plans, standups, meetings, mi... | `pack-manifest` | `yes` |
| `obsidian-synthesis-map` | `community-claude-scholar-obsidian-project-memory` | Use this skill when generating higher-level synthesis notes such as literature reviews, comparison m... | `pack-manifest` | `yes` |
| `zotero-obsidian-bridge` | `community-claude-scholar-zotero-obsidian-bridge` | Use this skill when papers are collected in Zotero but the user wants detailed reading notes, projec... | `pack-manifest` | `yes` |

### 检索/搜索/Prompt资产

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `ai-search-hub` | `community-search-aggregation` | Run the AI Search Hub browser automation scripts for Yuanbao, LongCat, Doubao, Qwen, Gemini, Grok, a... | `pack-manifest` | `yes` |
| `deepagent-memory-fold` | `ruc-nlpir-augmentation` | DeepAgent-style memory folding for VCO sessions: compress long context into structured working/tool... | `pack-manifest` | `no` |
| `deepagent-toolchain-plan` | `ruc-nlpir-augmentation` | DeepAgent-style tool discovery for VCO: propose a minimal skill/tool chain (with verification points... | `pack-manifest` | `no` |
| `ena-database` | `heuristic-search` | Access European Nucleotide Archive via API/FTP. Retrieve DNA/RNA sequences, raw reads (FASTQ), genom... | `path-only` | `no` |
| `flashrag-evidence` | `ruc-nlpir-augmentation` | Local evidence retrieval (FlashRAG-style) for VCO/vibe: search protocols/config/skills docs and retu... | `pack-manifest` | `no` |
| `metabolomics-workbench-database` | `heuristic-search` | Access NIH Metabolomics Workbench via REST API (4,200+ studies). Query metabolites, RefMet nomenclat... | `path-only` | `no` |
| `perplexity-search` | `community-search-aggregation` | Perform AI-powered web searches with real-time information using Perplexity models via LiteLLM and O... | `pack-manifest` | `no` |
| `playwright` | `web-scraping` | Use when the task requires automating a real browser from the terminal (navigation, form filling, sn... | `pack-manifest` | `no` |
| `prompt-library` | `prompt-assets-local` | Activates when the user wants to manage, browse, classify, add, or reuse local prompt assets inside... | `pack-manifest` | `yes` |
| `prowler-docs` | `heuristic-search` | > | `path-only` | `no` |
| `scrapling` | `web-scraping` | CLI-first web scraping & content extraction with optional MCP server. Use when you have target URLs... | `pack-manifest` | `no` |
| `senior-prompt-engineer` | `heuristic-search` | World-class prompt engineering skill for LLM optimization, prompt patterns, structured outputs, and... | `path-only` | `no` |
| `uniprot-database` | `heuristic-search` | Direct REST API access to UniProt. Protein searches, FASTA retrieval, ID mapping, Swiss-Prot/TrEMBL.... | `path-only` | `no` |
| `webthinker-deep-research` | `ruc-nlpir-augmentation` | Deep web research for VCO: multi-hop search+browse+extract with an auditable action trace and a stru... | `pack-manifest` | `no` |

### 文档/Office/多媒体

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `content-research-writer` | `docs-media` | Assists in writing high-quality content by conducting research, adding citations, improving hooks, i... | `pack-manifest` | `no` |
| `doc` | `docs-media` | Use when the task involves reading, creating, or editing `.docx` documents, especially when formatti... | `pack-manifest` | `no` |
| `docs-review` | `docs-media` | Review documentation changes for compliance with the Metabase writing style guide. Use when reviewin... | `pack-manifest` | `no` |
| `docs-write` | `docs-media` | Write documentation following Metabase's conversational, clear, and user-focused style. Use when cre... | `pack-manifest` | `no` |
| `docx` | `docs-media` | Document toolkit (.docx). Create/edit documents, tracked changes, comments, formatting preservation,... | `pack-manifest` | `no` |
| `docx-comment-reply` | `docs-media` | Reply to comments (批注) in Word .docx/.doc files: extract comment context, draft replies, write threa... | `pack-manifest` | `no` |
| `Excel Analysis` | `heuristic-doc-media` | Analyze Excel spreadsheets, create pivot tables, generate charts, and perform data analysis. Use whe... | `path-only` | `no` |
| `imagegen` | `docs-media` | Use when the user asks to generate or edit images via the OpenAI Image API (for example: generate im... | `pack-manifest` | `no` |
| `jupyter-notebook` | `docs-media` | Use when the user asks to create, scaffold, or edit Jupyter notebooks (`.ipynb`) for experiments, ex... | `pack-manifest` | `no` |
| `pdf` | `docs-media` | PDF manipulation toolkit. Extract text/tables, create PDFs, merge/split, fill forms, for programmati... | `pack-manifest` | `no` |
| `pptx` | `document-skills` | Presentation toolkit (.pptx). Create/edit slides, layouts, content, speaker notes, comments, for pro... | `path-only` | `no` |
| `screenshot` | `docs-media` | Use when the user explicitly asks for a desktop or system screenshot (full screen, specific app or w... | `pack-manifest` | `no` |
| `senior-computer-vision` | `heuristic-doc-media` | World-class computer vision skill for image/video processing, object detection, segmentation, and vi... | `path-only` | `no` |
| `speech` | `docs-media` | Use when the user asks for text-to-speech narration or voiceover, accessibility reads, audio prompts... | `pack-manifest` | `no` |
| `spreadsheet` | `docs-media` | Use when tasks involve creating, editing, analyzing, or formatting spreadsheets (`.xlsx`, `.csv`, `.... | `pack-manifest` | `no` |
| `theme-factory` | `heuristic-doc-media` | Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML la... | `path-only` | `no` |
| `transcribe` | `docs-media` | Transcribe audio files to text with optional diarization and known-speaker hints. Use when a user as... | `pack-manifest` | `no` |
| `video-studio` | `media-video` | Use when the user asks to create or edit videos end-to-end (script→video, auto-cut/jumpcut, captions... | `pack-manifest` | `no` |
| `writing-docs` | `docs-media` | Guides for writing and editing Remotion documentation. Use when adding docs pages, editing MDX files... | `pack-manifest` | `no` |
| `xan` | `docs-media` | High-performance CSV processing with xan CLI for large tabular datasets, streaming transformations,... | `pack-manifest` | `no` |
| `xlsx` | `docs-media` | Spreadsheet toolkit (.xlsx/.csv). Create/edit with formulas/formatting, analyze data, visualization,... | `pack-manifest` | `no` |

### 部署/宿主/MCP/集成

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `gh-address-comments` | `integration-devops` | Help address review/issue comments on the open GitHub PR for the current branch using gh CLI; verify... | `pack-manifest` | `no` |
| `gh-fix-ci` | `integration-devops` | Use when a user asks to debug or fix failing GitHub PR checks that run in GitHub Actions; use `gh` t... | `pack-manifest` | `no` |
| `MCP Integration` | `heuristic-platform` | This skill should be used when the user asks to add MCP server, integrate MCP, configure MCP in plug... | `path-only` | `no` |
| `modal` | `heuristic-platform` | Run Python code in the cloud with serverless containers, GPUs, and autoscaling. Use when deploying M... | `path-only` | `no` |
| `modal-labs` | `cloud-modalcom` | Modal Labs (modal.com) — run Python on serverless containers with GPUs, batch jobs, and autoscaling.... | `pack-manifest` | `no` |
| `netlify-deploy` | `integration-devops` | Deploy web projects to Netlify using the Netlify CLI (`npx netlify`). Use when the user asks to depl... | `pack-manifest` | `no` |
| `node-zombie-guardian` | `integration-devops` | Use when diagnosing stale or orphaned Node.js processes launched by VCO, auditing ownership/liveness... | `pack-manifest` | `no` |
| `performance-testing` | `integration-devops` | Benchmark indicator performance with BenchmarkDotNet. Use for Series/Buffer/Stream benchmarks, regre... | `pack-manifest` | `no` |
| `security-best-practices` | `integration-devops` | Perform language and framework specific security best-practice reviews and suggest improvements. Tri... | `pack-manifest` | `no` |
| `security-ownership-map` | `integration-devops` | Analyze git repositories to build a security ownership topology (people-to-file), compute bus factor... | `pack-manifest` | `no` |
| `security-threat-model` | `integration-devops` | Repository-grounded threat modeling that enumerates trust boundaries, assets, attacker capabilities,... | `pack-manifest` | `no` |
| `sentry` | `integration-devops` | Use when the user asks to inspect Sentry issues or events, summarize recent production errors, or pu... | `pack-manifest` | `no` |
| `skypilot-multi-cloud-orchestration` | `heuristic-platform` | Multi-cloud orchestration for ML workloads with automatic cost optimization. Use when you need to ru... | `path-only` | `no` |
| `smart-file-writer` | `integration-devops` | Intelligent file write error handler: diagnoses permissions, disk space, path length, file locks bef... | `pack-manifest` | `no` |
| `ssh-skill` | `community-ssh-operations` | CRITICAL: This skill MUST be used for ALL SSH operations. NEVER use bash 'ssh' or 'scp' commands dir... | `pack-manifest` | `yes` |
| `vercel-deploy` | `integration-devops` | Deploy applications and websites to Vercel. Use when the user requests deployment actions like deplo... | `pack-manifest` | `no` |
| `yeet` | `integration-devops` | Use only when the user explicitly asks to stage, commit, push, and open a GitHub pull request in one... | `pack-manifest` | `no` |

### Skill维护与体系扩展

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `hook-development` | `community-claude-scholar-skill-ops` | This skill should be used when the user asks to create a hook, add a PreToolUse/PostToolUse/Stop hoo... | `pack-manifest` | `yes` |
| `skill-installer` | `.system` | Install Codex skills into $CODEX_HOME/skills from a curated list or a GitHub repo path. Use when a u... | `path-only` | `no` |

### 垂直领域专业能力

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `algorithm-engineer-dualstack` | `science-matlab-octave` | 面向调度算法、深度学习、图像算法、避障算法等任务的通用算法工程技能。负责从需求澄清、建模、算法选型、评价指标设计、Python/MATLAB实现、实验设计、结果落盘、测试验证到交付说明的完整链路。适用... | `pack-manifest` | `yes` |
| `alphafold-database` | `bio-science` | Access AlphaFold's 200M+ AI-predicted protein structures. Retrieve structures by UniProt ID, downloa... | `pack-manifest` | `no` |
| `anndata` | `bio-science` | This skill should be used when working with annotated data matrices in Python, particularly for sing... | `pack-manifest` | `no` |
| `arboreto` | `bio-science` | Infer gene regulatory networks (GRNs) from gene expression data using scalable algorithms (GRNBoost2... | `pack-manifest` | `no` |
| `astropy` | `science-astropy` | Comprehensive Python library for astronomy and astrophysics. This skill should be used when working... | `pack-manifest` | `no` |
| `benchling-integration` | `science-lab-automation` | Benchling R&D platform integration. Access registry (DNA, proteins), inventory, ELN entries, workflo... | `pack-manifest` | `no` |
| `biopython` | `bio-science` | Primary Python toolkit for molecular biology. Preferred for Python-based PubMed/NCBI queries (Bio.En... | `pack-manifest` | `no` |
| `bioservices` | `bio-science` | Primary Python tool for 40+ bioinformatics services. Preferred for multi-database workflows: UniProt... | `pack-manifest` | `no` |
| `brenda-database` | `science-chem-drug` | Access BRENDA enzyme database via SOAP API. Retrieve kinetic parameters (Km, kcat), reaction equatio... | `pack-manifest` | `no` |
| `cellxgene-census` | `bio-science` | Query CZ CELLxGENE Census (61M+ cells). Filter by cell type/tissue/disease, retrieve expression data... | `pack-manifest` | `no` |
| `chembl-database` | `science-chem-drug` | Query ChEMBL bioactive molecules and drug discovery data. Search compounds by structure/properties,... | `pack-manifest` | `no` |
| `cirq` | `science-quantum` | Google quantum computing framework. Use when targeting Google Quantum AI hardware, designing noise-a... | `pack-manifest` | `no` |
| `clinical-decision-support` | `science-clinical-regulatory` | Generate professional clinical decision support (CDS) documents for pharmaceutical and clinical rese... | `pack-manifest` | `no` |
| `clinical-reports` | `science-clinical-regulatory` | Write comprehensive clinical reports including case reports (CARE guidelines), diagnostic reports (r... | `pack-manifest` | `no` |
| `clinicaltrials-database` | `science-clinical-regulatory` | Query ClinicalTrials.gov via API v2. Search trials by condition, drug, location, status, or phase. R... | `pack-manifest` | `no` |
| `clinpgx-database` | `science-clinical-regulatory` | Access ClinPGx pharmacogenomics data (successor to PharmGKB). Query gene-drug interactions, CPIC gui... | `pack-manifest` | `no` |
| `clinvar-database` | `bio-science` | Query NCBI ClinVar for variant clinical significance. Search by gene/position, interpret pathogenici... | `pack-manifest` | `no` |
| `cobrapy` | `bio-science` | Constraint-based metabolic modeling (COBRA). FBA, FVA, gene knockouts, flux sampling, SBML models, f... | `pack-manifest` | `no` |
| `cosmic-database` | `bio-science` | Access COSMIC cancer mutation database. Query somatic mutations, Cancer Gene Census, mutational sign... | `pack-manifest` | `no` |
| `datamol` | `science-chem-drug` | Pythonic wrapper around RDKit with simplified interface and sensible defaults. Preferred for standar... | `pack-manifest` | `no` |
| `deepchem` | `science-chem-drug` | Molecular ML with diverse featurizers and pre-built datasets. Use for property prediction (ADMET, to... | `pack-manifest` | `no` |
| `deeptools` | `bio-science` | NGS analysis toolkit. BAM to bigWig conversion, QC (correlation, PCA, fingerprints), heatmaps/profil... | `pack-manifest` | `no` |
| `diffdock` | `science-chem-drug` | Diffusion-based molecular docking. Predict protein-ligand binding poses from PDB/SMILES, confidence... | `pack-manifest` | `no` |
| `drugbank-database` | `science-chem-drug` | Access and analyze comprehensive drug information from the DrugBank database including drug properti... | `pack-manifest` | `no` |
| `ensembl-database` | `bio-science` | Query Ensembl genome database REST API for 250+ species. Gene lookups, sequence retrieval, variant a... | `pack-manifest` | `no` |
| `esm` | `bio-science` | Comprehensive toolkit for protein language models including ESM3 (generative multimodal protein desi... | `pack-manifest` | `no` |
| `fda-database` | `science-clinical-regulatory` | Query openFDA API for drugs, devices, adverse events, recalls, regulatory submissions (510k, PMA), s... | `pack-manifest` | `no` |
| `flowio` | `bio-science` | Parse FCS (Flow Cytometry Standard) files v2.0-3.1. Extract events as NumPy arrays, read metadata/ch... | `pack-manifest` | `no` |
| `fluidsim` | `science-fluidsim-cfd` | Framework for computational fluid dynamics simulations using Python. Use when running fluid dynamics... | `pack-manifest` | `no` |
| `gene-database` | `bio-science` | Query NCBI Gene via E-utilities/Datasets API. Search by symbol/ID, retrieve gene info (RefSeqs, GO,... | `pack-manifest` | `no` |
| `geniml` | `bio-science` | This skill should be used when working with genomic interval data (BED files) for machine learning t... | `pack-manifest` | `no` |
| `geo-database` | `science-geospatial` | Access NCBI GEO for gene expression/genomics data. Search/download microarray and RNA-seq datasets (... | `pack-manifest` | `no` |
| `geomaster` | `science-geospatial` | Comprehensive geospatial science skill covering remote sensing, GIS, spatial analysis, machine learn... | `pack-manifest` | `no` |
| `geopandas` | `science-geospatial` | Python library for working with geospatial vector data including shapefiles, GeoJSON, and GeoPackage... | `pack-manifest` | `no` |
| `gget` | `bio-science` | CLI/Python toolkit for rapid bioinformatics queries. Preferred for quick BLAST searches. Access to 2... | `pack-manifest` | `no` |
| `ginkgo-cloud-lab` | `science-lab-automation` | Submit and manage protocols on Ginkgo Bioworks Cloud Lab (cloud.ginkgo.bio), a web-based interface f... | `pack-manifest` | `no` |
| `gtars` | `heuristic-domain` | High-performance toolkit for genomic interval analysis in Rust with Python bindings. Use when workin... | `path-only` | `no` |
| `gwas-database` | `bio-science` | Query NHGRI-EBI GWAS Catalog for SNP-trait associations. Search variants by rs ID, disease/trait, ge... | `pack-manifest` | `no` |
| `histolab` | `science-medical-imaging` | Lightweight WSI tile extraction and preprocessing. Use for basic slide processing tissue detection,... | `pack-manifest` | `no` |
| `hmdb-database` | `science-chem-drug` | Access Human Metabolome Database (220K+ metabolites). Search by name/ID/structure, retrieve chemical... | `pack-manifest` | `no` |
| `imaging-data-commons` | `science-medical-imaging` | Query and download public cancer imaging data from NCI Imaging Data Commons using idc-index. Use for... | `pack-manifest` | `no` |
| `iso-13485-certification` | `science-clinical-regulatory` | Comprehensive toolkit for preparing ISO 13485 certification documentation for medical device Quality... | `pack-manifest` | `no` |
| `kegg-database` | `bio-science` | Direct REST API access to KEGG (academic use only). Pathway analysis, gene-pathway mapping, metaboli... | `pack-manifest` | `no` |
| `labarchive-integration` | `science-lab-automation` | Electronic lab notebook API integration. Access notebooks, manage entries/attachments, backup notebo... | `pack-manifest` | `no` |
| `latchbio-integration` | `science-lab-automation` | Latch platform for bioinformatics workflows. Build pipelines with Latch SDK, @workflow/@task decorat... | `pack-manifest` | `no` |
| `matchms` | `science-matchms-spectra` | Spectral similarity and compound identification for metabolomics. Use for comparing mass spectra, co... | `pack-manifest` | `no` |
| `matlab` | `science-matlab-octave` | MATLAB and GNU Octave numerical computing for matrix operations, data analysis, visualization, and s... | `pack-manifest` | `no` |
| `medchem` | `science-chem-drug` | Medicinal chemistry filters. Apply drug-likeness rules (Lipinski, Veber), PAINS filters, structural... | `pack-manifest` | `no` |
| `molfeat` | `science-chem-drug` | Molecular featurization for ML (100+ featurizers). ECFP, MACCS, descriptors, pretrained models (Chem... | `pack-manifest` | `no` |
| `neuropixels-analysis` | `science-neuropixels` | Neuropixels neural recording analysis. Load SpikeGLX/OpenEphys data, preprocess, motion correction,... | `pack-manifest` | `no` |
| `omero-integration` | `science-medical-imaging` | Microscopy data management platform. Access images via Python, retrieve datasets, analyze pixels, ma... | `pack-manifest` | `no` |
| `opentargets-database` | `bio-science` | Query Open Targets Platform for target-disease associations, drug target discovery, tractability/saf... | `pack-manifest` | `no` |
| `opentrons-integration` | `science-lab-automation` | Official Opentrons Protocol API for OT-2 and Flex robots. Use when writing protocols specifically fo... | `pack-manifest` | `no` |
| `pathml` | `science-medical-imaging` | Computational pathology toolkit for analyzing whole-slide images (WSI) and multiparametric imaging d... | `pack-manifest` | `no` |
| `pdb-database` | `bio-science` | Access RCSB PDB for 3D protein/nucleic acid structures. Search by text/sequence/structure, download... | `pack-manifest` | `no` |
| `pennylane` | `science-quantum` | Hardware-agnostic quantum ML framework with automatic differentiation. Use when training quantum cir... | `pack-manifest` | `no` |
| `protocolsio-integration` | `science-lab-automation` | Integration with protocols.io API for managing scientific protocols. This skill should be used when... | `pack-manifest` | `no` |
| `pubchem-database` | `science-chem-drug` | Query PubChem via PUG-REST API/PubChemPy (110M+ compounds). Search by name/CID/SMILES, retrieve prop... | `pack-manifest` | `no` |
| `pydeseq2` | `bio-science` | Differential gene expression analysis (Python DESeq2). Identify DE genes from bulk RNA-seq counts, W... | `pack-manifest` | `no` |
| `pydicom` | `science-medical-imaging` | Python library for working with DICOM (Digital Imaging and Communications in Medicine) files. Use th... | `pack-manifest` | `no` |
| `pylabrobot` | `science-lab-automation` | Vendor-agnostic lab automation framework. Use when controlling multiple equipment types (Hamilton, T... | `pack-manifest` | `no` |
| `pymatgen` | `science-pymatgen` | Materials science toolkit. Crystal structures (CIF, POSCAR), phase diagrams, band structure, DOS, Ma... | `pack-manifest` | `no` |
| `pymoo` | `science-pymoo-optimization` | Multi-objective optimization framework. NSGA-II, NSGA-III, MOEA/D, Pareto fronts, constraint handlin... | `pack-manifest` | `no` |
| `pysam` | `bio-science` | Genomic file toolkit. Read/write SAM/BAM/CRAM alignments, VCF/BCF variants, FASTA/FASTQ sequences, e... | `pack-manifest` | `no` |
| `pytdc` | `science-chem-drug` | Therapeutics Data Commons. AI-ready drug discovery datasets (ADME, toxicity, DTI), benchmarks, scaff... | `pack-manifest` | `no` |
| `qiskit` | `science-quantum` | IBM quantum computing framework. Use when targeting IBM Quantum hardware, working with Qiskit Runtim... | `pack-manifest` | `no` |
| `qutip` | `science-quantum` | Quantum physics simulation library for open quantum systems. Use when studying master equations, Lin... | `pack-manifest` | `no` |
| `rdkit` | `science-chem-drug` | Cheminformatics toolkit for fine-grained molecular control. SMILES/SDF parsing, descriptors (MW, Log... | `pack-manifest` | `no` |
| `reactome-database` | `bio-science` | Query Reactome REST API for pathway analysis, enrichment, gene-pathway mapping, disease pathways, mo... | `pack-manifest` | `no` |
| `rowan` | `science-rowan-chemistry` | Cloud-based quantum chemistry platform with Python API. Preferred for computational chemistry workfl... | `pack-manifest` | `no` |
| `scanpy` | `bio-science` | Single-cell RNA-seq analysis. Load .h5ad/10X data, QC, normalization, PCA/UMAP/t-SNE, Leiden cluster... | `pack-manifest` | `no` |
| `scvi-tools` | `bio-science` | This skill should be used when working with single-cell omics data analysis using scvi-tools, includ... | `pack-manifest` | `no` |
| `simpy` | `science-simpy-simulation` | Process-based discrete-event simulation framework in Python. Use this skill when building simulation... | `pack-manifest` | `no` |
| `string-database` | `bio-science` | Query STRING API for protein-protein interactions (59M proteins, 20B interactions). Network analysis... | `pack-manifest` | `no` |
| `tiledbvcf` | `science-tiledbvcf` | Efficient storage and retrieval of genomic variant data using TileDB. Scalable VCF/BCF ingestion, in... | `pack-manifest` | `no` |
| `torchdrug` | `heuristic-domain` | Graph-based drug discovery toolkit. Molecular property prediction (ADMET), protein modeling, knowled... | `path-only` | `no` |
| `treatment-plans` | `science-clinical-regulatory` | Generate concise (3-4 page), focused medical treatment plans in LaTeX/PDF format for all clinical sp... | `pack-manifest` | `no` |
| `zinc-database` | `science-chem-drug` | Access ZINC (230M+ purchasable compounds). Search by ZINC ID/SMILES, similarity searches, 3D-ready s... | `pack-manifest` | `no` |

### 金融与经济

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `alpha-vantage` | `finance-edgar-macro` | Access real-time and historical stock market data, forex rates, cryptocurrency prices, commodities,... | `pack-manifest` | `no` |
| `datacommons-client` | `finance-edgar-macro` | Work with Data Commons, a platform providing programmatic access to public statistical data from glo... | `pack-manifest` | `no` |
| `edgartools` | `finance-edgar-macro` | Python library for accessing, analyzing, and extracting data from SEC EDGAR filings. Use when workin... | `pack-manifest` | `no` |
| `fred-economic-data` | `finance-edgar-macro` | Query FRED (Federal Reserve Economic Data) API for 800,000+ economic time series from 100+ sources.... | `pack-manifest` | `no` |
| `hedgefundmonitor` | `finance-edgar-macro` | Query the OFR (Office of Financial Research) Hedge Fund Monitor API for hedge fund data including SE... | `pack-manifest` | `no` |
| `market-research-reports` | `finance-edgar-macro` | Generate comprehensive market research reports (50+ pages) in the style of top consulting firms (McK... | `pack-manifest` | `no` |
| `usfiscaldata` | `finance-edgar-macro` | Query the U.S. Treasury Fiscal Data API for federal financial data including national debt, governme... | `pack-manifest` | `no` |

### 执行强化与流程纪律

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `mama` | `pua-family` | 妈妈唠叨模式 — 中国式妈妈唠叨驱动 AI 穷尽一切方案。底层行为约束不变（三条红线、方法论、7项清单），旁白从大厂PUA变成妈妈碎碎念。Triggers on: '/pua:mama', '/pua... | `path-only` | `no` |
| `p10` | `pua-family` | P10 CTO mode — define strategic direction, design org topology, manage P9 teams. Use when user says... | `path-only` | `no` |
| `p7` | `pua-family` | P7 Senior Engineer mode — solution-driven execution under P8 supervision. Use when user says 'P7模式',... | `path-only` | `no` |
| `p9` | `pua-family` | P9 Tech Lead mode — write Task Prompts, manage P8 agent teams, never write code yourself. Use when u... | `path-only` | `no` |
| `pro` | `pua-family` | PUA Pro extensions: self-evolution tracking, compaction state protection, KPI reporting, leaderboard... | `path-only` | `no` |
| `pua` | `community-high-agency` | Forces high-agency exhaustive problem-solving with corporate PUA pressure. Triggers on user frustrat... | `pack-manifest` | `yes` |
| `pua-en` | `pua-family` | Put your AI on a Performance Improvement Plan. Forces exhaustive problem-solving with Western big-te... | `path-only` | `no` |
| `pua-ja` | `pua-family` | お前のAIを詰めろ。日本企業の詰め文化と体系的デバッグ方法論で全ての手段を尽くさせる。トリガー条件：(1) タスク失敗2回以上または同じアプローチの微調整ループ; (2)「解決できません」と言おうとす... | `path-only` | `no` |
| `pua-loop` | `pua-family` | PUA Loop — autonomous iterative development with PUA pressure. Keeps running until task is done, no... | `path-only` | `no` |
| `shot` | `pua-family` | PUA Shot — v2 原始浓缩版（449行全量注入），拆分前的完整单文件版本，味道最浓。零依赖零 reference，一次性全部注入上下文。适合 sub-agent 注入、需要最强 PUA 效果... | `path-only` | `no` |
| `yes` | `pua-family` | SB Leader 夸夸模式 — ENFP 型领导，懂情绪有节奏。底层行为不变（三条红线、方法论），旁白从施压变成共情+鼓励+偶尔戏谑吐槽。Triggers on: '/pua:yes', '夸夸模式... | `path-only` | `no` |

### 未归档/路径级

| Skill | 二级分组 | 用途摘要 | 路由面 | Custom层 |
| --- | --- | --- | --- | --- |
| `algorithmic-art` | `path-only` | Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. U... | `path-only` | `no` |
| `etetoolkit` | `path-only` | Phylogenetic tree toolkit (ETE). Tree manipulation (Newick/NHX), evolutionary event detection, ortho... | `path-only` | `no` |
| `explaining-machine-learning-models` | `path-only` | Explain trained machine learning models through feature attribution, local explanations, and behavio... | `path-only` | `no` |
| `file-organizer` | `path-only` | Intelligently organizes your files and folders across your computer by understanding context, findin... | `path-only` | `no` |
| `gradient-methods` | `path-only` | Problem-solving strategies for gradient methods in optimization | `path-only` | `no` |
| `math` | `path-only` | Unified math capabilities - computation, solving, and explanation. I route to the right tool. | `path-only` | `no` |
| `mathematical-logic-expert` | `path-only` | Expert in formal logic, model theory, computability, and foundations of mathematics | `path-only` | `no` |
| `networkx` | `path-only` | Comprehensive toolkit for creating, analyzing, and visualizing complex networks and graphs in Python... | `path-only` | `no` |
| `propositional-logic` | `path-only` | Problem-solving strategies for propositional logic in mathematical logic | `path-only` | `no` |
| `pufferlib` | `path-only` | This skill should be used when working with reinforcement learning tasks including high-performance... | `path-only` | `no` |
| `pymc-bayesian-modeling` | `path-only` | Compatibility alias for the descriptive PyMC skill name. Delegate to the canonical local `pymc` payl... | `path-only` | `no` |
| `pytorch-lightning` | `path-only` | Deep learning framework (PyTorch Lightning). Organize PyTorch code into LightningModules, configure... | `path-only` | `no` |
| `sympy` | `path-only` | Use this skill when working with symbolic mathematics in Python. This skill should be used for symbo... | `path-only` | `no` |
| `vibe-do-it` | `path-only` | Execute through the full governed path with an implementation-forward bias while keeping canonical v... | `path-only` | `no` |
| `weights-and-biases` | `path-only` | Track ML experiments with automatic logging, visualize training in real-time, optimize hyperparamete... | `path-only` | `no` |



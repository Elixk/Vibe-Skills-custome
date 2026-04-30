# Custom Doc Migration Notes

Updated: 2026-04-29

## 迁移目标

这轮不是把 3.0.0 的中文文档原样复制到 3.1.0 custom fork，而是保留高价值认知，重写成适合当前仓库维护面的文档。

## 主要来源

高价值旧文档：

- `skills管理和安装指南.md`
- `skill智能调用与复杂Skill接入指南.md`

参考但不直接继承的 3.1.0 文档：

- `docs/status/current-state.md`
- `docs/install/custom-workflow-onboarding.md`

## 保留了什么

- 对项目结构和 custom layer 的整体理解
- “可见不等于可调用”的路由观念
- 新增 skill 必须同时满足结构、准入、验证、记录的标准
- 用 inventory / verification / task log 追踪迁移状态的做法

## 明确废弃了什么

- 把 3.0.0 的安装说明直接当成 3.1.0 custom fork 维护指南
- 把宿主侧 `skills/custom` 接入模式，混同为仓库侧 `bundled/skills` 维护模式
- 把运行时治理模板中的 TDD 约束直接套到纯文档任务
- 只复制 skill 或只改文档，不做 route smoke test 和锁文件更新

## 本轮补写说明

本轮 `/vibe` governance artifacts 已生成，但 runtime 执行阶段实际没有写出目标文档，而是跑了无关 gate。最终交付以仓库中补写的以下文件为准：

- `docs/custom-fork-current-state.md`
- `docs/custom-skill-onboarding-and-verification-guide.md`
- 本说明文件
- `logs/tasks/2026-04-29-documentation-migration-and-guide-rewrite.md`

# game-dev-skills

[English quick start](#english-quick-start) · [MIT License](LICENSE)

游戏开发 Skill 库：把《万历丰穰录》项目中的可复用设计、开发与验收方法沉淀为独立的 AI Agent Skills。适用于 Godot 4.x / GDScript 与 2D 模拟经营类游戏，玩法设计与资源流程也可用于其他引擎。

## 技能索引

| Skill | 何时使用 |
| --- | --- |
| [gameplay-loop-design](skills/gameplay-loop-design/SKILL.md) | 核心玩法、区域规划、主线目标、简化操作 |
| [godot-system-integration](skills/godot-system-integration/SKILL.md) | 既有工程功能开发、模块协同、资源/场景接入 |
| [simulation-economy](skills/simulation-economy/SKILL.md) | 库存、生产链、独立区域、贸易、时间结算 |
| [npc-population-jobs](skills/npc-population-jobs/SKILL.md) | NPC 自治、职业调度、人口容量和对话招募 |
| [farming-content-systems](skills/farming-content-systems/SKILL.md) | 作物注册、季节、田地、水分和农业配套 |
| [pixel-art-pipeline](skills/pixel-art-pipeline/SKILL.md) | 横版像素美术、视差、帧动画、季节与昼夜 |
| [game-save-migrations](skills/game-save-migrations/SKILL.md) | 存档兼容、迁移、状态恢复 |
| [godot-qa-handoff](skills/godot-qa-handoff/SKILL.md) | 引擎验证、回归测试、阶段归档和 AI 交接 |

## 如何使用

每个技能目录都包含带有 name 和 description 的 SKILL.md，可独立作为 Agent Skill 使用。将所需目录整体复制到支持 Agent Skills 的工具的技能目录，或让 AI 阅读对应 SKILL.md 并执行。不要将整个库当成全局强制规则；按当前任务选择必要技能。

例：新增水稻或其他农业内容时，先用 godot-system-integration 检查真实工程，再用 farming-content-systems 实施；涉及持久化时参考 game-save-migrations，最后使用 godot-qa-handoff 验收。

## 设计原则

- 可玩性优先于系统堆积；玩家决定方向，自动化减少重复劳动。
- 渐进式扩展、职责分离、数据驱动；优先复用现有工程。
- 设计决策与实际代码分开，版本和参数以当前工程为准。
- 静态检查、引擎测试、实际试玩分别报告，不将未经运行的项目标成已通过。

整理依据：原项目总体设计纲领 V2.2、农业第二轮开发记录（水稻与水田基础）及居民招募、城市/庄园独立运营和像素美术相关设计讨论。项目特定例子用于解释方法，不代表其他项目必须采用相同机制。

本库仅存放可复用技能与使用说明，不包含游戏源码、素材或存档。

## 开源许可与贡献

本仓库的 Skill 文档采用 [MIT 许可证](LICENSE)。允许个人及商业项目自由使用、修改与再分发，保留版权与许可证声明即可。许可仅覆盖本仓库内容，不包含原游戏工程、素材或存档。

欢迎独立开发者通过 [Issues](https://github.com/mol1234567777/game-dev-skills/issues) 分享实际应用中的问题、改进建议，也欢迎提交 Pull Request。建议每次贡献聚焦一项可复用方法，说明适用场景、具体做法及验证结果；请勿提交他人未授权的素材、源代码或个人数据。

## English quick start

This repository contains eight reusable AI agent skills distilled from the development of a 2D side-view management game. The workflows are especially useful for Godot 4 and GDScript, but many design principles are engine-independent. Instructions are primarily in Chinese with English skill names and descriptions; agents can read and apply them in your preferred language.

1. Browse the skill index above and choose the skill that matches your current development task.
2. Copy its folder into your assistant's supported Agent Skills directory, or point the assistant directly to the corresponding `SKILL.md`.
3. Provide your actual project context and ask the assistant to follow the relevant workflow. Combine skills when needed (for example, agriculture + save migrations + QA).
4. Verify results in your engine. A static review alone does not prove playability or runtime correctness.

Free for personal and commercial use under the [MIT License](LICENSE). Issues and pull requests based on real development experience are welcome. The original game code and assets are not included.

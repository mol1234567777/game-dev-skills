---
name: godot-system-integration
description: Extend an existing Godot 4 project with GDScript gameplay modules, scenes, resources and system integrations. Use when implementing or reviewing a subsystem; prefer incremental changes over greenfield rewrites.
---

# Godot 增量系统开发

1. 确认最新工程和真实引擎版本：读 project.godot、主场景、Autoload、输入映射、相关 .gd/.tscn/.tres、当前存档与测试。设计稿、旧 ZIP 和历史命名不是现有实现的证据。
2. 追踪现有调用链，列出状态所有者、调用入口、信号和持久化字段，先复用已有管理器。局部节点能处理的职责不新增全局 Autoload；不因新系统重写无关模块。
3. 定义最小接口与规则。配置（Resource/.tres）和运行时状态分别存放；统一稳定 ID，不靠显示名称识别数据。跨系统通过明确 API 或信号更新，不直接改别的管理器内部字典。
4. 沿完整链路集成：注册数据 → 场景/动作 → 规则 → 状态更新 → UI/动画反馈 → 存档 → 测试。新增内容应进入现有筛选、列表、统计、事件与货物链，而非只在单一面板能看到。
5. 保留既有资源 ID、节点路径和信号契约，确需迁移时提供迁移规则。让初始化、离开场景及再次进入时的注册/注销可重复；防止重复信号、悬空引用和初始化顺序问题。

## Godot 特有检查
- .tscn/.tres 引用实际存在；脚本类名与注册一致；节点类型、NodePath、信号参数与脚本匹配。
- 物理行为在对应更新阶段处理，模拟按统一时钟/明确事件驱动，不把资源增长与帧率绑定。
- UI 读状态、发出合法请求，不维护业务数据的第二份权威副本。
- 在可用引擎中执行导入、GDScript 解析、最小场景及旧流程回归。若只有静态审查，明确标注，不能写“可正常运行”。

交付工作包含真实变更、接口和依赖说明、测试结果；按任务范围决定是否改存档或打包，不默认扩张功能。

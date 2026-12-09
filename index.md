# 阅读索引
更新：2026-12-09

## 正式阅读产物

### Agent Memory
[Reflective Memory：从 Agent 记忆到持续学习系统](topics/reflective-memory.md)
专题技术文章，涵盖记忆与学习的区别、Harness、Agent-centric 架构、证据链、运行时、可靠性及效果评估。包含学习闭环、Agent-centric 架构和演进地图三幅 SVG，以及 Mermaid 机制图。基于讨论综合，原文及实验待进一步核验。

### Agent Organization
[从 AI 工具到持续学习的智能组织](topics/agent-organization.md)
专题综述：多 Agent 与 RM 的价值、成本模型、组织学习、对照评估及四幅 SVG 图示。

### Agent Training
[WorkFactory：从专业工作意图到可执行的 Agent 训练环境](readings/workfactory.md)
深度解读：语义依赖、执行修复、教师轨迹、实验与工程启发；基于二手解读，原论文待核验。

### Agent Engineering
[Loops You Can Trust：从 Agent 执行到可信工作闭环](readings/loops-you-can-trust.md)
深度解读：验证瓶颈、可观测工具、执行隔离、质量门禁、自动调度、StyleX 迁移与持续学习；基于公开转载，区分作者实践与工程推论。

[精读 Hanako《Loops and Graphs》：Agent 如何验收、返工与学习](readings/agent-loops-and-graphs-hanako.md)
深度解读。通过模块迁移解释四类节点、局部返工、学习回边和按风险审批，附可复算的并行与重试成本例子。

## 配套技术资料
- [把开发团队的 Agent 接成工作图](architecture/software-delivery-graph.md)：用功能交付与缺陷修复说明两层主管、局部返工、独立验收与新增角色的条件。
- [Agent-centric Memory](architecture/agent-centric-memory.md)：身份、作用域、迁移。
- [Qoder Reflective Memory 适配实践：踩坑复盘与架构收敛](practice/qoder-rm-implementation.md)：11 项问题、采集架构演进图、Hook 时序、反思隔离、状态语义、恢复与验收；区分实施反馈与待验证建议。
- [Google RM 系列参考](readings/google-reflective-memory-series.md)：原始链接与参考实现。

## 维护
[维护规范](AGENTS.md)。

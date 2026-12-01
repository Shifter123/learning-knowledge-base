# Agent-centric Memory
日期：2026-12-01；状态：设计建议

![Agent-centric 架构](../assets/reflective-memory/agent-centric-memory.svg)

- Agent：稳定逻辑身份，私有轨迹及经验；存储独立于工作目录。
- User：授权范围内共享偏好，唯一权威来源。
- Repository：薄层权威项目知识，优先引用代码、README、AGENTS.md；稳定仓库映射，歧义不合并。
- Workspace：临时执行状态；Session：短期上下文。

经验 schema：id、owner agent_id、visibility、type、status、trigger、preconditions、lesson、recommended_action、limitations、applicability（repo、工具版本等）、origin（task、workspace、commit）、evidence、timestamps、version、usage。
授权过滤先于检索；再按相关性、适用性、状态、时效及上下文预算选择。当前事实与明确规则优先。默认禁止跨 Agent 私有访问。

迁移：盘点备份、可信归属、未知隔离、保留 ID 和证据、修复引用、dry-run、幂等、完整性验证、并发切换与回滚；旧库只读归档，不长期双写。
验收：同 Agent 跨 workspace、不同 Agent 隔离、并发不丢失、去重、适用性负例、恢复与真实对话自动触发。

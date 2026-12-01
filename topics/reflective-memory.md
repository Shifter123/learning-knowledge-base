# Reflective Memory（RM）
更新：2026-12-01

## 核心模型
RM 是外部持续学习机制，不等同于模型参数训练。Learn the User 与 Learn the Job 是两个学习方向。建议闭环：Recall → Execute → Observe → Reflect → Validate → Remember → Reuse → Evaluate。
Working、User、Episodic、Job（semantic/procedural）是逻辑类型，独立于所有权和适用范围。

## 架构决策（设计建议）
Agent 是学习主体，Workspace 是执行环境，Repository 是适用边界，Task 是学习单元。稳定可信 agent_id 独立于会话和目录；经验默认私有，跨自身工作区复用。所有权、适用性、来源独立建模。详见 [Agent-centric 架构](../architecture/agent-centric-memory.md)。

## 生命周期
任务轨迹记录目标、尝试、失败、恢复、结果和验证。反思门控优先处理纠错、失败恢复、复杂任务及经验反证；允许无新经验。验证因果、证据、适用性、安全及冲突后去重写入。
状态建议：Candidate → Verified / Rejected；Verified → Disputed / Deprecated；Disputed 可重新验证。记录证据、版本、使用反馈和反证。不得将候选当作事实。

## 运行时
Always-on RM, On-demand Memory。会话初始化身份、路径、运行规则及必要用户偏好；每个独立任务按需检索相关经验；任务结束按门控反思。不要全量注入轨迹或经验。若已有全局用户记忆可靠读写接口，Learn the User 可复用它，避免双重权威来源。自动触发须以真实对话验证，脚本可调用不等于自动集成。

## 工程与评估
先建立 baseline，再处理原子写入、恢复、隐私、身份隔离、并发、幂等、状态机与证据链，随后优化反思与检索质量。未知身份拒绝私有访问；检索失败可无记忆降级。
ON/OFF 对照保持模型、任务、工具和预算一致；衡量成功率、重复错误、工具调用、返工、token、延迟、错误应用、反思成本和长期收益。功能通过不等于学习有效。
不预设向量库、云服务或复杂状态机。Dreaming、自动技能演化、跨 Agent 共享和 Harness 演化属于后续可选方向。

## 来源与状态
[Google Reflective Memory 系列参考索引](../readings/google-reflective-memory-series.md)。本文为讨论综合及工程建议，非原文逐条复述；本次未重新核验原文或复现实验。

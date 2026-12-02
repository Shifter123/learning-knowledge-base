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


## 运行边界与语义任务边界分离（2026-12-02）

### 参考架构的事实与边界

Google Cloud Reflective Memory 系列 [Part 3](https://medium.com/google-cloud/ai-agent-vs-ai-harness-where-memory-actually-lives-7067e64d20a3) 和 [Part 4](https://medium.com/google-cloud/anthropic-just-gave-agents-dreams-here-s-how-to-build-your-own-on-google-cloud-e509b0e1e6ba) 将工作轨迹的保存、作用域与反思调度交给 Harness。其[基准脚本](https://github.com/cuppibla/reflective-memory-demo/blob/main/learn-the-job/bench_trajectory.py) 由外部程序执行独立工单，显式记录种子轨迹及已知失败原因，然后反思并执行 ON/OFF 测试。[ADK Event Loop](https://adk.dev/runtime/event-loop/) 区分 Session 与 Invocation，一个 Invocation 可以关联多次模型和工具调用。该示例未证明任意多轮聊天的自动语义任务切分，也未证明自动判定所有任务结果；未成功读取 demo_trajectory.py 全文。

### 设计建议：Capture First, Interpret Later

不要把业务模型输出特定字符串作为采集证据的前置条件。程序负责记录运行事实，反思器负责理解任务语义和经验。Session 是交互容器，Run/Invocation 是可观测执行单元，Task 是语义工作单元，Episode 是可反思的证据集合，Lesson 是派生知识。一个 Task 可以跨多个 Run，一个 Run 也可能涉及多个 Task。

```mermaid
flowchart TD
    A[Runtime events] --> B{Authorized business run?}
    B -->|No| C[Internal audit only]
    B -->|Yes| D[Incremental evidence checkpoints]
    D --> E[Run spans with stable IDs]
    E --> F[Pending evidence]
    F --> G[Semantic grouping and reflection]
    G --> H{Evidence supports lesson?}
    H -->|Yes| I[Validate and persist]
    H -->|Uncertain| J[Candidate or defer]
    H -->|No value| K[Dismiss]
```

在可控制的调度器中，可信 task_id 优先；在开放式 IDE 中，可用 UserPromptSubmit、Stop、工具事件与 transcript 增量构造 Run span，不等于每轮均生成 Lesson。Qoder [Hook 文档](https://docs.qoder.com/zh/extensions/hooks) 描述这些事件与 transcript，且示例显示 Stop 后可能还有最终文本，因此需在下一事件时补采尾部；实际版本须实测，不能假定 Hook 完整可靠。程序使用事件 ID/采集游标、稳定 span ID 和幂等入队；上下文压缩、截断、重复事件及中断均需处理。无可靠任务边界时允许保留 provisional span 或在反思阶段合并相邻证据，禁止凭空宣称任务完成。无工具调用也可能有用户纠错或设计决策，不能一律丢弃。

采集是机械职责，语义分组及经验归纳可以使用模型，但其失败不应使原始证据丢失。Run stopped 不等于 Task success；整体 Outcome unknown 也不阻止充分证据支持的局部 Lesson 获得验证。内部反思/验证会话按可信用途元数据排除业务采集。保留已有队列、证据快照、验证与幂等回写，优先局部修改。

验收：无任何特殊模型标记的普通多轮任务、跨任务切换、同任务延续、纠错、工具失败、Stop 重试、Stop 后尾部事件、压缩及关闭、内部会话隔离。分别测量证据覆盖率、重复率、分组准确性、反思成本与学习效果，而非只统计 Episode 数量。以上为适配开放式 Harness 的设计建议，未独立验证实际 IDE 实现。

# Qoder Reflective Memory 适配实践：踩坑复盘与架构收敛

更新：2026-12-02｜Engineering Guide / 实践复盘

## 导读

在通用 IDE Agent Runtime 上实现 Reflective Memory（RM），困难不只是如何提炼经验，而是如何在不干扰正常任务的前提下可靠观察执行过程、隔离内部学习活动、正确验证经验并在未来任务中复用。

本次实践最重要的发现是：**会话生命周期、运行生命周期、语义任务生命周期和学习生命周期必须分离。** 确定性的采集和持久化应由程序承担，语义理解和经验提炼才由模型承担。

证据边界：本文根据阶段性实施反馈和实现报告归纳通用工程问题，未独立审计本地代码、测试日志、实际记忆数据或运行环境。报告通过不等于独立验证；尚未实施或验证的方案明确标记为设计建议。本文不披露私有代码、工作区路径、会话标识或任务内容。

## 1. 问题总览

| 问题 | 证据性质 | 当前状态 |
|---|---|---|
| 记忆以项目/工作区为归属 | 实际实施反馈 | 报告已改为 Agent-centric |
| 功能可调用与自动运行混淆 | 集成验收缺口 | 部分验证 |
| 一次会话只生成一个 Episode | 实际运行反馈 | 有条件修复 |
| 依赖 RM_TASK_END 输出标记 | 报告明确限制 | 运行事件驱动改造待验证 |
| auto-session-end 固定 outcome unknown | 实际运行反馈 | 经验晋升阻塞已报告修复；真实关闭路径待验证 |
| 反思子会话生成业务 Episode | 实际运行反馈 | 报告已隔离并初步实测 |
| 任务结果与经验可信度耦合 | 实际流程设计缺陷 | 报告已分离 |
| Reflection Apply 跨文件部分失败 | 报告明确限制 | 可重试，完整恢复待验证 |
| Hook 时序与语义边界不等价 | 运行时适配风险 | 需按安装版本实测 |
| 手动反思可用不代表自动调度 | 实际运行方式及验收缺口 | 自动调度未证明 |
| 功能通过不代表学习有效 | 效果评估缺口 | 长期净收益未证明 |

这些问题主要集中在身份与存储、运行时集成、证据采集、反思治理、效果评估五个层次。底层数据缺失和污染会逐级影响上层，不能只靠优化 Reflection Prompt 补救。

## 2. 身份与存储：从 Project-centric 到 Agent-centric

初版按项目保存记忆，对于长期存在且在多个工作区中执行任务的 Agent，这会使同一个学习主体的经验被拆散。正确的抽象应区分所有权、适用性和来源（Ownership / Applicability / Origin）。

![Agent-centric Memory](../assets/reflective-memory/agent-centric-memory.svg)

Agent 是长期学习主体；Workspace 是执行环境；Repository 是权威项目知识来源及适用边界之一；Session 是交互容器；Task 是语义工作单元。稳定 agent_id 不应从当前路径或模型自报身份推导。经验默认私有，授权过滤先于检索；项目特定经验可以属于某个 Agent，并在同一仓库的不同工作区复用。不同项目之间不能仅凭路径或文本相似度合并经验。

报告称已完成 Agent-centric 改造及既定验收；实际跨工作区召回和并发隔离仍应持续验证。迁移需要备份、可信归属、未知记录隔离、保留版本及证据、幂等和回滚。详见 [Agent-centric 架构](../architecture/agent-centric-memory.md)。

## 3. 自动运行：可调用不是已集成

脚本、Skill、Rules 和 Hook 代表不同程度的运行时控制。脚本成功执行只能证明能力存在；Rules 依赖模型遵守；Hook 依赖实际事件覆盖；能够控制完整执行循环的 Harness 才有更强的生命周期保证。不能假定第三方 IDE 提供不存在的原生接口。

Always-on Reflective Memory, On-demand Memory Loading：会话开始初始化身份和存储入口，按需注入用户偏好和适用经验，不把全部历史注入上下文。Learn the User 可复用可信的全局用户记忆，避免重复权威来源；Job Memory 按 Agent 归属。

实际验收应从普通新会话开始，不显式提示 RM，记录自动召回、实际应用、反思触发和写入。手动命令成功不能替代这一验收。

## 4. Episode 粒度与任务结束标记：三阶段演进

![Episode capture evolution](../assets/qoder-rm/runtime-capture-evolution.svg)

### 第一阶段：Session-centric

实际现象是一个会话只产生一个 Episode，后续对话未获得有效采集。可能根因是只在 SessionEnd 采集，或幂等键错误地以 session_id 为单位，尚未独立审计源码确认具体原因。

### 第二阶段：Task-aware，但依赖模型输出

第一次修复引入 RM_TASK_END，以显式标记分隔任务。报告中的真实会话包含任务 A/B，产生两个 Episode；但未输出标记的多任务会话仍只能得到一个 SessionEnd 补偿 Episode。这是有条件的修复：数据模型支持多 Episode，但运行可靠性仍依赖概率性的模型行为。

### 第三阶段：Runtime-driven Capture（建议，待验证）

不要为了采集先判断任务是否结束。先保存客观运行证据，再解释语义边界（Capture First, Interpret Later）。

Session 容纳多个 Run；Run 由可观测执行事件关联；Task 是语义工作目标；Episode 是可反思的证据集合；Lesson 是派生知识。一个 Task 可以跨多个 Run，一个 Run 也可能涉及多个 Task。Checkpoint 只负责保存增量证据，不等于 Episode；Episode 也不必产生 Lesson。

在开放式 IDE 中，从实际可用的 Hook 与 Transcript 构造运行跨度，维护稳定事件标识、采集游标、证据修订号和幂等写入。已有可靠 Transcript 可通过引用与必要快照保存证据，避免重复复制整个会话。语义分组可交给已有 Reflector，不必新增一个强制模型调用；边界不确定时保留 provisional 记录，不虚构任务完成。RM_TASK_END 最多作为兼容性辅助信号，不得成为采集前提。

Google RM 的参考 benchmark 由外部程序执行明确的客服工单，ADK 则区分 Session 和 Invocation；不能把该示例理解为已解决任意开放式聊天的自动任务切分。参考 [Google RM 源码](https://github.com/cuppibla/reflective-memory-demo/blob/main/learn-the-job/bench_trajectory.py)、[ADK Event Loop](https://adk.dev/runtime/event-loop/) 与 [运行边界设计](../architecture/agent-centric-memory.md#运行边界与语义任务边界分离2026-12-02)。

## 5. Hook 时序：运行停止不是任务成功

下表是设计映射，不是所有 Qoder 版本的能力保证。需对照 [Qoder Hook 文档](https://docs.qoder.com/zh/extensions/hooks) 和实际安装版本验证事件名称、输入字段与触发时机。

| 事件 | 建议处理 | 不应推导 |
|---|---|---|
| UserPromptSubmit | 记录请求边界，补采前次尾部 | 必然开始独立业务 Task |
| Tool / PostToolUse / Failure | 记录必要操作和结果 | 整体任务成功 |
| Stop | 保存运行检查点 | 语义任务结束或成功 |
| PreCompact | 保存未处理的必要证据 | 任务结束 |
| SessionEnd | 补偿剩余证据 | 所有任务完成且证据完整 |

此前查阅的文档示例显示最终响应可能晚于 Stop；这应在本地验证而非视为已复现故障。真实 UI 关闭路径尚未单独复验。不能只依赖 SessionEnd，否则关闭异常、压缩或时序差异可能造成证据遗漏。增量游标需处理重复事件、晚到记录、截断、重写、中断及恢复；无法保证尾部最终补采时，应暴露完整性限制。

```mermaid
sequenceDiagram
    participant U as User
    participant H as Runtime
    participant C as Collector
    participant S as Evidence Store
    participant R as Reflector
    U->>H: Normal request
    H->>C: Prompt event
    C->>S: Start or resume run
    H->>C: Tool events
    C->>S: Incremental evidence
    H->>C: Stop
    C->>S: Checkpoint
    H->>C: Later runtime event
    C->>S: Reconcile late evidence
    S->>R: Selected evidence packet
    R->>R: Group tasks and extract lessons
```

## 6. Outcome Unknown 与 Lesson Validity

实际问题：auto-session-end 固定写入 Unknown，并且旧晋升条件要求 Verifier 批准且 Episode Outcome 非 Unknown。

Unknown 不是天然无效；它表示整体结果尚不能确认。失败或未完成的任务仍可能具有充分支持的局部负向经验；成功任务中的因果解释也可能缺乏证据。任务结果必须与经验主张的证据强度分开。

| 对象 | 示例状态或决策 |
|---|---|
| Task | Running / Completed / Interrupted |
| Episode | Provisional / Finalized |
| Outcome | Success / Partial / Failure / Unknown |
| Reflection processing | Pending / Processing / Processed |
| Reflection decision | Dismiss / Create / Update / Dispute |
| Lesson | Candidate / Verified / Rejected / Disputed / Deprecated |

报告显示已取消整体 Outcome 非 Unknown 的晋升前提，支持多条 Lesson、拒绝原因分类，并避免将 Rejected / Disputed / Deprecated 强制降为 Candidate。真实关闭路径的 Outcome 采集和回写仍待验证。

Verified 需要具体主张有充分证据、明确适用条件、验证结果一致、无未处理关键反证并满足治理要求。Schema 校验仅保证结构合法，独立模型批准也不能代替外部证据。Dismiss 是正常的无新增价值决策，证据不足可保留 Candidate，已证伪应拒绝。

## 7. 内部会话递归污染

实际现象：反思子会话被当成普通业务会话生成 Episode。

```mermaid
flowchart TD
    A[Business session] --> B[Business episode]
    B --> R[Reflector and verifier]
    R -->|incorrect capture| X[Internal episode]
    X -->|recursive reflection| R
    R -->|controlled apply| L[Original episode and lessons]
    R -->|audit only| Q[Internal logs]
    classDef bad fill:#fbe8e6,stroke:#b6534e,color:#334155
    class X bad
```

这可能令模型推论被再次当作业务事实，形成自我确认和递归排队。应隔离业务数据面与内部学习控制面。内部 Reflection、Verification、Maintenance 会话保留必要审计日志，但不得创建新的业务 Episode、Pending Job 或触发普通反思。

报告称已用内部会话登记、内部 Agent ID、标题前缀和 RM_INTERNAL_ROLE 标识多层识别，并在多个 Hook 跳过内部活动；初步真实会话中没有生成第三条业务 Episode。标题和文本标记只能作为辅助信息，不应作为可信身份或授权的唯一依据；内部用途应由可信启动器或 Harness 在首次采集前登记，并传播至内部子会话。

旧污染数据应先备份、识别与隔离，不不可逆批量删除；确保不进入正常召回、反思和学习指标。

## 8. Reflection Apply：可重试不等于可恢复

报告明确指出跨文件 Apply 不具备完整事务：Episode 更新成功而 Lesson 写入失败时保留可重试状态，但不回滚。这是已知限制，并非已经发生的生产数据损坏。现有 per-episode lock 和 Packet 版本保护是基础，但仍需故障注入验证。

```mermaid
flowchart TD
    P[Prepare: stable apply ID and evidence revision] --> E[Idempotent episode update]
    E --> L[Idempotent lesson operations]
    L --> C[Commit and publish]
    E -->|partial failure| R[Persist retry state]
    L -->|partial failure| R
    R --> P
```

小规模文件存储不必立即迁移数据库。可以先采用可恢复操作记录、幂等键、版本检查和明确提交可见性。每条 Lesson 的写入进度应可恢复；未完成的必要提交不应提前暴露给正常召回；旧 Packet 不覆盖新证据；Pending 不提前标记完成。并发涉及同一 Lesson 时，单个 Episode 锁未必充分，需确认跨 Episode 冲突控制。

## 9. 反思调度与学习效果：两个独立验收问题

手动执行 /rm-reflect 得到 Dismiss、Candidate 和 Verified，证明反思路径至少可调用；不能证明常规任务会自动调度它，也不能证明这些经验正确或能改善未来执行。当前应保持采集与反思调度解耦，先证实采集可靠，再决定是否有可信、低成本的自动调度入口。暂不引入 Dreaming、自动技能演化或跨 Agent 自动共享。

实施报告给出 verify.mjs 46/46、rms.test.mjs 41/41、生命周期 10/10、Hook 18/18、Reflection Pipeline 4/4；真实会话 A/B 生成两条业务 Episode，内部角色未新增第三条。这些是报告数据，未独立复验，不应将不同测试组加总为覆盖率或学习有效性结论。

| 验收层 | 核心问题 |
|---|---|
| Functional Correctness | 能否可靠采集、隔离、持久化与恢复 |
| Memory Quality | 是否形成正确、有适用条件的有效经验 |
| Task Improvement | 经验是否真正影响决策并改善任务结果 |
| Longitudinal Learning | 多次学习后是否取得长期净收益、避免退化 |

应区分 Retrieved、Injected、Applied、Validated。观察真实错误、返工、人类纠错、工具调用、适用性、负迁移和总成本。使用隔离的 Memory OFF / ON / Frozen Memory 对照，固定模型、任务及验收标准；Oracle Memory 可作为应用能力诊断，但不能泄漏正式测试答案。详见 [RM 专题](../topics/reflective-memory.md) 与 [Agent Organization](../topics/agent-organization.md)。

## 10. 下一轮改造与验收

优先保留现有 Pending、Packet、Reflector、Verifier、Schema Validation、Reflection Apply 及知识治理模块，不重新实现完整 RM。

1. 移除 RM_TASK_END 强制依赖：使用真实运行事件采集，不要求业务 Agent 输出控制字符串。
2. 验证多任务与多轮：无标记普通对话中的所有必要证据可追溯；同一任务多轮不被机械切分；边界不确定时保留 provisional。
3. 验证真实 Hook 路径：Stop 重试、尾部事件、压缩、中断、恢复、UI 关闭；记录采集覆盖率与重复率。
4. 强化内部隔离：反思、验证及其子会话不产生业务 Episode；旧污染数据不进入正常路径。
5. 故障注入：在 Apply 各关键写入步骤中断，验证幂等、版本保护、可见性与恢复。
6. 保留 Unknown 的真实性：成功、部分成功、失败和不确定案例分别测试；局部经验验证不依赖整体成功。
7. 独立验证调度、召回和应用：普通任务无需主动提示 RM，明确哪些环节已经自动、哪些仍手动。
8. 在采集可靠后冻结基础架构，开展真实任务观察与受控 ON/OFF 评估；不以增加模块或记忆数量代替效果证据。

## 11. 可迁移的工程原则

- 学习主体、执行环境、适用范围及来源独立建模。
- Capture First, Interpret Later：语义边界不确定不应造成原始证据丢失。
- 让 Runtime 管运行，让 Harness 管事实采集，让模型管理解，让证据约束经验验证。
- 任务完成、任务成功、经验正确和经验有效复用是四件不同的事。
- 隔离业务数据面与内部学习控制面，避免模型自我确认。
- 可靠性以可恢复、幂等和明确可见性为准，不只看文件生成。
- 自动采集、自动反思、自动召回与实际应用分别验证。
- 功能闭环是学习闭环的前提，不是学习收益的证明。

## 12. 演进记录与阅读关联

2026-12-01：初始实践记录称 Agent-centric RM 已实施并通过既定验收；建议优先可靠性、安全、状态机与证据链、身份并发、benchmark、反思及检索质量。
2026-12-02：根据实际问题与实施报告扩展为工程复盘；引入 Runtime-driven Capture 作为下一阶段设计，而非已完成能力。

相关资料：[Agent-centric Memory](../architecture/agent-centric-memory.md)、[Reflective Memory 专题](../topics/reflective-memory.md)、[Google RM 系列参考](../readings/google-reflective-memory-series.md)。

最终目标不是让系统更可靠地制造记忆，而是使 Agent 因为拥有有效经验而更可靠地完成真实工作。

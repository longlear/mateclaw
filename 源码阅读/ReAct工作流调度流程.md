# ReAct 工作流调度流程

## 概述

ReAct 工作流基于 LangGraph4j 框架构建，实现了经典的 Reasoning-Action-Observation 循环。工作流由 `AgentGraphBuilder.buildReActGraph()` 方法创建，编译为 `CompiledGraph` 后供 `StateGraphReActAgent` 调用。

## 工作流调度流程图

```mermaid
graph TD
    START([START]) --> ReasoningNode[推理节点<br/>ReasoningNode]
    
    ReasoningNode -->|需要工具调用| ActionNode[执行节点<br/>ActionNode]
    ReasoningNode -->|观察历史过长| SummarizingNode[总结节点<br/>SummarizingNode]
    ReasoningNode -->|直接回答| FinalAnswerNode[最终回答节点<br/>FinalAnswerNode]
    ReasoningNode -->|迭代超限| LimitExceededNode[超限处理节点<br/>LimitExceededNode]
    
    ActionNode --> ObservationNode[观察节点<br/>ObservationNode]
    
    ObservationNode -->|继续推理| ReasoningNode
    ObservationNode -->|观察历史过长| SummarizingNode
    ObservationNode -->|迭代超限| LimitExceededNode
    ObservationNode -->|可以回答| FinalAnswerNode
    
    SummarizingNode --> ReasoningNode
    
    LimitExceededNode --> FinalAnswerNode
    
    FinalAnswerNode -->|有目标且未评估| GoalEvaluationNode[目标评估节点<br/>GoalEvaluationNode]
    FinalAnswerNode -->|无目标或已评估| END([END])
    
    GoalEvaluationNode -->|需要追问| ReasoningNode
    GoalEvaluationNode -->|完成或跳过| END
```

## 节点详解

### 1. ReasoningNode（推理节点）

**位置**: `vip.mate.agent.graph.node.ReasoningNode`

**职责**:
- ReAct 循环的 "Thought" 阶段
- 调用 LLM 进行单次推理，判断是否需要工具调用
- 通过 `internalToolExecutionEnabled=false` 禁用 ChatModel 内部工具循环，使 StateGraph 完全控制 ReAct 循环
- 支持 `forced_tool_call` 机制：审批通过后的重放请求可跳过 LLM 调用，直接发出预批准的工具调用
- 使用 `NodeStreamingChatHelper` 进行流式调用，实时推送 content/thinking 增量

**是否调用模型**: ✅ **是** - 调用 LLM 进行推理

---

### 2. ActionNode（执行节点）

**位置**: `vip.mate.agent.graph.node.ActionNode`

**职责**:
- ReAct 循环的 "Action" 阶段
- 将工具调用委托给 `ToolExecutionExecutor` 执行
- 支持并发执行和审批屏障
- 支持 `forced_replay` 阶段：审批通过的重放调用跳过 ToolGuard 检查直接执行
- 检测 `load_skill` 调用时，提取技能清单的约束条件写入 ProgressLedger
- 工具调用成功后自动回填 ProgressLedger，使 LLM 在下一轮看到已完成的工具调用记录

**是否调用模型**: ❌ **否** - 仅执行工具，不调用 LLM

---

### 3. ObservationNode（观察节点）

**位置**: `vip.mate.agent.graph.node.ObservationNode`

**职责**:
- ReAct 循环的 "Observation" 阶段
- 处理工具执行结果，通过 `ObservationProcessor` 进行标准化和截断
- 递增迭代计数器
- 判断是否需要进入 summarizing 阶段
- 是 `maxIterations` 强制执行的核心节点之一
- 支持迭代退款机制：当一轮只包含 `load_skill`、`enable_tool` 等元工具时，退还该轮迭代计数
- 文件修改工具（`write_file`、`edit_file`）首次成功调用后，注入验证提醒

**是否调用模型**: ❌ **否** - 仅处理工具结果，不调用 LLM

---

### 4. SummarizingNode（总结节点）

**位置**: `vip.mate.agent.graph.node.SummarizingNode`

**职责**:
- 当观察历史过长或单次工具结果超过阈值时，对历史进行总结压缩
- 触发条件：
  - 最后一轮不再需要工具调用，但 observationHistory 过长
  - 单次工具结果超过阈值
  - 多轮观察已经足够回答，但直接传给 FinalAnswerNode 过于冗长
- 使用 `NodeStreamingChatHelper` 进行流式调用，实时推送 content/thinking 增量

**是否调用模型**: ✅ **是** - 调用 LLM 进行总结压缩

---

### 5. LimitExceededNode（超限处理节点）

**位置**: `vip.mate.agent.graph.node.LimitExceededNode`

**职责**:
- 当迭代次数达到 `maxIterations` 时由 dispatcher 路由至此节点
- 不会直接抛异常，而是向 LLM 注入友好的系统提示，要求其基于已有信息给出最终回答
- 工程化超限机制：
  1. 如果 observationHistory 过长，先做内联压缩
  2. 注入 "停止工具调用" 系统指令
  3. 让 LLM 生成简洁最终回答
  4. 标记 `finishReason = MAX_ITERATIONS_REACHED`
- 使用 `NodeStreamingChatHelper` 进行流式调用，实时推送 content/thinking 增量

**是否调用模型**: ✅ **是** - 调用 LLM 生成超限后的最终回答

---

### 6. FinalAnswerNode（最终回答节点）

**位置**: `vip.mate.agent.graph.node.FinalAnswerNode`

**职责**:
- 汇聚所有终止路径的最终回答生成
- 处理三种路径：
  - **直接回答路径**: 使用 ReasoningNode 产出的 `finalAnswer`
  - **Summarizing 路径**: 基于 `summarizedContext` 构建回答
  - **LimitExceeded 路径**: 使用 `finalAnswerDraft`
- 支持 RFC-052 `RETURN_DIRECT` 路径：工具结果直接作为最终回答，无需 LLM 处理
- 负责设置最终的 `finalAnswer`、`finalThinking` 和 `finishReason`
- 保留上游节点设置的 `CONTENT_STREAMED` / `THINKING_STREAMED` 标志位

**是否调用模型**: ❌ **否** - 仅汇聚上游结果，不调用 LLM

---

### 7. GoalEvaluationNode（目标评估节点）

**位置**: `vip.mate.agent.graph.node.GoalEvaluationNode`

**职责**:
- 位于 FinalAnswerNode 和图 END 之间
- 在稳定的终端答案上运行评估（上游 finishReason / evidence 检查已完成）
- 对特定 `finishReason` 跳过评估（`evidence_insufficient`、`stopped`、`error_fallback`、`return_direct`、`max_iterations_reached`、`awaiting_approval`）
- 调用评估器，持久化 agent/eval LLM 调用差异 + 分数 + 差距
- 决策：`completed` / `exhausted` / `followup` / `continue`
- `completed` 和 `exhausted` 仅更新 `mate_agent_goal.status`，不影响图的 `FINISH_REASON`
- 对于 `followup`，设置 `GOAL_FOLLOWUP_PROMPT` 并清除可能导致重入短路的状态

**是否调用模型**: ✅ **是** - 调用 LLM 进行目标评估

---

## 调度规则

### 边定义

| 源节点 | 目标节点 | 类型 | 说明 |
|--------|----------|------|------|
| START | ReasoningNode | 固定边 | 工作流入口 |
| ReasoningNode | ActionNode / SummarizingNode / FinalAnswerNode / LimitExceededNode | 条件边 | 由 `ReasoningDispatcher` 决定 |
| ActionNode | ObservationNode | 固定边 | 工具执行后进入观察 |
| ObservationNode | ReasoningNode / SummarizingNode / LimitExceededNode / FinalAnswerNode | 条件边 | 由 `ObservationDispatcher` 决定 |
| SummarizingNode | ReasoningNode | 固定边 | 总结后继续推理 |
| LimitExceededNode | FinalAnswerNode | 固定边 | 超限后生成最终回答 |
| FinalAnswerNode | GoalEvaluationNode / END | 条件边 | 有目标且未评估时进入评估 |
| GoalEvaluationNode | ReasoningNode / END | 条件边 | 由 `GoalEvaluationDispatcher` 决定 |

### 条件路由逻辑

#### ReasoningDispatcher
根据以下状态决定下一节点：
- `NEEDS_TOOL_CALL` = true → ActionNode
- `OBSERVATION_HISTORY` 过长 → SummarizingNode
- `FINAL_ANSWER` 已生成 → FinalAnswerNode
- 迭代超限 → LimitExceededNode

#### ObservationDispatcher
根据以下状态决定下一节点：
- 迭代次数 >= maxIterations → LimitExceededNode
- `OBSERVATION_HISTORY` 过长 → SummarizingNode
- 可以继续推理 → ReasoningNode
- 可以直接回答 → FinalAnswerNode

#### GoalEvaluationDispatcher
根据评估结果决定：
- 需要追问 → ReasoningNode
- 完成或跳过 → END

---

## 模型调用统计

| 节点 | 调用模型 | 调用方式 | 用途 |
|------|----------|----------|------|
| ReasoningNode | ✅ | 流式调用 | LLM 推理，判断是否需要工具调用 |
| ActionNode | ❌ | - | 仅执行工具 |
| ObservationNode | ❌ | - | 仅处理工具结果 |
| SummarizingNode | ✅ | 流式调用 | 总结压缩观察历史 |
| LimitExceededNode | ✅ | 流式调用 | 超限后生成最终回答 |
| FinalAnswerNode | ❌ | - | 仅汇聚结果 |
| GoalEvaluationNode | ✅ | 流式调用 | 目标评估 |

---

## 关键设计特点

1. **完全控制的 ReAct 循环**: 通过 `internalToolExecutionEnabled=false` 禁用 ChatModel 内部工具循环，使 StateGraph 完全控制推理-执行-观察循环

2. **流式输出**: 所有调用 LLM 的节点都使用 `NodeStreamingChatHelper` 进行流式调用，实时推送 content/thinking 增量到前端

3. **迭代控制**: 通过 `maxIterations` 和 `ObservationDispatcher` 实现迭代上限控制，超限时由 `LimitExceededNode` 优雅处理

4. **上下文压缩**: 当观察历史过长时，由 `SummarizingNode` 进行总结压缩，避免上下文溢出

5. **目标追踪**: `GoalEvaluationNode` 在回答生成后评估目标完成情况，支持追问机制

6. **审批集成**: 支持 `forced_tool_call` 机制，审批通过后可跳过 LLM 推理直接执行工具

7. **迭代退款**: 元工具（`load_skill`、`enable_tool`）调用不消耗迭代计数

8. **生命周期监听**: 使用 `ReActLifecycleListener` 监听节点生命周期事件

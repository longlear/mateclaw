# Plan-Execute 工作流调度流程

## 概述

Plan-Execute 工作流基于 LangGraph4j 框架构建，实现了"先规划后执行"的 Agent 模式。工作流由 `AgentGraphBuilder.buildPlanExecuteGraph()` 方法创建，编译为 `CompiledGraph` 后供 `StateGraphPlanExecuteAgent` 调用。

与 ReAct 工作流的"边推理边执行"不同，Plan-Execute 工作流先让 LLM 制定完整计划，再逐步执行每个步骤。

## 工作流调度流程图

```mermaid
graph TD
    START([START]) --> PlanGenerationNode[计划生成节点<br/>PlanGenerationNode]
    
    PlanGenerationNode -->|需要规划| StepExecutionNode[步骤执行节点<br/>StepExecutionNode]
    PlanGenerationNode -->|直接回答| DirectAnswerNode[直接回答节点<br/>DirectAnswerNode]
    
    StepExecutionNode -->|还有步骤| StepExecutionNode
    StepExecutionNode -->|步骤失败需重新规划| PlanGenerationNode
    StepExecutionNode -->|所有步骤完成| PlanSummaryNode[计划汇总节点<br/>PlanSummaryNode]
    StepExecutionNode -->|异常终止| END
    
    PlanSummaryNode -->|有目标且未评估| GoalEvaluationNode[目标评估节点<br/>GoalEvaluationNode]
    PlanSummaryNode -->|无目标或已评估| END([END])
    
    DirectAnswerNode -->|有目标且未评估| GoalEvaluationNode
    DirectAnswerNode -->|无目标或已评估| END
    
    GoalEvaluationNode -->|需要追问| PlanGenerationNode
    GoalEvaluationNode -->|完成或跳过| END
```

## 节点详解

### 1. PlanGenerationNode（计划生成节点）

**位置**: `vip.mate.agent.graph.plan.node.PlanGenerationNode`

**职责**:
- 任务分流节点，决定用户请求的处理路径
- 输出三种路由决策之一：
  - `direct_answer` — 纯知识问题，无需工具调用，无需规划
  - 单步计划 — 需要工具但只需单个连贯操作（steps=1）
  - 多步计划 — 真正独立的子任务（2-6 步）
- 当 `needs_planning=false` 时，通过 `NodeStreamingChatHelper` 流式输出直接回答，图经 `DirectAnswerNode` 退出
- 当需要规划时，通过 `PlanningService` 持久化计划，然后进入 `StepExecutionNode`
- 支持自动从计划派生目标（当步骤数 >= 2 时）
- 支持按步骤分配给不同的专家 Agent（per-step delegation）

**是否调用模型**: ✅ **是** - 调用 LLM 进行任务分类和计划生成

---

### 2. StepExecutionNode（步骤执行节点）

**位置**: `vip.mate.agent.graph.plan.node.StepExecutionNode`

**职责**:
- 执行当前步骤，使用显式工具执行循环（`internalToolExecutionEnabled=false`）
- 单步最大工具调用次数限制为 `MAX_TOOL_CALLS_PER_STEP=100`，与 `BaseAgent.MAX_ITERATIONS_HARD_CEILING` 对齐
- 单步墙钟超时限制（`stepWallClockTimeoutMs`），防止单个 LLM 流卡住
- 支持 `NEEDS_APPROVAL` 审批流程：对需要审批的工具调用创建 pending，发出 SSE 事件后返回审批提示（非阻塞）
- 支持按步骤委派：当步骤分配给专家 Agent 时，通过 `DelegateAgentTool` 执行
- 每步执行后更新 `CURRENT_STEP_INDEX`、`CURRENT_STEP_RESULT`、`COMPLETED_RESULTS` 等状态

**是否调用模型**: ✅ **是** - 调用 LLM 进行单步推理（决定使用哪些工具）

---

### 3. PlanSummaryNode（计划汇总节点）

**位置**: `vip.mate.agent.graph.plan.node.PlanSummaryNode`

**职责**:
- 汇总所有步骤的执行结果
- 调用 LLM 生成最终总结回答
- 调用 `planningService.completePlan()` 标记计划完成
- 构建汇总 prompt：结合 `workingContext`（包含对话历史摘要）和各步骤结果
- 使用 `NodeStreamingChatHelper` 进行流式调用，实时推送 content/thinking 增量

**是否调用模型**: ✅ **是** - 调用 LLM 生成最终总结

---

### 4. DirectAnswerNode（直接回答节点）

**位置**: `vip.mate.agent.graph.plan.node.DirectAnswerNode`

**职责**:
- 当 `PlanGenerationNode` 将用户消息分类为简单问题时，此节点传递直接回答
- 将 `DIRECT_ANSWER` 状态值传播到 `FINAL_SUMMARY`，使图以规范位置终止
- 不修改内容，仅做状态转移
- 早期版本在 `CONTENT_STREAMED=true` 时跳过写入 `FINAL_SUMMARY`，导致 IM 渠道（钉钉/Slack/Telegram）回复丢失

**是否调用模型**: ❌ **否** - 仅传递状态，不调用 LLM

---

### 5. GoalEvaluationNode（目标评估节点）

**位置**: `vip.mate.agent.graph.node.GoalEvaluationNode`

**职责**:
- 位于 `PlanSummaryNode` / `DirectAnswerNode` 和图 END 之间
- 在稳定的终端答案上运行评估（上游 finishReason / evidence 检查已完成）
- 对特定 `finishReason` 跳过评估（`evidence_insufficient`、`stopped`、`error_fallback`、`return_direct`、`max_iterations_reached`、`awaiting_approval`）
- 调用评估器，持久化 agent/eval LLM 调用差异 + 分数 + 差距
- 决策：`completed` / `exhausted` / `followup` / `continue`
- `completed` 和 `exhausted` 仅更新 `mate_agent_goal.status`，不影响图的 `FINISH_REASON`
- 对于 `followup`，设置 `GOAL_FOLLOWUP_PROMPT` 并清除可能导致重入短路的状态
- 使用 `GraphFlavor.PLAN_EXECUTE` 标识，与 ReAct 工作流的评估行为区分

**是否调用模型**: ✅ **是** - 调用 LLM 进行目标评估

---

## 调度规则

### 边定义

| 源节点 | 目标节点 | 类型 | 说明 |
|--------|----------|------|------|
| START | PlanGenerationNode | 固定边 | 工作流入口 |
| PlanGenerationNode | StepExecutionNode / DirectAnswerNode | 条件边 | 由 `PlanGenerationDispatcher` 决定 |
| StepExecutionNode | StepExecutionNode / PlanSummaryNode / PlanGenerationNode / END | 条件边 | 由 `StepProgressDispatcher` 决定 |
| PlanSummaryNode | GoalEvaluationNode / END | 条件边 | 有目标且未评估时进入评估 |
| DirectAnswerNode | GoalEvaluationNode / END | 条件边 | 有目标且未评估时进入评估 |
| GoalEvaluationNode | PlanGenerationNode / END | 条件边 | 由 `GoalEvaluationDispatcher` 决定 |

### 条件路由逻辑

#### PlanGenerationDispatcher
根据 `NEEDS_PLANNING` 状态决定下一节点：
- `NEEDS_PLANNING=true` → StepExecutionNode（需要执行计划）
- `NEEDS_PLANNING=false` → DirectAnswerNode（直接回答）

#### StepProgressDispatcher
根据步骤执行进度决定下一节点：
- 还有未执行步骤 → StepExecutionNode（继续执行）
- 所有步骤完成 → PlanSummaryNode（生成总结）
- 步骤失败需重新规划 → PlanGenerationNode（re-plan，受 `PLAN_REPLAN_COUNT` 限制）
- 异常终止 → END

#### PlanSummaryNode / DirectAnswerNode 后的目标评估路由
根据目标状态决定：
- 有活跃目标且本轮未评估 → GoalEvaluationNode
- 无目标或已评估 → END

#### GoalEvaluationDispatcher
根据评估结果决定：
- 需要追问 → PlanGenerationNode（重新规划）
- 完成或跳过 → END

---

## 模型调用统计

| 节点 | 调用模型 | 调用方式 | 用途 |
|------|----------|----------|------|
| PlanGenerationNode | ✅ | 流式调用 | 任务分类 + 计划生成 |
| StepExecutionNode | ✅ | 流式调用 | 单步推理（决定工具调用） |
| PlanSummaryNode | ✅ | 流式调用 | 生成最终总结 |
| DirectAnswerNode | ❌ | - | 仅传递状态 |
| GoalEvaluationNode | ✅ | 流式调用 | 目标评估 |

---

## 关键设计特点

1. **先规划后执行**: 与 ReAct 的"边推理边执行"不同，Plan-Execute 先制定完整计划，再逐步执行

2. **任务分流**: `PlanGenerationNode` 不仅生成计划，还负责判断是否需要规划，简单问题直接回答

3. **步骤级工具循环**: 每个步骤内部有自己的工具调用循环，单步最多 100 次工具调用

4. **步骤失败恢复**: 步骤失败时可触发重新规划（re-plan），受 `PLAN_REPLAN_COUNT` 限制

5. **流式输出**: 所有调用 LLM 的节点都使用 `NodeStreamingChatHelper` 进行流式调用

6. **审批集成**: 支持 `NEEDS_APPROVAL` 流程，需要审批的工具调用会暂停执行等待用户确认

7. **按步骤委派**: 支持将不同步骤分配给不同的专家 Agent 执行

8. **目标追踪**: `GoalEvaluationNode` 在回答生成后评估目标完成情况，支持追问机制

9. **直接回答优化**: 简单问题不生成计划，直接回答，减少不必要的 LLM 调用

10. **计划持久化**: 通过 `PlanningService` 持久化计划状态，支持跨会话恢复

---

## 与 ReAct 工作流的对比

| 特性 | ReAct 工作流 | Plan-Execute 工作流 |
|------|-------------|-------------------|
| 执行模式 | 边推理边执行 | 先规划后执行 |
| 规划能力 | 无显式规划 | 显式生成多步计划 |
| 工具调用 | 每轮推理后可能调用工具 | 每步内部有工具调用循环 |
| 适用场景 | 简单到中等复杂度任务 | 复杂多步骤任务 |
| 失败恢复 | 依赖迭代重试 | 支持步骤级重新规划 |
| 节点数量 | 7 个 | 5 个 |
| 目标评估 | 有 | 有 |

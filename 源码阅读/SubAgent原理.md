# SubAgent（子Agent）原理

> 本文档基于 MateClaw 源码分析，梳理子Agent能力的整体架构、核心实现、触发场景与安全护栏。

---

## 一、整体架构概览

子Agent能力围绕 **委派（Delegation）** 模式构建，核心组件分布如下：

| 层级 | 核心类/文件 | 职责 |
|------|------------|------|
| **工具层** | `DelegateAgentTool.java` | 提供三种委派工具方法给LLM调用 |
| **上下文层** | `DelegationContext.java` | 基于 ThreadLocal 的栈式委派上下文管理 |
| **值对象层** | `SubagentRunContext.java` | 不可变的委派层身份快照（depth、parent、root等） |
| **注册中心** | `SubagentRegistry.java` | 进程级子Agent注册表，管理生命周期 |
| **REST API** | `SubagentController.java` | 中断、暂停、查询子Agent的HTTP接口 |
| **心跳监控** | `SubagentHeartbeat.java` | 检测僵死子Agent |
| **Token统计** | `DelegatedUsageAccumulator.java` | 跨委派树的Token用量累计 |
| **前端展示** | `DelegationNodeView.vue` | 嵌套委派树时间线渲染 |

所有核心代码位于：
- 后端：`mateclaw-server/src/main/java/vip/mate/tool/builtin/` 和 `mateclaw-server/src/main/java/vip/mate/agent/delegation/`
- 前端：`mateclaw-ui/src/components/chat/DelegationNodeView.vue`

---

## 二、三种委派模式

### 2.1 同步委派 — `delegateToAgent`

```
父Agent → delegateToAgent(agentName, task) → 等待子Agent完成 → 返回结果
```

- 子Agent在**独立的子会话**中执行，父Agent**阻塞等待**结果返回
- 可选 `inheritParentContext=true` 将父会话最近10条消息作为上下文前缀传递给子Agent
- 返回结果中附带 `session_id`，父Agent可通过 `sendToSubagent` 继续与该子Agent对话

### 2.2 并行委派 — `delegateParallel`

```
父Agent → delegateParallel([{agentName, task}, ...]) → 最多8个子Agent并发执行 → 汇总结果
```

- 使用 **JDK 21 虚拟线程**（`Executors.newVirtualThreadPerTaskExecutor()`）实现并发
- 每个子Agent在隔离会话中独立运行
- 支持 `optional` 标记（可选任务失败不中断批次）和 `timeout_seconds` 覆盖
- **Fail-fast 机制**：当必选任务失败时，提前取消剩余任务，不浪费等待时间
- 共享超时预算默认 300 秒，可配置 `mateclaw.delegation.parallel-timeout-seconds`

### 2.3 异步委派 — `delegateAsync`

```
父Agent → delegateAsync(agentName, task) → 立即返回 task_id → 后台执行 → 用 taskOutput 取结果
```

- 立刻返回 `task_id`，子Agent在后台运行
- 通过 `taskOutput` 工具查询结果，支持 `block=true` 阻塞等待
- **归属闸门**：只有发起委派的同一会话+同一用户才能读取结果，防止跨租户泄露

---

## 三、核心实现机制

### 3.1 委派树身份追踪

`SubagentRunContext` 是一个 `record`，携带每一层委派的身份信息：

```java
// vip.mate.agent.delegation.SubagentRunContext
public record SubagentRunContext(
    int depth,                    // 树深度，0=顶层，1=第一层子Agent
    String parentConversationId,  // 直接父会话ID
    String rootConversationId,    // 根会话ID（用户看到的），所有层共享
    String currentSubagentId,     // 当前层的子Agent ID
    Set<String> deniedTools       // 该层被禁用的工具集
)
```

通过 `childFrame()` 方法可以派生出下一层的上下文，root 会话ID被**逐层继承**，确保深层子Agent的事件能广播到用户正在看的流。

### 3.2 ThreadLocal 栈式上下文管理

`DelegationContext` 维护一个**每线程的栈**，每进入一层委派就 `push`，退出时 `pop`：

```java
// vip.mate.tool.builtin.DelegationContext
private static final ThreadLocal<Deque<SubagentRunContext>> STACK = ...;

// 进入委派层
public static void enter(String parentConversationId, Set<String> deniedTools, ...) {
    push(new SubagentRunContext(depth, parentConversationId, ...));
}

// 退出，恢复上一层上下文
public static void exit() {
    STACK.get().pop();
}
```

对于异步/并行子Agent（运行在新的虚拟线程上），通过**显式传递 depth** 解决 ThreadLocal 不跨线程的问题。

### 3.3 递归深度保护

最大委派深度为 **3 层**（`MAX_DELEGATION_DEPTH = 3`），每次委派前检查：

```java
// DelegateAgentTool.java
int depth = DelegationContext.currentDepth();
if (depth >= MAX_DELEGATION_DEPTH) {
    return "[错误] 委派层级已达上限（3 层），请直接处理任务。";
}
```

### 3.4 子Agent工具禁用列表

子Agent默认被禁用一组工具，防止递归失控和安全问题：

| 类别 | 禁用的工具 | 原因 |
|------|-----------|------|
| **递归护栏** | `delegateToAgent`, `delegateParallel`, `listAvailableAgents`, `sendToSubagent` | 子Agent不能再发起同步/并行委派 |
| **记忆保护** | `remember`, `remember_structured`, `forget_structured` | 子Agent不能写入父Agent的长期记忆 |
| **目标所有权** | `setGoal`, `addGoalCriterion`, `completeGoal`, `getGoalStatus` | 目标管理权归父Agent |
| **创建限制** | `create_employee` | 子Agent不能创建新Agent |

禁用列表可通过 `mateclaw.delegation.child-denied-tools` 配置扩展。

### 3.5 子Agent注册与生命周期

`SubagentRegistry` 用 `ConcurrentHashMap` 管理所有活跃子Agent：

- **注册**：分配 `sa-{timestamp}-{hex}` 格式的唯一ID，记录树身份（parentSubagentId、depth、rootConversationId）
- **状态流转**：`running → completed / interrupted / stale / timeout`
- **中断**：`interrupt(subagentId)` 翻转状态并 dispose 底层流订阅
- **暂停生成**：`setSpawnPaused(parentConvId, true)` 可暂停某棵委派树的新子Agent生成
- **树快照**：`snapshotTree(rootConvId)` 返回整棵委派树的所有节点

### 3.6 事件中继与实时广播

子Agent执行过程中的事件通过**批量中继**转发到根会话：

1. 委派开始时广播 `delegation_start`（携带 subagentId、parentSubagentId、depth）
2. 子Agent的推理/工具调用事件通过 `registerBatchedRelay` 批量中继到根会话流
3. 每个子Agent完成时广播 `delegation_child_complete`
4. 全部完成后广播 `delegation_end`（含汇总统计）

前端 UI 据此渲染**嵌套的委派树时间线**，而非扁平日志。

### 3.7 ChatOrigin 继承

子Agent继承父Agent的 `ChatOrigin`（渠道绑定、工作空间、请求者信息），只替换 `agentId`，确保子Agent创建的定时任务等仍绑定到原始渠道。

---

## 四、REST 管理接口

`SubagentController` 提供三个端点（`/api/v1/subagents`）：

| 接口 | 功能 |
|------|------|
| `POST /{subagentId}/interrupt` | 中断运行中的子Agent |
| `POST /spawn-pause` | 暂停/恢复某会话的子Agent生成 |
| `GET /active?parentConversationId=xxx` | 列出某委派树的所有活跃子Agent |

所有接口都做了**会话所有权校验**，防止跨租户枚举。

---

## 五、Plan-and-Execute 中的按步骤委派

在 Plan-and-Execute 模式下，规划员可以将**单个计划步骤**指派给更对口的专职Agent执行：

- 规划阶段，系统把工作空间里其他已启用员工摊给规划员看
- 规划员在计划中标记某步骤委派给某员工，存储在 `mate_sub_plan.assigned_agent_id`
- 被委派步骤在子会话中执行，结果回流到主计划
- 通过 `delegateByAgentId` 方法实现

---

## 六、子Agent触发场景

### 6.1 LLM 自主决策触发（ReAct 模式）

在 ReAct 推理循环中，委派工具（`delegateToAgent`、`delegateParallel`、`delegateAsync`）作为**普通工具**暴露给 LLM。LLM 在 `ReasoningNode` 中推理时，会根据任务需要**自主决定**是否调用委派工具。

| 场景 | 触发逻辑 |
|------|---------|
| **任务超出自身能力** | LLM 判断当前任务需要其他 Agent 的专长（如代码 Agent 遇到需要数据分析的任务） |
| **多步骤并行任务** | 有多个独立子任务可同时执行，LLM 选择 `delegateParallel` 扇出 |
| **长时间后台任务** | 任务耗时较长但父 Agent 还有其他事要做，选择 `delegateAsync` 异步执行 |
| **需要专业领域知识** | 任务明显属于某专职 Agent 的领域（如法律、财务、翻译等） |

### 6.2 Plan-and-Execute 步骤委派（自动触发）

在 Plan-and-Execute 模式下，**规划阶段**会自动触发按步骤委派：

1. **规划阶段**：`PlanGenerationNode.listDelegatableAgents()` 获取工作空间内其他已启用员工列表
2. **注入提示**：系统将可委派员工信息注入到规划员的 prompt 中：
   ```
   可委派的专职 Agent（仅当某步骤明显属于其专长时才指派，否则该步骤留空、由你自己执行）：
   - 产品研究员：竞品调研、市场动态追踪...
   - 数据分析师：查数据源、跑 SQL...
   若要委派，在 step_agents 数组对应位置填写 Agent 名称...
   ```
3. **规划员决策**：LLM 在生成计划时，判断某步骤属于某员工专长，就在 `step_agents` 数组中填写该员工名称
4. **执行阶段**：`StepExecutionNode` 检查步骤是否有 `assignedAgentId`，如果有则调用 `delegateByAgentIdStructured()` 触发子Agent执行

关键代码：

```java
// StepExecutionNode.java
Long assignedAgentId = planningService.getStepAssignedAgent(planId, stepIndex);
if (delegateAgentTool != null && assignedAgentId != null
        && !assignedAgentId.equals(parseLongOrNull(agentId))) {
    return executeDelegatedStep(accessor, stepIndex, step, planId, assignedAgentId,
            conversationId, chatOrigin, events, iterationEventsOn);
}
```

### 6.3 触发条件总结

| 触发方式 | 触发时机 | 决策者 | 适用模式 |
|---------|---------|--------|---------|
| **工具调用** | LLM 推理过程中 | LLM 自主判断 | ReAct / Plan-Execute |
| **步骤委派** | 计划生成阶段 | 规划员 LLM | Plan-Execute |
| **步骤委派** | 步骤执行阶段 | 系统自动（根据计划标记） | Plan-Execute |

### 6.4 前置条件

无论哪种触发方式，都需要满足以下条件：

1. **委派深度未超限**：`currentDepth < MAX_DELEGATION_DEPTH (3)`
2. **目标 Agent 存在且启用**：`findAgent(agentName)` 返回非空且 `enabled=true`
3. **未被暂停生成**：`subagentRegistry.isSpawnPaused(parentConvId) == false`
4. **工具未被禁用**：子Agent不能调用 `delegateToAgent`/`delegateParallel` 等递归护栏工具

### 6.5 典型用户场景

| 用户输入 | 触发方式 | 说明 |
|---------|---------|------|
| "研究一下竞品A，同时分析一下销售数据" | LLM 调用 `delegateParallel` | 两个独立任务，LLM 判断可并行 |
| "帮我写一份报告，需要查新闻、整理数据、生成Word" | Plan-Execute 步骤委派 | 规划员拆成3步，分别指派给研究/分析/文档员工 |
| "这个法律问题需要专业意见" | LLM 调用 `delegateToAgent` | 当前 Agent 判断超出能力范围，委派给法律员工 |
| "后台帮我处理这个大文件，我还有其他事" | LLM 调用 `delegateAsync` | 长耗时任务，异步执行不阻塞父 Agent |

---

## 七、设计亮点总结

1. **三级委派**：同步、并行（最多8个）、异步三种模式覆盖不同场景
2. **递归深度限制（3层）** + **工具禁用列表** = 安全护栏
3. **树身份追踪**：每层携带 subagentId/parentSubagentId/depth/rootConversationId
4. **虚拟线程并发**：JDK 21 虚拟线程实现高效并行执行
5. **实时事件中继**：子Agent进度实时广播到用户可见的根会话流
6. **完整的管理API**：中断、暂停、查询，支持前端可视化操控
7. **Token用量累计**：跨委派树的Token消耗统一统计

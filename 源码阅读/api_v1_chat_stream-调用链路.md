# `/api/v1/chat/stream` 调用链路分析

## 调用链路总览

```mermaid
sequenceDiagram
    participant Client as 客户端 (Browser/App)
    participant CC as ChatController
    participant ST as ChatStreamTracker
    participant CS as ConversationService
    participant AS as AgentService
    participant Agent as BaseAgent<br/>(ReAct / Plan-Execute)
    participant SG as CompiledGraph<br/>(Spring AI StateGraph)
    participant LLM as LLM Provider<br/>(DashScope/OpenAI...)
    participant Tool as Tool 执行器

    Client->>CC: POST /api/v1/chat/stream<br/>(SSE, text/event-stream)
    CC->>CC: 解析 ChatStreamRequest<br/>(agentId, message, conversationId...)
    CC->>ST: register(conversationId)
    CC->>CC: 创建 SseEmitter
    CC->>ST: attach(conversationId, emitter)
    CC-->>Client: SSE: stream_started

    Note over CC: sseExecutor.execute (VirtualThread)

    CC->>CS: getOrCreateConversation()
    CC->>CS: saveMessage("user", message)
    CC->>CS: updateStreamStatus("running")
    CC-->>Client: SSE: session {conversationId, agentId}
    CC-->>Client: SSE: message_start {role: assistant}

    CC->>AS: chatStructuredStream(agentId, prompt,<br/>conversationId, username, thinkingLevel, origin)
    AS->>AS: getOrBuildAgentForConversation()
    AS->>AS: ThinkingLevelHolder.set()
    AS->>Agent: capable.chatStructuredStream(msg, convId, requesterId)

    Agent->>Agent: buildInitialState()<br/>(加载历史消息, 裁剪上下文窗口)
    Agent->>SG: compiledGraph.stream(inputs, config)

    loop StateGraph 节点循环 (ReAct: Reasoning→Action→Observation)
        SG->>LLM: ChatModel.call(messages)
        LLM-->>SG: 流式 token (Flux)
        SG-->>Agent: NodeOutput (含 content, events, toolCalls)
        Agent-->>AS: Flux<StreamDelta>
        AS-->>CC: Flux<StreamDelta>

        alt 内容 delta
            CC->>CC: accumulator.accept(delta)
            CC-->>Client: SSE: content_delta
        end
        alt 事件 delta (工具调用/阶段变更)
            CC-->>Client: SSE: tool_call_start / phase_change ...
        end
        alt 工具调用
            SG->>Tool: 执行工具
            Tool-->>SG: 工具结果 → Observation
        end
    end

    SG-->>Agent: 流完成 (finalAnswer)
    Agent-->>AS: Flux 完成
    AS-->>CC: doOnComplete

    CC->>CS: saveMessage("assistant", content, tokens...)
    CC-->>Client: SSE: message_complete
    CC-->>Client: SSE: done {conversationId, status, tokens...}
    CC->>CS: updateStreamStatus("idle")
    CC->>ST: complete(conversationId)
    CC->>CC: emitter.complete()
```

---

## 分层详解

### 第 1 层：HTTP 入口 — ChatController

**文件**: `mateclaw-server/src/main/java/vip/mate/channel/web/ChatController.java`

| 步骤 | 说明 |
|------|------|
| 接收请求 | 解析 `ChatStreamRequest`（agentId / message / conversationId / thinkingLevel / reconnect 等） |
| 重连判断 | 若 `reconnect=true`，从 `ChatStreamTracker` 恢复已有流，不发送新消息 |
| 创建 SSE | `SseEmitter` + 虚拟线程池 `sseExecutor`（`Executors.newVirtualThreadPerTaskExecutor()`） |
| 注册追踪 | `streamTracker.register()` / `attach()` 绑定 emitter 到会话 |
| 保存用户消息 | `conversationService.saveMessage("user", ...)` |
| 订阅流 | 调用 `agentService.chatStructuredStream()` 返回 `Flux<StreamDelta>` |
| 累积 & 广播 | `StreamAccumulator.accept(delta)` → 按类型广播 SSE 事件 |
| 完成处理 | `doOnComplete` → 持久化 assistant 消息 → 发送 `done` 事件 → 检查消息队列 |

#### 请求体结构 (`ChatStreamRequest`)

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `agentId` | string | — | 必填，目标 Agent ID |
| `message` | string | — | 本轮用户消息（与 contentParts 互斥） |
| `contentParts` | array | — | 多模态消息部分（文本+图片），与 message 互斥 |
| `conversationId` | string | `"default"` | 会话 ID |
| `reconnect` | boolean | — | `true` = 重连到进行中的流，不发送新消息 |
| `lastEventId` | string | — | 配合 reconnect 使用，跳过已接收的事件 |
| `thinkingLevel` | string | null | 推理深度：off / low / medium / high / max |
| `modelProvider` | string | null | 会话级 provider 覆盖 |
| `modelName` | string | null | 会话级模型名覆盖 |
| `endUserId` | string | null | 第三方终端用户 ID，隔离记忆 |

---

### 第 2 层：Agent 编排 — AgentService

**文件**: `mateclaw-server/src/main/java/vip/mate/agent/AgentService.java`

```
chatStructuredStream(agentId, message, conversationId, requesterId, thinkingLevel, origin)
    │
    ├── getOrBuildAgentForConversation(agentId, conversationId)  ← 获取/构建 Agent 实例
    ├── ThinkingLevelHolder.set(thinkingLevel)                   ← ThreadLocal 传递思考深度
    ├── ChatOriginHolder.set(origin)                             ← ThreadLocal 传递来源信息
    │
    └── if (agent instanceof StructuredStreamCapable capable)
            capable.chatStructuredStream(msg, convId, requesterId)  ← 委托给具体 Agent
        else
            agent.chatStream(msg, convId).map(chunk → StreamDelta)  ← 降级为纯文本流
```

#### StreamDelta 结构

```java
record StreamDelta(
    String content,           // 文本内容增量
    String thinking,          // 思考过程增量
    String eventType,         // 事件类型（tool_call_start, phase_change 等）
    Map<String, Object> eventData,  // 事件数据
    boolean persistenceOnly,  // 仅持久化，不广播给前端
    boolean segmentOnly       // 仅进入 segments 时间线，不进入顶层 content
)
```

---

### 第 3 层：Agent 实现 — 两种模式

```
                    ┌──────────────────────────────┐
                    │    StructuredStreamCapable    │  (接口)
                    └──────────┬───────────────────┘
                               │
              ┌────────────────┴────────────────┐
              ▼                                  ▼
  ┌───────────────────────┐       ┌──────────────────────────────┐
  │  StateGraphReActAgent  │       │ StateGraphPlanExecuteAgent   │
  │  (ReAct 循环模式)       │       │ (Plan-Execute 计划模式)       │
  │                        │       │                              │
  │  Reasoning → Action →  │       │  Planning → StepExecution →  │
  │  Observation → ... →   │       │  PlanSummary → ... →         │
  │  FinalAnswer           │       │  FinalSummary                │
  └───────────────────────┘       └──────────────────────────────┘
```

**文件**:
- `mateclaw-server/src/main/java/vip/mate/agent/StructuredStreamCapable.java`
- `mateclaw-server/src/main/java/vip/mate/agent/graph/StateGraphReActAgent.java`
- `mateclaw-server/src/main/java/vip/mate/agent/graph/plan/StateGraphPlanExecuteAgent.java`

**两者共同点**：
- 都实现 `StructuredStreamCapable` 接口
- 都调用 `compiledGraph.stream(inputs, config)` 驱动 Spring AI StateGraph
- 都通过 `flatMapIterable` 将 `NodeOutput` 转换为 `Flux<StreamDelta>`
- 都在流末尾追加 `_usage_final` 事件（token 统计）
- 都有去重保护（`persistOnly` / `segmentOnly` 标记）

#### StateGraphReActAgent 的 chatStructuredStream 核心逻辑

```
1. buildInitialState()
   ├── buildConversationHistory()         ← 加载历史消息
   ├── conversationWindowManager.fitToWindow()  ← 上下文窗口裁剪
   └── buildCurrentUserMessageWithRouting()     ← 构建用户消息(支持多模态)

2. compiledGraph.stream(inputs, config)
   └── flatMapIterable(output → deltas)
       ├── 提取事件 (GraphEventPublisher.extractEvents)
       ├── 提取内容 (STREAMED_CONTENT / FINAL_ANSWER)
       ├── 提取思考 (FINAL_THINKING)
       └── 更新 token 计数

3. concatWith(_usage_final)  ← 追加 token 用量事件

4. doOnComplete → setState(IDLE)
   doOnError → setState(ERROR)
   doFinally → 清理 DelegatedUsageAccumulator
```

#### StateGraphPlanExecuteAgent 的 executeStream 核心逻辑

```
1. buildInitialState()  (同 ReAct)

2. compiledGraph.stream(inputs, config)
   └── flatMapIterable(output → deltas)
       ├── 提取事件 (plan_created / plan_step_started / plan_step_completed)
       ├── 提取步骤结果 (CURRENT_STEP_RESULT → persistOnly)
       ├── 提取步骤思考 (CURRENT_STEP_THINKING → persistOnly)
       ├── 提取最终汇总 (FINAL_SUMMARY)
       └── 更新 token 计数

3. concatWith(_usage_final)

4. doOnComplete / doOnError / doFinally  (同 ReAct)
```

---

### 第 4 层：StateGraph 执行 — Spring AI

```
compiledGraph.stream(inputs, config)
    │
    ├── buildInitialState()
    │     ├── buildConversationHistory()     ← 加载历史消息
    │     ├── conversationWindowManager.fitToWindow()  ← 上下文窗口裁剪
    │     └── buildCurrentUserMessageWithRouting()     ← 构建用户消息(支持多模态)
    │
    ├── 节点循环 (每个节点产出 NodeOutput)
    │     ├── ReasoningNode    → LLM 调用 → 思考/工具决策
    │     ├── ActionNode       → 执行工具调用
    │     ├── ObservationNode  → 收集工具结果
    │     └── SummarizingNode  → 生成最终回答
    │
    └── GraphEventPublisher    → 收集结构化事件 (tool_call, phase_change, plan_step...)
```

---

### 第 5 层：SSE 事件协议

| SSE 事件 | 方向 | 说明 |
|----------|------|------|
| `stream_started` | 直推 emitter | 流已建立，客户端可重置占位 UI |
| `session` | broadcast | 返回 conversationId + agentId |
| `message_start` | broadcast | 助手消息开始（`{role: "assistant"}`） |
| `content_delta` | broadcast | 流式文本增量（含 content / thinking） |
| `tool_call_start` | broadcast | 工具调用开始 |
| `tool_call_end` | broadcast | 工具调用完成 |
| `phase_change` | broadcast | 执行阶段变更（reasoning / executing_tool / drafting_answer） |
| `plan_created` | broadcast | Plan-Execute 模式：计划已创建 |
| `plan_step_started` | broadcast | Plan-Execute 模式：步骤开始执行 |
| `plan_step_completed` | broadcast | Plan-Execute 模式：步骤执行完成 |
| `message_complete` | broadcast | 助手消息完成（含 status: completed/stopped/interrupted） |
| `_usage_final` | 内部 | token 用量统计（promptTokens / completionTokens / cacheReadTokens 等） |
| `turn_interrupted` | broadcast | 用户中断当前 turn（含 hasQueuedMessage） |
| `done` | broadcast | 整个 turn 结束（含 conversationId / status / tokens / messageCount） |
| `error` | broadcast | 错误信息 |

---

## 关键设计要点

### 1. 虚拟线程模型

```java
private final ExecutorService sseExecutor = Executors.newVirtualThreadPerTaskExecutor();
```

每个 SSE 连接使用独立虚拟线程，不复用线程，避免 ThreadLocal 泄漏（`ThinkingLevelHolder` / `ChatOriginHolder`）。

### 2. 流追踪 — ChatStreamTracker

管理每个会话的流状态：

| 职责 | 方法 |
|------|------|
| 注册/完成 | `register()` / `complete()` |
| 绑定 emitter | `attach()` |
| 管理 Disposable | `setDisposable()` — 用于用户主动停止 |
| 消息队列 | `enqueueMessage()` / `hasQueuedMessage()` |
| 中断状态 | `setInterruptType()` / `getInterruptType()` |
| Flux 计数 | `incrementFlux()` — 支持多 Flux 场景 |
| 强制回收 | `isRecycled()` — 处理用户主动停止时的竞态 |
| 紧急保存 | `setEmergencySaveCallback()` — 异常时保存已生成内容 |

### 3. 消息队列机制

流式输出过程中收到新消息**仅入队**（`interruptStream`），等当前 turn 自然结束后由 `startQueuedMessage` 接续。

```
用户发送消息 B（当前正在处理消息 A）
    │
    ├── POST /api/v1/chat/{conversationId}/interrupt
    │     └── streamTracker.enqueueMessage(convId, messageB, ...)
    │           → 仅入队，不 dispose 当前流
    │
    └── 当前 turn 完成 (doOnComplete)
          └── streamTracker.completeAndConsumeIfLast(convId)
                └── cr.allDone() && cr.queuedInput() != null
                      └── startQueuedMessage(convId, emitter, ..., messageB)
```

### 4. 去重保护

| 标记 | 作用 |
|------|------|
| `persistOnly` | 内容已通过 `NodeStreamingChatHelper` 广播过，此处仅持久化到 `mate_message`，不重复推送 SSE |
| `segmentOnly` | 仅进入 segments 时间线（用于分段渲染），不进入顶层 content 字段，也不广播 |
| `finalAnswerEmitted` | `AtomicBoolean` 保证 FINAL_ANSWER 只 emit 一次，避免后续节点重复追加 |
| `lastEmittedStreamedContent` | `AtomicReference` 跟踪已发送的 STREAMED_CONTENT，避免重复发送 |

### 5. 强制回收 (Force-Recycle)

处理用户主动停止时的竞态：

```
用户点击"停止" → requestStop()
    │
    ├── dispose disposable (中断 LLM 流)
    ├── 写入 "[已被用户中止]" 占位消息
    └── streamTracker 标记 recycled

同时 LLM 流 doOnComplete 触发
    │
    └── isRecycled() == true
          └── 跳过 saveMessage + broadcast（避免重复写入）
          └── 仅执行清理（stream_status → idle, emitter close）
```

### 6. Token 用量追踪

```
每次 NodeOutput → 更新 finalPromptTokens / finalCompletionTokens / ...
                                    ↓
流完成 → concatWith(_usage_final)
                                    ↓
              DelegatedUsageAccumulator.drain(conversationId)
              （汇总子 Agent 委托的 token 用量）
                                    ↓
              合并后发送 _usage_final 事件
                                    ↓
              ChatController accumulator 接收 → done 事件 payload
```

### 7. 审批流 (Approval Workflow)

审批不走独立 REST 端点，而是通过同一个 SSE 流：

```
Agent 调用需要审批的工具
    │
    ├── 流暂停，发送 approval_required 事件
    ├── PendingApproval 持久化到 DB
    │
    └── 用户发送 /approve 或 /deny
          │
          ├── ChatController 拦截消息
          ├── ApprovalWorkflowService.resolve()
          ├── 恢复流 (chatWithReplayStream)
          │     └── 从 DB 恢复计划上下文 + 注入预批准工具调用
          └── 继续执行
```

---

## 核心类关系图

```mermaid
classDiagram
    class ChatController {
        +streamChat() SSE入口
        +interruptStream() 排队后续消息
        +stopStream() 停止流
        -sseExecutor 虚拟线程池
        -streamTracker 流追踪器
        -agentService Agent服务
        -conversationService 会话服务
    }

    class ChatStreamTracker {
        +register() 注册流
        +attach() 绑定emitter
        +complete() 完成流
        +enqueueMessage() 消息入队
        +setDisposable() 设置可取消引用
        +isRecycled() 检查强制回收
    }

    class AgentService {
        +chatStructuredStream() 结构化流
        +chatStream() 纯文本流
        +chat() 同步对话
        +getOrBuildAgentForConversation() 获取Agent
    }

    class StreamDelta {
        +content 文本增量
        +thinking 思考增量
        +eventType 事件类型
        +eventData 事件数据
        +persistenceOnly 仅持久化
        +segmentOnly 仅分段
    }

    class StructuredStreamCapable {
        <<interface>>
        +chatStructuredStream()
    }

    class StateGraphReActAgent {
        +chatStructuredStream() ReAct模式
        -compiledGraph 编译后的状态图
        -buildInitialState() 构建初始状态
    }

    class StateGraphPlanExecuteAgent {
        +chatStructuredStream() Plan-Execute模式
        -compiledGraph 编译后的状态图
        -executeStream() 公共流执行
    }

    class StreamAccumulator {
        +accept() 接收delta
        +getContent() 获取完整内容
        +getThinking() 获取思考内容
        +getPromptTokens() token统计
    }

    ChatController --> ChatStreamTracker : 管理流状态
    ChatController --> AgentService : 调用结构化流
    ChatController --> StreamAccumulator : 累积流内容
    AgentService --> StructuredStreamCapable : 委托
    StructuredStreamCapable <|.. StateGraphReActAgent
    StructuredStreamCapable <|.. StateGraphPlanExecuteAgent
    AgentService --> StreamDelta : 返回
    StateGraphReActAgent --> StreamDelta : 产出
    StateGraphPlanExecuteAgent --> StreamDelta : 产出
```

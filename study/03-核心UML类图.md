# 03 · 核心 UML 类图详解

> 本文按域拆解 dsh 的关键类型与关系。所有类名/方法名均核对自源码；
> 泛型在图中以 `~T~` 表示（mermaid 语法），联合类型以具名类型表示。
> 事件表不画进类图，以表格附在对应小节。

## 0. Cordis 内核（vendor/cordis）

一切的地基。业务插件看到的是 `Context`，运行时实际由 Fiber 驱动：

```mermaid
classDiagram
  direction TB
  class Context {
    +root: Context
    +extend(options?): Context
    +isolate(): Context
    +effect(setup, label?): () => void
    +on(event, listener): () => void
    +emit / waterfall / parallel / serial
    +plugin(Plugin, config?): Fiber
    +inject(keys, callback)
  }
  class Fiber {
    «一次插件挂载的运行时实例»
    +state: PENDING|LOADING|ACTIVE|UNLOADING|DISPOSED
    +effect(setup): () => void
    +await(): Promise~void~
    +restart(): Promise~boolean~
    +update(config): Promise~void~
  }
  class Service {
    «业务服务基类»
    +static inject: string[]
    +[Service.init]()$
    +[Service.check]()$
    +[Service.resolveConfig]()$
  }
  class RegistryService {
    +plugin(Plugin, config?): Fiber
    +get(key): unknown
    +delete(fiber): boolean
  }
  class EventsService {
    +on / once
    +emit(event): void
    +waterfall(event, args): any
    +parallel(event): Promise~void~
    +serial(event): any
  }
  class ReflectService {
    +provide(key, value): () => void
  }
  class LoggerService {
    +info / warn / error
  }

  Context *-- RegistryService : ctx.registry
  Context *-- EventsService : ctx.events
  Context *-- ReflectService : ctx.reflect
  Context *-- LoggerService : ctx.logger
  Context "1" o-- "0..*" Fiber : 挂载的插件
  Fiber ..> Service : 生命周期内实例化
  Service ..> Context : 构造参数
```

插件本身有三种等价形态（`Plugin.Function` / `Plugin.Constructor` / `Plugin.Object`），
元数据字段 `name` / `Config`（Standard Schema）/ `inject` / `provide` 决定它认领哪个 `ctx.<key>`、
依赖哪些服务。

## 1. 会话域（packages/core/session）

事件溯源的核心。`Session` 是一个纯类（不是 Cordis 服务），`SessionStore` 才是服务。

```mermaid
classDiagram
  direction TB
  class SessionId {
    «Branded string»
  }
  class SessionHeader {
    +version: number
    +id: SessionId
    +createdAt: number
    +cwd?: string
    +parentSession?: SessionId
    +seedLength?: number
    +origin?: subagent
    +delegationDepth?: number
    +agentPreset?: string
  }
  class SessionEvent {
    «按 type 判别的不可变联合»
    +type: SessionEventType
    +seq: number
    +time: number
    +data: SessionEventMap[type]
    +ignorable?: true
    +sourceEventSeqs?: number[] «仅 surface 事件»
    +surfaceOp?: SurfaceOp «仅 surface 事件»
  }
  class Session {
    +header: SessionHeader$
    +id: SessionId
    +events: readonly SessionEvent[]$
    +seq: number$
    +surface: SessionSurface$
    +firstLiveSeq: number
    +create(id, seed?, header?)$
    +fromRestore(id, seed, header)$
    +append(type, data, ...opts): SessionEvent
    +requestHeader(): EpochHeader
    +requestContext(): RequestContext
    +deriveMessages(): Message[]
  }
  class SessionStore {
    «ctx.sessions»
    +create(id?, options?): Session
    +prepare(id?, options?): Session
    +enter(session): () => void
    +announce(session): void
    +flush(session): Promise~boolean~
    +get(id): Session
    +list(): Session[]
    +fork(source, boundary?, childId?): Session
  }

  SessionStore "1" o-- "0..*" Session : 活会话
  Session *-- SessionHeader : 元数据
  Session "1" *-- "0..*" SessionEvent : append-only 日志
  Session ..> SessionId : 标识
  note for SessionEvent "SurfaceEventType（会产生 LLM 消息、\n可携带 surfaceOp 的事件子集）：\nuser/message · assistant/message · tool/result\n\nSurfaceOp: append 或 {replace, start, end}\n（compaction 用 replace 覆写表面节点）"
```

`SessionEventMap` 核心 13 个事件（各包可声明合并扩展）：

| 事件 | 载荷要点 | 性质 |
|---|---|---|
| `turn/start` / `turn/end` | turn 号；end 带 `TurnEndReason` | 边界 |
| `step/start` / `step/end` | turn+step 号 | 边界 |
| `user/message` | `UserMessage`（人类提示 / inject 上下文 / goal 续轮，靠 `source` 区分） | surface |
| `assistant/chunk` | 原始流分块（token 级回放保真） | log-only |
| `assistant/message` | 组装后的助手消息 + `usage` | surface |
| `tool/call` | `callId`、`name`、原始 `arguments` JSON 串（未解析） | log-only |
| `tool/result` | `ToolResultMessage`、可选 `error`、工具私有 `meta` | surface |
| `todo/write` | 全量快照 `TodoItem[]`，last-write-wins | log-only |
| `request/header` | `EpochHeader`（config/system/tools 快照），reason: initial/resume/change | log-only |
| `request/context` | 路由元数据（contextWindow 等） | log-only |
| `session/end-seed` | 空载荷；位置即语义（种子历史边界） | log-only |

## 2. Agent 域（packages/core/agent + agent-loop + scope）

`Agent` 是公开接口（插件面向它编程），`ReactLoopAgent` 是默认驱动实现，`AgentRegistry` 是活代理注册表。

```mermaid
classDiagram
  direction TB
  class AgentOptions {
    +provider?: string
    +model?: string
    +maxTokens?: number
    «可合并扩展»
  }
  class Inbox {
    «持久 pending 列表的一次性投影»
    +nextTurn: readonly UserMessage[]$
    +nextStep: readonly UserMessage[]$
    +hasPending: boolean$
    +claim(target, turn): UserMessage[]
    +append / prepend / splice
    +replace / remove / clear
  }
  class Agent {
    «interface — 公开活代理句柄»
    +id: SessionId
    +options: AgentOptions
    +session: Session
    +inbox: Inbox
    +status: AgentStatus$
    +ctx: Context «agent 作用域»
    +cancel(cause, options?): void
    +whenIdle(): Promise~void~
    +runMaintenance(task): Promise~T~
    +send(message, target, wakeup): void
    +followup(message): void «排队下一轮并唤醒»
    +steer(message): void «最近 step 边界插入»
    +inject(message): void «排队上下文不唤醒»
  }
  class AgentHandle {
    +agent: Agent
    +dispose(): Promise~void~
  }
  class AgentRegistry {
    «ctx.agents»
    +create(options): Promise~AgentHandle~
    +resume(options): Promise~AgentHandle~
    +register(agent): () => void
    +get(id): Agent
    +list(): Agent[]
    +roots(): Agent[]
    +setFactory(factory): () => void
    +currentInitiator(): Agent
    +withInitiator(agent, op): T
    +isOwnedBy(id, owner): boolean
  }
  class Scope {
    «作用域 = 可见性 × 生命周期»
    +ctx: Context
    +dispose(): Promise~void~
  }
  class AgentLoop {
    «ctx.agentLoop — 默认工厂服务»
    +create(id, options?, meta?): Agent
    +createAgent(ownerCtx, options): Promise~AgentHandle~
    +resume(ownerCtx, options): Promise~AgentHandle~
  }
  class ReactLoopAgent {
    «默认驱动：turn/step 状态机»
    -phase: Phase «idle|maintenance|running»
    -dispatch: AgentEventDispatch
    -runtimeContext: RuntimeContextProjection
    -kick(): Promise~void~ «主驱动»
    -turn(): Promise~boolean~
    -preStep(target, position): PreparedStep
    -step(assembly): StepEndReason
    -buildRequest(...): 请求组装
  }

  Agent <|.. ReactLoopAgent : implements
  AgentLoop ..> ReactLoopAgent : 创建
  AgentLoop ..> AgentRegistry : 注册 AgentFactory
  AgentRegistry "1" o-- "0..*" Agent : 活代理
  AgentHandle *-- Agent : 所有权
  Agent *-- Inbox
  Agent *-- Session : 驱动
  Agent *-- Scope : 注册边界
  ReactLoopAgent --|> Scope : 持有
  Agent --> AgentOptions
```

`agent/*` 事件一览（`this: Scoped<Agent>` 表示按代理作用域过滤派发）：

| 事件 | 模式 | 语义 |
|---|---|---|
| `agent/created` / `agent/disposed` | emit | 代理发布/移出注册表 |
| `agent/status` | emit | `idle ⇄ running` |
| `agent/inbox/inserted·claimed·discarded` | emit | 收件箱生命周期 |
| `agent/session-start` | emit | 会话生命周期开始（inject 种子上下文的时机） |
| `agent/pre-step` | waterfall | 拒绝拟议 step 或改写进入它的消息（决定模型看到什么） |
| `agent/request` | waterfall | 替换冻结的调用配置（provider/model/采样参数） |
| `agent/request-error` | waterfall | 拥有恢复权的监听器返回 `{kind:'retry'}`，否则失败终局 |
| `agent/turn-stopping` | serial | turn 关闭前终局检查；异议者 `agent.steer()` 触发再跑一步 |
| `agent/error` | emit | step/turn 错误通知 |

## 3. 工具域（packages/core/tools）

注册表 + 五段管线。`ToolDefinition` 是工具作者实现的契约，`ToolRuntime` 是注册表服务。

```mermaid
classDiagram
  direction TB
  class ToolSchema {
    «模型可见部分（schemas() 白名单）»
    +name: string
    +description: string
    +parameters: JsonSchema
  }
  class ToolOutputDefinition {
    +schema: JsonSchemaNode
    +render(args, value): ContentBlock[]
    +presentationMeta?(args, value): JsonValue
  }
  class ToolDefinition {
    «注册的工具 = schema + 执行函数»
    +output: ToolOutputDefinition
    +execute(args, exec): Promise~unknown~
    +finalizeContent?(exec, result): ContentBlock[]
    +timeoutMs?: number
    +isConcurrencySafe?(args): boolean
    +presentCall?(args): ToolCallView
    +presentResult?(args, result): ToolResultView
  }
  class ToolExecution {
    «冻结的调用身份»
    +callId: CallId
    +rootCallId: CallId
    +token: ToolExecutionToken
    +name: string
    +arguments: unknown
    +agent?: Agent
    +parent?: ToolExecutionToken
    +signal: AbortSignal
  }
  class ToolRunContext {
    «交给工具体的运行时上下文»
    +deferContext(context): void
    +concludeTurn(): void
  }
  class ToolExecutionSuccess {
    +isError: false
    +value: JsonValue
    +content: ContentBlock[]
    +meta?: JsonValue
    +additionalContexts?: UserMessage[]
    +concludesTurn?: true
  }
  class ToolExecutionFailure {
    +isError: true
    +error: ToolFailure
    +content: ContentBlock[]
    +meta?: JsonValue
    +additionalContexts?: UserMessage[]
  }
  class ToolRuntime {
    «ctx.tools»
    +register(definition): () => void
    +restrict(filter): () => void «按 scope 过滤全局工具»
    +guard(guard): () => void «单调只许 deny»
    +get(name, scope?): ToolDefinition
    +schemas(scope?): ToolSchema[]
    +executionMode(exec): ToolExecutionMode
    +execute(exec): Promise~ToolExecutionResult~
    +presentAs(mode): () => void
  }

  ToolDefinition --|> ToolSchema
  ToolDefinition *-- ToolOutputDefinition
  ToolRunContext --|> ToolExecution
  ToolExecutionSuccess ..> ToolExecutionResult
  ToolExecutionFailure ..> ToolExecutionResult
  ToolRuntime "1" o-- "0..*" ToolDefinition : 全局+作用域注册
  ToolRuntime ..> ToolExecution : execute() 入参
  note for ToolRuntime "执行管线顺序：\n1 tools/pre-execute (waterfall: allow/deny/ask)\n2 单调 guards (deny 或弃权)\n3 tools/execute (waterfall: 超时/重试/指标)\n4 工具体 execute()\n5 tools/post-execute (waterfall: accept/block/replace)\n6 finalizeContent (定义所有)\n7 tools/result (emit, 冻结局)"
```

要点：

- **返回值是"规范 JSON 值"而非内容块**：工具只返回 `output.schema` 声明的 JSON 值，
  `render()` 负责投影成模型可见内容——这让结果可校验、可回放、可被 Code Mode 复用。
- **`concludesTurn` / `additionalContexts`**：工具结果可以声明"本 turn 到此为止"或
  携带"结果之后追加进日志的上下文"，循环按数据行事而非回调。
- **并发模型**：`isConcurrencySafe` 为 true 的调用可并行，其余独占（排序屏障）；
  有界滚动池 + 按模型顺序提交结果。

## 4. LLM 域（packages/llm）

```mermaid
classDiagram
  direction TB
  class LlmRuntime {
    «ctx.llm — 适配器注册表»
    +registerAdapter(providers, adapter): () => void
    +prepareCall(config, signal): Promise~PreparedLlmCall~
    +stream(options): AsyncIterable~StreamChunk~
    +listProviders(): LlmProviderInfo[]
    +listModels(provider): LlmModelInfo[]
    +discoverModels(request): Promise~LlmDiscoveredModel[]~
  }
  class LlmAdapter {
    «interface — 提供方线缆适配器»
    +providerInfo(provider): LlmProviderInfo
    +providerRetryPolicy(provider): ResolvedRetryPolicy
    +listModels(provider): LlmModelInfo[]
    +resolveModel(provider, model): LlmResolvedModelInfo
    +stream(options): AsyncIterable~StreamChunk~
  }
  class GenerateOptions {
    +provider: string
    +model: string
    +messages: Message[]
    +system?: string
    +tools?: ToolSchema[]
    +reasoningEffort?: ReasoningEffortId
    +temperature?: number
    +maxTokens?: number
    +signal?: AbortSignal
    +purpose?: compaction|session-title
  }
  class Message {
    «role 判别联合»
  }
  class ContentBlock {
    «type 判别联合（可合并扩展）»
    text · reasoning · image · tool-call · tool-result
  }
  class StreamChunk {
    «流协议分块»
    block-start · text-delta · reasoning-delta · tool-call-delta · block-end · usage · finish
  }
  class BlockAssembler {
    +feed(chunk): void
    +message(): AssistantMessage «分块→消息组装»
  }
  class LlmFailure {
    +message: string
    +code: string
    +status?: number
    +providerRetryAfterMs?: number
    +requestId?: ProviderRequestId
  }
  class PreparedLlmCall {
    +config: LlmCallConfig «深冻结»
    +retryPolicy: ResolvedRetryPolicy
    +context?: LlmModelContext
    +adapterDefaults: LlmCallConfigAdapterDefaults
  }

  LlmRuntime "1" o-- "0..*" LlmAdapter : 按 provider 路由
  LlmRuntime ..> GenerateOptions : stream() 入参
  GenerateOptions *-- Message
  Message *-- ContentBlock
  BlockAssembler ..> StreamChunk : 消费
  BlockAssembler ..> Message : 产出
  LlmRuntime ..> PreparedLlmCall : prepareCall()
  PreparedLlmCall ..> LlmFailure : 失败词汇
```

`llm/stream`（waterfall）环绕每一次流式调用——遥测、缓存等关注点挂这里而不进循环。
内置适配器：`dsh-llm-pi-ai`（多提供方）与 `dsh-llm-deepseek`。

## 5. 系统提示词（packages/core/system-prompt）

```mermaid
classDiagram
  direction LR
  class SystemPrompt {
    «ctx.systemPrompt»
    +section(section): () => void
    +context(context): () => void
    +tools(provider): () => void
    +variable(name, provider): () => void
    +suppressRuntimeContext(): () => void
    +assemble(context?): Promise~PromptAssembly~
  }
  class PromptSection {
    +name: string
    +order: number «-100 身份 · 0 persona»
    +text: string | fn
    +complete?: boolean
  }
  class PromptContext {
    +name: string
    +order: number
    +text: string | fn
  }
  class PromptAssembly {
    +sections: AssembledSection[]
    +contexts: AssembledContext[]
    +tools: ToolSchema[]
    +variables: Record~string,string~
  }

  SystemPrompt --> PromptSection : 注册
  SystemPrompt --> PromptContext : 注册
  SystemPrompt ..> PromptAssembly : assemble()
  note for SystemPrompt "system-prompt/assemble (waterfall)\n在组装结果上做最终加工；\nsystem-prompt/change (emit) 注册表变化通知"
```

## 6. Subagent 域（packages/subagent）

```mermaid
classDiagram
  direction TB
  class SubagentRuntime {
    «ctx.subagents — 具名提供方注册表»
    +registerProvider(provider): () => void
    +getProvider(name): SubagentProvider
    +list(): string[]
    +start(name, request): Promise~SubagentRun~
    +startContinuable(spec): Promise~ContinuableStart~
    +followup(parent, childId, content, options): Promise~MessageId~
    +interrupt(targetId, authority): void
    +reportFrom(child, content, options): Promise~MessageId~
    +registerContinuableSetup(c): () => void
    +drainContinuableDescendants(parents): Promise~void~
    +listChildren(parentId, signal?): Promise~SubagentListEntry[]~
    +listDescendants(rootId, signal?): Promise~SubagentDescendantListEntry[]~
  }
  class SubagentProvider {
    «interface — 传输层»
    +name: string
    +capabilities: SubagentCapabilities
    +inheritsParentContext: boolean
    +start(request): Promise~SubagentRun~
    +prepareContinuable?(request): Promise~ContinuableCreateSpec~
  }
  class SubagentCapabilities {
    +outputSchema: boolean
    +depthLimit: boolean
    +toolFilter: boolean
    +persona: boolean
  }
  class SubagentRun {
    «一次性前台委派句柄»
    +id: SessionId
    +localAgent: Agent
    +result: Promise~SubagentResult~
    +dispose(): Promise~void~
  }
  class SubagentResult {
    +output: ContentBlock[]
    +structured?: unknown
    +stopReason: SubagentStopReason
  }

  SubagentRuntime "1" o-- "0..*" SubagentProvider : spawn/fork/acp/codex/claude-code/dsh-sdk
  SubagentProvider *-- SubagentCapabilities
  SubagentProvider ..> SubagentRun : start() 返回
  SubagentRun ..> SubagentResult : settle
  note for SubagentRuntime "可继续子代理 = 持久化 Session + 至多一个进程内 Activation：\npersisted Session → optional live Activation\n  → retained AgentHandle\n  → Agent inbox（唯一 FIFO）\n  → owned child Activations\n\n事件：subagent/start · subagent/end (emit, 按父作用域过滤)\n      subagent/provider-added · provider-removed (emit)"
```

与 bash 的单执行器不同，这里**多提供方共存**；继续执行管理器统一持有
`AgentHandle` 并负责冷恢复，提供方只贡献"创建输入数据"（是否带父历史种子）。

## 7. 能力缝隙：执行世界（fs / subprocess / shell / terminal / sandbox）

```mermaid
classDiagram
  direction TB
  class FileSystem {
    «ctx.fs — abstract»
    +resolve(path, opts?): Promise~FsTarget~
    +readText(target, signal?): Promise~string~
    +writeText(target, content, ...): Promise~FsWriteOutcome~
    +editText(target, edit, ...): Promise~FsEditOutcome~
    +stat(target, signal?): Promise~FsInfo~
    +processPath(target): string
  }
  class SubprocessRuntime {
    «ctx.subprocess — abstract»
    +resolveExecutable(cmd, env, signal?): Promise~string~
    +spawn(spec): SubprocessHandle
    +spawnTerminal(spec): Promise~SubprocessTerminalHandle~
  }
  class ShellExecutor {
    «ctx.shell — abstract»
    +resolve(request): ShellExecSpec
    +run(spec): Promise~ShellRunResult~
    +start(spec): ShellProcess
  }
  class TerminalSessionService {
    «ctx.terminals»
    +registerBackend(backend): () => void
    +spawn(owner, request, signal?): Promise~TerminalSpawnResult~
    +startSend / read / signal / kill
  }
  class SandboxProvider {
    «ctx.sandbox — abstract»
    +confine(argv, policy): ConfinedArgv
  }

  FileSystem ..> SandboxProvider : 写入按策略围栏
  ShellExecutor ..> SubprocessRuntime : 本地后端经子进程孵化
  TerminalSessionService ..> SubprocessRuntime : PTY 经子进程孵化
  SubprocessRuntime ..> SandboxProvider : argv 包裹限制
  note for SandboxProvider "SandboxPolicy.mode：\nread-only · workspace-write · danger-full-access\n平台后端：Linux Landlock(native/landlock-run) ·\nmacOS Seatbelt · Windows ACL\n\n升级循环：拒绝标记 → 模型带 sandbox_permissions+justification 重试\n→ ctx.approval.request() → 放行则放宽 mode 重跑"
```

模型可见工具按能力分组（`docs/tool-catalog.md` 有生成版全表）：

| 能力 | 工具 |
|---|---|
| 命令执行 | `bash`、`pwsh`、`run_code`（Code Mode） |
| 文件读写 | `read`、`write`、`edit`、`read_image`、`str_replace_editor` |
| 文件发现 | `glob`、`grep` |
| 持久终端 | `terminal_open/close/list/read/send/signal` |
| 后台作业 | `job_list/output/kill` |
| 代码智能 | `lsp`（定义/引用/实现/hover） |
| 子代理 | `subagent`、`subagent_fork`、`send_message`、`interrupt_agent`、`list_agents`、`report` |
| 用户交互 | `ask_user_question` |
| Web | `web_search`、`web_fetch` |
| 编排 | `workflow`、`ralph`、`skill`、`exit_plan_mode` |
| 任务/目标 | `todo_write`、`create_goal`、`get_goal`、`update_goal` |
| 会话查询 | `session_event_read/search/trace`、`session_search/trace` |
| 定时 | `schedule_create/delete/list` |
| 动态 Cordis | `cordis_define/run/stop/undefine/inspect_*`（opt-in） |

## 8. 客户端域（packages/client）

```mermaid
classDiagram
  direction TB
  class ConnectionController {
    «packages/client/connection»
    +start(): void
    +stop(): void
    -generation: number «防串线»
    -backoff(): 500ms×2 封顶10s
  }
  class IApiClient {
    +events.mux(payload, signal): AsyncIterable~MuxFrame~
    +events.host(payload, signal): AsyncIterable~HostFrame~
    +host.describe(): Promise~HostDescription~
  }
  class ClientModuleSystem {
    «packages/client/modules»
    «懒加载 CJS bundle（script 标签注册工厂）»
    +require(spec): unknown
  }
  class SlotsService {
    «packages/client/runtime — ctx.slots»
    +register(slot, component): () => void
  }
  class ISessions {
    «packages/client/runtime»
    +list: SnapshotStore~SessionListState~
    +open(id): void
    +create(opts): Promise~SessionId~
    +fork(opts): Promise~SessionId~
    +scope(id): AgentContext
    +search(query, signal): Promise~RpcResult~
  }
  class ConversationNodeDefinition {
    «interface — 会话节点契约»
    +kind: string
    +match(event): ConversationMatchResult
    +start(context, match, reader): State
    +update(context, match): State
    +buildViewNode(context): ConversationViewNode
    +publication?(match): ConversationPublication
  }
  class SnapshotStore {
    «Zustand+Immer 快照存储»
    +getState(): T
    +subscribe(selector, cb): () => void
  }

  ConnectionController ..> IApiClient : 消费
  ISessions --> SnapshotStore : 列表状态
  ConversationNodeDefinition ..> SnapshotStore : 经 assembler 驱动
  SlotsService ..> ClientModuleSystem : 组件来自模块
```

会话渲染管线：`SessionEvent`（来自 `/events/mux` WS 流）→
`ConversationNodeDefinition.match()` 匹配 → `start()/update()` 维护 State →
`buildViewNode()` 产出视图节点 → `ChatViewBuilder.apply/replace` 合成 ChatSnapshot →
React 组件树渲染。

已注册的会话节点 kind：`input-message`、`assistant-step`、`tool-call`、`inbox-next-step`、
`command`、`compaction`、`retry`、`turn-error`、`turn-max-tokens`、`turn-tail`、`fallback`
（兜底未知事件）。UI 插件 39 个（layout/sidebar/conversation/settings/theme/commands…），
全部经 `ctx.slots.register()` 挂进 `root → sidebar/conversation/details` 槽位树。

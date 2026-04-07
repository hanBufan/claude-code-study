# LLM Agent 架构面试准备笔记（基于 Claude Code 源码）

---

# Phase 1: Tool Use（工具调用）面试知识笔记

## 1. 核心概念（面试口述用）

Claude Code 的工具系统是一个**声明式 + 权限门控 + 自动并行**的架构：

- 每个工具是一个实现了 `Tool` 接口的对象，通过 `buildTool()` 工厂函数创建
- 工具有三层安全机制：**输入校验 → 权限检查 → 用户确认**
- 并行执行是**自动的**：系统根据 `isConcurrencySafe()` 自动将只读工具并行、写操作串行
- 工具结果超过阈值会**自动持久化到磁盘**，模型只收到预览
- MCP（Model Context Protocol）允许外部工具动态注册进系统

## 2. 源码架构分析

### 关键文件与职责

| 文件 | 职责 |
|------|------|
| `src/Tool.ts` | Tool 接口定义、`buildTool()` 工厂函数 |
| `src/tools.ts` | 工具全局注册表 `getAllBaseTools()`、过滤 `getTools()` |
| `src/tools/BashTool/bashSecurity.ts` | Bash 命令 21 项安全检查 |
| `src/tools/BashTool/bashPermissions.ts` | Bash 权限规则匹配（前缀规则 `git:*`） |
| `src/services/tools/toolExecution.ts` | 单工具执行流程（校验→权限→执行→结果） |
| `src/services/tools/toolOrchestration.ts` | 批量执行与并行分组策略 |
| `src/utils/permissions/permissions.ts` | 权限决策集中逻辑 |
| `src/utils/toolResultStorage.ts` | 大结果持久化到磁盘 |
| `src/constants/prompts.ts` | System prompt 中的工具使用指引 |
| `src/services/mcp/client.ts` | MCP 工具动态注册与调用 |
| `src/plugins/builtinPlugins.ts` | 内置插件注册机制 |

### 核心数据结构

```typescript
// src/Tool.ts:362-695 — Tool 接口
type Tool<Input, Output, Progress> = {
  name: string
  inputSchema: Input                    // Zod schema
  call(args, context, ...): Promise<ToolResult>

  // 安全三件套
  validateInput(input, context): Promise<ValidationResult>
  checkPermissions(input, context): Promise<PermissionResult>
  isConcurrencySafe(input): boolean     // 能否并行？默认 false (fail-closed)
  isReadOnly(input): boolean            // 是否只读？默认 false
  isDestructive?(input): boolean        // 不可逆？默认 false

  maxResultSizeChars: number            // 超过则持久化
  isMcp?: boolean                       // 是否来自 MCP
}
```

### 流程图：工具执行完整链路

```
模型输出 tool_use block
       ↓
┌──────────────────────────────────┐
│ 1. 解析输入 (Zod safeParse)      │
│ 2. validateInput()               │ ← 输入合法性
│ 3. checkPermissions()            │ ← 工具特定权限
│ 4. 规则匹配 (allow/deny/ask)     │ ← 用户配置规则
│ 5. Hook 检查 (PreToolUse)        │ ← 用户脚本
│ 6. 用户确认 (如需要)             │
└──────────────────────────────────┘
       ↓ (通过)
┌──────────────────────────────────┐
│ 7. tool.call() 执行              │
│ 8. 结果大小检查                  │
│    > threshold → 持久化到磁盘     │
│    ≤ threshold → 直接返回         │
└──────────────────────────────────┘
       ↓
模型收到 tool_result
```

### 并行执行分批策略

```
输入: [Read, Glob, Grep, Edit, Read]
              ↓ partitionToolCalls()
批次1 (safe=true):  [Read, Glob, Grep]  → 并行执行
批次2 (safe=false): [Edit]              → 串行执行
批次3 (safe=true):  [Read]              → 并行执行
```

## 3. 关键代码片段

### 工具工厂函数（fail-closed 设计）
```typescript
// src/Tool.ts:783-792
const TOOL_DEFAULTS = {
  isConcurrencySafe: () => false,  // 默认不安全
  isReadOnly: () => false,         // 默认有写操作
  isDestructive: () => false,
}

export function buildTool<D>(def: D): BuiltTool<D> {
  return { ...TOOL_DEFAULTS, userFacingName: () => def.name, ...def }
}
```

### Bash 安全检查（21 项防护）
```typescript
// src/tools/BashTool/bashSecurity.ts — 关键检查项
INCOMPLETE_COMMANDS     // 未结束的引号/括号
COMMAND_SUBSTITUTION    // $(), <() 命令注入
NEWLINES               // 嵌入式换行符
IFS_INJECTION          // IFS=':' 分词符篡改
UNICODE_WHITESPACE     // 隐形 Unicode 字符
ZSH_DANGEROUS_COMMANDS // zmodload, sysopen 等 24 个危险命令
PROC_ENVIRON_ACCESS    // /proc/self/environ 读取
```

### 并行调用的 System Prompt 指引
```typescript
// src/constants/prompts.ts:310
"You can call multiple tools in a single response. If you intend to call
multiple tools and there are no dependencies between them, make all
independent tool calls in parallel. Maximize use of parallel tool calls
where possible to increase efficiency."
```

### MCP 工具名称规范化
```typescript
// src/services/mcp/mcpStringUtils.ts
buildMcpToolName("github", "add-comment")
// → "mcp__github__add_comment"
```

## 4. 设计决策与 Trade-off

| 决策 | 原因 | 替代方案 | 优劣 |
|------|------|--------|------|
| **Fail-closed 默认** | 未声明安全的工具默认不并行、不只读 | Fail-open | 安全 > 性能 |
| **Lazy Schema** | 50+ 工具的 Zod schema 构造开销大 | 启动时全构造 | 首次延迟 vs 启动慢 |
| **结果持久化** | 防止大日志撑爆 context window | 强制截断 | 保留完整数据 vs 丢失 |
| **FileRead 不持久化** | 避免 Read→文件→Read 循环 | 统一持久化 | 特殊但合理 |
| **Bash 前缀规则** | `git:*` 一条覆盖 git 全族 | 精确匹配 | 简洁 vs 灵活 |
| **MCP 统一接口** | 外部工具和内置工具用同一 Tool 类型 | 分开处理 | 一致性 vs 复杂性 |

### Prompt Cache Boundary 优化
```typescript
// src/constants/prompts.ts:105
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
// 之前：静态部分，跨用户可缓存（50-70K tokens）
// 之后：动态部分（权限、MEMORY.md、MCP 指令等）
```

## 5. 面试模拟 Q&A

**Q: Agent 如何定义和注册工具？**
> A: Claude Code 使用 `Tool` 接口 + `buildTool()` 工厂模式。每个工具定义 `inputSchema`（Zod schema）、`call()` 执行函数、`checkPermissions()` 权限检查。所有工具在 `src/tools.ts` 的 `getAllBaseTools()` 中注册，通过 feature flag 条件编译。与 LangChain 的函数装饰器不同，这里每个工具自带权限、并发安全性、结果大小声明。

**Q: 如何防止 Bash 工具被命令注入？**
> A: 三层防御：(1) 语法层 — 检查未结束引号、`$()`命令替换、嵌入式换行符；(2) 语义层 — 检测 Zsh 危险命令（zmodload等）、IFS注入、/proc访问；(3) 规则层 — 前缀匹配 `Bash(git:*)` 只允许特定命令族。共 21 项检查 ID，见 `bashSecurity.ts`。

**Q: 工具结果太大怎么办？**
> A: 超过 `maxResultSizeChars`（默认 50K）的结果会被持久化到 `~/.claude/sessions/{id}/tool-results/`，模型只收到预览和文件路径。需要时可用 Read 工具重新读取。FileReadTool 设置 `maxResultSizeChars=Infinity` 以避免循环。

**Q: 如何实现工具并行执行？**
> A: 每个工具声明 `isConcurrencySafe()`，默认 false（fail-closed）。`toolOrchestration.ts` 的 `partitionToolCalls()` 自动将连续的 safe 工具分为一批并行，遇到 unsafe 工具则开新批次串行。最大并发数由 `getMaxToolUseConcurrency()` 控制。

**Q: MCP 工具和内置工具有什么区别？**
> A: 内置工具编译时固定在 `src/tools/` 目录；MCP 工具运行时通过 JSON-RPC `tools/list` 从外部服务器获取，动态转换为 `Tool` 对象。名称格式为 `mcp__server__tool`。权限默认 `passthrough`（需用户确认），而内置工具可预配置 allow/deny。

## 6. 与业界对比

| 维度 | Claude Code | LangChain | OpenAI Function Calling |
|------|-----------|----------|----------------------|
| **工具定义** | 接口 + 权限 + 安全声明 | 函数 + @tool 装饰器 | JSON Schema |
| **权限系统** | 多级 allow/deny/ask + Hook | 无 | 无 |
| **安全检查** | 21 项语法/语义检查 | 调用方自行处理 | 无 |
| **并行策略** | 自动分批（基于安全性声明） | 不支持 | 模型决定 |
| **外部扩展** | MCP 协议标准化 | 自定义 Tool 类 | Plugin 已废弃 |
| **结果处理** | 自动持久化 + 预览 | 内存中 | 直接返回 |

---

# Phase 2: Memory（记忆系统）面试知识笔记

## 1. 核心概念（面试口述用）

Claude Code 的记忆系统是一个**三层架构**：

- **L1: In-Context Window** — 当前对话消息，由 compaction 机制管理，当 token 使用达到有效 context 的 ~93% 时自动压缩
- **L2: MEMORY.md Pointer Index** — 项目级持久记忆，存储在 `~/.claude/projects/<id>/memory/`，采用**索引+文件**分离设计，每次对话自动加载
- **L3: CLAUDE.md 项目配置** — 四层优先级（Managed > User > Project > Local），检入代码库，跟随项目走

核心设计哲学：**文件系统即记忆，索引与存储分离，摘要优于截断**。

## 2. 源码架构分析

### 关键文件与职责

| 文件 | 职责 |
|------|------|
| `src/services/compact/autoCompact.ts` | Compaction 触发阈值与条件判断 |
| `src/services/compact/compact.ts` | Compaction 主流程（15+ 步骤） |
| `src/services/compact/prompt.ts` | Compaction prompt 模板（9 部分结构） |
| `src/services/compact/microCompact.ts` | 轻量级工具结果清理（三层策略） |
| `src/memdir/memdir.ts` | MEMORY.md 加载、截断、提示词生成 |
| `src/memdir/memoryTypes.ts` | 四种记忆类型定义与排除规则 |
| `src/memdir/memoryScan.ts` | 记忆文件扫描（读 frontmatter） |
| `src/memdir/findRelevantMemories.ts` | 用 Sonnet 选择相关记忆（最多 5 个） |
| `src/services/extractMemories/` | 自动记忆提取 fork agent |
| `src/utils/claudemd.ts` | CLAUDE.md 四层加载（向上遍历目录树） |
| `src/context.ts` | 上下文顶层接口、getUserContext() |
| `src/constants/prompts.ts` | System prompt 组装与 DYNAMIC_BOUNDARY |
| `src/utils/api.ts` | Prompt cache 分割实现 |
| `src/state/` | Session 状态持久化（JSONL 格式） |

### 三层记忆架构图

```
┌─────────────────────────────────────────────────────────┐
│                   L1: In-Context Window                  │
│  ┌──────────────────────────────────────────────────┐   │
│  │ System Prompt (static + dynamic)                  │   │
│  │ + CLAUDE.md contents                              │   │
│  │ + MEMORY.md index (≤200 lines, ≤25KB)            │   │
│  │ + Conversation messages                           │   │
│  │ + Tool results                                    │   │
│  └──────────────────────────────────────────────────┘   │
│  ← 触发 compaction @ ~93% effective context →           │
├─────────────────────────────────────────────────────────┤
│                L2: MEMORY.md Pointer Index               │
│  ~/.claude/projects/<id>/memory/                         │
│  ├── MEMORY.md          (索引, ≤200行/25KB)             │
│  ├── user_role.md       (frontmatter: type=user)        │
│  ├── feedback_test.md   (frontmatter: type=feedback)    │
│  ├── project_goal.md    (frontmatter: type=project)     │
│  └── team/              (团队共享记忆)                   │
│      ├── MEMORY.md                                       │
│      └── team_policy.md                                  │
├─────────────────────────────────────────────────────────┤
│              L3: CLAUDE.md 项目配置                       │
│  优先级: Local > Project > User > Managed                │
│  /etc/claude-code/CLAUDE.md       (Managed, 最低)       │
│  ~/.claude/CLAUDE.md              (User)                 │
│  ./CLAUDE.md, .claude/rules/*.md  (Project, 检入)       │
│  ./CLAUDE.local.md                (Local, 最高)          │
└─────────────────────────────────────────────────────────┘
```

## 3. 关键代码片段

### Compaction 触发阈值
```typescript
// src/services/compact/autoCompact.ts:62-91
export const AUTOCOMPACT_BUFFER_TOKENS = 13_000
// effectiveWindow = 200K - 20K(output reserve) = 180K
// threshold = 180K - 13K = 167K ≈ 92.8% of effective context
```

### Compaction Prompt 的 9 部分结构
```
// src/services/compact/prompt.ts — BASE_COMPACT_PROMPT
1. Primary Request and Intent    ← 用户意图
2. Key Technical Concepts        ← 技术概念
3. Files and Code Sections       ← 文件和代码片段（完整保留）
4. Errors and fixes              ← 错误和修复
5. Problem Solving               ← 问题解决过程
6. All user messages             ← 所有用户消息（非工具结果）
7. Pending Tasks                 ← 未完成任务
8. Current Work                  ← 当前工作细节
9. Optional Next Step            ← 下一步建议
```

### MEMORY.md 索引截断
```typescript
// src/memdir/memdir.ts:57-103
MAX_ENTRYPOINT_LINES = 200   // 最大 200 行
MAX_ENTRYPOINT_BYTES = 25_000 // 最大 25KB
// 超出时截断 + 警告: "Keep index entries to one line under ~200 chars"
```

### Prompt Cache 分割
```typescript
// src/constants/prompts.ts:114
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
// 之前: 静态内容 (~100K tokens), cacheScope='global' → 跨会话缓存
// 之后: 动态内容 (CLAUDE.md, env, MCP), cacheScope=null → 每次发送
```

### 自动记忆提取
```typescript
// src/services/extractMemories/extractMemories.ts
// 触发时机: 每次 query loop 结束 (handleStopHooks)
// 方式: runForkedAgent() — 共享主对话 prompt cache
// 限制: maxTurns=5, skipTranscript=true
// 互斥: hasMemoryWritesSince() — 主 agent 已写则跳过
```

### Microcompact 三层策略
```
1. Time-Based: 超过60分钟间隔 → 清除旧工具结果 "[Old tool result content cleared]"
2. Cached: cache_edits API（不破坏 prompt cache）
3. Session Memory: 用 MEMORY.md 替代生成摘要（保留最近 10K-40K tokens）
```

## 4. 设计决策与 Trade-off

| 决策 | 原因 | 替代方案 | 优劣 |
|------|------|--------|------|
| **摘要式 Compaction** | 保留完整语义理解 | RAG 向量检索 | 无信息损失 vs 依赖检索质量 |
| **92.8% 触发点** | 生产数据 P99 安全边际 | 80%/95% | 太早浪费成本，太晚溢出 |
| **索引+文件分离** | MEMORY.md 限制 25KB 但支持无限记忆 | 单文件 | 可扩展 vs 多文件管理 |
| **四层 CLAUDE.md** | 最小权限 + 多租户 | 单文件 | 灵活 vs 复杂 |
| **Prompt Cache 分割** | 静态部分跨会话复用，省 20-40% | 全缓存/无缓存 | 高效 vs 有限灵活 |
| **Compaction 无工具权限** | 防止摘要时的副作用 | 允许工具 | 安全 vs 功能 |

### Compaction 摘要 vs RAG 对比

| 维度 | 摘要式（Claude Code） | RAG 检索式（LangChain） |
|------|---------------------|----------------------|
| **信息保留** | 全语义，无遗漏 | 依赖嵌入质量，可能丢失 |
| **成本** | 每次 compaction 一次 API 调用 | 需要向量数据库维护 |
| **延迟** | 秒级（生成摘要） | 毫秒级（向量查询） |
| **适用场景** | 对话历史（线性、有序） | 知识库（无序、大规模） |
| **可解释性** | 摘要可读 | 向量不可读 |

## 5. 面试模拟 Q&A

**Q: Agent 如何在有限 context window 下维持长期记忆？**
> A: 三层架构：(1) In-context window 用 compaction 在 ~93% 时自动压缩对话为结构化摘要（9 部分），保留文件路径、代码片段、用户意图等关键信息；(2) MEMORY.md 作为持久化索引（200行/25KB），指向独立记忆文件，每次对话自动加载；(3) CLAUDE.md 四层配置随项目走。三层形成短期→中期→长期的梯度。

**Q: Compaction 在什么时候触发？阈值怎么定的？**
> A: 有效 context = 模型 context window (200K) - 输出预留 (20K) = 180K。触发阈值 = 180K - 13K buffer = 167K tokens，即有效 context 的 92.8%。13K buffer 是基于生产数据 P99 的安全边际。

**Q: Compaction 时如何防止 prompt injection？**
> A: 三重防护：(1) Compaction agent 无工具权限（prompt 开头和结尾都强调 "Do NOT call any tools"）；(2) tool_result 完整保留不做摘要（避免丢失系统状态信息）；(3) 图片被剥离（减少注入面）。

**Q: MEMORY.md 为什么是索引而非存储？**
> A: Token 效率。MEMORY.md 每次对话都加载到 system prompt，如果存储完整内容会浪费大量 tokens。作为索引（200行/25KB），可以指向数百个记忆文件。模型需要详细内容时通过 Read 工具按需加载。

**Q: Prompt cache boundary 如何降低成本？**
> A: System prompt 用 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 分割。静态部分（~100K tokens）标记 `cacheScope='global'`，跨会话缓存。动态部分每次发送。效果：省 20-40% token 成本。

**Q: 自动记忆提取是怎么工作的？**
> A: 每次 query loop 结束时，`extractMemories` 作为 fork agent 运行（共享 prompt cache）。分析最近 N 条消息，按四种类型（user/feedback/project/reference）提取值得持久化的信息。关键设计：(1) 与主 agent 互斥；(2) 最多 5 turn；(3) 预注入现有记忆清单避免重复。

## 6. 与业界对比

| 维度 | Claude Code | LangChain Memory | LlamaIndex | OpenAI Assistants |
|------|-----------|-----------------|-----------|-----------------|
| **存储** | 文件系统 | Vector DB | 树索引 | Cloud API |
| **Compaction** | 摘要式自动 | 向量检索 | 层级检索 | 手动管理 |
| **持久化** | MEMORY.md + .md 文件 | 外部 DB | 外部索引 | File API |
| **Cache 优化** | Prompt cache 分割 | 无 | 无 | 无 |
| **透明性** | 用户可直接编辑 | 黑盒向量 | 可配置 | 黑盒 |
| **成本** | 零基础设施 | 需要 DB | 需要索引 | 按 API 付费 |

---

# Phase 3: Planning（规划系统）面试知识笔记

## 1. 核心概念（面试口述用）

Claude Code 的规划系统由三大模块组成：

- **Task System** — 两代任务管理（V1 TodoWrite 全量替换 / V2 TaskCreate 单任务操作），支持依赖关系、团队分配、Hook 验证
- **Agentic Loop** — `query()` 主循环，基于"是否生成 tool_use block"判断继续/停止，支持 max_turns、prompt-too-long 恢复、output token 恢复
- **Plan Mode + Coordinator** — 双工作流（5-Phase 瀑布式 / Interview 迭代式），Coordinator 模式实现 orchestrator-workers 多 agent 协调

核心设计哲学：**渐进式权限（plan→implement），强制合成（不盲目委派），用户始终在环路中**。

## 2. 源码架构分析

### 关键文件与职责

| 文件 | 职责 |
|------|------|
| `src/tools/TodoWriteTool/` | V1 任务：全量替换 todo 列表（SDK 非交互模式） |
| `src/tools/TaskCreateTool/` | V2 任务：单任务创建 + Hook |
| `src/tools/TaskUpdateTool/` | V2 任务：状态更新 + 依赖 + 验证 agent |
| `src/utils/tasks.ts` | 任务核心逻辑（ID 生成、文件锁、依赖管理、claim） |
| `src/query.ts` | Agentic loop 主循环（模型调用→工具执行→继续/停止） |
| `src/tools/AgentTool/AgentTool.tsx` | 子 agent spawn（同步/异步/fork） |
| `src/tools/AgentTool/runAgent.ts` | 单 agent 的 query 循环管理 |
| `src/tools/AgentTool/forkSubagent.ts` | Fork agent 定义（继承父 context + cache） |
| `src/tools/EnterPlanModeTool/` | 进入 plan mode（权限转换） |
| `src/tools/ExitPlanModeTool/` | 退出 plan mode（批准流、权限恢复） |
| `src/coordinator/coordinatorMode.ts` | Coordinator 系统 prompt、worker 配置 |
| `src/tools/SendMessageTool/` | Agent 间通信（队列/mailbox/重启） |
| `src/utils/messages.ts` | 5-Phase 和 Interview 工作流指令 |

### 任务数据结构

```typescript
// src/utils/tasks.ts — V2 Task
Task = {
  id: string               // 文件系统自增 "1","2","3"
  subject: string           // 命令式标题 "Fix auth bug"
  description: string       // 详细描述
  activeForm?: string       // 进行时 "Fixing auth bug"（spinner 显示）
  status: 'pending' | 'in_progress' | 'completed'
  owner?: string            // 分配给的 agent/teammate
  blocks: string[]          // 该任务阻塞的其他任务
  blockedBy: string[]       // 阻塞该任务的前置任务
  metadata?: Record<string, unknown>
}

// 存储路径: ~/.clauderc/tasks/{taskListId}/{taskId}.json
// 并发控制: proper-lockfile（30 次重试）
```

### TodoWrite(V1) vs TaskCreate(V2)

| 特性 | TodoWrite (V1) | TaskCreate/Update (V2) |
|------|---|---|
| **操作粒度** | 整个列表（原子） | 单任务 |
| **ID 管理** | 无 ID，位置基 | 文件系统自增 ID |
| **任务依赖** | 不支持 | `blocks`, `blockedBy` |
| **团队分配** | 不支持 | `owner` 字段 + Hook |
| **启用条件** | `!isTodoV2Enabled()` | `isTodoV2Enabled()` |
| **目标会话** | SDK（非交互） | CLI（交互式） |

### Agentic Loop 流程图

```
用户输入
    ↓
┌─── query() while(true) ───────────────────┐
│                                             │
│  1. callModel() → 流式接收 assistant msg    │
│     ├─ 有 tool_use blocks? → needsFollowUp=true
│     └─ 纯文本响应?       → needsFollowUp=false
│                                             │
│  2. if !needsFollowUp:                     │
│     ├─ 执行 stop hooks                     │
│     ├─ prompt-too-long? → context collapse  │
│     │   或 reactive compact → continue      │
│     ├─ max-output-tokens? → 重试(最多3次)   │
│     └─ 正常停止 → return 'completed'        │
│                                             │
│  3. runTools() → 执行所有 tool_use blocks   │
│     ├─ 只读工具 → 并行                      │
│     └─ 写操作   → 串行                      │
│                                             │
│  4. if maxTurns reached → return 'max_turns'│
│                                             │
│  5. continue → 带工具结果进入下一轮         │
└─────────────────────────────────────────────┘
```

### 停止条件完整分类

| 停止原因 | 含义 |
|--------|------|
| `completed` | 模型输出纯文本，无 tool_use |
| `max_turns` | 达到 maxTurns 限制（默认 200） |
| `aborted_tools` | 用户中断工具执行 |
| `aborted_streaming` | 用户中断流式响应 |
| `hook_stopped` | Stop hook 阻止继续 |
| `prompt_too_long` | 无法恢复的 prompt 超长 |
| `token_budget_completed` | Token 预算耗尽 |

### 子 Agent 三种模式

```
┌─────────────────┬───────────────┬──────────────┐
│   Fresh Agent    │   Fork Agent  │  Async Agent │
├─────────────────┼───────────────┼──────────────┤
│ subagent_type=X  │ omit type     │ background=T │
│ 零 context       │ 继承全部 ctx  │ 独立生存     │
│ 独立 cache       │ 共享父 cache  │ 不绑父 turn  │
│ 独立工具池       │ 父的工具池    │ 后台通知     │
│ 研究/审计        │ 实现/调试     │ 长期任务     │
└─────────────────┴───────────────┴──────────────┘
```

### Plan Mode 双工作流

```
                    EnterPlanMode
                         ↓
           ┌─────────────┴─────────────┐
           ↓                           ↓
   5-Phase Standard              Interview Iterative
   ┌──────────────┐             ┌──────────────────┐
   │P1: Explore ×N│             │ Loop:            │
   │  (并行 agent) │             │  1. 读代码       │
   │P2: Design ×N │             │  2. 更新计划     │
   │  (并行 agent) │             │  3. AskUser      │
   │P3: Review    │             │  → 重复直到完成  │
   │P4: Final Plan│             └──────────────────┘
   │P5: Exit      │                    ↓
   └──────┬───────┘              ExitPlanMode
          ↓
    ExitPlanMode → 恢复权限模式 (prePlanMode)
```

### Coordinator-Workers 协调模式

```
Coordinator (受限工具: Agent, SendMessage, TaskStop)
    │
    ├─ Phase 1: Research → Workers 并行（只读）
    ├─ Phase 2: Synthesis → Coordinator 理解结果，提炼具体指令
    │   ⚠️ "不要写'基于你的发现'这样的懒惰委派"
    │   ✅ 必须包含：文件路径、行号、确切操作
    ├─ Phase 3: Implementation → Workers 顺序（修改相同文件）
    └─ Phase 4: Verification → Workers 并行（不同区域）
```

## 3. 关键代码片段

### 停止条件的核心判断
```typescript
// src/query.ts — 不基于 stop_reason，而基于 tool_use 块
let needsFollowUp = false
if (msgToolUseBlocks.length > 0) {
  needsFollowUp = true  // 有工具调用 → 继续
}
if (!needsFollowUp) {
  return { reason: 'completed' }  // 无工具调用 → 停止
}
```

### 任务依赖的 claim 检查
```typescript
// src/utils/tasks.ts — 领取任务前检查阻塞
export async function claimTask(taskListId, taskId, claimantAgentId) {
  const blockers = task.blockedBy.filter(id => getTask(id).status !== 'completed')
  if (blockers.length > 0) return { result: 'blocked', blockedBy: blockers }
}
```

### 验证 Agent 自动触发
```typescript
// src/tools/TaskUpdateTool — 完成 3+ 任务且无验证步骤时
if (allDone && allTasks.length >= 3 && !allTasks.some(t => /verif/i.test(t.subject))) {
  // 附加提示: "spawn the verification agent before writing your final summary"
}
```

### Fork Agent 共享 cache
```typescript
// src/tools/AgentTool/forkSubagent.ts
export const FORK_AGENT = {
  tools: ['*'],           // 继承父工具池（字节一致 → cache 命中）
  model: 'inherit',       // 继承父模型
  permissionMode: 'bubble', // 权限提示冒泡到父
}
```

## 4. 设计决策与 Trade-off

| 决策 | 原因 | 替代方案 | 优劣 |
|------|------|--------|------|
| **tool_use 判停** | API stop_reason 不总准确 | 依赖 stop_reason | 更稳健 |
| **V1/V2 共存** | SDK 用 TodoWrite（简单），CLI 用 TaskCreate（强大） | 统一 | 兼容性 |
| **Fork 共享 cache** | 省 token（字节一致前缀） | 每次新 cache | 成本低 vs 灵活性低 |
| **强制合成** | 防止模型幻觉链式传播 | 自动传递 context | 质量高 vs 延迟高 |
| **Interview vs 5-Phase** | 不确定需求用迭代，明确需求用瀑布 | 单一流程 | 灵活 vs 复杂 |
| **Coordinator 受限工具** | 协调者不应直接编辑代码 | 完整工具 | 安全 vs 效率 |

## 5. 面试模拟 Q&A

**Q: Agent 如何决定"任务完成"？**
> A: 核心判断不依赖 API 的 `stop_reason`（不够可靠），而是看模型是否生成了 `tool_use` block。如果本轮输出纯文本无工具调用，则 `needsFollowUp=false`，执行 stop hooks 后返回 `completed`。此外还有 `max_turns`（默认 200）、`token_budget` 等硬性限制。

**Q: 子 Agent 有几种模式？区别是什么？**
> A: 三种：(1) **Fresh Agent**（指定 subagent_type）— 零 context，独立 cache，用于隔离的研究/审计；(2) **Fork Agent**（省略 type）— 继承全部对话 context 和 prompt cache，成本极低，用于实现/调试；(3) **Async Agent**（run_in_background=true）— 独立生存，不绑定父 turn，用于长期任务。

**Q: Plan Mode 的两种工作流有什么区别？**
> A: (1) **5-Phase Standard**：瀑布式，Explore Agent 并行 → Plan Agent 并行 → Coordinator 审查 → 最终计划 → Exit。适合需求明确的大任务。(2) **Interview Iterative**：迭代式，读代码 → 更新计划 → AskUser → 循环。成本更低、用户参与度更高。

**Q: Coordinator 模式下，为什么强调"合成"？**
> A: 防止模型幻觉链式传播。Worker 看不到对话历史，Coordinator 必须在 prompt 中包含**具体文件路径、行号、确切操作**。"Never delegate understanding" 原则。

**Q: TodoWrite(V1) 和 TaskCreate(V2) 的区别？**
> A: V1 全量替换（输入整个数组），无 ID 无依赖，用于 SDK。V2 单任务操作，支持自增 ID、blocks/blockedBy 依赖、owner 分配、Hook（TaskCreated/TaskCompleted），用于 CLI 和团队协作。

## 6. 与业界对比

| 维度 | Claude Code | LangChain Agent | AutoGPT | OpenAI Assistants |
|------|-----------|----------------|---------|-----------------|
| **任务管理** | 依赖+Hook+团队 | 无内置 | Memory bank | 无依赖 |
| **停止条件** | tool_use 判定+恢复 | 固定 max_iter | ReAct 循环 | max_turns |
| **子 Agent** | Fork+Fresh+Async | Chain/Graph | 单 agent | 单 agent |
| **规划** | 5-Phase+Interview | 无 plan mode | 无 | 无 |
| **协调** | Coordinator+Mailbox | Graph | 无 | 无 |
| **权限** | Mode-based | 无 | 无 | 无 |

---

# Phase 4: 综合与高级话题 面试知识笔记

## 1. 核心概念（面试口述用）

- **Hook 系统** — 25+ 事件类型的事件驱动架构，支持 shell/HTTP/agent-based hooks，通过 exit code 和 JSON 返回值精细控制工具执行流
- **防蒸馏机制** — `fake_tools` 注入虚拟工具定义 + 可信设备 Token，防止模型通过 fine-tuning 反推工具行为
- **Feature Flag 系统** — GrowthBook 集成，三种访问模式（cached/blocking/deprecated），支持 A/B 测试和渐进式发布

## 2. Hook 系统事件模型

### 支持的 25+ 事件

```
工具生命周期:     PreToolUse, PostToolUse, PostToolUseFailure
会话生命周期:     SessionStart, SessionEnd, UserPromptSubmit
记忆生命周期:     PreCompact, PostCompact
规划生命周期:     TaskCreated, TaskCompleted, Stop, StopFailure
权限控制:         PermissionRequest, PermissionDenied
团队协作:         SubagentStart/Stop, TeammateIdle
基础设施:         ConfigChange, WorktreeCreate/Remove,
                  InstructionsLoaded, CwdChanged, FileChanged,
                  Notification, Elicitation, ElicitationResult
```

### Hook 返回值控制流

```
Hook 执行
    ↓
exit code 0 → 正常继续
    ├─ JSON: continue: false → 阻止操作
    ├─ JSON: updatedInput: {...} → 修改工具参数
    ├─ JSON: permissionDecision: 'allow'|'deny' → 覆盖权限
    └─ JSON: additionalContext: "..." → 追加给模型

exit code 2 → 阻止操作（stderr 显示给模型）
其他 exit code → 显示给用户，继续执行
```

### Agent-based Hook（LLM 驱动）
```typescript
// src/utils/hooks/execAgentHook.ts
// Stop hooks 可以是 agent — 多轮 LLM query 验证完成条件
const MAX_AGENT_TURNS = 50
// Agent 可以读 transcript、inspect codebase
// 返回 { ok: true/false, reason: "..." }
```

## 3. 防蒸馏机制

```typescript
// src/services/api/claude.ts:301-313
// 条件: CLI入口 + first-party用户 + GrowthBook gate
if (feature('ANTI_DISTILLATION_CC') && shouldInclude1PBetas()) {
  result.anti_distillation = ['fake_tools']
  // → API 注入虚拟工具定义到 system prompt
  // → 混淆模型对真实工具 schema 的理解
  // → 防止 fine-tuning 反推工具行为
}
```

## 4. Feature Flag 系统

### 三种访问模式
```
1. getFeatureValue_CACHED_MAY_BE_STALE (推荐)
   → 非阻塞，内存缓存，可能过期。用于热路径

2. checkGate_CACHED_OR_BLOCKING (安全)
   → 等待初始化完成。用于安全决策

3. getFeatureValue_DEPRECATED (遗留)
   → 异步等待远程 eval。避免使用

优先级: Env vars > /config overrides > Remote eval > Disk cache
```

### 关键 Feature Flags
```
KAIROS              — 完整 assistant 模式（日志、渠道、brief）
COORDINATOR_MODE    — 多 agent 协调模式
TRANSCRIPT_CLASSIFIER — 自动权限分类器
ANTI_DISTILLATION_CC — 防蒸馏机制
PROACTIVE           — 主动建议功能
```

## 5. 生产级 Agent 安全考量清单

| 层 | 机制 | 实现 |
|---|------|------|
| **工具层** | Bash 21 项安全检查 + allow/deny/ask | `bashSecurity.ts` |
| **Hook 层** | PreToolUse 拦截修改、PermissionRequest 自动决策 | `hooks.ts` |
| **记忆层** | Compaction 无工具权限、工作区信任验证 | `compact/prompt.ts` |
| **权限层** | Mode-based（plan/auto/default），渐进式权限 | `permissions.ts` |
| **防蒸馏层** | fake_tools + 可信设备 Token | `claude.ts` |
| **实验层** | Feature flag 渐进发布 + A/B 测试 | GrowthBook |

## 6. Prompt Cache 优化策略

| 策略 | 实现 | 效果 |
|------|------|------|
| **DYNAMIC_BOUNDARY 分割** | 静态部分 cacheScope='global' | 省 20-40% |
| **Fork Agent cache 共享** | 子 agent 字节一致的工具池前缀 | 零额外 cache 成本 |
| **Beta header latching** | 一旦发送则整 session 持续 | 避免 mid-session 失效 |
| **Prompt cache 1h allowlist** | GrowthBook 控制的 1 小时缓存 | 大幅降低 repeat 成本 |
| **Cached microcompact** | cache_edits API 清理工具结果 | 不破坏 prompt cache |

## 7. 面试模拟 Q&A

**Q: Hook 系统如何实现事件驱动？**
> A: 25+ 事件覆盖全生命周期。用户在 settings.json 配置 shell 命令。执行时先做工作区信任验证，然后并行运行匹配的 hooks。返回值通过 exit code（0=继续, 2=阻止）和 JSON 响应精细控制。特殊的 agent-based hooks 使用多轮 LLM query 做复杂条件验证。

**Q: fake_tools 防蒸馏的原理？**
> A: 向 Claude API 发送 `anti_distillation: ['fake_tools']` header，API 在 system prompt 中注入虚拟工具定义，即使攻击者通过 fine-tuning 学习工具调用模式，得到的也是混淆过的 schema。仅对 CLI 入口 + first-party 用户启用。

**Q: 生产级 Agent 有哪些安全考量？**
> A: 六层防护：(1) 工具层 — Bash 21 项检查 + 权限；(2) Hook 层 — PreToolUse 拦截、权限自动决策；(3) 记忆层 — Compaction 无工具、工作区信任；(4) 权限层 — Mode-based 渐进权限；(5) 防蒸馏层 — fake_tools + 可信设备；(6) 实验层 — Feature flag 渐进发布。

**Q: Prompt Cache 有哪些优化策略？**
> A: 五层：(1) DYNAMIC_BOUNDARY 分割静态/动态部分，省 20-40%；(2) Fork Agent 共享父 cache；(3) Beta header latching 避免 mid-session 失效；(4) 1h allowlist 长期缓存；(5) Cached microcompact 用 cache_edits API 不破坏缓存。

---

# 总结

| 阶段 | 核心主题 | 关键架构模式 |
|------|--------|------------|
| **Phase 1: Tool Use** | 工具定义 + 权限门控 + 并行执行 | 接口+工厂, Fail-closed, 自动分批 |
| **Phase 2: Memory** | 三层记忆 + Compaction + Cache分割 | 索引/存储分离, 摘要优于截断, Boundary marker |
| **Phase 3: Planning** | 任务系统 + Agentic Loop + Plan Mode | V1/V2共存, tool_use判停, 双工作流 |
| **Phase 4: 综合** | Hook事件 + 防蒸馏 + Feature Flags | 25+事件, fake_tools, GrowthBook |

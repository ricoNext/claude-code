# 第一章：Claude Code 架构全景

> **本章目标**：在读代码之前，先建立整体架构认知，了解模块边界、数据流向和设计决策的权衡。

---

## 1.1 从源码看整体架构

> [Claude Code 泄露版代码仓库](https://github.com/ricoNext/claude-code)

### 规模与组成

在拿到这份反编译代码库后，先看一下 `src/` 目录的规模：

| 模块 | 文件 | 行数 |
| --- | --- | --- |
| `src/entrypoints/cli.tsx` | 入口引导 | 320 行 |
| `src/main.tsx` | CLI 命令定义与初始化 | 4,683 行 |
| `src/screens/REPL.tsx` | 终端交互界面 | 5,009 行 |
| `src/query.ts` | Agentic Loop 核心 | 1,732 行 |
| `src/QueryEngine.ts` | 会话引擎（封装 query） | 1,320 行 |
| `src/services/api/claude.ts` | Anthropic API 客户端 | 3,420 行 |
| `src/services/mcp/` | MCP 协议全栈实现 | 12,242 行 |
| `src/tools/` | 56 个工具目录 | — |
| **`src/` 合计** | **2,768 个 .ts/.tsx 文件** | **— ** |

这是 Anthropic 团队持续维护的代码。不过核心逻辑集中在少数几个文件中，其余大都是围绕它们的功能扩展。

### 四层架构模型

Claude Code 的整体架构可以抽象成四个层次：

```plaintext
┌─────────────────────────────────────────────────┐
│                  用户层（User Layer）              │
│          键盘输入 / 管道（-p）/ 脚本调用            │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│               交互层（UI Layer）                  │
│    src/screens/REPL.tsx     src/main.tsx         │
│    React Ink 终端渲染        Commander.js CLI     │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│              引擎层（Engine Layer）               │
│    src/QueryEngine.ts   ←→   src/query.ts        │
│    会话管理/状态机            Agentic Loop 核心   │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│            基础设施层（Infrastructure Layer）      │
│  claude.ts（API）  tools/（工具）  mcp/（协议）    │
│  context.ts（上下文）  memdir/（记忆）             │
└─────────────────────────────────────────────────┘
```

### 完整数据流：从用户输入到工具执行

一次完整的用户交互经历以下路径：

```plaintext
用户按下 Enter
      │
      ▼
REPL.tsx 捕获输入
      │ 调用 QueryEngine.runQuery()
      ▼
QueryEngine.ts
  ├─ 从 memdir/ 加载记忆
  ├─ 调用 context.ts 构建上下文
  │     ├─ getGitStatus()   → git status/log（并行执行）
  │     └─ getUserContext() → CLAUDE.md + 当前日期
  └─ 调用 query()
         │
         ▼
    query.ts（Agentic Loop）
      ├─ 构建消息列表（含 system prompt）
      ├─ 调用 claude.ts → Anthropic API（SSE 流式）
      ├─ 解析 stream events
      │     ├─ text_delta    → 流式渲染到 REPL
      │     └─ tool_use      → 提取工具调用
      └─ 如有工具调用：
            ├─ 权限检查（hooks/toolPermission/）
            ├─ 用户确认（Manual/Auto 模式）
            ├─ 工具执行（tools/<ToolName>/）
            └─ 结果注入 → 回到 Agentic Loop 顶部
```

这个循环会持续运行，直到模型输出结束（没有工具调用）或用户中断。

### 核心模块职责速览

**`src/entrypoints/cli.tsx`（320 行）**

真正的程序入口。它的核心设计原则是**零代价路径**：运行 `claude --version` 时，整个程序只加载这一个文件，不触碰 Node.js 模块系统中任何其他模块。这是通过将所有 import 改为 `await import()` 动态加载实现的。

此外，它还负责在进程启动最早期注入两样东西：

```typescript
// 1. Feature Flag 降级：所有 feature() 调用永远返回 false
const feature = (_name: string) => false;

// 2. 构建时宏模拟：VERSION、BUILD_TIME 等常量
globalThis.MACRO = {
    VERSION: "2.1.888",
    BUILD_TIME: new Date().toISOString(),
    ...
};
```

**`src/main.tsx`（4,683 行）**

使用 Commander.js 定义所有子命令（`claude`、`mcp`、`auth`、`plugin`、`doctor` 等），并完成三件关键的初始化工作：认证（OAuth + API Key）、策略限制（`policyLimits`）、配置加载（6 层优先级）。

**`src/screens/REPL.tsx`（5,009 行）**

整个终端 UI 的核心。这是一个 React 组件，但渲染目标不是浏览器 DOM，而是终端。它管理消息列表的渲染、流式输出的追加、工具调用的权限弹窗，以及所有键盘快捷键。

**`src/query.ts`（1,732 行）**

Agentic Loop 的精确实现。它处理 SSE 流式事件、并行工具调用（parallel tool use）、错误重试，以及上下文压缩触发。这是整个系统最核心的一段代码。

**`src/QueryEngine.ts`（1,320 行）**

`query.ts` 的上层封装。它维护跨轮次的会话状态（消息历史、文件快照、token 统计），并在 `query.ts` 之上提供 `/resume`、auto-compact 触发、会话归因（commit attribution）等高级功能。

---

## 1.2 技术栈选择的深层原因

每一个技术选型背后都有权衡。下面逐个分析。

### 为什么是 React + Ink？

终端 UI 有三种传统做法：

1. `console.log` 打印（简单，但无法更新已渲染的内容）
2. `ncurses`/`blessed`（功能强大，但命令式 API 难以维护）
3. React + Ink（声明式，组件化，可复用）

Ink 的本质是一个**自定义 React Reconciler**，它把 React 的虚拟 DOM 映射到终端 ANSI 转义码，而不是浏览器 DOM。这意味着你可以用写 React 组件的方式写终端界面：

```typescript
// 这是真实的终端 UI 组件写法
function MessageRow({ message }: { message: Message }) {
  return (
    <Box flexDirection="column">
      <Text color="cyan">[Assistant]</Text>
      <Text>{message.content}</Text>
    </Box>
  );
}
```

对于 Claude Code 这样高度动态的界面（流式输出、实时工具状态、权限弹窗），声明式 UI 的优势很明显：状态变了，界面自然刷新，不需要手动管理光标位置。

一个重要的副作用：Anthropic 的前端工程师可以直接参与 CLI 开发，因为技术栈和他们熟悉的 Web 技术完全一样。

### 为什么是 Bun？

Claude Code 的 `package.json` 明确要求 `bun >= 1.2.0`，不支持 Node.js 直接运行。原因是多方面的：

**启动速度**：Bun 的 JavaScript 引擎（JavaScriptCore）启动时间比 V8 快 4-10 倍。命令行工具的冷启动延迟直接影响用户体感，运行 `claude --version` 几乎是瞬间的。

**构建能力**：`bun build` 提供了生产级的打包能力——Tree Shaking、Code Splitting、单文件输出。Claude Code 最终产物 `dist/cli.js` 是一个 ~25MB 的自包含文件，无需运行时依赖。

**`bun:bundle` API**：这是一个 Bun 独有的构建时 API，允许在打包阶段将 `feature('SOME_FLAG')` 替换为 `true` 或 `false`，从而死代码消除（Dead Code Elimination）。这意味着 Anthropic 内部版和外部版可以用同一套源码构建出行为完全不同的产物：

```typescript
// 源码
if (feature('VOICE_MODE')) {
    const { VoiceProvider } = await import('../context/voice.js');
    // ... 语音功能
}

// 外部版构建后（feature 被替换为 false）
if (false) {
    // 整个块被打包器移除，不出现在 dist 里
}
```

### 为什么是单进程事件循环？

Claude Code 没有采用多进程架构（如 master-worker 模型）。整个程序运行在一个 Bun 进程中，通过事件循环处理并发。

这个选择的权衡：

| 方面 | 单进程事件循环 | 多进程架构 |
| --- | --- | --- |
| 启动开销 | 极低 | 高（fork 成本） |
| 内存占用 | 低 | 高（每进程独立内存空间） |
| 状态共享 | 直接（同一内存） | 复杂（需要 IPC） |
| 崩溃隔离 | 无（一处崩溃影响全局） | 好（worker 崩溃不影响主进程） |
| 适用场景 | I/O 密集（API 调用） | CPU 密集（图像处理） |

对于 Claude Code 来说，主要工作是 I/O 密集的：等待 API 响应、读写文件、执行 shell 命令。这些操作都是异步的，单进程事件循环完全够用，且避免了多进程通信的复杂性。

> **例外**：执行用户命令的 `BashTool` 会用 `child_process.spawn` 派生子进程，但这是执行外部命令的正常模式，不属于架构的多进程化。

### 状态管理的设计哲学

`src/state/AppStateStore.ts` 定义了整个应用的中央状态。这是一个自研的类 Zustand 轻量 Store，没有引入 Redux 或 MobX。

中央状态包含的关键字段：

```typescript
type AppState = {
  messages: Message[];           // 对话消息历史
  tools: Tool[];                 // 当前可用工具列表
  toolPermissionContext: ToolPermissionContext;  // 权限上下文
  mcp: {
    connections: MCPServerConnection[];
    tools: Tool[];
  };
  settings: SettingsJson;        // 用户配置
  tasks: TaskState;              // 后台任务状态
  // ... 还有十余个字段
};
```

这个 Store 通过 React Context 注入到组件树，让 `REPL.tsx` 中的任何子组件都能读取和更新状态——这正是 Ink 组件系统与业务逻辑解耦的关键。

---

## 1.3 与其他 Agent 工具的架构对比

理解 Claude Code 的最好方式之一，是看它和同类工具做了哪些不同的选择。

### Claude Code vs Cursor：终端原生 vs IDE 集成

```plaintext
Cursor：
    IDE（Electron）→ 语言服务器（LSP）→ AI 推理 → 代码补全/Chat
    优势：深度语法理解、可视化 Diff、IDE 工作流集成
    约束：必须在 GUI 中运行

Claude Code：
    终端进程 → Shell + 文件工具 → AI 推理 → 任意操作
    优势：无 GUI 依赖、可 SSH 远程、可集成到 CI/CD
    约束：没有语法级别的语言理解（LSPTool 是可选增强）
```

Claude Code 的核心能力是**任意执行**（可以跑 `make`、`docker build`、`git rebase`……），而 Cursor 的核心能力是**语法感知**（理解光标位置、符号引用、类型信息）。两者面向不同场景。

### Claude Code vs Aider：Agentic Loop vs Git Patch

```plaintext
Aider：
    用户输入 → AI 生成统一 Diff → 用户确认 → git apply
    特点：每次修改是原子的 Git Commit，历史清晰可回滚
    限制：AI 看不到命令执行结果，无法根据反馈迭代

Claude Code：
    用户输入 → AI 推理 → 工具调用 → 观察结果 → 继续推理
    特点：真正的反馈循环，AI 可以运行测试、看报错、修复再测
    限制：操作历史分散，不像 Aider 每步都有 Git 记录
```

Agentic Loop 的核心价值在于**观察-行动循环**（Observe-Act Loop）。当 AI 能看到 `pytest` 的报错输出，然后根据报错修改代码、再次运行测试——这种迭代能力是 Diff-only 工具无法实现的。

### Claude Code vs ChatGPT Code Interpreter：本地执行 vs 云端沙箱

```plaintext
ChatGPT Code Interpreter：
    代码在 OpenAI 服务器沙箱中运行
    绝对隔离，不能访问用户本地文件系统
    适合数据分析、图表生成等自包含任务

Claude Code：
    代码在用户本地机器上直接运行（有权限系统保护）
    可以访问项目代码、Git 历史、本地环境
    适合真实的软件开发工作流
```

这是最根本的架构差异。本地执行意味着 Claude Code 可以读取你的 `.env` 文件，运行测试套件，推送到 Git 远程仓库，拥有完整的真实上下文。代价是需要一套完善的权限系统（第 15 章会展开）来防止破坏性操作。

### 架构选择的权衡总结

| 设计决策 | Claude Code 的选择 | 替代方案 | 权衡点 |
| --- | --- | --- | --- |
| UI 框架 | React + Ink | ncurses / 纯 console | 工程效率 vs 性能 |
| 运行时 | Bun | Node.js | 启动速度 vs 生态兼容 |
| 执行模式 | 本地进程 | 云端沙箱 | 真实上下文 vs 安全隔离 |
| 并发模型 | 单进程事件循环 | 多进程 Worker | 简单性 vs 崩溃隔离 |
| 工具范式 | Agentic Loop | Diff Patch | 反馈迭代 vs 历史清晰 |
| 状态管理 | 自研轻量 Store | Redux/Zustand | 控制力 vs 生态 |

没有哪种选择是绝对正确的。Claude Code 的每个决策都针对开发者日常编码场景做了优化：启动快、能访问本地环境、能迭代调试。如果要构建面向数据科学家的工具，云端沙箱可能更合适。

---

## 本章小结

本章覆盖了以下内容：

1. **宏观结构**：四层架构（用户层 → 交互层 → 引擎层 → 基础设施层），数据流从 `cli.tsx` 流向 `claude.ts`，再经工具执行后回到 `query.ts`。

2. **核心文件**：5 个关键文件是 `cli.tsx`（入口）、`REPL.tsx`（界面）、`query.ts`（循环）、`QueryEngine.ts`（会话）、`claude.ts`（API）。

3. **技术选型**：Bun 为启动速度，React+Ink 为工程效率，单进程为简单性，本地执行为真实上下文。

4. **竞品差异**：Claude Code 的核心优势是 Agentic Loop + 本地执行的组合。

**下一章**：拆解 `cli.tsx` 的 320 行代码，看零模块加载的快速路径、Feature Flag 系统的工作原理，以及如何用约 100 行代码实现一个 CLI 入口。

---

## 延伸阅读

- `src/entrypoints/cli.tsx`：阅读所有 `fast-path` 注释，理解不同命令的分发逻辑
- `src/query.ts` 第 1-100 行：了解 Agentic Loop 的函数签名和状态初始化
- `src/state/AppStateStore.ts`：扫描 `AppState` 类型定义，建立状态管理的全貌认知

---

> **动手练习**：在本地克隆仓库后，运行 `bun run dev`，在另一个终端执行 `claude --version`，观察两者的响应速度差异——这就是零模块加载快速路径在起作用。

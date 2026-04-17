# 第二章：启动流程与入口设计

> **本章目标**：拆解 Claude Code 从按下 Enter 到 REPL 就绪的完整过程，理解高性能 CLI 工具的入口设计哲学，并实现一个生产可用的最小化入口。

---

## 2.1 cli.tsx：320 行的入口艺术

`src/entrypoints/cli.tsx` 是整个程序唯一真正的入口。Bun 从这里开始执行，在它 `import` 任何其他模块之前，有三件事已经发生了。

### 全局注入：在所有模块之前

文件的最顶部（第 1-19 行），在任何 `import` 语句之前，直接执行了两段注入代码：

```typescript
// 1. Feature Flag 降级
const feature = (_name: string) => false;

// 2. 构建时宏模拟
if (typeof globalThis.MACRO === "undefined") {
    (globalThis as any).MACRO = {
        VERSION: "2.1.888",
        BUILD_TIME: new Date().toISOString(),
        FEEDBACK_CHANNEL: "",
        // ...
    };
}
```

这两个注入是整个 Feature Flag 系统和宏系统的基础。在 Anthropic 内部构建时，Bun 的 `bun:bundle` 插件会在打包阶段将 `feature('VOICE_MODE')` 替换为 `true` 或 `false`，并将 `MACRO.VERSION` 内联为字符串常量。这份开源版本用运行时 polyfill 模拟了这个行为：`feature()` 永远返回 `false`，所有内部功能被屏蔽。

### 快速路径：零模块加载的 `--version`

`cli.tsx` 的核心设计原则是**快速路径（Fast Path）**。所有 `import` 都是动态的 `await import()`，这意味着什么模块被加载、何时加载，完全由运行逻辑决定。

对于 `--version`，路径是这样的：

```typescript
async function main(): Promise<void> {
    const args = process.argv.slice(2);

    // 快速路径：零模块加载
    if (args.length === 1 && (args[0] === "--version" || args[0] === "-v")) {
        console.log(`${MACRO.VERSION} (Claude Code)`);
        return; // 整个程序到此结束，没有加载任何模块
    }

    // 只有非 --version 请求，才加载性能分析器
    const { profileCheckpoint } = await import("../utils/startupProfiler.js");
    profileCheckpoint("cli_entry");

    // ... 更多快速路径检查 ...

    // 最后才加载完整 CLI
    const { main: cliMain } = await import("../main.jsx");
    await cliMain();
}
```

运行 `claude --version` 的耗时是微秒级的，因为整个 Node.js/Bun 模块系统几乎没有被触碰。

### 快速路径的完整分发图

`cli.tsx` 实际上是一个**分发路由器**，在加载 4683 行的 `main.tsx` 之前，它已经处理了多种内部模式：

```plaintext
用户运行 claude [args]
         │
         ├─ --version / -v / -V
         │       └─ 打印版本，0 模块加载，退出
         │
         ├─ --claude-in-chrome-mcp
         │       └─ 启动 Chrome MCP Server 模式
         │
         ├─ --daemon-worker=<kind>     [feature: DAEMON]
         │       └─ 后台守护进程 Worker 模式（精简初始化）
         │
         ├─ remote-control / rc / bridge  [feature: BRIDGE_MODE]
         │       └─ Bridge 远程控制模式（需认证 + 策略检查）
         │
         ├─ daemon [subcommand]        [feature: DAEMON]
         │       └─ 守护进程主进程模式
         │
         ├─ ps / logs / attach / kill  [feature: BG_SESSIONS]
         │       └─ 后台会话管理命令
         │
         ├─ --worktree + --tmux
         │       └─ 创建 tmux + Git Worktree 环境
         │
         └─ (其他所有情况)
                 └─ 加载 main.tsx，进入完整 CLI 流程
```

注意方括号中的 `[feature: ...]`——这些路径在本开源版中因 Feature Flag 全部为 `false` 而永远不会执行，但代码结构清晰展示了 Anthropic 内部产品的能力边界。

---

## 2.2 启动性能追踪系统

在所有快速路径之后，一旦进入正常流程，`profileCheckpoint()` 就开始在关键位置插入时间戳。

### 工作原理

`src/utils/startupProfiler.ts` 基于 Node.js 内置的 `performance.mark()` API：

```typescript
// 预定义的性能阶段
const PHASE_DEFINITIONS = {
  import_time:    ['cli_entry',           'main_tsx_imports_loaded'],
  init_time:      ['init_function_start', 'init_function_end'],
  settings_time:  ['eagerLoadSettings_start', 'eagerLoadSettings_end'],
  total_time:     ['cli_entry',           'main_after_run'],
}

export function profileCheckpoint(name: string): void {
  if (!SHOULD_PROFILE) return;
  performance.mark(name);
  if (DETAILED_PROFILING) {
    memorySnapshots.push(process.memoryUsage()); // 记录内存快照
  }
}
```

整个 CLI 的启动序列中大约有 17 个检查点，从 `cli_entry` 到 `main_after_run`。

### 采样策略

性能数据不是每次都上报——这本身也有性能成本：

```typescript
const STATSIG_SAMPLE_RATE = 0.005  // 外部用户 0.5% 采样
const STATSIG_LOGGING_SAMPLED =
  process.env.USER_TYPE === 'ant' || Math.random() < STATSIG_SAMPLE_RATE
```

Anthropic 内部员工（`USER_TYPE === 'ant'`）100% 采样，外部用户 0.5% 采样，这样 Anthropic 工程师能实时感知启动性能退化，而不给普通用户带来额外开销。

### 开启详细模式

作为开发者，你可以开启详细启动分析：

```bash
CLAUDE_CODE_PROFILE_STARTUP=1 bun run src/entrypoints/cli.tsx
```

这会在 `~/.claude/startup-perf/<session-id>.txt` 生成一份格式化报告，包含每个检查点的耗时和内存占用。

---

## 2.3 main.tsx：模块加载的艺术

`main.tsx` 是整个项目最重的文件（4,683 行），但它的**前三行静态 import** 有严格的顺序要求——这是故意的：

```typescript
// 这三行的顺序不能改变，注释解释了原因
import { profileCheckpoint, profileReport } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead(); // 立即触发 MDM 子进程（与后续 135ms 模块加载并行）

import { ensureKeychainPrefetchCompleted, startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch(); // 立即触发 macOS Keychain 读取（节省 ~65ms）
```

这里体现了一个精妙的优化：**在模块加载期间并行执行 I/O 操作**。

- 加载 135 个模块需要约 135ms
- 读取 macOS Keychain 需要约 65ms
- 两者串行：200ms
- 两者并行（上面的做法）：135ms

只需要把 `startKeychainPrefetch()` 提前到模块加载第一行，就节省了 65ms 的冷启动时间。

### 防调试检查

`main.tsx` 还在模块顶层执行了一个安全检查：

```typescript
function isBeingDebugged() {
  const hasInspectArg = process.execArgv.some(
    arg => /--inspect(-brk)?/.test(arg)
  );
  const hasInspectEnv = process.env.NODE_OPTIONS &&
    /--inspect(-brk)?/.test(process.env.NODE_OPTIONS);
  // ...
  return hasInspectArg || hasInspectEnv;
}

// 外部构建版本，检测到调试器直接退出
if (("external" as string) !== 'ant' && isBeingDebugged()) {
  process.exit(1);
}
```

这是生产安全保护：外部发布版本检测到 `--inspect` 或 `--inspect-brk` 参数时立即退出，防止用户通过调试器分析内部逻辑。注意 `("external" as string) !== 'ant'` 这个写法——在 Ant 内部构建时，打包器会把 `"external"` 替换为 `"ant"`，使得这个检查恒为 `false`，内部工程师可以正常调试。

### Commander.js 参数定义

主命令在 `main.tsx` 约第 968 行定义：

```typescript
const program = new CommanderCommand()
  .configureHelp(createSortedHelpConfig())
  .enablePositionalOptions();

program
  .name('claude')
  .description('Claude Code - starts an interactive session by default...')
  .argument('[prompt]', 'Your prompt', String)
  .option('-p, --print', 'Print response and exit...')
  .option('--bare', 'Minimal mode: skip hooks, LSP, plugin sync...')
  .option('--model <model>', 'Specify model to use')
  .option('--permission-mode <mode>', 'Permission mode...')
  // ... 约 50 个选项
```

关键子命令和选项：

| 命令/选项 | 功能 |
| --- | --- |
| `claude [prompt]` | 启动交互式 REPL |
| `claude -p "..."` | 管道模式（非交互，打印后退出） |
| `claude mcp` | MCP 服务器管理 |
| `claude auth` | 认证管理 |
| `claude doctor` | 环境诊断 |
| `claude --model <name>` | 指定模型 |
| `claude --permission-mode auto` | YOLO 自动权限模式 |
| `claude --bare` | 极简模式（无 Hooks、无插件、无记忆） |
| `claude --dangerously-skip-permissions` | 跳过所有权限检查（仅沙箱用） |

---

## 2.4 初始化流程：init.ts 的并行策略

当 Commander.js 解析完参数、执行 action handler 时，第一件事就是调用 `init()`（来自 `src/entrypoints/init.ts`，340 行）。

### 初始化的执行顺序

```plaintext
init() 开始
  │
  ├─ enableConfigs()           → 加载 ~/.claude.json 和 settings.json，启用配置系统
  │
  ├─ applySafeConfigEnvironmentVariables()  → 应用安全的环境变量（信任对话框之前）
  │
  ├─ applyExtraCACertsFromConfig()    → TLS CA 证书（必须在第一次 TLS 握手前完成）
  │
  ├─ setupGracefulShutdown()    → 注册 exit handler，确保 session 数据落盘
  │
  ├─ [fire-and-forget] 并行启动以下 4 个任务：
  │    ├─ import firstPartyEventLogger   → 初始化 1P 事件日志（延迟加载 OTel）
  │    ├─ populateOAuthAccountInfoIfNeeded → 补全 OAuth 账户信息缓存
  │    ├─ initJetBrainsDetection         → JetBrains IDE 检测
  │    └─ detectCurrentRepository        → GitHub 仓库检测（PR 链接用）
  │
  ├─ initializePolicyLimitsLoadingPromise()   → 企业策略限制加载（异步）
  │
  ├─ configureGlobalMTLS()     → mTLS 证书配置
  │
  ├─ configureGlobalAgents()   → HTTP 代理配置
  │
  ├─ preconnectAnthropicApi()  → TCP+TLS 预热（节省 100-200ms）
  │
  └─ init() 完成
```

### 关键优化：API 预连接

`preconnectAnthropicApi()` 是一个精妙的优化。它在 `init()` 完成后（用户还在看信任对话框/加载界面时），就已经与 Anthropic API 建立了 TCP 连接并完成 TLS 握手。当用户真正发出第一条消息时，TLS 握手的 100-200ms 延迟已经被"隐藏"在初始化过程中了。

```typescript
// preconnectAnthropicApi()：TCP+TLS 预热，与初始化并行
// 在 CA certs + proxy agents 配置完成后才能调用
// fire-and-forget：预连接失败不影响主流程
preconnectAnthropicApi();
```

注释中特别提到："skipped for proxy/mTLS/unix/cloud-provider"——这些情况下 SDK 不会复用全局连接池，预连接没有意义。

### 遥测系统的延迟加载

OpenTelemetry 的完整 SDK（包含 protobuf、gRPC）体积约 1.1MB，在初始化阶段**不加载**：

```typescript
async function setMeterState(): Promise<void> {
  // 延迟到真正需要时才加载，节省约 400KB 的 OTel 模块 + protobuf
  const { initializeTelemetry } = await import(
    '../utils/telemetry/instrumentation.js'
  )
  // gRPC exporters (~700KB via @grpc/grpc-js) 进一步在内部延迟加载
  const meter = await initializeTelemetry()
  // ...
}
```

这种"按需加载"策略在大型 TypeScript 项目中极为重要：把代价高昂的模块推迟到真正需要时加载，可以显著改善首次响应时间。

---

## 2.5 认证系统：三条路径

Claude Code 支持三种认证方式，通过一套优先级链来决定使用哪个：

```plaintext
认证优先级链（从高到低）：

1. OAuth Token（来自 Claude.ai 订阅登录）
   └─ 存储在 macOS Keychain / Linux secret store

2. API Key（来自环境变量）
   └─ ANTHROPIC_API_KEY 或 ANTHROPIC_AUTH_TOKEN

3. API Key（来自配置文件）
   └─ settings.json 中的 apiKeyHelper 或 env.ANTHROPIC_API_KEY
```

代码中的实现（`src/utils/auth.ts`）：

```typescript
// 认证优先级：OAuth FD Token > 环境变量 > Keychain OAuth > apiKeyHelper
const oauthTokenFromFd = getOAuthTokenFromFileDescriptor(); // CCR 子进程
if (oauthTokenFromFd) return oauthTokenFromFd;

if (process.env.ANTHROPIC_AUTH_TOKEN && !isManagedOAuthContext())
  return { key: process.env.ANTHROPIC_AUTH_TOKEN, source: 'ANTHROPIC_AUTH_TOKEN' };

const oauthTokens = getClaudeAIOAuthTokens(); // macOS Keychain
if (oauthTokens?.accessToken) return { token: oauthTokens, source: 'oauth' };

if (process.env.ANTHROPIC_API_KEY)
  return { key: process.env.ANTHROPIC_API_KEY, source: 'ANTHROPIC_API_KEY' };
```

### `--bare` 模式的特殊处理

`--bare` 是为脚本/自动化场景设计的极简模式。它对认证有特殊限制：

```plaintext
普通模式：OAuth > 环境变量 > Keychain > apiKeyHelper
--bare 模式：只接受 ANTHROPIC_API_KEY 或 apiKeyHelper（跳过 Keychain 读取）
```

这确保了在 CI/CD 环境中，`--bare` 模式永远是纯粹的"API Key 模式"，不会因为意外读取到开发者本地的 OAuth Token 而产生权限混乱。

### 信任对话框

首次运行时，Claude Code 会弹出信任对话框（通过 `checkHasTrustDialogAccepted()` 检测）。它的实现要点：

- 接受后将标记写入 `~/.claude.json`
- `-p` 管道模式**跳过**信任对话框（因为脚本环境无法交互）
- 信任状态确立后，`initializeTelemetryAfterTrust()` 才会被调用

---

## 2.6 配置系统：6 层优先级

Claude Code 的配置从 6 个来源合并，优先级从低到高：

```plaintext
优先级（由低到高）：

1. 内置默认值
   └─ 代码中的 DEFAULT_* 常量

2. 全局配置（~/.claude.json）
   └─ 认证信息、用户偏好、会话历史

3. 项目配置（项目根目录 settings.json / .claude/settings.json）
   └─ 项目级工具权限、MCP 服务器、Hook 配置

4. 远程托管配置（企业版 MDM）
   └─ 通过 loadRemoteManagedSettings() 从组织服务器拉取

5. 环境变量
   └─ ANTHROPIC_API_KEY、ANTHROPIC_MODEL 等

6. 命令行参数
   └─ --model、--permission-mode 等（最高优先级）
```

`enableConfigs()` 在 `init.ts` 中调用，它会加载并验证所有配置文件，若配置格式错误则抛出 `ConfigParseError`，触发交互式的错误提示对话框。

---

## 2.7 实战：实现最小化的 CLI 入口

理解了 Claude Code 的入口设计后，我们来实现一个遵循相同原则的最小化版本（约 100 行）：

```typescript
#!/usr/bin/env bun
// src/entrypoints/cli.ts

// === 步骤 1：全局注入（在所有 import 之前）===
// 这些必须在任何模块加载前执行
(globalThis as any).VERSION = process.env.npm_package_version ?? "0.0.1";

async function main(): Promise<void> {
  const args = process.argv.slice(2);

  // === 步骤 2：零成本快速路径 ===
  if (args[0] === "--version" || args[0] === "-v") {
    console.log(`${(globalThis as any).VERSION}`);
    return;
  }

  // === 步骤 3：加载性能分析器（非 --version 路径才加载）===
  const startTime = Date.now();
  console.error(`[boot] cli_entry: ${startTime}`);

  // === 步骤 4：并行触发 I/O 操作（在模块加载期间）===
  // 这里可以放：keychain 读取、配置文件预读、API 预连接等
  const configPromise = import("./config.js").then((m) => m.loadConfig());

  // === 步骤 5：加载完整 CLI（最后才加载）===
  const { runCli } = await import("./cli-main.js");
  const config = await configPromise; // 等待并行加载完成

  console.error(`[boot] main_imported: ${Date.now() - startTime}ms`);

  await runCli({ args, config });
}

void main();
```

```typescript
// src/entrypoints/cli-main.ts

import { Command } from "commander";

interface Config {
  apiKey: string;
  model: string;
}

export async function runCli({ args, config }: {
  args: string[];
  config: Config;
}): Promise<void> {
  const program = new Command();

  program
    .name("my-agent")
    .description("My Agent CLI")
    .argument("[prompt]", "Your prompt")
    .option("-p, --print", "Non-interactive mode")
    .option("--model <model>", "Model to use", config.model)
    .action(async (prompt, options) => {
      if (options.print && prompt) {
        // 管道模式
        const { runHeadless } = await import("./headless.js");
        await runHeadless({ prompt, model: options.model, config });
      } else {
        // 交互式 REPL
        const { launchRepl } = await import("./repl.js");
        await launchRepl({ initialPrompt: prompt, model: options.model, config });
      }
    });

  // 子命令：auth
  program
    .command("auth")
    .description("Manage authentication")
    .action(async () => {
      const { runAuth } = await import("./auth.js");
      await runAuth();
    });

  await program.parseAsync(["node", "cli", ...args]);
}
```

**设计要点对照**：

| Claude Code 的设计 | 最小化实现 |
| --- | --- |
| `feature()` polyfill | `globalThis.VERSION` 注入 |
| `--version` 零模块加载 | 同样的早返回模式 |
| `startKeychainPrefetch()` 并行 I/O | `configPromise` 并行加载 |
| `await import("../main.jsx")` 延迟加载 | `await import("./cli-main.js")` |
| Commander.js 定义命令 | 同样使用 Commander.js |
| `launchRepl()` vs 管道模式 | 同样的分支逻辑 |

---

## 本章小结

通过本章，你应该理解了：

1. **入口即路由**：`cli.tsx` 不是一个简单的入口，而是一个精心设计的分发路由器，每条快速路径都有零成本保证。

2. **并行即性能**：`startKeychainPrefetch()`、`preconnectAnthropicApi()`、以及各种 fire-and-forget 任务，都是把等待时间"隐藏"在其他工作后面的技巧。

3. **延迟即优化**：OpenTelemetry（1.1MB）、React/Ink（渲染层）、完整工具列表——这些都不在启动时加载，而是在真正需要时才 `await import()`。

4. **分层即健壮**：6 层配置优先级、3 条认证路径、多个安全检查——每一层都有其存在的理由。

**下一章**：我们将深入 `REPL.tsx` 这 5009 行代码，理解 React + Ink 如何把虚拟 DOM 渲染到终端，以及如何处理流式输出、工具调用可视化和键盘交互。

---

## 延伸阅读

- `src/entrypoints/cli.tsx`：完整阅读，注意每条 fast-path 的注释
- `src/entrypoints/init.ts`：阅读 `init()` 函数，理解每步的顺序依赖关系
- `src/utils/startupProfiler.ts`：理解 `PHASE_DEFINITIONS` 的四个阶段
- `src/utils/auth.ts`：阅读 `getApiKey()` 函数，理解完整的认证优先级链

---

> **动手练习**：在项目根目录运行以下命令，观察启动的各个阶段耗时：
>
> ```bash
> CLAUDE_CODE_PROFILE_STARTUP=1 bun run src/entrypoints/cli.tsx "hello"
> # 然后查看生成的性能报告：
> cat ~/.claude/startup-perf/*.txt
> ```

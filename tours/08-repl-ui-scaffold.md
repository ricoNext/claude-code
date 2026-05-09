# Hello Agent CLI（08）：REPL 展示与交互优化——搭建正式终端 UI 骨架

> 本章将完成 Agent CLI 的基础部分搭建， 完成后你就拥有一个 MVP 版本的 Agent CLI 工具。你可以给你的 CLI 工具取一个合适的名称， 并发布到 npm 上。

这是一套从 0 到 1 构建 Agent CLI 的分阶段实战教程。你会沿着  
`REPL -> Agentic Loop -> Context Builder -> 工具系统 -> 工程化`  
的路线逐章推进，最终做出一个可运行、可扩展、可发布的完整工具。

**技术栈**：`TypeScript + Node.js/Bun + React Ink + OpenAI 兼容 API`

仓库在这：[hello-agent-cli](https://github.com/ricoNext/hello-agent-cli)。  
作者博客：<https://www.riconext.cn/>。

1. 每章的代码按照分支存放在仓库中， 分支名称为 `chapter-xxx`， 本章的代码分支为 `chapter-08`。
2. 本章的代码改动会基于上节的代码进行改动，所以你可以直接查看上一节的代码学习，跟着本章的节奏一步步实现。

---

在第 7 章中， 我们把链路打通：`REPL` 与 `-p` 共用 `runAgentConversation`，并在 `REPL` 拿到最后一轮流式文本体验。

但现在的 `UI` 仍是“能用版本”：消息、输入、状态都堆在同一列里，缺少正式产品该有的布局层次与交互分区。

这一章我们先把**正式 REPL 组件骨架**搭好，为后面 CLI 拥有更多能力搭建 UI 展示基础：

+ 顶部状态区（模型、模式、会话状态）；
+ 中间消息区（消息列表 + 工具进行中提示）；
+ 底部输入区（输入框 + hint + 快捷键提示）；
+ 右下角或底部次级状态（token 粗算、耗时、错误提示占位）。

最终达到的效果差不多是这个样子的：

![](https://neptune-ipc.oss-cn-shenzhen.aliyuncs.com/img/20260505171605439.png)

根据上面的规划我们把已经实现的 `REPLApp` 拆分成 4 个展示组件：


```typescript
// src/ui/repl-app.tsx

// REPLApp （结构示意）
export function REPLApp(...) {
  return (
    <Box flexDirection="column">
      <ReplHeader ... />
      <ReplMessages ... />
      <ReplComposer ... />
      <ReplFooter ... />
    </Box>
  );
}
```

职责划分是：

+ `ReplHeader`：模型名、模式、忙闲状态、会话标签；
+ `ReplMessages`：消息列表、`streaming` 光标、工具进行中行；
+ `ReplComposer`：输入框、键位提示、焦点态；
+ `ReplFooter`：本轮耗时、`token` 粗算、最近错误。

这样后续要改滚动、虚拟列表、快捷键，不会污染业务逻辑。

进入代码实现部分。

## 代码实现

代码实现部分我们分为两部分进行， 首先是定义 4 个展示组件， 然后是改造 `REPLApp` 组件。

### 1. 定义 4 个展示组件的入口文件

新增 `src/ui/repl-layout.tsx` 文件， 用于存放 4 个展示组件的入口文件。

### 2. 定义 `ReplHeader` 组件

这里按照 Claude Code 风格顶栏的样式， 左侧是小图标， 右侧是信息展示。
小图标是纯 ASCII， 避免终端字体缺字。
信息展示包括模型名、模式、忙闲状态、会话标签。

下面是 `ReplHeader` 组件的代码：

```tsx
// src/ui/repl-layout.tsx
import { Box, Text } from "ink";

/** Claude Code 风格顶栏的强调色（偏陶土橙） */
const HEADER_ACCENT = "#d97757";

/** 左侧小图标：纯 ASCII，避免终端字体缺字（每行 id 唯一，供 React key） */
const HEADER_MASCOT_LINES = [
  { id: "mascot-top", text: " +--+ " },
  { id: "mascot-face", text: " |oo| " },
  { id: "mascot-bottom", text: " +--+ " },
  { id: "mascot-feet", text: " ^^^^ " },
] as const;

// 缩短路径显示
function shortenPathForDisplay(cwd: string): string {
  const home = process.env.HOME ?? process.env.USERPROFILE ?? "";
  if (home && (cwd === home || cwd.startsWith(`${home}/`))) {
    return `~${cwd.slice(home.length)}`;
  }
  return cwd;
}


// ReplHeader 组件参数定义
export interface ReplHeaderProps {
  busy: boolean;
  cwd: string;
  maxTurns: number;
  model: string;
  statusText: string;
  version: string;
}

export function ReplHeader({
  model,
  busy,
  statusText,
  version,
  cwd,
  maxTurns,
}: ReplHeaderProps) {
  const pathLine = shortenPathForDisplay(cwd);
  const line2 = `${model} · max ${maxTurns} 轮 · ${busy ? "busy" : "idle"}`;
  const line4Left = busy ? "Thinking…" : "Hello Agent REPL";

  return (
    <Box flexDirection="row" paddingX={1} paddingY={0}>
      {/* 左侧小图标 */}
      <Box flexDirection="column" marginRight={1}>
        {HEADER_MASCOT_LINES.map(({ id, text }) => (
          <Text color={HEADER_ACCENT} key={id}>
            {text}
          </Text>
        ))}
      </Box>
      {/* 右侧 信息展示 */}
      <Box flexDirection="column">
        <Box flexDirection="row">
          {/* 模型名 */}
          <Text bold color="white">
            Hello Agent
          </Text>
          {/* 版本号 */}
          <Text dimColor>{` v${version}`}</Text>
        </Box>
        {/* 模型 */}
        <Text dimColor>{line2}</Text>
        {/* 会话标签 */}
        <Text dimColor>{pathLine}</Text>
        {/* 忙闲状态 */}
        <Box flexDirection="row" flexWrap="wrap">
          {/* 忙闲状态提示 */}
          <Text color={HEADER_ACCENT}>{line4Left}</Text>
          <Text dimColor>{` · ${statusText} · /help /clear /exit`}</Text>
        </Box>
      </Box>
    </Box>
  );
}
```

### 3. 定义 `ReplFooter` 组件

```tsx
// src/ui/repl-layout.tsx

// ReplFooter 组件参数定义
export interface ReplFooterProps {
  lastError?: string;
  showFooter: boolean;
  statusText: string;
}

export function ReplFooter({
  showFooter,
  statusText,
  lastError,
}: ReplFooterProps) {
  if (!showFooter) {
    return null;
  }
  return (
    <Box paddingX={1}>
      <Text color={lastError ? "red" : "green"}>Status: {statusText}</Text>
      {lastError ? <Text color="red">{` · Error: ${lastError}`}</Text> : null}
    </Box>
  );
}
```

### 4. 定义 `ReplMessages` 组件

`ReplMessages` 组件的职责是根据 `rows` 数组渲染消息列表， 我们为了将模型输出和工具执行进行区分， 所以需要在已经定义的 `ChatRow` 类型基础上扩展出 `status` 行：

为了不影响  `Role` 类型的定义， 我们使用联合类型来定义 `ChatRow` 类型：
这样 `ChatRow` 既可以表示用户消息， 也可以表示工具执行状态。

```typescript
// src/types/chat-row.ts
import type { Role } from "./message";

export type ChatRow =
  | {
      id: string;
      role: Role;
      content: string;
      streaming?: boolean;
    }
  | {
      id: string;
      role: "status";
      kind: "tool";
      content: string;
    };
```

然后就是定义 `ReplMessages` 组件：

```tsx
// src/ui/repl-layout.tsx
import { Box, Text } from "ink";
import type { ChatRow } from "../types/chat-row";

export interface ReplMessagesProps {
  rows: ChatRow[];
}

export function ReplMessages({ rows }: ReplMessagesProps) {
  return (
    <Box flexDirection="column" paddingX={1}>
      {rows.length > 0 ? (
        rows.map((row) => {
          // 工具调用状态
          if (row.role === "status") {
            return (
              <Text color="yellow" key={row.id}>
                · {row.content}
              </Text>
            );
          }
          // 用户或助手消息
          return (
            <Text dimColor={row.role === "user"} key={row.id}>
              {row.role === "user" ? "> " : "◆ "}
              {row.content}
              {"streaming" in row && row.streaming ? "▋" : ""}
            </Text>
          );
        })
      ) : (
        <Text>Welcome to hello-agent-cli</Text>
      )}
    </Box>
  );
}
```

### 5. 定义 `ReplComposer` 组件

`ReplComposer` 组件的职责是根据 `input` 和 `busy` 状态渲染输入框和提示文本。

为了展现输入框的焦点状态， 我们还定义了输入框鼠标闪烁效果， 当输入框有焦点时， 鼠标会闪烁。


```tsx
// src/ui/repl-layout.tsx
export interface ReplComposerProps {
  busy: boolean;
  input: string;
}

export function ReplComposer({ input, busy }: ReplComposerProps) {
  const [cursorOn, setCursorOn] = useState(true);

  // 根据 busy 状态控制光标闪烁
  useEffect(() => {
    if (busy) {
      setCursorOn(false);
      return;
    }
    setCursorOn(true);
    const id = setInterval(() => {
      setCursorOn((v) => !v);
    }, CURSOR_BLINK_MS);
    return () => clearInterval(id);
  }, [busy]);

  return (
    <Box borderStyle="single" flexDirection="column" paddingX={1}>
      <Box flexDirection="row">
        <Text>{`> ${input}`}</Text>
        {busy ? null : (
          <Text color="cyan" inverse={cursorOn}>
            {" "}
          </Text>
        )}
      </Box>
      <Text dimColor>
        {busy ? "Thinking..." : "Hints: /help /clear /exit · Ctrl+C 退出"}
      </Text>
    </Box>
  );
}
```


下面我们改造 `REPLApp` 组件， 将 4 个展示组件组合起来。

### 6. 改造 `REPLApp` 组件

对于已经实现的 `REPLApp` 组件的逻辑层， 我们不做改动， 只改动 UI 层， 我们需要将 4 个展示组件组合起来。

下面代码只展示改动部分：

增加 4 个展示组件的导入：
```tsx
// src/ui/repl-app.tsx

// 。。。省略未改动代码。。。
import {
  ReplHeader,
  ReplMessages,
  ReplComposer,
  ReplFooter,
} from "./repl-layout";
// 。。。省略未改动代码。。。


export function REPLApp({
  model,
  maxTurns,
}: {
  model: string;
  maxTurns: number;
}) {
  // 。。。省略未改动代码。。。

  return (
    <Box flexDirection="column">
      <ReplHeader model={model} busy={busy} statusText={ui.statusText} />
      <ReplMessages rows={rows} />
      <ReplComposer input={input} busy={busy} />
      <ReplFooter
        showFooter={ui.showFooter}
        statusText={ui.statusText}
        lastError={ui.lastError}
      />
    </Box>
  );
}

```

组件中我们使用到了  `ui` 状态变量， 下面是 `ui` 状态变量的类型定义和初始化：

新增 UI 状态类型定义：

```typescript
// src/ui/repl-app.tsx

// UI 状态定义
interface ReplUIState {
  focus: "composer" | "messages";
  // 最近错误， 只有当状态为 'error' 时才有值
  lastError?: string;
  showFooter: boolean;
  // 状态文本， 用于显示状态信息
  // 可选值：ready、thinking、tool-running、error、cleared
  statusText: "ready" | "thinking" | "tool-running" | "error" | "cleared";
}
```

在 `REPLApp` 组件中定义 `ui` 状态变量, 类型为 `ReplUIState`：

```typescript
// src/ui/repl-app.tsx

// REPLApp 内部状态定义
const [ui, setUI] = useState<ReplUIState>({
  focus: "composer",
  showFooter: true,
  statusText: "ready",
});
```

然后我们需要输出和提交问题时， 更新 `ui` 状态变量：

首先是输入 `/clear` 斜杠命令时， 在 `runSlash` 函数中更新 ui 状态：

```tsx
// src/ui/repl-app.tsx

// REPLApp 内部函数
// 运行斜杠命令
const runSlash = (line: string): boolean => {
  // 。。。省略未改动代码。。。
  if (cmd === "clear") {
    setRows([]);
    setHistory([]);
    // 清空消息列表后， 更新 ui 状态为 "cleared"
    setUI((s) => ({ ...s, statusText: "cleared", lastError: undefined }));
    return true;
  }
 // 。。。省略未改动代码。。。
};
```

接着是提交问题时， 在 `submit` 函数中更新 ui 状态：

在调用 `runAgentConversation` 函数（调用模型）前后、 工具调用时， 都要更新 ui 状态：

```tsx
// src/ui/repl-app.tsx

// REPLApp 内部函数
// 提交问题
const submit = async (line: string) => {
  // 。。。省略未改动代码。。。
  
  // 在调用模型前， 更新 ui 状态为 "thinking"
  setUI((s) => ({ ...s, statusText: "thinking", lastError: undefined }));

  try {
    const { messages: after, finalAssistantText } =
      await runAgentConversation(nextMessages, {
        model,
        maxTurns,
        streamFinalAssistant: true,
        onToolRound: ({ toolNames }) => {
          setRows((prev) => [
            ...prev,
            {
              id: uid(),
              role: "status",
              kind: "tool",
              content: `正在调用工具：${toolNames.join(", ") || "(未知)"}`,
            },
          ]);
          // 工具调用时， 更新 ui 状态为 "tool-running"
          setUI((s) => ({ ...s, statusText: "tool-running" }));
        },
        onAssistantDelta: (piece) => {
          // 。。。省略未改动代码。。。
        },
      });

    // 。。。省略未改动代码。。。

    // 最后模型调用完成， 更新 ui 状态为 "ready"
    setUI((s) => ({ ...s, statusText: "ready" }));
  } catch (e) {
    // 。。。省略未改动代码。。。

    // 模型调用失败， 更新 ui 状态为 "error"
    setUI((s) => ({ ...s, statusText: "error", lastError: msg }));
  } finally {
    // 。。。省略未改动代码。。。
  }
  // 。。。省略未改动代码。。。
};

```

这个版本已经满足“正式骨架”目标：

+ 分区清晰；
+ 流式文本与工具状态解耦；
+ 留有后续交互扩展入口。

效果是这样的： 

![](https://neptune-ipc.oss-cn-shenzhen.aliyuncs.com/img/20260505171503797.png)


---

截止到目前为止，关于 `Hello Agent CLI` 系列的基础版就完成了，结合前面几章对 `Agentic Loop`、 流式回复、 工具调用、 上下文构建、 会话状态管理等核心机制的实现， 我们已经拥有一个 MVP 版本的 `Agent CLI` 工具。 

从下章开始我们开始进入 `Agent CLI` 实现的进阶部分， 包含工具框架、 文件操作工具、 `Shell` 执行与代码搜索、 网络与交互工具、 生产力工具、 子代理系统、 `MCP` 协议接入等。

感谢阅读， 如果你对我们这个系列感兴趣， 欢迎关注我的公众号：「闲不住的李先森」， 我们会持续更新更多关于 AI 全栈开发的内容。

![公众号二维码](https://neptune-ipc.oss-cn-shenzhen.aliyuncs.com/img/%E6%89%AB%E7%A0%81_%E6%90%9C%E7%B4%A2%E8%81%94%E5%90%88%E4%BC%A0%E6%92%AD%E6%A0%B7%E5%BC%8F-%E7%99%BD%E8%89%B2%E7%89%88.png)



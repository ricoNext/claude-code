#（06）：链路打通，让 REPL 复用 Loop 与 Context

章节目标：

- 把 REPL 与 `-p` 的执行路径统一到同一个 Agent 执行引擎。
- 抽象 `runAgentTurn` 作为统一入口，解耦执行层与展示层。
- 让 REPL 复用 Agentic Loop 和 Context Builder，不再是单轮聊天。
- 保持 REPL 交互体验，并支持工具调用过程可视化。

关键词：

- REPL
- Agentic Loop
- Context Builder
- runAgentTurn
- event handlers
- unified execution path

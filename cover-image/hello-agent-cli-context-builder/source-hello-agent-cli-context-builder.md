# Hello Agent CLI（05）：Context Builder，上下文构建

本文核心主题：

- 解释为什么 Agent 需要 Context Builder，避免每轮重复探测环境信息。
- 对齐 `claude-js` 的实现思路：`SystemContext` 与 `UserContext` 分层。
- 演示会话级缓存（`memoize`）、Git 快照截断、`CLAUDE.md` 指令链加载。
- 将上下文注入 `system prompt`，并接入 Agentic Loop。

关键关键词：

- Context Builder
- SystemContext / UserContext
- git status snapshot
- CLAUDE.md memory chain
- buildSystemPrompt
- memoize cache

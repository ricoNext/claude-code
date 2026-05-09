# 源：Hello Agent CLI 第 7 章

正文见：`tours/07-stream-unified-repl.md`

## 标题（与正文 H1 一致）

Hello Agent CLI（07）：统一执行链路的流式回复

## 核心意象

- 工具轮非流式阻塞；最后一轮 assistant 文本用 `stream: true` 的 delta。
- REPL（Ink）与 `-p` 共用 `runAgentConversation` 与 Context。

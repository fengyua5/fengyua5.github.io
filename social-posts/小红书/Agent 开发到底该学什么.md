Agent 开发到底该学什么？我整理了一条不绕路的学习路线 🚀

我一开始学 Agent 最大的问题不是难，是零散：今天刷 RAG、明天看多 Agent，回头看全是碎片。后来把这十件事按顺序排了一遍，才算是真正入门 ✨

1️⃣ 先补语言

Python 或 TypeScript 会一门就够。异步、类型、环境管理、调 HTTP 接口、看懂 JSON，这些是 Agent 代码的地基。

2️⃣ LLM 基础认知

先搞清楚模型能做什么、为什么会错：token、上下文窗口、训练阶段、解码参数、幻觉、成本和延迟、怎么选模型。⚠️ 别把模型的锅当成工程的锅。

3️⃣ 提示词工程

本质是上下文工程：把正确的信息、用正确的形式、塞进有限的窗口。指令设计、示例、结构化输出、上下文分层与压缩、prompt 缓存。

4️⃣ 工具调用

让模型从「说」变成「做」：function calling 原理、工具 schema 怎么设计、并行调用、错误怎么回传、MCP、沙箱与权限控制。

5️⃣ RAG 与记忆

把模型不知道的东西给它：切分、embedding、向量 + 关键词混合检索、重排、query 改写，还有短期记忆和长期记忆的写入与遗忘。

6️⃣ Agent 核心机制

整条路的分水岭：谁来控制循环，循环什么时候停。ReAct、Plan-and-Execute、Reflection、状态机、终止条件、错误恢复、human-in-the-loop。建议手写一遍 loop，别一上来就上框架 👉

7️⃣ 多 Agent 与编排

先确认真的需要：Supervisor / Handoff / Swarm 等拓扑、上下文隔离、共享状态、最终决策权归谁。大多数场景单 Agent 就够。

8️⃣ 工程栈与框架

不要为了框架学框架：Agent SDK、LangGraph 这类编排工具、MCP 与工具网关、沙箱、存储与会话状态。

9️⃣ 评估与可观测性

能不能上生产就看这块：评测集怎么建、LLM-as-judge、分阶段评估、trace、成功率 / 延迟 / 单任务成本、回归 CI。

🔟 实战落地

流式聊天 → 工具调用 Agent → RAG 问答 → 手写 Agent Loop → 补评测与 trace → 接 MCP 与沙箱 → 多 Agent → 生产化改造。

一句话总结：LLM 边界 → 上下文 → 工具 → 循环 → 评测 → 风险，按这个顺序走，不会绕路 ✅

原文：https://github.com/fengyua5/fengyua5.github.io

#AI编程 #Agent开发 #LLM #学习路线 #程序员 #RAG #效率工具

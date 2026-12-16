# 面试题库 · LangChain4j 专项（题 + 答案 + 追问）

> **版本基线**：LangChain4j 1.24.1（1.25.0-beta 线在测）；**Java 17+**；模块分 stable / `-beta`；用 `langchain4j-bom` 对齐版本。核实日期 2026-12-16，详见 `11-AI框架选型对比与版本核实.md`。
> **资料**：官方 Introduction、Stability and Versioning、Spring Boot Integration、Features 列表。
> **配套项目**：P2（商品知识库 RAG）、P3（Agent 工具/审批）。

---

## 一、定位、版本与结构

**Q1. LangChain4j 是什么？和 Python LangChain 是什么关系？**
- 答案要点：开源 Java 库，用于构建 LLM 应用与 Agent；提供"多模型一个 API"和常见模式积木（Prompt 模板、Chat Memory、工具、结构化输出、RAG、Guardrails、Agents）。**它不是 Python LangChain 的 Java 移植**：官方明确"not a port of LangChain"，按 Java 习惯从零设计，API/内部实现/发布节奏独立——因此"LangChain 官方 Java 版"的说法是**错的**。
- 追问：为什么名字像 LangChain？（受启发命名，但不是官方移植）

**Q2. 版本与 Java 要求？**
- 答案要点：**Java 17 or newer**；模块分 stable（纯版本号）与 beta（`-beta` 后缀，API 可变）；用 `langchain4j-bom` 同步全部模块；每约 3 周一个 minor，breaking changes 写在 release notes 里。
- 追问：老 JDK 8 项目能用吗？（当前主线不行；老版本已不在支持范围，别拿旧版本当"兼容"依据）

**Q3. 库的结构与两层抽象？**
- 答案要点：`langchain4j-core`（核心抽象：ChatModel、EmbeddingStore 等）；`langchain4j`（AI Services、文档加载、记忆等高级能力）；`langchain4j-{integration}` 各模型/向量库集成；`langchain4j-bom` 管版本。两层抽象：**low-level**（直接操作 ChatModel/EmbeddingStore 等，控制强但胶水多）与 **high-level**（AI Services、Agents 声明式）。
- 追问：什么时候用 low-level？（要精细控制链路/自定义 RAG 步骤时）

**Q4. AI Services 是什么？**
- 答案要点：声明式高阶 API——写一个 Java 接口，用 `@SystemMessage`/`@UserMessage`/`@V` 等注解，框架生成实现；可自动注入 ChatModel、StreamingChatModel、ChatMemory、ChatMemoryProvider、ContentRetriever、RetrievalAugmentor、ToolProvider 和带 `@Tool` 的方法。Spring Boot 里用 `@AiService` 声明，启动时扫描生成 Bean。
- 追问：多个同类型 Bean 会怎样？（默认装配会启动失败，要用 EXPLICIT wiring 指定 bean）

**Q5. Spring Boot 怎么集成？**
- 答案要点：官方有 Spring Boot starters。命名：**Boot 3 → `langchain4j-{integration}-spring-boot-starter`**；**Boot 4 → `langchain4j-{integration}-spring-boot4-starter`**；AI Services 用 `langchain4j-spring-boot-starter`（Boot 3）/ `langchain4j-spring-boot4-starter`（Boot 4）。支持 `@AiService`、自动装配、显式 wiring（也可用占位符配置 bean 名）。流式返回 `Flux<String>` 需要 `langchain4j-reactor`。
- 追问：`Dependency Injection` 如何复用 Spring 安全/事务？（starter 在 Spring 体系里，ChatModel 等是 Bean；业务方法用 @Tool 可继续走容器）

---

## 二、核心能力

**Q6. Chat Memory 怎么实现？多租户怎么隔离？**
- 答案要点：支持消息窗口和 Token 窗口，存内存或持久化（官方列有 15+ chat memory stores）；AI Services 自动注入 ChatMemory；多租户按"每用户/每会话一个 memory"隔离（ChatMemoryProvider + 会话 ID）。
- 追问：只保留最近 N 条会丢什么？（早期关键约束/计划需要单独保存）

**Q7. 结构化输出怎么做？**
- 答案要点：让模型回答映射为 Java 对象（POJO/record）；框架有结构化输出支持与转换；不合规时可重试/校验，但重试会放大大模型调用成本，要限次数并做降级。
- 追问：模型返回非法 JSON 怎么兜底？（schema 校验 + 重试 + 失败降级）

**Q8. 工具调用（Function Calling）怎么工作？**
- 答案要点：用 `@Tool` 标注方法，或提供 `ToolProvider`；框架把工具描述给模型，模型返回调用意图，框架执行并回填结果；可配 `ToolExecutionErrorHandler`/`ToolArgumentsErrorHandler` 处理工具执行/参数错误。
- 追问：参数错误自动重试会不会死循环？（要限次数 + 返回清晰错误信息）

**Q9. Tool Approval 和 Guardrails 是什么？**
- 答案要点：**Tool Approval**：危险工具调用在运行前由人（或模型）审批，用于 HITL；**Guardrails**：输入/输出的防护（校验、改写、拒绝），并有 **Tool Guardrails** 管工具参数与返回内容。
- 追问：Guardrails 能替代安全审计吗？（不能，还要权限、日志、沙箱）

**Q10. MCP 支持情况？**
- 答案要点：可消费 MCP Server 的工具，也可基于 LangChain4j 自己构建 MCP Server（官方有 Building a Java MCP server 教程）。
- 追问：MCP 和 @Tool 的关系？（MCP 是标准化的外部工具接入；@Tool 是进程内工具）

**Q11. RAG 的 ingestion 链路？**
- 答案要点：从多源加载文档（文件系统/URL/GitHub/S3 等，支持 TXT/PDF/DOC/PPT/XLS 等）→ 切分（多种 splitter）→ 后处理 → Embedding → 写入 Embedding Store；每个步骤可定制。
- 追问：切分不好会怎样？（召回率/回答质量直接崩）

**Q12. RAG 的 retrieval 链路？**
- 答案要点：查询变换（扩展/压缩）→ 查询路由 → 从向量库或自定义源检索 → 重排 → RRF（倒数排名融合）/自定义拼接 → 注入 Prompt；每步可替换。
- 追问：混合检索和 RRF 的关系？（多路召回结果按排名融合，再用 rerank 精排）

**Q13. 重排（rerank）支持怎么样？**
- 答案要点：官方集成 5+ scoring/reranking 模型（如各类 rerank/评分模型），RAG 检索链路支持重排与 RRF；这让 LangChain4j 在 RAG 精细调优上比"开箱式"框架更灵活。
- 追问：重排模型和向量检索什么区别？（前者精排 Top-K，后者粗召回）

**Q14. Agents 能力有哪些？**
- 答案要点：官方 Agents 含工作流（sequence/loop/parallel/conditional）、supervisor 监督者模式、更多 agentic 模式、human-in-the-loop、A2A（agent-to-agent）以及可挂起/持久化/恢复的运行（suspend/persist/resume）。
- 追问：和"手写 if-else 工作流"比，什么时候用 Agent？（需要自主决策/工具循环时）

**Q15. Skills 是什么？**
- 答案要点：可复用指令（模型按需加载）；用于沉淀领域流程/规则，按需注入上下文。
- 追问：和 RAG 的区别？（Skill 是程序化指令，RAG 是外部知识检索）

**Q16. 可观测性怎么做？**
- 答案要点：**监听器**覆盖模型调用、工具、RAG、AI Service 事件；**Micrometer 指标**；还有请求/响应日志；可通过 Spring 的 task executor 让异步调用带上 tracing/MDC/安全上下文（`langchain4j.executor.use-spring-task-executor=true`）。
- 追问："企业级监控全部手写"这个说法对吗？（不严谨，官方有监听器+Micrometer）

**Q17. 测试与评估怎么做？**
- 答案要点：官方 Testing 支持 mock 模型与基于模型的检查；Evaluation 支持回答质量评估；上线前应自建黄金集做回归。
- 追问：改一句提示词怎么保证不变差？（回归评测 + 断言）

**Q18. 非阻塞/响应式和超时？**
- 答案要点：支持响应式/非阻塞，`Flux<String>` 需 `langchain4j-reactor`（提供 Mono/Flux 等）；有 `Spring Boot` 集成时可让 offload 走 Spring task executor 以保留 tracing/MDC。**HTTP 超时由 LangChain4j 自己管**：如 `langchain4j.open-ai.chat-model.timeout`，未配置时默认 connect 15s / read 60s，Spring Boot 的 connect/read timeout 不生效。
- 追问：高并发下线程/连接池要注意什么？（异步、连接池、超时、背压）

---

## 三、对比与选型

**Q19. LangChain4j vs Spring AI 怎么选？**
- 答案要点：Spring AI 深度绑定 Spring Boot/Spring 生态，适合已有 Spring 项目；LangChain4j 不绑定框架、适配模型/向量库多、RAG（重排/RRF）与 Agent（工作流/HITL/A2A）组件丰富、灵活适合 POC/定制；Spring AI 有官方 SAA 生态。
- 追问：都要求 JDK 17+，老 JDK8 系统怎么选？（当前两个都不行，改架构或找兼容框架）

**Q20. LangChain4j vs AgentScope Java？**
- 答案要点：LangChain4j 是通用 LLM 应用/Agent 库（RAG/工具/护栏/审批/Agents 模式）；AgentScope 更强在长任务、企业分布式、Workspace/Memory/Session/Sandbox/Subagent/Permission 的 Harness 体系。
- 追问：两者能一起用吗？（可以，各取所长，注意抽象层与依赖体量）

---

## 四、项目落点（面试实例）

**Q21. P2 商品知识库 RAG 用 LangChain4j 怎么落地？**
- 答案要点：文档加载/切分/embedding/向量库（Milvus/pgvector）；查询变换 + 混合检索 + rerank + RRF；引用溯源 + 评测；Java 编排 + Python 重活（OCR/嵌入/重排）；binlog 增量同步。
- 追问：为什么 P2 选 LangChain4j 而不是 Spring AI？（P2 需要重排/RRF 等 RAG 细粒度能力；Java 侧不绑框架，方便与 Python 混合）

**Q22. P3 售后审批 Agent 用 LangChain4j 怎么落地？**
- 答案要点：AI Services + @Tool（查订单/政策/提退款）+ Tool Approval + Guardrails + Chat Memory 会话隔离 + 监听器/指标；审批用人工确认；MCP 接内部系统。
- 追问：长任务/多 Agent 场景还够用吗？（LangChain4j 有 agents/HITL/A2A；超长任务与沙箱更建议 AgentScope）

---

## 五、高频"雷区"自查

1. 说"LangChain4j 是 LangChain 官方 Java 版"——**错**，官方明确不是移植。
2. 说"LangChain4j 能在 JDK 8 跑"——**错**，要求 Java 17+。
3. 说"LangChain4j 没有企业级监控/权限，只能 Demo"——**不准确**：有监听器、Micrometer、Guardrails、Tool Approval 等（具体程度以版本文档为准）。
4. 说"Spring Boot 3 和 Boot 4 的 starter 名字一样"——**错**：Boot 4 用 `-spring-boot4-starter`。
5. 说"Spring Boot 的 connect/read timeout 会控制模型调用"——**错**：由 LangChain4j 自己的超时配置控制。

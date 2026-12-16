# 面试题库 · Spring AI 专项（题 + 答案 + 追问）

> **版本基线**：Spring AI 2.1.0（Spring Boot 4.2.x、Java 17+）；老线 1.1.x（Spring Boot 3.5.x）。核实日期 2026-12-16，详见 `11-AI框架选型对比与版本核实.md`。
> **用法**：每题三部分——题目、参考答案要点、面试官追问。答案要点以官方文档能力口径为准，具体类名/配置以当前版本文档为准。
> **配套项目**：P2（商品知识库 RAG）、P3（售后审批 Agent / HITL）。

---

## 一、定位、版本与接入

**Q1. Spring AI 是什么？核心抽象和能力有哪些？**
- 答案要点：把企业数据/API 与大模型连接起来的 Spring 生态框架。核心：多模型可移植 API（Chat/Embedding/Image/Audio/Moderation，同步+流式）、Structured Output、Vector Store（20+）、Tool Calling、MCP、RAG/ETL、ChatClient、Advisors、Chat Memory、Observability、Evaluation、Spring Boot 自动配置与 Starters。
- 追问：Spring AI 是不是 LangChain 的 Java 移植？（官方说受 LangChain/LlamaIndex 启发，但不是移植）

**Q2. Spring AI 的版本与运行门槛？**
- 答案要点：2.1.x → Java 17+、Spring Boot 4.2.x；2.0.x → Boot 4.0.x/4.1.x；1.1.x → Boot 3.5.x。依赖用 `spring-ai-bom` 统一管理，制品在 Maven Central。
- 追问：Boot 3.5 项目能直接升 Spring AI 2.x 吗？（不能，要连 Boot 一起升，或留在 1.1.x）

**Q3. Spring AI 怎么接入 Spring Boot？**
- 答案要点：引入 `spring-ai-bom` + 对应 model starter（如 `spring-ai-starter-model-*`），配置 API Key/模型参数后自动装配 ChatModel、EmbeddingModel、VectorStore 等，再用 ChatClient 调用。
- 追问：starter 和裸依赖有什么区别（自动配置/属性绑定/可观测集成）？

**Q4. ChatClient 和 ChatModel 的区别？**
- 答案要点：ChatModel 是可移植的底层模型接口（同步/流式、多 provider）；ChatClient 是类似 WebClient/RestClient 的流式 fluent API，封装了 advisor 链、结构化输出、流式、工具与记忆，日常业务用 ChatClient。
- 追问：什么时候直接用 ChatModel（需要模型原生特性、或做更低层控制时）

**Q5. 为什么需要 Advisor？Advisor 链怎么工作？**
- 答案要点：Advisor 把"反复出现的 GenAI 模式"（记忆、RAG 检索增强、日志、请求改写）封装成可插拔组件，在请求发往模型前后做增强/拦截，且跨模型可移植；多个 Advisor 按 order 串成链，2.1 还支持递归 Advisor。
- 追问：常见内置 Advisor 有哪些？（聊天记忆、RAG、日志等；类名如 MessageChatMemoryAdvisor/QuestionAnswerAdvisor/SimpleLoggerAdvisor，以版本文档为准）

---

## 二、对话、记忆与上下文

**Q6. Chat Memory 怎么做？窗口满了怎么办？多租户怎么隔离？**
- 答案要点：ChatMemory 接口 + 窗口实现（消息窗口 / Token 窗口），由记忆 Advisor 自动注入历史消息；窗口满按策略截断/保留最近消息；多租户靠"每用户/每会话一个 memory 实例"（ChatMemoryProvider/会话 ID 路由）隔离，持久化可换实现（2.x Session Memory 提供 JDBC 仓储）。
- 追问：只保留最近 N 条会丢什么？重要计划/约束怎么不丢？

**Q7. Spring AI 2.x 的 Session Memory 是什么？和 Chat Memory 的区别？**
- 答案要点：2.x 新增的会话级记忆能力（官方目录含 Concepts、Event Filtering、Compaction、Recall、System Messages、ChatClient Integration、JDBC Repository、Extension Points）；比只管理对话消息窗口的 Chat Memory 更完整，覆盖压缩、召回、事件过滤、系统消息与持久化仓储（具体语义以官方 Session Memory 文档为准）。
- 追问：多用户共用同一个 Agent，怎么保证记忆不串台？（按 user/session 维度做 key 隔离）

**Q8. 上下文压缩（Compaction）怎么做？哪些信息不能压？**
- 答案要点：官方提供会话上下文压缩能力；工程上要区分"可压缩的流水消息"与"不可丢的关键状态"（任务计划、子任务状态、待办、权限/授权记录、工具落盘引用等）。大工具结果可截断并落盘为文件引用，再按需读回。
- 追问：压缩是靠大模型总结吗？会不会引入额外耗时和费用？（通常会用模型摘要，要设预算/失败兜底）

**Q9. 流式输出（SSE）怎么做？高并发下阻塞线程的问题怎么解？**
- 答案要点：ChatClient 支持流式（Flux/流式回调），前端用 SSE 做打字机效果；大模型响应慢，若每请求占一个 Servlet 工作线程傻等，高并发会把线程池占满 → 用异步/WebFlux、线程池隔离、合理超时与降级；注意不要在事件循环里做阻塞调用。
- 追问：流式接口上用户断开连接，后端如何取消对模型的调用？（取消订阅/中断信号，释放资源）

---

## 三、结构化输出与工具调用

**Q10. 如何保证模型返回合法 POJO？校验失败怎么办？**
- 答案要点：Structured Output 把模型输出映射成 Java 对象；2.1 支持 Schema 校验与自纠错重试、provider-native structured output、自定义 Output Converter。失败时靠"校验失败 → 回传错误让模型自纠错"，要限制重试次数并配置降级。
- 追问：自纠错为什么会放大 Token 成本？怎么防死循环？

**Q11. Tool Calling 怎么工作？@Tool / ToolCallback 与 ToolCallingAdvisor 的区别？**
- 答案要点：声明工具（@Tool 方法或 ToolCallback），模型决定是否调用、产出调用参数，框架执行并把结果回填，模型继续生成最终答案；ChatModel 原生 tool calling 与基于 Advisor 的 ToolCallingAdvisor 是两种接入方式，按模型支持/是否需要拦截控制来选。
- 追问：工具参数模型传错了怎么办？（参数校验、错误信息回传、失败重试与兜底）

**Q12. Tool Search Tool 解决什么问题？**
- 答案要点：工具多到几十个时，全部塞进上下文会烧 Token、干扰模型选择；Tool Search Tool / 动态工具发现按需搜索并只暴露相关工具，降低上下文与误选。官方有 Dynamic Tool Discovery 指南。
- 追问：动态覆盖的工具有没有"权限漏放"风险？（搜索与权限要分开控制）

**Q13. 工具调用的"人工确认"怎么做？**
- 答案要点：2.1 提供 Tool Call Confirmation，模型提出敏感工具调用时先让人确认（允许/拒绝）再执行；可与前端交互结合实现 HITL。与 AgentScope 的 Permission 系统（模式+规则+确认事件）相比，后者粒度更体系化。
- 追问：哪些工具必须审批？（写操作、资金、删数据、对外发请求；按风险/金额/可逆性划界）

**Q14. 工具调用安全要注意什么？**
- 答案要点：参数校验、最小权限、工具白名单、危险操作人工审批/沙箱、工具返回内容防 prompt injection、审计日志；MCP 场景还要防恶意 Server/工具描述投毒。
- 追问：只做白名单够吗？（不够，返回内容和参数都可能被注入）

---

## 四、MCP（模型上下文协议）

**Q15. MCP 是什么？Spring AI 在 MCP 里扮演什么角色？**
- 答案要点：MCP 是"大模型 ↔ 外部工具/数据源"的标准化协议；Spring AI 提供 MCP Client（消费 MCP Server）和 MCP Server（把 Spring 服务暴露给 AI 生态）两方向支持，并有官方 Boot Starters。
- 追问：MCP 和 Function Calling 什么关系？（MCP 标准化工具的发现与调用方式）

**Q16. MCP starter 和传输方式有哪些？**
- 答案要点：Client starter：`spring-ai-starter-mcp-client`，支持 STDIO、Servlet 版 Streamable-HTTP、Stateless Streamable-HTTP、SSE；Server starters 覆盖 STDIO/SSE、Streamable-HTTP、Stateless、以及 MCP 2026-07-28（Modern）规范。MCP Java SDK 2.2.0（与 Spring AI 2.1.x 配套）。
- 追问：STDIO 和 Streamable-HTTP 怎么选？（本地进程 vs 远程 HTTP 服务）

**Q17. MCP 注解怎么用？**
- 答案要点：Spring AI 提供 MCP 客户端/服务端注解（Client Annotations / Server Annotations / Special Parameters），可把普通 Java 方法声明成 MCP 工具/资源。
- 追问：和 @Tool 的区别？（@Tool 用于本地工具调用；MCP 注解用于跨进程/跨生态协议暴露）

**Q18. MCP 的安全风险？**
- 答案要点：官方 MCP Security 仍标注 WIP；风险包括恶意工具描述、提示注入、越权调用、数据外泄、供应链；对策：来源可信、白名单/最小权限、人工审批、沙箱、审计与过滤返回内容。
- 追问：怎么判断一个第三方 MCP Server 能不能接？（看维护方/权限范围/是否最小权限/能否隔离）

---

## 五、RAG

**Q19. 用 Spring AI 搭 RAG 全链路？**
- 答案要点：文档解析/切分/向量化/写向量库（ETL）→ 检索（VectorStore + 相似度/过滤）→ 通过 RAG Advisor 把检索结果注入 Prompt → 生成回答；配合引用溯源与评测。官方有 ETL Pipeline、RAG、Vector Store、Evaluation 文档。
- 追问：引用溯源和"回答不编出处"框架负责吗？（框架提供上下文注入，溯源要自己设计并在 Prompt/输出结构约束）

**Q20. ETL pipeline 三段是什么？切分/向量化怎么做？**
- 答案要点：Reader（读文档）→ Transformer（切分、补充元数据等）→ Writer（写入 VectorStore）；切分可用 TokenTextSplitter 等；向量化用 EmbeddingModel。切分不合理是效果差主因。
- 追问：切片窗口/重叠怎么定？表格/图片怎么处理？（要定向解析，Java 侧常需借助外部服务）

**Q21. 向量库怎么选？元数据过滤怎么做？**
- 答案要点：官方支持 Milvus、PGVector、Elasticsearch、Redis、Chroma、Qdrant、Weaviate、Neo4j 等 20+；可按已有基础设施与规模选（已有 PG → pgvector；规模大 → Milvus；要全文+向量 → ES）；提供可移植 API 与 SQL-like 元数据过滤。
- 追问：向量库和关系库怎么分工？（元数据/业务数据留关系库，向量留向量库）

**Q22. Spring AI 有混合检索/重排吗？没有怎么办？**
- 答案要点：核心提供 VectorStore 检索+过滤与 RAG Advisor，**不内建完整混合检索+重排链路**；可借助向量库的混合能力、Spring AI Alibaba 扩展，或接外部 Rerank 模型/仓库（含 Python 服务）；LangChain4j 在 RAG 链路上（改写/路由/重排/RRF）更全。
- 追问：纯向量不行时为什么加 BM25？RRF 是什么？

**Q23. RAG 效果怎么评估？怎么防幻觉？**
- 答案要点：Model Evaluation + LLM-as-a-judge 指南；自建黄金集测召回率/准确率/引用正确率；Prompt 约束只基于检索内容回答、强制引用、无依据就拒答。框架不负责"效果"，换框架不能解决切分/数据质量问题。
- 追问：改了一句提示词，怎么证明整体没变差？（回归评测集）

---

## 六、生产化与可观测

**Q24. Spring AI 的可观测怎么做？**
- 答案要点：基于 Micrometer 的指标与链路，接入 Spring Boot 观测体系（Prometheus/Grafana、Tracing）；可在 ChatResponse 元数据里取 Token 使用量；智能体侧需额外记录工具调用、会话、决策链。
- 追问：传统 Java 看异常堆栈，Agent "没报错但选错工具"怎么排查？（记录每步输入输出/工具调用/Token）

**Q25. Spring AI 内置了超时、重试、熔断、Token 配额吗？**
- 答案要点：**不内置完整治理**——超时/重试/熔断要结合 Resilience4j/Spring Cloud 或自建；Token 预算、限流、异常降级、幂等、取消工具调用都要业务兜底。框架是封装层。
- 追问：框架到底帮你省了什么、没省什么？（省协议/模型适配/结构化/记忆/RAG 原语；不省生产治理）

**Q26. 高并发/长耗时 AI 场景怎么设计？**
- 答案要点：流式 + 异步、线程池隔离/有界队列、超时与重试（幂等）、限流熔断、Token/成本控制、会话并发锁、可观测与审计；沿用项目 P1 的高并发底座思路（缓存/MQ/限流）。
- 追问：大模型回复 10s+，网关和 Tomcat 线程怎么撑？（异步/SSE/WebFlux + 网关超时匹配）

---

## 七、Spring AI Alibaba

**Q27. Spring AI Alibaba 和 Spring AI 什么关系？版本怎么对齐？**
- 答案要点：SAA 基于 Spring AI 构建，是 Spring AI 在阿里云/通义生态的增强与最佳实践；2.1.x 对齐 Spring AI 2.1.0 + Boot 4.2.0 + MCP SDK 2.2.0 + Nacos Client 3.3.0；1.x 对齐 Spring AI 1.1.2 + Boot 3.5.x。用各自 BOM 管理。
- 追问：只做简单知识库问答，需要上 SAA 吗？（不需要，Spring AI 1.1/2.x 就够）

**Q28. SAA 补齐了哪些能力？**
- 答案要点：Agent Framework（ReactAgent）、Graph Core（工作流编排）、Studio（可视化调试）、DashScope 等 Extensions、Nacos 集成、Admin；生态内有 DeepResearch、DataAgent、JManus 等参考智能体。
- 追问：Graph 编排和 ChatClient 链式调用什么区别？（显式状态图 vs 线性调用）

**Q29. 用 SAA 的锁定风险怎么控制？**
- 答案要点：专属 API（DashScope/Nacos/Graph/Studio）别散落业务代码，用接口/适配层隔离；提示词、MCP、Skill 当"资源"版本化管理；保留切回原生 Spring AI / 其他模型/云的可替换路径。
- 追问：换云/私有化部署时，哪些最难换？（模型服务、向量库、Graph 编排绑定与依赖版本）

---

## 八、项目落点（面试必被问的实例）

**Q30. P2 商品知识库 RAG 用 Spring AI 怎么落地？**
- 答案要点：Java 侧 Spring AI 做 ChatClient/Advisor/ETL 编排与对外接口；Python 侧做 OCR/向量化/重排等重活（HTTP/gRPC）；向量库 Milvus/pgvector；引用溯源 + 黄金集评测；商品变更走 binlog 增量同步。
- 追问：为什么不让全 Spring AI 做 OCR/重排？（Java 生态弱项，见核心文档 Q61）

**Q31. P3 售后审批 Agent 用 Spring AI 怎么落地？**
- 答案要点：ChatClient + @Tool 声明查订单/查政策/提退款；退款类敏感工具用 Tool Call Confirmation 做 HITL；Session Memory 管理会话、按 user/session 隔离；MCP 接入订单/物流服务；Micrometer/SkyWalking 做可观测；超时/降级/Token 预算自建。
- 追问：和 AgentScope Java 比，哪个更适合长任务多 Agent？（AgentScope 的 Harness 更适合）

**Q32. Java + Python 混合架构里 Spring AI 放哪？**
- 答案要点：Spring AI 在 Java 侧做业务编排、鉴权、事务、会话与模型调用；Python 独立服务承担 OCR/向量化/重排/微调推理等重 AI 任务，通过接口通信；两边用 OpenTelemetry/TraceId 串链路。
- 追问：为什么不整套用 Python？（Java 团队存量业务/网关/权限/审计复用，见核心文档 Q13）

---

## 九、高频"雷区"自查

1. 说"Spring AI 只支持 Spring Boot 3"——**已过时**：2.x 主线配 Boot 4.2。
2. 说"LangChain4j 能在 JDK 8 跑"——**错**：官方要求 Java 17+。
3. 说"用了 Spring AI 就有完整多 Agent 编排"——**错**：核心是原语；Graph/ReactAgent 在 Spring AI Alibaba。
4. 说"Spring AI 内置重试熔断限流"——**错**：要结合 Resilience4j/Spring Cloud 或自建。
5. 说"Spring AI 自带混合检索+重排"——**错**：核心只有向量检索/过滤/Advisor，重排要自建或借生态。
6. 说"MCP 接了白名单就安全"——**错**：还有提示注入、工具投毒、越权。

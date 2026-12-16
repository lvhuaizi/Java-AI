# 面试题库 · AgentScope Java 专项（题 + 答案 + 追问）

> **版本基线**：AgentScope Java 2.0.0 GA（2.1.0-beta2 在测）；JDK 17+、Maven 3.9+；`io.agentscope:agentscope-harness`（传递引入 `agentscope-core`）。核实日期 2026-12-16，详见 `11-AI框架选型对比与版本核实.md`。
> **资料**：官方 quickstart、2.0 官方博客《AgentScope 2.0 Production-Ready - Enterprise Harness Explained》、v2 文档目录（Building Blocks / Harness / Reference）。
> **配套项目**：P3（售后审批 Agent，HITL）、P4（直播选品多 Agent + 沙箱）。
> **标记**：⚠️＝官方 2.0 资料未展开、仍需按文档/源码核实，面试别当定论。

---

## 一、定位与版本

**Q1. AgentScope Java 是什么？定位是什么？**
- 答案要点：阿里开源的 Java Agent 框架（GitHub 组织 `agentscope-ai`），面向**企业级、分布式、长任务**的 Agent 场景。2.0 核心 = `ReActAgent` 推理内核 + `Harness` 工程层；同时提供 Python/TypeScript 版（Go 在开发中）。
- 追问：为什么不是"Spring AI 的替代品"？（定位不同：Spring AI 强在 Spring 集成与 RAG/工具；AgentScope 强在长任务/多 Agent/沙箱/审批）

**Q2. ReActAgent 和 HarnessAgent 的区别？**
- 答案要点：ReActAgent 是**无状态推理内核**（reason→tool call→respond 的 ReAct 循环）；HarnessAgent 在其上通过 Middleware/Toolkit 扩展出工程能力：Workspace、长期记忆、Session、Sandbox、Skill、Subagent、Plan Mode、Channel、Permission 等。轻量 Demo 用 ReActAgent，生产长任务用 HarnessAgent。
- 追问：从 ReActAgent 换 HarnessAgent 业务代码真的"无须改动"吗？（💡接口边界：底层仍 ReAct；但流式事件、多租户 Runtime Context、审批中断等需适配——官方 blog 未承诺零改动 ⚠️）

**Q3. 环境与依赖要求？**
- 答案要点：JDK 17+、Maven 3.9+；只做裸 ReActAgent 用 `agentscope-core` 即可，要 Workspace/记忆/子 Agent/沙箱需 `agentscope-harness`；具体模型 provider 是独立模块 `agentscope-extensions-model-*`。
- 追问：和 Spring Boot 版本强绑定吗？（不绑定，纯 Java 库）

**Q4. 2.0 相对 1.0 有哪些必须注意的变化？**
- 答案要点：①引入全框架统一的 **Agent State**（内部数据格式与旧 Session 不同，有兼容层）；②`call()`/`stream()` 入口必须传 **Runtime Context**（用户/Session 多租户隔离）；③**Hook 被 Middleware 取代**（2.0 仍保留 deprecated 兼容）；后续 deprecated 项计划在 2.1 移除；官方有迁移指南。
- 追问：老项目从 1.0 切 2.0 先改什么？（先改 State/Session 与 Runtime Context 的 breaking 部分）

---

## 二、核心原理

**Q5. ReAct 循环怎么工作？**
- 答案要点：模型**推理**（决定下一步）→ **行动**（调用工具）→ **观察**（拿到工具结果）→ 再推理，循环直至给出答案或触发终止。2.0 内核基本沿用 1.0，新增 Permission 做工具调用权限控制。
- 追问：和写死流程 A→B→C 比，什么时候用 ReAct？（工具返回不可预期、需要自主决策时；固定流程可用 Graph/编排）

**Q6. Agent State、Session、Runtime Context 分别是什么？**
- 答案要点：Agent State 是框架统一的运行时状态；Session 是会话维度的状态管理（2.0 改了底层格式）；Runtime Context 在 `call`/`stream` 入口传入，承载用户、会话等**多租户隔离**信息与扩展能力。
- 追问：同一 Agent 被多用户用，怎么不串数据？（在 Workspace 内做 user/session/agent 级逻辑隔离）

**Q7. 为什么 API 是响应式的（Mono/Flux `.block()`）？和 Java 21 虚拟线程怎么选？**
- 答案要点：长耗时调用（模型、工具）用响应式非阻塞，避免平台线程被阻塞；示例用 `.block()` 只是同步等待。虚拟线程让同步写法也能扛并发，但对背压、流式事件、异步编排仍需设计，两种方案可以结合（视框架/团队）。
- 追问：传统 Spring MVC 开发者学 Reactor 的门槛在哪？（调试、线程切换、背压）

**Q8. 流式事件模型怎么工作？**
- 答案要点：`call()` 可返回事件流（流式输出/工具事件/审批事件等），前端用 SSE 渲染"思考过程"；可观测性（OpenTelemetry）与 Studio 用来回放/排查。⚠️ 事件类型清单以 2.x 文档为准。
- 追问：事件回调里能阻塞吗？（不能长期阻塞事件线程）

**Q9. 模型接入与多模型容错？**
- 答案要点：2.0 支持 Qwen、DeepSeek、OpenAI 兼容模型等；provider 独立模块接入；容错/备用模型能力需按版本与业务自建（⚠️ 官方 blog 未展开自动切换细节）。
- 追问：切换模型后 Tool Call 格式差异怎么抹平？（适配层/统一 schema/回归测试）

---

## 三、Harness 工程层

**Q10. Harness 是什么？为什么要在 ReAct 外再包一层？**
- 答案要点：Harness = 在 ReAct 内核上打包"长期运行所需"的工程能力（上下文管理/压缩、编排、Skill、沙箱执行、计划与任务状态、IM 接入、工具权限控制），让同一套 Agent 逻辑能落到企业级分布式服务。
- 追问：不打包会怎样？（每个项目重复造记忆/压缩/沙箱/审批，难上生产）

**Q11. Workspace 是什么？静态资产和运行时数据各指什么？**
- 答案要点：Workspace 是 Agent 演进的核心抽象，是逻辑概念；**静态资产**＝Agent 定义（`AGENTS.md`、Skills、Subagent 声明）；**运行时数据**＝Session 状态、Task 状态、`MEMORY.md` 沉淀的记忆等。
- 追问：Workspace 能不能共享/隔离？（可按 user/session/agent 粒度隔离，也可接共享存储）

**Q12. Abstract File System 怎么支撑分布式与多租户？**
- 答案要点：Workspace 的物理存储走 Abstract File System：本地磁盘、树形（用户隔离）、数据库（MySQL/Redis）/OSS 可让多实例共享同一 Workspace；隔离要求高时可映射到 Sandbox。
- 追问：为什么不能让 Workspace 直接绑本地磁盘？（多实例看不到彼此、无法分布式）

**Q13. 上下文压缩（Compaction）有哪些策略？哪些信息不能压掉？**
- 答案要点：官方内置多策略：工具结果过大时**截断并落盘**（给文件引用路径）、工具输入参数过长时截断、压缩历史消息保留最近等；**不可丢失**：任务计划、异步子 Agent 状态、TODO、工具权限授权记录。
- 追问：压缩靠大模型总结会不会增加费用？怎么兜底？（设预算、保留结构化状态）

**Q14. 长期记忆（Memory）怎么设计？**
- 答案要点：两层：压缩前把有价值信息 Flush 到**每日记录**；后台任务定期扫描蒸馏进全局 `MEMORY.md`（每次请求注入 System Prompt）；配 Memory Search / Memory Get / Session Search 工具供模型查询；相关 Prompt 可定制。
- 追问：MEMORY.md 太大怎么办？（检索式访问 + 定期蒸馏 + 限制注入长度）

**Q15. Session 恢复、跨实例状态存哪？**
- 答案要点：Agent State/Runtime Context 走统一状态管理；Workspace 持久化到共享存储（DB/Redis/OSS）即可跨实例恢复；`AGENTS.md`/`MEMORY.md` 是长期资产，Session 是会话态。⚠️ 具体恢复时机与 API 以 2.x 文档为准。
- 追问：恢复失败怎么兜底？（新建会话 + 告警 + 保留旧状态排查）

---

## 四、多 Agent、Skill 与协议

**Q16. Subagent 编排支持哪些能力？**
- 答案要点：父 Agent 用 Agent Fork / Agent Spawn 创建子 Agent；分同步/异步（异步适合长任务，完成后主动回推父 Agent）；支持**远程子 Agent**；提供 Task List 工具查看子 Agent 及其状态；用户也可直接与子 Agent 对话。
- 追问：为什么不能把所有工具塞给一个大 Agent？（上下文爆炸、目标漂移；拆子 Agent 各司其职）

**Q17. 子 Agent 的事件、上下文、权限怎么处理？**
- 答案要点：上下文是否共享可配置；子 Agent 事件经父 Agent 转发并**带来源标记**（区分父/子）；子 Agent 权限是否继承父 Agent 由框架机制处理。
- 追问：多 Agent 互相发消息死循环怎么办？（轮次/预算上限，⚠️ 需业务侧或确认框架内置能力）

**Q18. Skill 是什么？怎么管理？**
- 答案要点：Skill 是可复用指令/流程（可带脚本与资源）；可接 **Nacos** 集中管理自动加载、按用户细粒度隔离；支持投影到 **Sandbox** 内执行（安全闭环）；官方 2.0 博客提到 Skills 的"四层注册"（⚠️ 具体分层以文档为准）。
- 追问：Skill 学坏了怎么回滚？（版本与审批机制；⚠️ "自学习闸门"官方未展开）

**Q19. Plan Mode 怎么工作？**
- 答案要点：先想清楚→写下来→再执行；内置 PlanEnter/PlanExit 工具；可显式开启，也可由 Agent 自主识别切换；切换涉及权限时会请求用户确认。
- 追问：和 ReAct 的关系？（Plan 是可选模式，底层仍按计划驱动 ReAct 执行）

**Q20. A2A / Agent Teams 与跨语言协作？**
- 答案要点：AgentScope 有 Python/Java/TypeScript 实现（Go 在开发），生态有 Agent Teams、Nacos 做技能/MCP 市场、Higress 做模型/MCP 代理；跨语言协作可按 A2A 协议对接（⚠️ 协议细节与支持度以官方为准）。
- 追问：A2A 和普通微服务调用异同？（服务发现+协议标准化 vs 面向 Agent 的语义交互）

**Q21. MCP 怎么集成？**
- 答案要点：可通过生态接入 MCP Server（Higress/Nacos 管理 MCP 市场）；官方 2.0 资料提到 Nacos 管理 Skill/MCP；⚠️ MCP 具体客户端 API 以文档为准。
- 追问：MCP 返回内容有注入风险怎么办？（过滤 + 权限 + 审批 + 沙箱）

**Q22. Tool 定义与 Permission 怎么配合？**
- 答案要点：工具（类/方法）声明可被模型调用；2.0 新增 Permission 做工具调用权限控制，Permission 规则决定"直接放行 / 询问用户 / 拒绝"；敏感工具应走审批，读操作可默认放行。
- 追问：按什么划分授权边界？（风险、是否写操作、金额、可逆性）

---

## 五、安全与 HITL

**Q23. Permission 系统有什么？**
- 答案要点：PermissionMode（模式）与 PermissionRule（规则）配合；ASK 模式会把确认请求推给前端；返回中可识别"权限询问"状态（`PERMISSION_ASKING`）与 ASKING 的 ToolUseBlocks；全部被拒时返回 `ALL_TOOLS_DENIED`。社区文章称 PermissionMode 有 5 种、PermissionRule 4 个字段（⚠️ 以官方文档为准）。
- 追问：为什么"默认放行"危险？（幻觉误操作/提示注入会直接改数据）

**Q24. HITL（人工审批）挂起/恢复机制？**
- 答案要点：工具执行触发权限询问时暂停（`RequireUserConfirmEvent`），用户确认后以 `UserConfirmResultEvent` 恢复，`replyId` 与先前事件对应；挂起现场靠 Agent State/会话持久化。要设计超时策略。
- 追问：用户一直不点确认怎么办？（超时 → 拒绝/转人工/释放资源）

**Q25. Middleware 是什么？和 Hook 什么关系？**
- 答案要点：Middleware 是 2.0 的拦截扩展机制（替代 1.0 的 Hook，旧 Hook 标记废弃但保留），可在 Agent 执行周期关键节点介入/转换消息与事件（洋葱模型）；SystemPrompt 变换也在其中。
- 追问："四个洋葱钩子"具体是哪四个？（⚠️ 官方 blog 未点名，需查 2.x 文档）

**Q26. Sandbox 解决什么问题？管理哪些方面？**
- 答案要点：把工具/脚本执行放进隔离环境，防越权/破坏宿主机；框架管生命周期、隔离、恢复、分布式；Workspace 隔离要求高时可映射 Sandbox。⚠️ 具体实现（Docker/E2B 等）以 2.x 文档为准。
- 追问：有沙箱，Agent 发外部 HTTP 请求就能安全吗？（不能，沙箱 ≠ 撤销外部副作用）

---

## 六、生产化

**Q27. 可观测性怎么做？**
- 答案要点：框架默认 **OpenTelemetry** 埋点，可接 LangFuse、阿里云 ARMS 等；AgentScope Studio 做可视化/回放排查；传统异常堆栈不足，要记录每步思考、工具调用、Token 消耗。
- 追问：如何排查"没报错但选错工具"？（回放事件流 + 工具调用审计）

**Q28. 死循环/Token 成本有内置控制吗？**
- 答案要点：2.0 官方 blog 未明确提供预算熔断/限流/最大步数等内置能力（⚠️ 需按文档核实）；工程上应在业务层设最大步数、单次任务预算、多 Agent 轮次上限、配额与告警。
- 追问：ReAct 多轮 + 结构化自纠错为什么会放大成本？（多次模型调用）

**Q29. 同 sessionId 并发消息怎么防状态错乱？**
- 答案要点：按 sessionId 串行化/加锁或排队；依赖框架的 Agent State 持久化保证恢复一致性；异步子 Agent 要避免同一会话并发写。⚠️ 框架内置并发控制需核实。
- 追问：为什么用 Redis 分布式锁而不用本地锁？（多实例部署）

**Q30. 怎么和 Spring Boot 集成？**
- 答案要点：`agentscope-harness/core` 是普通 Java 库，可做成 Spring Bean；把模型、工具（依赖 Service/Mapper）、Memory、权限等交给容器管理；注意 @Tool 方法的事务/权限与线程上下文。⚠️ 官方若有 Spring Boot 集成文档以文档为准。
- 追问：@Tool 方法里用 @Transactional 会有问题吗？（事务边界/反射调用/异步线程要注意）

**Q31. GraalVM 原生镜像能跑吗？**
- 答案要点：⚠️ 官方 2.0 资料未直接给出 GraalVM 支持结论；此前文章称冷启动到 200ms 级别但需自己配置反射/动态代理；涉及大量反射与动态代理的框架通常需要额外 reachability 配置，建议实测。
- 追问：Serverless 场景值不值得？（看冷启动收益 vs 兼容成本）

**Q32. AgentScope vs Spring AI / SAA / LangChain4j 怎么选？**
- 答案要点：Spring AI＝Spring 生态通用接入（RAG/工具/MCP/会话）；SAA＝Spring AI + Graph/ReactAgent/DashScope/Nacos/Studio；AgentScope＝企业分布式、长任务、多 Agent、沙箱、审批、Workspace；LangChain4j＝不绑框架、RAG 链路最全、轻量灵活。
- 追问：做普通知识库问答要不要用 AgentScope？（太重，Spring AI/LangChain4j 足够）

**Q33. P3 售后审批 Agent 怎么用 AgentScope 落地？**
- 答案要点：HarnessAgent + 工具（查订单/政策/退款）+ Permission（退款走 ASK/HITL）+ Memory（会话/长期）+ Sandbox（脚本类工具）+ OpenTelemetry；审批挂起用 Confirm 事件。
- 追问：和 Spring AI 版实现比，优势在哪？（内置审批/记忆/沙箱更完整，少自建）

**Q34. P4 直播选品多 Agent 怎么落地？**
- 答案要点：主 Agent（Orchestrator）+ 子 Agent（选品/脚本/审核）用 spawn 异步协作；子 Agent 之间事件带回来源标记；Skill 沉淀选品规则；多模态模型抽卖点；A2A/Agent Teams 跨语言接 Python 子 Agent。
- 追问：子 Agent 大量 spawn 烧钱怎么控？（预算/轮次上限 + 任务队列）

---

## 七、高频"雷区"自查

1. 说"AgentScope Java 兼容 JDK 8"——**错**：JDK 17+、Maven 3.9+。
2. 说"ReActAgent 和 HarnessAgent 只是换名字"——**错**：Harness 多了 Workspace/记忆/Session/Sandbox/Skill/Subagent 等工程层。
3. 说"2.0 的 Hook 没了"——**不准确**：被 Middleware 取代，但 2.0 仍保留 deprecated 兼容。
4. 说"Workspace 就是本地目录"——**不准确**：逻辑抽象，物理可接本地/tree/DB/Redis/OSS/Sandbox。
5. 说"有沙箱就万事大吉"——**错**：外部 HTTP 副作用仍要审批与补偿。
6. 说"框架自带了成本熔断/最大步数"——**⚠️ 未证实**：需按文档核实，别当定论。

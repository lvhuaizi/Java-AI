# 面试题库 · Spring Cloud 专项（题 + 答案 + 追问）

> **用法**：每题三部分——题目、参考答案要点、面试官追问。标注 `〔微服务 Qxx〕` 表示对齐工作区 `微服务架构设计研究问题体系-整编版.md` 的对应问题。
> **定位**：补齐 Java 微服务面试里 Spring Cloud 组件"实现级"深挖——之前 09 只给了概念级题目，本文件按组件拆开讲原理、配置、坑。
> **配套项目**：P1 秒杀下单后端（Gateway / Feign / Sentinel / Seata / Nacos 都会用）。

---

## 一、Nacos：注册中心 + 配置中心

**Q1. Nacos 的服务注册与发现流程？客户端怎么感知实例变化？〔微服务 Q29/Q29b〕**
- 答案要点：服务启动时向 Nacos 注册实例（ip:port、元数据）；调用方拉取实例列表并本地缓存；Nacos 用心跳 + 推送（2.x 走 gRPC 长连接）通知变更；调用方订阅后收到变更事件刷新本地缓存。已缓存实例列表在注册中心短暂不可用时仍能调用，但感知不到新实例/宕机。
- 追问：为什么服务发现要"本地缓存 + 订阅推送"，每次调用都去注册中心拉行不行？（延迟 + 注册中心被打爆）

**Q2. Nacos 的 AP 和 CP 模式为什么并存？〔微服务 Q40a〕**
- 答案要点：AP（Distro 协议）保证可用性，适合注册中心（实例随时上下线、短时不一致可接受）；CP（Raft，1.x 是 Raft）保证强一致，适合配置中心。Nacos 2.x 的注册中心默认 AP，可通过配置切 CP。
- 追问：注册中心选 AP 还是 CP？（多数选 AP：宁可暂时看到旧实例，也别整个集群不可用）

**Q3. Nacos 心跳怎么算健康？实例多久被剔除？**
- 答案要点：临时实例默认 5s 心跳、15s 不健康、30s 剔除；持久实例不走客户端心跳，由服务端主动探活（健康检查）。2.x 用 gRPC 长连接做心跳。
- 追问：服务注册后要先预热（延迟注册、启动预热）吗？为什么？（刚启动就全量接流量会把冷启动服务打垮）

**Q4. Nacos 配置中心的动态刷新原理？〔微服务 Q37/Q38b〕**
- 答案要点：客户端长轮询（默认 29.5s 超时挂起请求）+ 内容 MD5 比对，变更时返回；Spring Cloud 的 `@RefreshScope` 会在刷新时销毁并重建对应 Bean，让 `@Value`/`@ConfigurationProperties` 拿到新值。
- 追问：`@RefreshScope` 用在什么 Bean 上合适？什么情况下动态刷新会失效（不在 Spring 管理、没加注解、写死在 static final）？

**Q5. Nacos 集群怎么保证数据同步？注册中心挂了服务还能调吗？**
- 答案要点：AP 集群间实例数据最终同步；解析**写**冲突：注册中心整体不可用只影响"发现新实例"，已拉取到本地的实例列表还能正常调用。
- 追问：多机房/同城双活时 Nacos 怎么部署？

---

## 二、Spring Cloud Gateway

**Q6. Gateway 的核心组成和请求处理流程？〔微服务 Q31〕**
- 答案要点：Route（路由）＝ 断言 Predicate + 过滤器 Filter；请求进来先匹配 Route，再走过滤器链（GlobalFilter + GatewayFilter），最后转发。基于 **Spring WebFlux + Reactor Netty**，全异步非阻塞。
- 追问：为什么 Gateway 不能引 `spring-boot-starter-web`？（会和 WebFlux 冲突，启动报错）

**Q7. 断言（Predicate）和过滤器（Filter）各管什么？**
- 答案要点：断言决定"这个请求走不走这条路由"（Path、Host、Header、Query、Weight、After/Before 时间等）；过滤器在请求前后加工（改头、鉴权、限流、记录耗时、重试）。可组合多个。
- 追问：按权重做灰度（Weight 路由）怎么写？路径重写 `StripPrefix` 什么作用？

**Q8. GlobalFilter、GatewayFilter、局部过滤器有什么区别？自定义鉴权写哪个？**
- 答案要点：GlobalFilter 全局生效（所有路由）；GatewayFilter 绑定某条路由（可用工厂+配置）；实现 `GatewayFilter` + `Ordered` 控制顺序。鉴权一般写 GlobalFilter。
- 追问：过滤器链的 Order 怎么排？如果鉴权过滤器还没跑，限流先跑了会怎样？

**Q9. Gateway 能做哪些通用逻辑？哪些绝不能放网关？〔微服务 Q31〕**
- 答案要点：适合放鉴权、路由、限流、日志、跨域、灰度；不能放业务逻辑、不能做重计算（阻塞事件循环会拖垮整个网关），不能把网关当"业务编排中心"。
- 追问：网关限流和 Sentinel 服务限流的区别？两者都用吗？

**Q10. Gateway 的限流怎么做？〔微服务 Q32g / 高并发 Q99〕**
- 答案要点：内置 `RequestRateLimiter`（基于 Redis + Lua 令牌桶），配 `key-resolver` 决定按 IP/用户/接口限；也可接 Sentinel 网关限流插件做按路由/参数流控。
- 追问：令牌桶和漏桶为什么一个允许突发一个不允许？集群限流为什么必须用 Redis/集中令牌？

**Q11. Gateway 和 Nginx 的分工？〔高并发 Q3a〕**
- 答案要点：Nginx/LVS 放在最前面做接入层负载均衡、TLS 卸载、静态资源、四层/七层转发；Gateway 在后做业务级路由、鉴权、按服务限流。两者不冲突，是分层。
- 追问：为什么不干脆只用 Nginx？（Nginx 不适合跑 Java 业务鉴权与动态路由）

---

## 三、OpenFeign

**Q12. Feign 的原理是什么？〔微服务 Q30/Q30a〕**
- 答案要点：`@FeignClient` 接口在启动时被扫描，用 **JDK 动态代理**生成实现类；调用时经 `Contract` 解析注解、`Encoder/Decoder` 编解码、`Client` 发 HTTP 请求，再用 `LoadBalancer` 选实例（2020 版后 Ribbon 换 LoadBalancer）。
- 追问：Feign 和 RestTemplate 比，谁更省心？什么时候不用 Feign？

**Q13. Feign 的超时怎么配？默认值是多少？〔微服务 Q32b / Q47〕**
- 答案要点：`feign.client.config.<name>.connectTimeout / readTimeout`；老版本还有 `ribbon.ReadTimeout`（可配 per-client）。默认值并不适合生产，连接超时、读取超时要按接口类型分开配，不能一刀切。
- 追问：connectTimeout 和 readTimeout 对应哪两个阶段？为什么"合理超时是所有弹性模式的前提"？

**Q14. Feign 默认不重试，为什么？〔微服务 Q32c〕**
- 答案要点：`Retryer.NEVER_RETRY`——盲目重试在非幂等接口上会造成重复扣款；只有**幂等**接口（查询、幂等写）才可重试。下游已经处理成功但响应超时，重试会重复执行。
- 追问：什么接口绝对不能重试？怎么用"幂等设计"让写接口可重试？

**Q15. Feign 怎么透传 Token / TraceId？**
- 答案要点：实现 `RequestInterceptor`，从 `RequestContextHolder` 取当前请求头塞进 Feign 请求；TraceId 一般由链路追踪组件/MDC 自动透传。注意异步线程会丢 ThreadLocal，要用包装/TransmittableThreadLocal。
- 追问：微服务间鉴权用 Token 透传还是内部签发？哪个安全？

**Q16. Feign 默认用什么 HTTP 客户端？为什么生产要换？〔微服务 Q48〕**
- 答案要点：默认 `Client.Default` 基于 `HttpURLConnection`，没有连接池，高并发下性能差、易耗尽端口。生产换 Apache HttpClient 或 OkHttp，并配连接池（最大连接、每路由最大连接、超时）。
- 追问：连接池和线程池在高并发里各解决什么问题？

**Q17. Feign 日志级别怎么配？配了 FULL 为什么没打印？〔微服务 Q44〕**
- 答案要点：`Logger.Level.FULL` 只是 Feign 侧设定，**底层日志框架默认 INFO**，需把对应 client 接口的 logger 调到 DEBUG 才会输出；生产别开 FULL，会把 Authorization、Cookie 等敏感头打进日志。
- 追问：高并发下 FULL 日志有什么代价？怎么脱敏？

**Q18. Feign 怎么做熔断降级？**
- 答案要点：`@FeignClient(fallback = ...)` 或 `fallbackFactory`（能拿到异常原因），配合 Sentinel 或 Resilience4j 开关；注意 fallback 类要注册成 Bean，且别把降级逻辑写死在业务 try-catch 里导致复用困难。
- 追问：fallback 和 try-catch 各适合放什么逻辑？查黑名单失败必须阻断，该降级吗？

**Q19. Feign 统一响应解析怎么处理？〔微服务 Q45〕**
- 答案要点：自定义 `Decoder` 解析统一响应结构 `{code,msg,data}`；但外部系统返回结构不同（如 IDaaS）会 NPE/解析失败，要分层配置：公共配置与特定客户端隔离，防止 `@Configuration` 被全局扫描误用。
- 追问：`response.body()` 为 null（204）怎么办？`@Configuration` 放错位置为什么会污染全部客户端？

**Q20. Feign 和 Dubbo 的区别？什么时候用哪个？〔微服务 Q30/Q50〕**
- 答案要点：Feign 走 HTTP/JSON，通用、跨语言、调试方便；Dubbo 走 Netty NIO + 二进制序列化，性能/延迟更优，但需要更强治理。Spring Cloud 全家桶生态全，Dubbo 要自己补网关/配置中心。
- 追问：混合架构（对内 Dubbo、对外 Feign）什么规模才值得？

---

## 四、Sentinel

**Q21. Sentinel 是什么？它和 Hystrix 有什么区别？〔微服务 Q32 / 高并发 Q16a〕**
- 答案要点：Sentinel 是流量控制、熔断降级、热点参数限流、系统自适应保护的组件；Hystrix 已停更，Sentinel 功能更全（热点参数、自适应、规则可控）、控制台实时监控。Resilience4j 更轻量、函数式、不强制控制台。
- 追问：如果只做基础熔断，Sentinel 和 Resilience4j 怎么选？

**Q22. Sentinel 的滑动窗口是怎么实现的？**
- 答案要点：核心是 `LeapArray`（环形数组），把时间切成多个窗口格（默认 Resource 有 1s 内 2 个窗口、熔断降级有 10s 内 6 个窗口），每格统计 QPS/异常数，用 CAS 更新，靠"当前时间桶 + 复用"避免锁竞争。
- 追问：为什么不用固定窗口？（临界点双倍流量）滑动窗口怎么避免临界问题？

**Q23. 流控模式有哪几种？流控效果有哪几种？**
- 答案要点：流控模式——直接、关联（A 触发限 B）、链路（只限入口链路）；流控效果——快速失败、Warm Up（冷启动预热）、排队等待（匀速通过）。
- 追问：Warm Up 为什么适合秒杀/刚启动的服务？排队等待和消息队列削峰什么关系？

**Q24. 熔断降级的三态和触发条件？〔微服务 Q32f〕**
- 答案要点：CLOSED → OPEN → HALF_OPEN；触发按慢调用比例、异常比例、异常数（且需最小请求数）。半开状态放少量探测请求，成功则关闭、失败则继续 OPEN。之前例子里的坑：状态切换没清计数、半开直接全放行、并发竞态。
- 追问：没有半开会怎样？半开时并发请求怎么控？

**Q25. 热点参数限流怎么用？**
- 答案要点：按方法参数的值单独限流（如针对热点商品 ID 限制），需 `@SentinelResource` + 热点参数规则，可对参数值做例外配置。
- 追问：和 Redis 分布式限流叠加会怎样？

**Q26. Sentinel 集群限流是什么？**
- 答案要点：单机限流按每台机器的阈值算，总和超了；集群限流引入 Token Server 统一发令牌，有独立模式和嵌入模式；需要额外运维。
- 追问：小规模系统要不要上集群限流？

**Q27. Sentinel 规则怎么持久化？**
- 答案要点：控制台改的规则默认只在内存，重启丢；生产接 Nacos/ Apollo 配置中心，用 `sentinel-datasource-nacos` 拉规则；要实时推送得改控制台或用 Nacos 推。
- 追问：降级开关放配置中心为什么必要？〔高并发 Q16c〕

**Q28. 线程池隔离和信号量隔离的区别？〔微服务 Q32e / 高并发 Q45〕**
- 答案要点：线程池隔离给每个依赖独立线程池，慢调用不占主线程、可快速失败，但线程开销大、上下文切换；信号量隔离是计数器，轻量但拿不到线程级超时、可能被慢调用占住。
- 追问：为什么线程池一定要有界队列？无界队列会怎样（OOM）？

---

## 五、Seata 分布式事务

**Q29. Seata 的三个角色各是什么？〔微服务 Q36〕**
- 答案要点：TC（事务协调者，独立服务，管全局事务状态/提交回滚）、TM（事务管理器，入口发起全局事务，如 `@GlobalTransactional`）、RM（资源管理器，各分支数据库，管理分支事务与 undo 日志）。
- 追问：不做分布式事务、用本地消息表会怎样？两者怎么选？

**Q30. AT 模式的原理？为什么它能"无侵入"？**
- 答案要点：一阶段：执行 SQL 前后取数据镜像存 `undo_log`，提交本地事务、注册分支、申请**全局锁**；二阶段：提交就删 undo_log，回滚就按 undo_log 反向补偿。业务代码用普通 SQL 即可，所以无侵入。
- 追问：AT 模式默认隔离级别？弱一致性下有什么脏读风险？

**Q31. AT 模式怎么防脏写？读隔离怎么保证？**
- 答案要点：写隔离：更新前拿全局锁，冲突则重试，避免两个全局事务改同一行；读隔离：默认读已提交（本地事务已提交），要强读一致用 `SELECT ... FOR UPDATE` 或 `@GlobalLock`。
- 追问：全局锁持有太久会怎样？可以手动降级到只锁本地吗？

**Q32. Seata 的 AT、TCC、Saga、XA 怎么选？**
- 答案要点：AT 无侵入、适合大部分业务；TCC 性能好但要写 Try/Confirm/Cancel、有侵入，需幂等/空回滚/防悬挂；Saga 适合长流程、用补偿但无隔离；XA 强一致但性能差、依赖数据库支持。
- 追问：TCC 的"空回滚、悬挂"是什么？怎么处理？

**Q33. Seata 的性能损耗在哪？能不能用其他方案替代？**
- 答案要点：全局锁竞争、undo_log 写放大、两阶段等待、TC 单点/瓶颈；替代：本地消息表/Outbox、事务消息、最终一致 + 对账。
- 追问：秒杀这种高并发写场景适合 AT 吗？答案倾向不适合。

---

## 六、负载均衡、容错与配置中心

**Q34. Spring Cloud LoadBalancer 和 Ribbon 的关系？策略有哪些？**
- 答案要点：Ribbon 在 2020.0 后被废弃，由 Spring Cloud LoadBalancer 替代；默认 RoundRobin（轮询）、Random（随机），可自定义（权重、同 zone 优先），配合 `ServiceInstanceListSupplier` 和缓存。
- 追问：客户端负载均衡 vs 服务端负载均衡（LVS/Nginx）各解决什么？

**Q35. 网关、Feign、LoadBalancer、Nacos 这几个组件分别管什么，别搞混？**
- 答案要点：Nacos=注册发现+配置；LoadBalancer=调用方自己选实例；Feign=远程调用封装；Gateway=入口路由鉴权限流；Sentinel=服务保护；Seata=分布式事务；SkyWalking=链路追踪。
- 追问：一次请求从 Gateway 到服务端内部调另一个服务，会经过哪些组件、各做什么？

**Q36. Resilience4j 和 Sentinel 的定位区别？**
- 答案要点：Resilience4j 基于函数式，轻量、无控制台依赖，适合 Spring Boot 原生；Sentinel 规则更丰富（热点参数、集群限流、实时控制台），适合流量治理重的场景。两者都支持熔断/限流/重试/舱壁。
- 追问：如果团队明确使用 Spring Cloud 官方栈，倾向选谁？

**Q37. 优雅停机、启动预热、延迟注册解决什么问题？〔微服务 Q52〕**
- 答案要点：优雅停机=停止接收新请求、等待在途请求完成再退出（`server.shutdown=graceful`）；启动预热=刚启动不接全量流量（Warm Up / 慢启动 / 就绪探针）；延迟注册=服务准备就绪后再注册到 Nacos。小集群无感，大集群会踩。
- 追问：K8s 里 readinessProbe 和这些有什么关系？

**Q38. Spring Cloud 的版本配套怎么选？**
- 答案要点：Boot 2.7 对应 Spring Cloud 2021.0（Jubilee）；Boot 3.0/3.1 → 2022.0（Kilburn）；Boot 3.2 → 2023.0（Leyton）；Boot 3.4 → 2024.0（Moorgate）。Boot 3 需 JDK 17+，与 Node/Cloud 版本强绑定，升级不能只升一个。
- 追问：三年前的老项目要升 Spring Boot 处理安全漏洞，怎么评估风险？

**Q39. Spring Cloud 官方、Spring Cloud Alibaba、腾讯 Spring Cloud Tencent 怎么选？〔微服务 Q53/Q54〕**
- 答案要点：官方全家桶组件适配性最好（Gateway、LoadBalancer、Resilience4j、Config）；SCA 提供 Nacos/Sentinel/Seata/RocketMQ，阿里云生态契合；SCT 用北极星一套统管发现/配置/治理。选型要看云厂商、团队熟悉度、锁定性风险。
- 追问：用了 SCA 专属能力，换云迁移成本落哪？

---

## 七、连环问（面试官常串着问）

1. 秒杀请求进来：Nginx → Gateway（限流/鉴权）→ 秒杀服务 → Feign 调库存 → LoadBalancer 选实例 → Nacos 提供地址 → Sentinel 保护 → Seata 保证扣库存+建订单一致 → SkyWalking 串链路——每一步说清楚。
2. 为什么网关要用 Gateway 而不是 Nginx？两者怎么分工？
3. Spring Cloud 全家桶和 Dubbo + 自建治理，怎么对团队说实话？
4. 你项目里哪个组件出过问题、怎么定位？（答题模板：现象 → 排查链路 → 根因 → 修复 → 预防）

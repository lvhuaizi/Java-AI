# 面试题库 · Java SE / Java EE（题 + 答案 + 追问）

> **用法**：每题三部分——题目、参考答案要点、面试官追问。标注【P1】表示与简历项目 P1（秒杀下单后端）强相关，面试大概率被问到。
> **定位**：面向「Python 学员转 Java」的 Java 基础补强，答案以"能讲清机制、能落面试"为准，不追求源码级细节。

---

## 一、Java SE

### 1.1 面向对象与基础

**Q1. 重载（Overload）和重写（Override）的区别？**
- 答案要点：重载是同一类里方法名相同、参数列表不同（编译期多态）；重写是子类覆盖父类同签名方法（运行期多态）。重写要求返回类型协变、访问权限不能更严、不能抛更宽异常。
- 追问：构造方法能重载吗（能）、能重写吗（不能）？

**Q2. `==` 和 `equals` 的区别？为什么要同时重写 `hashCode`？**
- 答案要点：`==` 比引用（基本类型比值）；`equals` 默认也是比引用，String/包装类重写了它来比内容。重写 equals 不重写 hashCode 会导致对象放进 HashSet/HashMap 时违反"equals 相等则 hashCode 必相等"约定，出现"取不出来"的 Bug。
- 追问：两个对象 hashCode 相同但 equals 不同，HashMap 里怎么处理（挂链表/红黑树）？

**Q3. String、StringBuilder、StringBuffer 的区别？**
- 答案要点：String 不可变（底层 final char[]/byte[]），每次拼接产生新对象；StringBuilder 可变、非线程安全、快；StringBuffer 可变、方法加 synchronized、线程安全、慢。
- 追问：`String s = "a" + "b" + "c"` 底层会创建几个对象（编译期常量折叠，直接是 "abc"）？

**Q4. Java 异常体系？checked 和 unchecked 的区别？**
- 答案要点：Throwable 分 Error（不捕获）和 Exception；Exception 分 RuntimeException（unchecked，编译不强制）和其他 checked 异常（编译强制处理）。经典坑：finally 里 return 会吞异常。
- 追问：catch 里吞掉异常不处理有什么危害？

**Q5. final、finally、finalize 分别是什么？**
- 答案要点：final 修饰变量（不可变）、方法（不可重写）、类（不可继承）；finally 是异常处理里必执行的块；finalize 是 GC 前回调（已废弃，别依赖它释放资源，用 try-with-resources）。

### 1.2 集合

**Q6. HashMap 底层原理？JDK 1.7 和 1.8 的区别？【P1】**
- 答案要点：数组 + 链表/红黑树；put 先算 hash→定位桶→冲突挂链表；1.8 链表长度 ≥8 且数组 ≥64 转红黑树；扩容 2 倍并 rehash。1.7 头插法（并发扩容会成环），1.8 尾插法 + 红黑树解决。
- 追问：为什么容量是 2 的幂（取模变位运算）？负载因子 0.75 的权衡？

**Q7. ConcurrentHashMap 怎么保证线程安全？1.7 和 1.8 区别？**
- 答案要点：1.7 分段锁（Segment + ReentrantLock）；1.8 用 CAS + synchronized 锁单个桶头节点，粒度更细、并发更高。
- 追问：它允许 null key/value 吗（都不允许）；为什么？

**Q8. ArrayList 和 LinkedList 的区别？**
- 答案要点：ArrayList 数组、随机访问 O(1)、扩容 1.5 倍；LinkedList 双向链表、插入删除 O(1)（已定位）、不支持随机访问。实际多选 ArrayList（缓存友好）。
- 追问：ArrayList 遍历时删除元素为什么报 ConcurrentModificationException（fail-fast）？怎么正确删（Iterator.remove）？

**Q9. fail-fast 和 fail-safe 的区别？**
- 答案要点：fail-fast 用 modCount 检测并发修改、立即抛异常（ArrayList/HashMap）；fail-safe 在副本上迭代、不抛但弱一致（CopyOnWriteArrayList/ConcurrentHashMap）。

### 1.3 JUC 并发

**Q10. synchronized 和 ReentrantLock 的区别？【P1】**
- 答案要点：synchronized 是 JVM 层面锁、自动加解锁、非公平；ReentrantLock 是 API 层、需手动解锁、可公平/非公平、可中断、可尝试加锁（tryLock）、可绑定多个 Condition。1.6 后 synchronized 做了锁升级（偏向→轻量→重量），性能差距不大。
- 追问：什么是可重入锁？为什么需要可重入（避免死锁）？

**Q11. volatile 的作用？能保证原子性吗？**
- 答案要点：保证可见性（写立刻刷主存）和有序性（禁止重排序，内存屏障）；不保证原子性（i++ 是读-改-写三步）。
- 追问：DCL 单例为什么 instance 要加 volatile（防指令重排导致半初始化对象可见）？

**Q12. ThreadLocal 原理？会内存泄漏吗？【P1 TraceId 透传】**
- 答案要点：每个线程持有 ThreadLocalMap，key 是弱引用 ThreadLocal、value 是强引用；key 被回收后 value 无法访问但线程不结束就泄漏 → 用完必须 remove()。应用：全链路 TraceId 透传。
- 追问：异步线程池里 ThreadLocal 会丢，怎么解决（包装 Runnable、TransmittableThreadLocal）？

**Q13. 线程池 7 个核心参数？拒绝策略有哪些？【P1】**
- 答案要点：核心线程数、最大线程数、空闲存活时间、时间单位、工作队列、线程工厂、拒绝策略。拒绝策略：AbortPolicy（抛异常）、CallerRunsPolicy（调用者执行）、DiscardPolicy（丢弃）、DiscardOldestPolicy（丢最老）。
- 追问：核心线程数一般怎么定（CPU 密集 = 核数，IO 密集 = 核数×2 左右）？为什么工作队列要用有界（无界会 OOM）？

**Q14. AQS 是什么？**
- 答案要点：AbstractQueuedSynchronizer，用 volatile state + CLH 双向队列 + CAS 实现锁/同步器的基础框架；ReentrantLock、CountDownLatch、Semaphore 都基于它。
- 追问：公平锁和非公平锁在 AQS 上怎么体现（公平锁先检查队列，非公平锁先 CAS 抢）？

**Q15. CAS 是什么？ABA 问题怎么解决？**
- 答案要点：Compare And Swap，乐观无锁，CPU 原子指令；ABA = 值从 A→B→A，CAS 误判没变，用版本号（AtomicStampedReference）解决。
- 追问：CAS 自旋失败太多会怎样（CPU 空转）？

**Q16. Java 线程有几种状态？**
- 答案要点：NEW、RUNNABLE、BLOCKED、WAITING、TIMED_WAITING、TERMINATED 六种。RUNNABLE 含就绪和运行。
- 追问：BLOCKED 和 WAITING 区别（BLOCKED 等锁、WAITING 等通知，如 wait/join）？

### 1.4 JVM

**Q17. JVM 运行时数据区？【P1】**
- 答案要点：程序计数器、虚拟机栈、本地方法栈（线程私有）+ 堆、方法区/元空间（线程共享）。堆存对象，栈存局部变量和帧。
- 追问：哪些区会 OOM（堆、栈、元空间分别什么 OOM）？

**Q18. 堆和栈的区别？**
- 答案要点：堆管对象分配、GC 管理、共享；栈管方法调用帧、线程私有、随方法结束出栈。

**Q19. GC 算法？G1 和 ZGC 的区别？【P1】**
- 答案要点：标记-清除（碎片）、标记-整理、复制（年轻代）；分代。G1 按 Region 分区、可设停顿目标；ZGC 用染色指针 + 读屏障、停顿亚毫秒级、适合超大堆低延迟。
- 追问：吞吐优先和低延迟分别选哪个 GC（Parallel GC vs G1/ZGC）？

**Q20. 类加载机制？双亲委派模型？**
- 答案要点：加载→验证→准备→解析→初始化→使用→卸载；双亲委派 = 先向上委派父加载器、父加载不了再自己加载，防核心类被篡改。
- 追问：为什么 Tomcat 要破坏双亲委派（隔离各 Web 应用的类）？

**Q21. OOM 怎么排查？【P1】**
- 答案要点：加 `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=...` 留现场，用 MAT/JProfiler 分析大对象、GC Root 引用链；配合 `-Xlog:gc*` 看 GC 日志。
- 追问：堆没满却 OOM 可能是哪（元空间、堆外内存、线程栈）？

**Q22. 强引用/软引用/弱引用/虚引用的区别？**
- 答案要点：强引用不回收；软引用内存不足才回收（适合缓存）；弱引用下次 GC 就回收（ThreadLocal key）；虚引用仅用于跟踪回收（配合引用队列）。

### 1.5 IO / NIO / 反射 / 泛型

**Q23. BIO、NIO、AIO 的区别？【P1 Netty】**
- 答案要点：BIO 一连接一线程、阻塞；NIO 多路复用（Selector 一个线程管多连接）、非阻塞；AIO 异步回调。Netty 基于 NIO。
- 追问：NIO 三大件（Buffer、Channel、Selector）分别干什么？

**Q24. 反射原理？典型应用？**
- 答案要点：运行期获取 Class 对象，动态获取/调用字段、方法、构造器；应用在 Spring IOC、动态代理、注解解析。代价是性能低、破坏封装。

**Q25. JDK 动态代理和 CGLIB 的区别？**
- 答案要点：JDK 动态代理基于接口（Proxy + InvocationHandler）、只能代理接口；CGLIB 基于字节码生成子类、可代理类、final 类/方法不行。Spring AOP 默认 JDK（有接口时），可切 CGLIB。
- 追问：Spring AOP 失效场景有哪些（自调用、非 Spring 管理对象）？

**Q26. 泛型擦除是什么？**
- 答案要点：编译期泛型被擦除成 Object（无上界时）+ 强转，运行期无泛型信息；桥方法解决继承冲突。
- 追问：`List<String>` 和 `List<Integer>` 运行期是同一个 Class 吗（是）？

---

## 二、Java EE

### 2.1 Servlet / Web 基础

**Q27. Servlet 生命周期？**
- 答案要点：加载→实例化→init()→service()（doGet/doPost）→destroy()。单实例多线程，所以不要用成员变量存请求态数据。
- 追问：Servlet 是线程安全的吗（不是，成员变量有并发问题）？

**Q28. Cookie 和 Session 的区别？**
- 答案要点：Cookie 存客户端（可被改、有大小限制）、Session 存服务端（靠 sessionId 关联）；分布式下 Session 要共享（Redis）。

### 2.2 Spring 核心

**Q29. IOC 和 AOP 分别解决什么问题？**
- 答案要点：IOC（控制反转/DI）把对象创建与依赖交给容器，解耦；AOP（面向切面）把横切关注点（日志、事务、鉴权）抽出来，不改业务代码。
- 追问：AOP 用在哪些场景（事务、限流、日志、幂等注解）？

**Q30. Spring Bean 的生命周期？**
- 答案要点：实例化→属性填充→Aware 回调→BeanPostProcessor 前置→初始化（@PostConstruct/InitializingBean）→后置→使用→销毁（@PreDestroy/DisposableBean）。
- 追问：BeanPostProcessor 用来干嘛（生成代理、扩展）？

**Q31. Spring 循环依赖怎么解决？三级缓存是什么？**
- 答案要点：三级缓存（singletonObjects 成品、earlySingletonObjects 半成品、singletonFactories 工厂）用提前暴露对象引用解决 setter/字段注入的循环依赖；构造器循环依赖无法解决。
- 追问：为什么构造器注入的循环依赖解决不了？

**Q32. Spring 事务传播行为？常见失效场景？【P1】**
- 答案要点：REQUIRED（默认，有则加入无则新建）、REQUIRES_NEW（挂起当前新建）、NESTED 等。失效：自调用（this 调自己不走代理）、方法非 public、异常被吞、抛出 checked 异常未指定 rollbackFor、类没被 Spring 管理。
- 追问：`@Transactional` 加在 private 方法为什么失效？

**Q33. @Autowired 和 @Resource 的区别？**
- 答案要点：@Autowired 是 Spring 的、默认按类型、可配 @Qualifier 按名；@Resource 是 JSR-250、默认按名称、再按类型。

### 2.3 Spring Boot

**Q34. Spring Boot 自动配置原理？**
- 答案要点：@SpringBootApplication 里的 @EnableAutoConfiguration + @Import(AutoConfigurationImportSelector)，读 spring.factories / META-INF/spring/...imports 加载自动配置类，再按 @Conditional 条件装配。
- 追问：怎么自定义一个 starter（配置类 + 自动配置 + 条件注解 + imports 注册）？

**Q35. Starter 是什么？**
- 答案要点：把一组依赖 + 自动配置封装成开箱即用组件，如 spring-boot-starter-web；解决"引依赖还要手配"的问题。

### 2.4 Spring Cloud（入门，实现级深挖见 10-面试题库-SpringCloud.md）

**Q36. 注册中心的作用？Nacos 做了什么？【P1】**
- 答案要点：服务上下线注册、实例健康心跳、调用方动态发现地址；Nacos 还兼任配置中心。没有它服务间只能写死 IP，实例宕机无法自动切换。
- 追问：注册中心挂了服务还能互相调吗（已缓存的还能调，新实例感知不到）？

---

## 三、Java SE/EE 面试"雷区"自查（学员对照）

1. 只会背"HashMap 线程不安全"，讲不清 1.8 红黑树化条件（链表 ≥8 且桶数 ≥64）。
2. 说"volatile 能保证原子性"——错，只保证可见性 + 有序性。
3. 说"Spring 循环依赖用二级缓存解决"——错，是三级缓存。
4. 说"线程池队列用无界队列没关系"——错，极端情况 OOM。
5. 说"@Transactional 加了就一定能回滚"——错，自调用/吞异常/非 public 都会失效。

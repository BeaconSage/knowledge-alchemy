# 搜索同义词映射表

本文档定义自然语言搜索中使用的同义词映射，用于扩展搜索关键词，提高召回率。

---

## Resource（资源约束）同义词

### 内存相关
```
内存 → 显存, HBM, VRAM, memory, RAM, 内存带宽
显存 → HBM, VRAM, GPU memory, 显存带宽
HBM → High Bandwidth Memory, 显存, VRAM
带宽 → bandwidth, throughput, 吞吐量, 传输速率
```

### 计算资源
```
CPU → 处理器, processor, 中央处理器, 算力
GPU → 显卡, graphics card, 图形处理器, 算力
TPU → Tensor Processing Unit, 张量处理器
算力 → compute, computing power, 计算能力
```

### 存储相关
```
磁盘 → disk, storage, 存储, 硬盘
SSD → Solid State Drive, 固态硬盘
HDD → Hard Disk Drive, 机械硬盘
缓存 → cache, 高速缓存, buffer
```

### 网络相关
```
网络 → network, 网络带宽, 网络延迟
延迟 → latency, lag, 时延, RTT
吞吐量 → throughput, bandwidth, 带宽
丢包 → packet loss, 数据包丢失
```

### 时间与空间
```
时间复杂度 → time complexity, 时间开销, 运行时间
空间复杂度 → space complexity, 空间开销, 内存占用
延迟 → latency, delay, 时延
响应时间 → response time, 响应延迟
```

### 能耗相关
```
能耗 → power consumption, 功耗, energy
功耗 → power, 能耗, 电力消耗
散热 → cooling, thermal, 热管理
```

---

## Problem（问题）同义词

### 性能问题
```
瓶颈 → bottleneck, 性能瓶颈, 限制, 制约
卡顿 → jank, lag, 掉帧, 不流畅, 延迟
慢 → slow, 性能差, 效率低
抖动 → jitter, 性能抖动, 不稳定
```

### 一致性问题
```
不一致 → inconsistency, 冲突, conflict, 数据不一致
冲突 → conflict, 竞争, race condition
脏读 → dirty read, 读脏数据
幻读 → phantom read
```

### 并发问题
```
死锁 → deadlock, 互相等待
活锁 → livelock
饥饿 → starvation, 资源饥饿
竞态条件 → race condition, 竞争条件
```

### 可靠性问题
```
失效 → failure, 故障, crash
崩溃 → crash, 宕机, down
泄漏 → leak, 内存泄漏, memory leak
溢出 → overflow, 缓冲区溢出
```

### 扩展性问题
```
扩展性差 → poor scalability, 不可扩展
单点故障 → single point of failure, SPOF
负载不均 → load imbalance, 负载不平衡
```

### 用户体验问题
```
响应慢 → slow response, 延迟高
卡顿 → jank, lag, 不流畅
掉帧 → frame drop, 帧率下降
白屏 → blank screen, 空白页面
```

---

## Paradigm（范式）同义词

### 优化理论
```
最优化 → optimization, 优化理论, 最优化理论
优化 → optimize, 性能优化, 效率提升
贪心 → greedy, 贪心算法
动态规划 → dynamic programming, DP
```

### 控制论
```
控制论 → control theory, 反馈控制, feedback
反馈 → feedback, 反馈机制, 闭环控制
PID → PID control, 比例积分微分
自适应 → adaptive, 自适应控制
```

### 信息论
```
信息论 → information theory, 信息理论
熵 → entropy, 信息熵, Shannon entropy
编码 → encoding, 信息编码, 压缩
冗余 → redundancy, 信息冗余
```

### 博弈论
```
博弈论 → game theory, 对策论
纳什均衡 → Nash equilibrium
零和博弈 → zero-sum game
囚徒困境 → prisoner's dilemma
```

### 图论
```
图论 → graph theory
最短路径 → shortest path, Dijkstra, A*
最小生成树 → minimum spanning tree, MST
拓扑排序 → topological sort
```

### 概率论与统计
```
概率论 → probability theory
统计学 → statistics, 统计分析
贝叶斯 → Bayesian, 贝叶斯推断
马尔可夫 → Markov, 马尔可夫链
```

### 热力学
```
热力学 → thermodynamics
熵 → entropy, 热力学熵
能量守恒 → energy conservation
不可逆 → irreversible
```

### 系统论
```
系统论 → systems theory, 系统思维
涌现 → emergence, 涌现性
反馈 → feedback, 反馈循环
自组织 → self-organization
```

### 计算理论
```
计算理论 → theory of computation
图灵机 → Turing machine
可计算性 → computability
复杂度理论 → complexity theory
```

### 调度理论
```
调度 → scheduling, 任务调度
协作式调度 → cooperative scheduling
抢占式调度 → preemptive scheduling
优先级 → priority, 优先级队列
```

---

## Domain（领域）同义词

### AI / 机器学习
```
AI → 人工智能, artificial intelligence, machine learning, ML
机器学习 → ML, machine learning, 深度学习
深度学习 → deep learning, DL, neural network
LLM → Large Language Model, 大语言模型, 语言模型
Transformer → 注意力机制, attention mechanism
训练 → training, 模型训练, 学习
推理 → inference, 推断, 预测
```

### 前端 / Web
```
前端 → frontend, front-end, web, 浏览器
React → React.js, Fiber, hooks
Vue → Vue.js, Vuex, composition API
浏览器 → browser, Chrome, Firefox, Safari
UI → user interface, 用户界面, 界面
UX → user experience, 用户体验
渲染 → rendering, 页面渲染, DOM
```

### 数据库
```
数据库 → database, DB, 存储
SQL → 关系型数据库, relational database
NoSQL → 非关系型数据库, document database
PostgreSQL → Postgres, PG
MySQL → MariaDB
事务 → transaction, ACID
索引 → index, 索引优化
```

### 分布式系统
```
分布式 → distributed, 分布式系统
集群 → cluster, 集群系统
微服务 → microservices, 服务化
一致性 → consistency, 分布式一致性
CAP → CAP theorem, CAP 定理
Raft → 共识算法, consensus
```

### 操作系统
```
操作系统 → OS, operating system, 内核
内核 → kernel, Linux kernel
进程 → process, 进程管理
线程 → thread, 多线程
调度 → scheduling, 进程调度
虚拟内存 → virtual memory, VM
```

### 网络
```
网络 → network, networking, 网络协议
TCP → Transmission Control Protocol
UDP → User Datagram Protocol
HTTP → HTTPS, HTTP/2, HTTP/3
协议 → protocol, 网络协议
路由 → routing, 路由算法
```

### 算法与数据结构
```
算法 → algorithm, 算法设计
数据结构 → data structure, DS
排序 → sorting, 排序算法
搜索 → search, 查找算法
树 → tree, 二叉树, binary tree
图 → graph, 图算法
```

### 安全
```
安全 → security, 信息安全, cybersecurity
加密 → encryption, 加密算法, crypto
认证 → authentication, 身份认证
授权 → authorization, 权限控制
攻击 → attack, 安全攻击, exploit
```

### 软件架构
```
架构 → architecture, 软件架构, system design
设计模式 → design pattern, 模式
微服务 → microservices, 服务化
领域驱动 → DDD, domain-driven design
CQRS → Command Query Responsibility Segregation
事件驱动 → event-driven, EDA
```

---

## 使用说明

### 1. 同义词扩展规则

- 双向扩展：`A → B` 意味着搜索 A 时也搜索 B，反之亦然
- 传递性：若 `A → B` 且 `B → C`，则 `A → C`
- 优先级：精确匹配 > 同义词匹配 > 部分匹配

### 2. 更新同义词表

根据实际使用情况，定期更新同义词表：
- 添加用户常用的术语
- 补充领域特定的同义词
- 删除误匹配的同义词

### 3. 自定义同义词

用户可以在 vault 根目录创建 `custom-synonyms.md`，定义自定义同义词：

```markdown
# 自定义同义词

## Resource
```
我的术语 → 标准术语1, 标准术语2
```

## Problem
```
我的问题描述 → 标准问题描述
```
```

系统会自动加载并合并自定义同义词。

---

## 注意事项

1. **避免过度扩展**：同义词过多会导致召回率高但精确率低
2. **领域特定性**：某些术语在不同领域有不同含义，需要根据 domain 区分
3. **版本控制**：同义词表应纳入版本控制，便于回滚和协作

---

## 未来优化

1. **自动学习**：从用户搜索历史中自动学习同义词
2. **语义嵌入**：使用 word2vec 或 BERT 自动发现语义相似词
3. **多语言支持**：支持中英文混合搜索，自动翻译

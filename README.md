<p align="center">
  <img src="./hitsz.jpg" width="440" alt="哈尔滨工业大学（深圳）">
</p>

<h1 align="center">面向领域的计算机系统设计与开发实践项目库</h1>
<p align="center">全国大学生计算机系统能力大赛　操作系统设计赛　功能挑战赛</p>

## 操作系统设计赛简介

全国大学生计算机系统能力大赛操作系统设计赛设有内核实现和功能挑战两个赛道。内核实现赛关注如何构建一个能运行应用程序的操作系统，功能挑战赛则从具体的应用需求出发，要求参赛队伍设计、实现并验证系统功能。本库收录的是功能挑战赛的获奖作品。

课堂实验通常会给定要实现的机制，赛题却往往从一个现象开始。例如，机器人同时接收多路传感器数据时，控制指令偶尔会延迟。问题出在消息排队、线程调度，还是硬件响应？团队需要沿着指令的传递路径测量各环节的耗时，再通过对照实验检验改动能否降低延迟、减小抖动。

从历年作品中，可以看到操作系统实践如何从底层资源管理延伸到具体应用。

- **软硬件协同设计**　操作系统如何感知硬件状态并分配资源？[MEMCOS](#p15) 结合处理器采样和页表信息识别频繁访问的页面，决定哪些数据值得迁入高速内存。[XiUOS](#p5) 则把操作系统移植到关节控制器上，让传感器采样和电机控制在本地完成。
- **系统软件与 I/O 优化**　沿一次文件访问追踪数据流，可以同时看到性能与可靠性的要求。[eFUSE](#p10) 用内核缓存减少请求在用户态与内核态之间的往返，[Asterinas EXT4](#p1) 则借助日志，让文件系统在意外断电后恢复一致状态。
- **人工智能与具身智能**　[FlexKV-OS](#p4) 在有限内存中协调模型权重与上下文缓存，[ROS 2 DDS](#p3) 研究如何在传感器流量较大时保障控制消息的实时性。反过来，[KFC-agent](#p7) 也尝试用大模型分析内核崩溃记录，辅助开发者定位和修复故障。

## 项目库建设目的

本项目库汇集哈尔滨工业大学（深圳）学生在 2022 至 2026 年全国总决赛中的 26 项获奖作品，梳理各队面对的问题、设计思路与实验结果，希望帮助后续同学从历届团队的经验中找到选题思路，读懂系统实现，并动手复现实验。

准备选题时，可以按[技术方向](#技术方向)比较不同团队对同一问题的解法。研读具体项目时，可以先展开架构图和实验结果，再结合技术报告与原仓库源码，了解设计取舍和测试方法。实验数据均来自参赛队伍，解读时请结合各自的硬件环境与测试负载。

## 历年项目

| 年份 | 一等奖 | 二等奖 | 三等奖 | 作品总数 |
| :--- | ---: | ---: | ---: | ---: |
| **[2026 年](#2026)** | 2 | 2 | 2 | [6 项](2026/) |
| **[2025 年](#2025)** | 3 | 2 | 2 | [7 项](2025/) |
| **[2024 年](#2024)** | 0 | 5 | 0 | [5 项](2024/) |
| **[2023 年](#2023)** | 3 | 1 | 2 | [6 项](2023/) |
| **[2022 年](#2022)** | 1 | 1 | 0 | [2 项](2022/) |
| **合计** | **9** | **11** | **6** | **26** |

## 技术方向

**内核调度与硬件协同**

[XiUOS](#p5)　[UXSched](#p2)　[eOMP](#p12)　[IOMP](#p16)　[MEMCOS](#p15)　[COS](#p20)

**文件系统与存储 I/O**

[Asterinas-EXT4](#p1)　[eFUSE](#p10)　[JFUSE](#p14)　[SUMP](#p23)　[wFSCK](#p22)　[eBPF-NFS](#p21)　[AquaFS](#p19)　[YOUBIFS](#p26)

**性能诊断与系统安全**

[MIAYC](#p8)　[NeuTrace](#p9)　[nfsdig](#p13)　[eNFSanalyzer](#p17)　[MemoryWatchdog](#p18)　[BoesFS](#p24)　[OSdetector](#p25)

**AI 系统与机器人通信**

[FlexKV-OS](#p4)　[ROS2-DDS](#p3)　[xPipeANN](#p6)　[KFC-agent](#p7)　[RustForgeAI](#p11)

## 2026

<a name="p4"></a>

### [FlexKV-OS 端侧推理内存优化](2026/FlexKV-OS/)

**一等奖**<br>
**队伍：** 一起去爬梧桐山<br>
**队员：** 苏安炫、李思甜

端侧推理时，模型权重、历史上下文缓存和预取数据会争用同一块物理内存。FlexKV-OS 为稠密模型和混合专家模型统一分配内存，预测即将激活的专家，保留重新加载风险较高的权重。内存吃紧时，系统根据恢复代价回收 KV Cache，并动态调整预取窗口。

**关键词：** `端侧推理` `混合专家模型` `KV Cache` `内存回收`

[项目详情与资料](2026/FlexKV-OS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)

<details>
<summary>项目图式</summary>

![FlexKV-OS 原项目图示](2026/FlexKV-OS/architecture.png)

</details>

---

<a name="p5"></a>

### [XiUOS 机器人关节控制](2026/XiUOS/)

**一等奖**<br>
**队伍：** 故障机器人<br>
**队员：** 陈浩、王鹏杰、王英基

团队将 XiUOS 移植到 STM32G474 微控制器，让机器人关节在本地完成电机控制。系统同步采集电流和编码器信号，通过磁场定向控制调节电机电流与转速，并适配 Kuavo 人形机器人手臂的 CAN 通信协议，使关节能够接收上位机指令、执行动作并处理异常。

**关键词：** `嵌入式系统` `关节控制` `磁场定向控制` `CAN 总线`

[项目详情与资料](2026/XiUOS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695)

<details>
<summary>项目图式</summary>

![XiUOS 原项目图示](2026/XiUOS/architecture.png)

</details>

---

<a name="p1"></a>

### [Asterinas 原生 EXT4 文件系统](2026/Asterinas-EXT4/)

**二等奖**<br>
**队伍：** 日志写了吗<br>
**队员：** 俞杰、梁丙煜、王毅航

在 Asterinas 中接入原生 EXT4，让应用通过统一的虚拟文件系统接口访问磁盘上的文件和目录。项目重点处理两类一致性问题。一类是多个线程同时读写时如何保持数据与元数据同步，另一类是意外断电后如何通过 JBD2 日志恢复文件系统。团队分别设计了并发读写和崩溃恢复测试。

**关键词：** `EXT4` `虚拟文件系统` `JBD2` `崩溃恢复`

[项目详情与资料](2026/Asterinas-EXT4/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504)

<details>
<summary>项目图式</summary>

![Asterinas-EXT4 原项目图示](2026/Asterinas-EXT4/architecture.png)

</details>

---

<a name="p3"></a>

### [ROS 2 DDS 实时通信](2026/ROS2-DDS/)

**二等奖**<br>
**队伍：** herun<br>
**队员：** 周毅铭、蓝天蔚、李明峰

机器人需要持续接收高频传感器数据，同时及时响应控制指令。团队按消息类型设计不同的服务质量（QoS）策略，调整 Fast DDS 传输配置，并结合实时内核优化通信路径。通过在混合负载下采集时延和抖动数据，比较不同配置对控制消息的影响。

**关键词：** `ROS 2` `Fast DDS` `QoS` `实时通信`

[项目详情与资料](2026/ROS2-DDS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940)

<details>
<summary>项目图式</summary>

![ROS2-DDS 原项目图示](2026/ROS2-DDS/architecture.png)

</details>

---

<a name="p2"></a>

### [UXSched AI 加速器调度](2026/UXSched/)

**三等奖**<br>
**队伍：** 芯想事成<br>
**队员：** 成奕可、曾淼、张予儒

训练和推理进程共用加速器时，长时间运行的计算任务可能阻塞紧急请求。即使任务暂停，它占用的显存也未必及时释放。UXSched 在用户态拦截 CUDA、Ascend 等接口调用，将计算切分成更小的调度单元，结合优先级和截止时间安排执行，并协调暂停与恢复时的显存使用。

**关键词：** `异构计算` `加速器调度` `显存管理`

[项目详情与资料](2026/UXSched/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)

<details>
<summary>项目图式</summary>

![UXSched 原项目图示](2026/UXSched/architecture.png)

</details>

---

<a name="p6"></a>

### [xPipeANN 智能体外存向量检索](2026/xPipeANN/)

**三等奖**<br>
**队伍：** 名字起什么队<br>
**队员：** 温非凡、孙昊、徐枭朋

随着智能体长期记忆增长，向量和索引逐渐超出内存容量。xPipeANN 将大部分数据保留在 SSD 上，在鲲鹏 ARM64 平台适配 PipeANN，通过 io_uring 批量提交读取请求，并用用户态缓存减少重复访问。新增记忆先写入预写日志，支持检索过程中持续更新数据。

**关键词：** `向量检索` `外存索引` `io uring` `智能体记忆`

[项目详情与资料](2026/xPipeANN/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)

<details>
<summary>项目图式</summary>

![xPipeANN 原项目图示](2026/xPipeANN/architecture.png)

</details>

---

## 2025

<a name="p10"></a>

### [eFUSE 用户态文件系统加速](2025/eFUSE/)

**一等奖**<br>
**队伍：** FastPoke<br>
**队员：** 许辰涛、冯可逸、赵胜杰

传统 FUSE 请求需要在内核和用户态文件系统进程之间往返，频繁的小文件访问会放大这部分开销。eFUSE 将文件元数据和内容缓存在内核的 eBPF Map 中，让符合条件的请求走内核快速路径。对于仍需用户态处理的请求，系统结合多核并发调度分配工作。

**关键词：** `FUSE` `eBPF` `内核缓存`

[项目详情与资料](2025/eFUSE/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645)

<details>
<summary>项目图式</summary>

![eFUSE 原项目图示](2025/eFUSE/architecture.png)

</details>

---

<a name="p7"></a>

### [KFC-agent 内核故障修复](2025/KFC-agent/)

**一等奖**<br>
**队伍：** 黑天鹅<br>
**队员：** 覃煜淮、岳亮、周健毅

面对内核崩溃转储，开发者通常需要在调用栈、内核源码和历史修复记录之间反复查证。KFC-agent 在挂载 Linux 源码的容器中运行，让大模型分步追踪故障、查阅代码并提交补丁。智能体保留过往分析经验，为后续相似故障提供参考。

**关键词：** `内核调试` `崩溃转储` `大模型辅助修复`

[项目详情与资料](2025/KFC-agent/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140)

<details>
<summary>项目图式</summary>

![KFC-agent 原项目图示](2025/KFC-agent/architecture.png)

</details>

---

<a name="p8"></a>

### [Memory Is All You Check 内存异常检测](2025/MIAYC/)

**一等奖**<br>
**队伍：** 我重生了这一世我要夺回属于我的OS赛冠军<br>
**队员：** 李紫剑、冯锦坤、郑旭晖

同一类内存错误在开发、测试和线上运行时能获得的线索并不相同。团队在开发阶段用符号执行检查潜在错误，在测试阶段利用静态分析结果减少运行时插桩，部署后再通过 eBPF 采样跟踪内存变化，识别可能持续增长的泄漏。

**关键词：** `内存安全` `符号执行` `静态分析`

[项目详情与资料](2025/MIAYC/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017)

<details>
<summary>项目图式</summary>

![MIAYC 原项目图示](2025/MIAYC/architecture.png)

</details>

---

<a name="p9"></a>

### [NeuTrace AI 性能追踪](2025/NeuTrace/)

**二等奖**<br>
**队伍：** NeuTrace<br>
**队员：** 唐梓涵、贺浩博、陈启航

模型运行时显存持续增长，可能源于内存泄漏，也可能与显存碎片有关。NeuTrace 使用 eBPF 追踪 llama.cpp、vLLM 等框架的运行过程，在不修改框架代码的情况下采集性能数据。项目分别分析显存泄漏、碎片化和神经元异常，并通过可视化展示异常发生的过程。

**关键词：** `eBPF` `推理性能分析` `显存追踪`

[项目详情与资料](2025/NeuTrace/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995967/project2721707-303300)

<details>
<summary>项目图式</summary>

![NeuTrace 原项目图示](2025/NeuTrace/architecture.png)

</details>

---

<a name="p12"></a>

### [eOMP OpenMP 扩展调度](2025/eOMP/)

**二等奖**<br>
**队伍：** 分久必合<br>
**队员：** 吴比乐、林慧燕、马奕斌

并行循环的迭代开销不均时，固定分块容易让一部分线程提前空闲。eOMP 在 LLVM OpenMP 中扩展循环分发策略，改进嵌套并行和任务窃取机制。团队还利用 eBPF 观察线程运行和 CPU 核心状态，分析不同策略对多应用混合负载的影响。

**关键词：** `LLVM` `OpenMP` `循环调度` `嵌套并行`

[项目详情与资料](2025/eOMP/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602)

<details>
<summary>项目图式</summary>

![eOMP 原项目图示](2025/eOMP/architecture.png)

</details>

---

<a name="p11"></a>

### [RustForgeAI C 到 Rust 自动转译](2025/RustForgeAI/)

**三等奖**<br>
**队伍：** RustForgeAI<br>
**队员：** 连牛、彭相儒、段伊樊

将已有 C 系统代码迁移到 Rust 时，开发者既要保留原程序的行为，也要重新考虑指针、资源释放和数据共享的表达方式。RustForgeAI 将大语言模型用于自动转译，由智能体读取 C 源码并生成相应的 Rust 实现，为后续人工审查和功能验证提供起点。

**关键词：** `C语言` `Rust` `代码转译`

[项目详情与资料](2025/RustForgeAI/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995576/project2721707-301638)

<details>
<summary>项目图式</summary>

![RustForgeAI 原项目图示](2025/RustForgeAI/architecture.png)

</details>

---

<a name="p13"></a>

### [nfsdig NFS 观测与调优](2025/nfsdig/)

**三等奖**<br>
**队伍：** 啥啥都队<br>
**队员：** 林义武、朱泽恩、邢瑞龙

一次 NFS 访问变慢，原因可能出在客户端、网络或服务端。nfsdig 通过 eBPF 关联各层的请求事件，重建访问路径并检测异常。调优模块先在离线环境中筛选参数组合，再根据线上负载变化调整配置，让故障定位和参数选择共享同一套观测数据。

**关键词：** `NFS` `eBPF` `请求追踪`

[项目详情与资料](2025/nfsdig/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682)

<details>
<summary>项目图式</summary>

![nfsdig 原项目图示](2025/nfsdig/architecture.png)

</details>

---

## 2024

<a name="p16"></a>

### [IOMP System 用户态线程调度](2024/IOMP/)

**二等奖**<br>
**队伍：** 叉子联合平行线<br>
**队员：** 黄俊杰、羊柯伍、陈希峻

并行任务执行时间差异较大时，最慢的线程往往决定整段程序的完成时间。团队在 LLVM OpenMP 中改进任务分发与工作窃取，让空闲线程分担剩余工作，并通过计算资源调度系统协调线程资源，研究不同并行负载下的弹性扩展方式。

**关键词：** `OpenMP` `工作窃取` `负载均衡`

[项目详情与资料](2024/IOMP/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)

<details>
<summary>项目图式</summary>

![IOMP 原项目图示](2024/IOMP/architecture.png)

</details>

---

<a name="p17"></a>

### [eNFSanalyzer 云原生 NFS 诊断](2024/eNFSanalyzer/)

**二等奖**<br>
**队伍：** code+7<br>
**队员：** 卿正宇、李冠达、林颀聪

在云原生环境中，应用感知到的文件访问延迟往往跨越容器、内核和网络。eNFSanalyzer 使用 eBPF 采集 NFS 请求的性能数据，结合运行环境分析各阶段耗时。开发者可以从异常请求入手，定位故障环节，再比较调整前后的访问表现。

**关键词：** `云原生` `NFS` `eBPF` `延迟分析`

[项目详情与资料](2024/eNFSanalyzer/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)

<details>
<summary>项目图式</summary>

![eNFSanalyzer 原项目图示](2024/eNFSanalyzer/architecture.png)

</details>

---

<a name="p14"></a>

### [JFUSE 场景自适应文件系统](2024/JFUSE/)

**二等奖**<br>
**队伍：** j2y::fans<br>
**队员：** 王柣骁、慎乐阳、林泽矩

不同工作负载对 FUSE 的需求差异很大。目录遍历会频繁查询元数据，大文件读写则更关注数据传输开销。JFUSE 扩展 FUSE 框架接口，使用 eBPF 监测访问行为，并按场景选择元数据缓存、直通 I/O 和请求调度策略。

**关键词：** `FUSE` `元数据` `负载自适应`

[项目详情与资料](2024/JFUSE/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)

<details>
<summary>项目图式</summary>

![JFUSE 原项目图示](2024/JFUSE/architecture.png)

</details>

---

<a name="p15"></a>

### [MEMCOS 多级内存管理](2024/MEMCOS/)

**二等奖**<br>
**队伍：** MEMCOS<br>
**队员：** 张洛源、钟家堯、段子豪

多级内存系统需要决定哪些页面值得放在容量有限的高速内存中。MEMCOS 从 Intel PEBS 硬件采样入手，引入基于页表项的访问检测，按照近期访问情况划分冷热页面。随着工作负载变化，系统调整页面所在的内存层级，在访问延迟和迁移开销之间取舍。

**关键词：** `多级内存` `PEBS` `页面迁移`

[项目详情与资料](2024/MEMCOS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993145/project2210132-239550)

<details>
<summary>项目图式</summary>

![MEMCOS 原项目图示](2024/MEMCOS/architecture.png)

</details>

---

<a name="p18"></a>

### [MemoryWatchdog 堆异常检测](2024/MemoryWatchdog/)

**二等奖**<br>
**队伍：** MemoryWatchdog<br>
**队员：** 李羿廷、孔维志、俞郅吉

堆异常检测需要在发现错误和控制运行开销之间取舍。MemoryWatchdog 在程序运行前做静态检查，运行时减少重复插桩。对于分布式应用，系统先用分桶统计找出具有泄漏特征的组件，再缩小到具体进程，减少逐个进程排查的工作量。

**关键词：** `堆内存` `静态分析` `运行时插桩`

[项目详情与资料](2024/MemoryWatchdog/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)

<details>
<summary>项目图式</summary>

![MemoryWatchdog 原项目图示](2024/MemoryWatchdog/architecture.png)

</details>

---

## 2023

<a name="p20"></a>

### [COS 用户态调度框架](2023/COS/)

**一等奖**<br>
**队伍：** COS<br>
**队员：** 段子豪、黄雯萱、谢岸峰

如果每次调整线程调度策略都要修改内核，策略试验和部署的成本会很高。COS 以 Linux 完全公平调度器（CFS）为基础，把稳定的执行机制留在内核，将可变策略交给用户态。团队通过改变干扰线程数量，比较任务委派的平均时延和最大时延。

**关键词：** `Linux` `CFS` `用户态调度`

[项目详情与资料](2023/COS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)

<details>
<summary>项目图式</summary>

![COS 原项目图示](2023/COS/architecture.jpg)

</details>

---

<a name="p23"></a>

### [SUMP Linux 用户态 I/O 多路径](2023/SUMP/)

**一等奖**<br>
**队伍：** BugMaker<br>
**队员：** 孙铎、赖嘉欣、俞文博

云环境中，计算节点可以通过多条网络路径访问同一块远端磁盘。SUMP 在用户态接管 SPDK 创建的连接，将多条物理路径聚合为应用可见的一条逻辑路径。应用无需修改原有 SPDK 代码，即可利用冗余链路分担请求，并在部分路径故障时继续访问存储。

**关键词：** `SPDK` `多路径 I/O` `远程存储`

[项目详情与资料](2023/SUMP/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111333/project1466467-176092)

<details>
<summary>项目图式</summary>

![SUMP 原项目图示](2023/SUMP/architecture.png)

</details>

---

<a name="p24"></a>

### [BoesFS 文件系统沙盒](2023/BoesFS/)

**一等奖**<br>
**队伍：** BoesFS<br>
**队员：** 杨大荣、林颀聪、孙赫辰

在无服务器计算场景中，不同函数需要访问的文件范围各不相同。BoesFS 利用命名空间隔离进程，在文件访问路径上运行 eBPF 程序，按访问控制列表或角色检查权限。管理者可以通过 eBPF Map 动态替换规则，记录访问行为并拒绝越权请求。

**关键词：** `无服务器计算` `eBPF` `文件访问控制`

[项目详情与资料](2023/BoesFS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)

<details>
<summary>项目图式</summary>

![BoesFS 原项目图示](2023/BoesFS/architecture.png)

</details>

---

<a name="p22"></a>

### [wFSCK F2FS 检查与恢复](2023/wFSCK/)

**二等奖**<br>
**队伍：** 刘航志强<br>
**队员：** 刘航、刘强、孙志航

大容量磁盘上的文件系统检查可能耗时较长，还会与前台应用争用资源。wFSCK 将并行检查机制移植到 fsck.f2fs，根据可用资源调整工作线程数，并复用检查时收集的元数据信息。团队还分析了 F2FS 前台垃圾回收中的无效操作，减少不必要的数据整理。

**关键词：** `F2FS` `一致性检查` `垃圾回收`

[项目详情与资料](2023/wFSCK/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111448/project1466467-176440)

<details>
<summary>项目图式</summary>

![wFSCK 原项目图示](2023/wFSCK/architecture.png)

</details>

---

<a name="p21"></a>

### [基于 eBPF 的网络文件系统](2023/eBPF-NFS/)

**三等奖**<br>
**队伍：** 嘉然今天吃OS<br>
**队员：** 黄振业、肖楚轩、吴若彬

网络文件服务需要在处理读写请求的同时检查访问权限。项目在网络收发路径上部署 eBPF 程序，提取请求参数并执行访问控制规则。常见请求可由快速处理逻辑响应，不符合规则的访问会被拦截并记录，便于追溯异常操作。

**关键词：** `eBPF` `网络文件系统` `访问控制`

[项目详情与资料](2023/eBPF-NFS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111305/project1466467-176007)

<details>
<summary>项目图式</summary>

![eBPF-NFS 原项目图示](2023/eBPF-NFS/architecture.png)

</details>

---

<a name="p19"></a>

### [AquaFS 智能文件系统](2023/AquaFS/)

**三等奖**<br>
**队伍：** RethinkFS<br>
**队员：** 李羿廷、梁鑫嵘

分区命名空间固态硬盘（ZNS SSD）对数据写入顺序有特殊要求。AquaFS 以 ZenFS 为原型，将存储管理功能拆分为独立模块，引入 RAID 分区策略，在数据冗余与额外写入量之间取舍。团队还设计了自动调参模块，探索不同访问负载下的数据布局。

**关键词：** `ZNS SSD` `ZenFS` `RAID`

[项目详情与资料](2023/AquaFS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111358/project1466467-176094)

<details>
<summary>项目图式</summary>

![AquaFS 原项目图示](2023/AquaFS/architecture.png)

</details>

---

## 2022

<a name="p25"></a>

### [OSdetector 进程级异常检测](2022/OSdetector/)

**一等奖**<br>
**队伍：** LMY<br>
**队员：** 满洋、于伯淳、李怡凯

OSdetector 以单个进程为观测对象，通过 eBPF 周期性记录 CPU 使用率、内存占用、网络流量和系统调用。采集模块按配置保存时间序列，分析模块再调用多种异常检测算法并将结果绘成图表，帮助开发者对照不同指标定位异常出现的时段。

**关键词：** `eBPF` `系统调用` `时间序列` `异常检测`

[项目详情与资料](2022/OSdetector/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)

<details>
<summary>项目图式</summary>

![OSdetector 原项目图示](2022/OSdetector/architecture.png)

</details>

---

<a name="p26"></a>

### [YOUBIFS 智能闪存文件系统](2022/YOUBIFS/)

**二等奖**<br>
**队伍：** 编译通过求求了<br>
**队员：** 黄浩、庞力源、董言昕

闪存设备的磨损程度会随使用时间变化，不同数据的可压缩性也有很大差异。YOUBIFS 在 UBIFS 上增加预压缩判断，动态调整压缩等级，并结合数据冷热与设备寿命选择纠错强度。团队通过注入不同数量的位错误，验证自适应纠错机制的恢复能力。

**关键词：** `UBIFS` `数据压缩` `自适应纠错`

[项目详情与资料](2022/YOUBIFS/)<br>
[项目原gitlab仓库](https://gitlab.eduxiji.net/why/project788067-124640)

<details>
<summary>项目图式</summary>

![YOUBIFS 原项目图示](2022/YOUBIFS/architecture.png)

</details>

---

## 资料来源与使用说明

本项目库由个人整理，供学习与交流。项目介绍依据各参赛队伍的原仓库、技术报告和答辩材料撰写。项目实现与实验数据请以团队原始资料为准，赛事信息以大赛组委会发布的内容为准。

引用作品时，请注明项目名称、参赛队伍及原仓库链接。转载、修改或分发相关材料前，请查阅原项目的许可说明，必要时联系权利人取得授权。本仓库的收录不代表对各项目统一授权。

如发现信息有误、链接失效或资料涉及署名及授权问题，欢迎通过 [Issues](https://github.com/Keyi-Feng/HITSZ-OS-Competition/issues) 提交项目名称和相关说明，以便核实、更正或移除。

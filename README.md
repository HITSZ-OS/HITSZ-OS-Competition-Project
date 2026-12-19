<p align="center">
  <img src="./hitsz.jpg" width="440" alt="哈尔滨工业大学（深圳）">
</p>

<h1 align="center">面向领域的计算机系统设计与开发实践项目库</h1>
<p align="center">全国大学生计算机系统能力大赛　操作系统设计赛　功能挑战赛</p>

## 项目库简介

本项目库收录哈尔滨工业大学（深圳）学生在 2022 至 2026 年全国总决赛中的 26 项获奖作品。机器人关节需要及时响应控制指令，端侧大模型需要在有限内存中完成推理。不同应用对时延、容量和可靠性的要求，直接影响操作系统的调度、存储和内存管理设计。

从理解系统机制到解决领域问题，可以沿三个层次阅读这些作品。

1. **内核与硬件协同**　从 [COS](projects/2023/COS/) 的线程调度和 [MEMCOS](projects/2024/MEMCOS/) 的冷热页面迁移入手，理解操作系统如何分配处理器与内存资源。
2. **系统软件与 I/O 优化**　通过 [eFUSE](projects/2025/eFUSE/) 的内核缓存和 [Asterinas EXT4](projects/2026/Asterinas-EXT4/) 的日志恢复，探索如何缩短文件访问路径，同时保障数据一致性。
3. **AI 与具身智能应用**　研究 [FlexKV-OS](projects/2026/FlexKV-OS/) 如何在有限内存中运行大模型、[ROS 2 DDS](projects/2026/ROS2-DDS/) 如何保障机器人控制消息的实时性，以及 [KFC-agent](projects/2025/KFC-agent/) 如何利用大模型辅助内核故障修复。

## 历年项目

[资料目录](projects/) 收录技术报告、答辩稿与演示视频。项目页按核心流程、设计思路和实验结果展开，性能数据均取自参赛队伍的测试。

| 年份 | 一等奖 | 二等奖 | 三等奖 | 作品总数 |
| :--- | ---: | ---: | ---: | ---: |
| **[2026 年](#2026)** | 2 | 2 | 2 | [6 项](projects/2026/) |
| **[2025 年](#2025)** | 3 | 2 | 2 | [7 项](projects/2025/) |
| **[2024 年](#2024)** | 0 | 5 | 0 | [5 项](projects/2024/) |
| **[2023 年](#2023)** | 3 | 1 | 2 | [6 项](projects/2023/) |
| **[2022 年](#2022)** | 1 | 1 | 0 | [2 项](projects/2022/) |
| **合计** | **9** | **11** | **6** | **26** |

## 技术方向

**内核调度与硬件协同**

[XiUOS](projects/2026/XiUOS/)　[UXSched](projects/2026/UXSched/)　[eOMP](projects/2025/eOMP/)　[IOMP](projects/2024/IOMP/)　[MEMCOS](projects/2024/MEMCOS/)　[COS](projects/2023/COS/)

**文件系统与存储 I/O**

[Asterinas-EXT4](projects/2026/Asterinas-EXT4/)　[eFUSE](projects/2025/eFUSE/)　[JFUSE](projects/2024/JFUSE/)　[SUMP](projects/2023/SUMP/)　[wFSCK](projects/2023/wFSCK/)　[eBPF-NFS](projects/2023/eBPF-NFS/)　[AquaFS](projects/2023/AquaFS/)　[YOUBIFS](projects/2022/YOUBIFS/)

**性能诊断与系统安全**

[MIAYC](projects/2025/MIAYC/)　[NeuTrace](projects/2025/NeuTrace/)　[nfsdig](projects/2025/nfsdig/)　[eNFSanalyzer](projects/2024/eNFSanalyzer/)　[MemoryWatchdog](projects/2024/MemoryWatchdog/)　[BoesFS](projects/2023/BoesFS/)　[OSdetector](projects/2022/OSdetector/)

**AI 系统与机器人通信**

[FlexKV-OS](projects/2026/FlexKV-OS/)　[ROS2-DDS](projects/2026/ROS2-DDS/)　[xPipeANN](projects/2026/xPipeANN/)　[KFC-agent](projects/2025/KFC-agent/)　[RustForgeAI](projects/2025/RustForgeAI/)

## 2026

<a name="p4"></a>

### [FlexKV-OS 端侧推理内存优化](projects/2026/FlexKV-OS/)

**一等奖**　　**队伍**　一起去爬梧桐山<br>
**队员**　苏安炫、李思甜

端侧推理时，模型权重、历史上下文缓存和预取数据会争用同一块物理内存。FlexKV-OS 为稠密模型和混合专家模型统一分配内存，预测即将激活的专家，保留重新加载风险较高的权重。内存吃紧时，系统根据恢复代价回收 KV Cache，并动态调整预取窗口。

[项目详情与资料](projects/2026/FlexKV-OS/)　　[GitLab](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)

<a name="p5"></a>

### [XiUOS 机器人关节控制](projects/2026/XiUOS/)

**一等奖**　　**队伍**　故障机器人<br>
**队员**　陈浩、王鹏杰、王英基

团队将 XiUOS 移植到 STM32G474 微控制器，让机器人关节在本地完成电机控制。系统同步采集电流和编码器信号，通过磁场定向控制调节电机电流与转速，并适配 Kuavo 人形机器人手臂的 CAN 通信协议，使关节能够接收上位机指令、执行动作并处理异常。

[项目详情与资料](projects/2026/XiUOS/)　　[GitLab](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695)

<a name="p1"></a>

### [Asterinas 原生 EXT4 文件系统](projects/2026/Asterinas-EXT4/)

**二等奖**　　**队伍**　日志写了吗<br>
**队员**　俞杰、梁丙煜、王毅航

在 Asterinas 中接入原生 EXT4，让应用通过统一的虚拟文件系统接口访问磁盘上的文件和目录。项目重点处理两类一致性问题。一类是多个线程同时读写时如何保持数据与元数据同步，另一类是意外断电后如何通过 JBD2 日志恢复文件系统。团队分别设计了并发读写和崩溃恢复测试。

[项目详情与资料](projects/2026/Asterinas-EXT4/)　　[GitLab](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504)

<a name="p3"></a>

### [ROS 2 DDS 实时通信](projects/2026/ROS2-DDS/)

**二等奖**　　**队伍**　herun<br>
**队员**　周毅铭、蓝天蔚、李明峰

机器人需要持续接收高频传感器数据，同时及时响应控制指令。团队按消息类型设计不同的服务质量（QoS）策略，调整 Fast DDS 传输配置，并结合实时内核优化通信路径。通过在混合负载下采集时延和抖动数据，比较不同配置对控制消息的影响。

[项目详情与资料](projects/2026/ROS2-DDS/)　　[GitLab](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940)

<a name="p2"></a>

### [UXSched AI 加速器调度](projects/2026/UXSched/)

**三等奖**　　**队伍**　芯想事成<br>
**队员**　成奕可、曾淼、张予儒

训练和推理进程共用加速器时，长时间运行的计算任务可能阻塞紧急请求。即使任务暂停，它占用的显存也未必及时释放。UXSched 在用户态拦截 CUDA、Ascend 等接口调用，将计算切分成更小的调度单元，结合优先级和截止时间安排执行，并协调暂停与恢复时的显存使用。

[项目详情与资料](projects/2026/UXSched/)　　[GitLab](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)

<a name="p6"></a>

### [xPipeANN 智能体外存向量检索](projects/2026/xPipeANN/)

**三等奖**　　**队伍**　名字起什么队<br>
**队员**　温非凡、孙昊、徐枭朋

随着智能体长期记忆增长，向量和索引逐渐超出内存容量。xPipeANN 将大部分数据保留在 SSD 上，在鲲鹏 ARM64 平台适配 PipeANN，通过 io_uring 批量提交读取请求，并用用户态缓存减少重复访问。新增记忆先写入预写日志，支持检索过程中持续更新数据。

[项目详情与资料](projects/2026/xPipeANN/)　　[GitLab](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)

## 2025

<a name="p10"></a>

### [eFUSE 用户态文件系统加速](projects/2025/eFUSE/)

**一等奖**　　**队伍**　FastPoke<br>
**队员**　许辰涛、冯可逸、赵胜杰

传统 FUSE 请求需要在内核和用户态文件系统进程之间往返，频繁的小文件访问会放大这部分开销。eFUSE 将文件元数据和内容缓存在内核的 eBPF Map 中，让符合条件的请求走内核快速路径。对于仍需用户态处理的请求，系统结合多核并发调度分配工作。

[项目详情与资料](projects/2025/eFUSE/)　　[GitLab](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645)

<a name="p7"></a>

### [KFC-agent 内核故障修复](projects/2025/KFC-agent/)

**一等奖**　　**队伍**　黑天鹅<br>
**队员**　覃煜淮、岳亮、周健毅

面对内核崩溃转储，开发者通常需要在调用栈、内核源码和历史修复记录之间反复查证。KFC-agent 在挂载 Linux 源码的容器中运行，让大模型分步追踪故障、查阅代码并提交补丁。智能体保留过往分析经验，为后续相似故障提供参考。

[项目详情与资料](projects/2025/KFC-agent/)　　[GitLab](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140)

<a name="p8"></a>

### [Memory Is All You Check 内存异常检测](projects/2025/MIAYC/)

**一等奖**　　**队伍**　我重生了这一世我要夺回属于我的OS赛冠军<br>
**队员**　李紫剑、冯锦坤、郑旭晖

同一类内存错误在开发、测试和线上运行时能获得的线索并不相同。团队在开发阶段用符号执行检查潜在错误，在测试阶段利用静态分析结果减少运行时插桩，部署后再通过 eBPF 采样跟踪内存变化，识别可能持续增长的泄漏。

[项目详情与资料](projects/2025/MIAYC/)　　[GitLab](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017)

<a name="p9"></a>

### [NeuTrace AI 性能追踪](projects/2025/NeuTrace/)

**二等奖**　　**队伍**　NeuTrace<br>
**队员**　唐梓涵、贺浩博、陈启航

模型运行时显存持续增长，可能源于内存泄漏，也可能与显存碎片有关。NeuTrace 使用 eBPF 追踪 llama.cpp、vLLM 等框架的运行过程，在不修改框架代码的情况下采集性能数据。项目分别分析显存泄漏、碎片化和神经元异常，并通过可视化展示异常发生的过程。

[项目详情与资料](projects/2025/NeuTrace/)　　[GitLab](https://gitlab.eduxiji.net/T202518123995967/project2721707-303300)

<a name="p12"></a>

### [eOMP OpenMP 扩展调度](projects/2025/eOMP/)

**二等奖**　　**队伍**　分久必合<br>
**队员**　吴比乐、林慧燕、马奕斌

并行循环的迭代开销不均时，固定分块容易让一部分线程提前空闲。eOMP 在 LLVM OpenMP 中扩展循环分发策略，改进嵌套并行和任务窃取机制。团队还利用 eBPF 观察线程运行和 CPU 核心状态，分析不同策略对多应用混合负载的影响。

[项目详情与资料](projects/2025/eOMP/)　　[GitLab](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602)

<a name="p11"></a>

### [RustForgeAI C 到 Rust 自动转译](projects/2025/RustForgeAI/)

**三等奖**　　**队伍**　RustForgeAI<br>
**队员**　连牛、彭相儒、段伊樊

将已有 C 系统代码迁移到 Rust 时，开发者既要保留原程序的行为，也要重新考虑指针、资源释放和数据共享的表达方式。RustForgeAI 将大语言模型用于自动转译，由智能体读取 C 源码并生成相应的 Rust 实现，为后续人工审查和功能验证提供起点。

[项目详情与资料](projects/2025/RustForgeAI/)　　[GitLab](https://gitlab.eduxiji.net/T202518123995576/project2721707-301638)

<a name="p13"></a>

### [nfsdig NFS 观测与调优](projects/2025/nfsdig/)

**三等奖**　　**队伍**　啥啥都队<br>
**队员**　林义武、朱泽恩、邢瑞龙

一次 NFS 访问变慢，原因可能出在客户端、网络或服务端。nfsdig 通过 eBPF 关联各层的请求事件，重建访问路径并检测异常。调优模块先在离线环境中筛选参数组合，再根据线上负载变化调整配置，让故障定位和参数选择共享同一套观测数据。

[项目详情与资料](projects/2025/nfsdig/)　　[GitLab](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682)

## 2024

<a name="p16"></a>

### [IOMP System 用户态线程调度](projects/2024/IOMP/)

**二等奖**　　**队伍**　叉子联合平行线<br>
**队员**　黄俊杰、羊柯伍、陈希峻

并行任务执行时间差异较大时，最慢的线程往往决定整段程序的完成时间。团队在 LLVM OpenMP 中改进任务分发与工作窃取，让空闲线程分担剩余工作，并通过计算资源调度系统协调线程资源，研究不同并行负载下的弹性扩展方式。

[项目详情与资料](projects/2024/IOMP/)　　[GitLab](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)

<a name="p17"></a>

### [eNFSanalyzer 云原生 NFS 诊断](projects/2024/eNFSanalyzer/)

**二等奖**　　**队伍**　code+7<br>
**队员**　卿正宇、李冠达、林颀聪

在云原生环境中，应用感知到的文件访问延迟往往跨越容器、内核和网络。eNFSanalyzer 使用 eBPF 采集 NFS 请求的性能数据，结合运行环境分析各阶段耗时。开发者可以从异常请求入手，定位故障环节，再比较调整前后的访问表现。

[项目详情与资料](projects/2024/eNFSanalyzer/)　　[GitLab](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)

<a name="p14"></a>

### [JFUSE 场景自适应文件系统](projects/2024/JFUSE/)

**二等奖**　　**队伍**　j2y::fans<br>
**队员**　王柣骁、慎乐阳、林泽矩

不同工作负载对 FUSE 的需求差异很大。目录遍历会频繁查询元数据，大文件读写则更关注数据传输开销。JFUSE 扩展 FUSE 框架接口，使用 eBPF 监测访问行为，并按场景选择元数据缓存、直通 I/O 和请求调度策略。

[项目详情与资料](projects/2024/JFUSE/)　　[GitLab](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)

<a name="p15"></a>

### [MEMCOS 多级内存管理](projects/2024/MEMCOS/)

**二等奖**　　**队伍**　MEMCOS<br>
**队员**　张洛源、钟家堯、段子豪

多级内存系统需要决定哪些页面值得放在容量有限的高速内存中。MEMCOS 从 Intel PEBS 硬件采样入手，引入基于页表项的访问检测，按照近期访问情况划分冷热页面。随着工作负载变化，系统调整页面所在的内存层级，在访问延迟和迁移开销之间取舍。

[项目详情与资料](projects/2024/MEMCOS/)　　[GitLab](https://gitlab.eduxiji.net/T202418123993145/project2210132-239550)

<a name="p18"></a>

### [MemoryWatchdog 堆异常检测](projects/2024/MemoryWatchdog/)

**二等奖**　　**队伍**　MemoryWatchdog<br>
**队员**　李羿廷、孔维志、俞郅吉

堆异常检测需要在发现错误和控制运行开销之间取舍。MemoryWatchdog 在程序运行前做静态检查，运行时减少重复插桩。对于分布式应用，系统先用分桶统计找出具有泄漏特征的组件，再缩小到具体进程，减少逐个进程排查的工作量。

[项目详情与资料](projects/2024/MemoryWatchdog/)　　[GitLab](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)

## 2023

<a name="p20"></a>

### [COS 用户态调度框架](projects/2023/COS/)

**一等奖**　　**队伍**　COS<br>
**队员**　段子豪、黄雯萱、谢岸峰

如果每次调整线程调度策略都要修改内核，策略试验和部署的成本会很高。COS 以 Linux 完全公平调度器（CFS）为基础，把稳定的执行机制留在内核，将可变策略交给用户态。团队通过改变干扰线程数量，比较任务委派的平均时延和最大时延。

[项目详情与资料](projects/2023/COS/)　　[GitLab](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)

<a name="p23"></a>

### [SUMP Linux 用户态 I/O 多路径](projects/2023/SUMP/)

**一等奖**　　**队伍**　BugMaker<br>
**队员**　孙铎、赖嘉欣、俞文博

云环境中，计算节点可以通过多条网络路径访问同一块远端磁盘。SUMP 在用户态接管 SPDK 创建的连接，将多条物理路径聚合为应用可见的一条逻辑路径。应用无需修改原有 SPDK 代码，即可利用冗余链路分担请求，并在部分路径故障时继续访问存储。

[项目详情与资料](projects/2023/SUMP/)　　[GitLab](https://gitlab.eduxiji.net/202318123111333/project1466467-176092)

<a name="p24"></a>

### [BoesFS 文件系统沙盒](projects/2023/BoesFS/)

**一等奖**　　**队伍**　BoesFS<br>
**队员**　杨大荣、林颀聪、孙赫辰

在无服务器计算场景中，不同函数需要访问的文件范围各不相同。BoesFS 利用命名空间隔离进程，在文件访问路径上运行 eBPF 程序，按访问控制列表或角色检查权限。管理者可以通过 eBPF Map 动态替换规则，记录访问行为并拒绝越权请求。

[项目详情与资料](projects/2023/BoesFS/)　　[GitLab](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)

<a name="p22"></a>

### [wFSCK F2FS 检查与恢复](projects/2023/wFSCK/)

**二等奖**　　**队伍**　刘航志强<br>
**队员**　刘航、刘强、孙志航

大容量磁盘上的文件系统检查可能耗时较长，还会与前台应用争用资源。wFSCK 将并行检查机制移植到 fsck.f2fs，根据可用资源调整工作线程数，并复用检查时收集的元数据信息。团队还分析了 F2FS 前台垃圾回收中的无效操作，减少不必要的数据整理。

[项目详情与资料](projects/2023/wFSCK/)　　[GitLab](https://gitlab.eduxiji.net/202318123111448/project1466467-176440)

<a name="p21"></a>

### [基于 eBPF 的网络文件系统](projects/2023/eBPF-NFS/)

**三等奖**　　**队伍**　嘉然今天吃OS<br>
**队员**　黄振业、肖楚轩、吴若彬

网络文件服务需要在处理读写请求的同时检查访问权限。项目在网络收发路径上部署 eBPF 程序，提取请求参数并执行访问控制规则。常见请求可由快速处理逻辑响应，不符合规则的访问会被拦截并记录，便于追溯异常操作。

[项目详情与资料](projects/2023/eBPF-NFS/)　　[GitLab](https://gitlab.eduxiji.net/202318123111305/project1466467-176007)

<a name="p19"></a>

### [AquaFS 智能文件系统](projects/2023/AquaFS/)

**三等奖**　　**队伍**　RethinkFS<br>
**队员**　李羿廷、梁鑫嵘

分区命名空间固态硬盘（ZNS SSD）对数据写入顺序有特殊要求。AquaFS 以 ZenFS 为原型，将存储管理功能拆分为独立模块，引入 RAID 分区策略，在数据冗余与额外写入量之间取舍。团队还设计了自动调参模块，探索不同访问负载下的数据布局。

[项目详情与资料](projects/2023/AquaFS/)　　[GitLab](https://gitlab.eduxiji.net/202318123111358/project1466467-176094)

## 2022

<a name="p25"></a>

### [OSdetector 进程级异常检测](projects/2022/OSdetector/)

**一等奖**　　**队伍**　LMY<br>
**队员**　满洋、于伯淳、李怡凯

OSdetector 以单个进程为观测对象，通过 eBPF 周期性记录 CPU 使用率、内存占用、网络流量和系统调用。采集模块按配置保存时间序列，分析模块再调用多种异常检测算法并将结果绘成图表，帮助开发者对照不同指标定位异常出现的时段。

[项目详情与资料](projects/2022/OSdetector/)　　[GitLab](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)

<a name="p26"></a>

### [YOUBIFS 智能闪存文件系统](projects/2022/YOUBIFS/)

**二等奖**　　**队伍**　编译通过求求了<br>
**队员**　黄浩、庞力源、董言昕

闪存设备的磨损程度会随使用时间变化，不同数据的可压缩性也有很大差异。YOUBIFS 在 UBIFS 上增加预压缩判断，动态调整压缩等级，并结合数据冷热与设备寿命选择纠错强度。团队通过注入不同数量的位错误，验证自适应纠错机制的恢复能力。

[项目详情与资料](projects/2022/YOUBIFS/)　　[GitLab](https://gitlab.eduxiji.net/why/project788067-124640)

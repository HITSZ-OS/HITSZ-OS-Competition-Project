<p align="center">
  <img src="./hitsz.jpg" width="500" alt="哈尔滨工业大学（深圳）">
</p>

<h1 align="center">OS 竞赛获奖项目集</h1>
<p align="center">全国大学生计算机系统能力大赛 · 操作系统设计赛 · 功能挑战赛</p>
<p align="center"><strong>2022 — 2026</strong>　·　<strong>26</strong> 项作品　　🥇 一等奖 9 项　　🥈 二等奖 11 项　　🥉 三等奖 6 项</p>

## 项目总览

| 年份 | 内核与硬件 · 6 | 文件系统与 I/O · 8 | 诊断与安全 · 7 | AI 系统 · 5 |
| :---: | :--- | :--- | :--- | :--- |
| **[2026](#2026)** | [XiUOS](#p2)<br>[UXSched](#p5) | [EXT4](#p3) | — | [FlexKV-OS](#p1)<br>[ROS 2](#p4)<br>[xPipeANN](#p6) |
| **[2025](#2025)** | [eOMP](#p11) | [eFUSE](#p7) | [Memory Is All You Check](#p9)<br>[NeuTrace](#p10)<br>[nfsdig](#p13) | [KFC-agent](#p8)<br>[RustForgeAI](#p12) |
| **[2024](#2024)** | [IOMP](#p14)<br>[MEMCOS](#p17) | [JFUSE](#p16) | [eNFSanalyzer](#p15)<br>[MemoryWatchdog](#p18) | — |
| **[2023](#2023)** | [COS](#p19) | [SUMP](#p20)<br>[wFSCK](#p22)<br>[eBPF-NFS](#p23)<br>[AquaFS](#p24) | [BoesFS](#p21) | — |
| **[2022](#2022)** | — | [UBIFS](#p26) | [异常检测](#p25) | — |

<details>
<summary><strong>历年获奖统计</strong></summary>

| 年份 | 一等奖 | 二等奖 | 三等奖 | 合计 |
| :--- | ---: | ---: | ---: | ---: |
| 2026 | 2 | 2 | 2 | 6 |
| 2025 | 3 | 2 | 2 | 7 |
| 2024 | 0 | 5 | 0 | 5 |
| 2023 | 3 | 1 | 2 | 6 |
| 2022 | 1 | 1 | 0 | 2 |
| **合计** | **9** | **11** | **6** | **26** |

</details>

## 2026

<a name="p1"></a>

### [FlexKV-OS（Flex-OS）· 端侧推理内存优化](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)

🥇 一等奖　 · 　`AI 系统`　 · 　队伍 · 一起去爬梧桐山

统一管理 Dense、MoE 模型权重与 KV Cache。预测即将激活的专家，结合恢复代价决定哪些缓存可以回收。

<a name="p2"></a>

### [XiUOS · 机器人关节控制](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695)

🥇 一等奖　 · 　`内核与硬件`　 · 　队伍 · 故障机器人

将裁剪后的 XiUOS 部署到机器人关节，让关节在本地执行控制指令，并在出现异常时自主保护。

<a name="p3"></a>

### [RustOS · 强一致性 EXT4](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504)

🥈 二等奖　 · 　`文件系统`　 · 　队伍 · 日志写了吗

在 Asterinas 上原生实现 EXT4，通过 JBD2 日志恢复崩溃前的操作，并验证并发读写的一致性。

<a name="p4"></a>

### [ROS 2 · DDS 实时通信](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940)

🥈 二等奖　 · 　`AI 系统`　 · 　队伍 · herun

针对高频感知数据和低延迟控制指令共用通信链路的场景，动态调整 QoS，并结合实时内核验证通信时延。

<a name="p5"></a>

### [UXSched · AI 加速器调度](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)

🥉 三等奖　 · 　`内核与硬件`　 · 　队伍 · 芯想事成

在用户态拦截并切分计算任务，依据优先级和剩余时间安排执行顺序，同时协调多个进程的显存使用。

<a name="p6"></a>

### [xPipeANN · 智能体外存向量检索](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)

🥉 三等奖　 · 　`AI 系统`　 · 　队伍 · 名字起什么队

面向内存受限的智能体长期记忆，结合 io_uring 和用户态读缓存优化向量检索，用预写日志支持增量写入。


## 2025

<a name="p7"></a>

### [eFUSE · 用户态文件系统加速](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645)

🥇 一等奖　 · 　`文件系统`　 · 　队伍 · FastPoke

用 eBPF Map 在内核缓存文件内容和元数据，结合并发调度选择读写路径，减少请求往返用户态的开销。

<a name="p8"></a>

### [KFC-agent · 内核故障修复](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140)

🥇 一等奖　 · 　`AI 系统`　 · 　队伍 · 黑天鹅

利用大语言模型分析 kdump 崩溃转储，生成修复建议，并通过持续学习复用以往的故障处理经验。

<a name="p9"></a>

### [Memory Is All You Check · 内存异常检测](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017)

🥇 一等奖　 · 　`诊断与安全`　 · 　队伍 · 我重生了这一世我要夺回属于我的OS赛冠军

开发阶段用符号执行发现隐患，测试阶段结合静态与动态分析，部署后通过 eBPF 采样预测内存泄漏。

<a name="p10"></a>

### [NeuTrace（NeuTracer）· AI 性能追踪](https://gitlab.eduxiji.net/T202518123995967/project2721707-303300)

🥈 二等奖　 · 　`诊断与安全`　 · 　GitLab 需登录

用 eBPF 追踪 llama.cpp、vLLM 等框架的运行过程，分析 GPU 显存泄漏、碎片化及神经元异常。

<a name="p11"></a>

### [eOMP · OpenMP 扩展调度](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602)

🥈 二等奖　 · 　`内核与硬件`　 · 　队伍 · 分久必合

扩展任务分发策略，改进嵌套并行中的工作窃取与负载均衡，处理多个应用混合运行时的资源竞争。

<a name="p12"></a>

### [RustForgeAI · C 到 Rust 自动转译](https://gitlab.eduxiji.net/T202518123995576/project2721707-301638)

🥉 三等奖　 · 　`AI 系统`　 · 　GitLab 需登录

将大语言模型用于系统代码迁移，由智能体读取 C 源码并生成对应的 Rust 实现。

<a name="p13"></a>

### [nfsdig · NFS 观测与调优](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682)

🥉 三等奖　 · 　`诊断与安全`　 · 　队伍 · 啥啥都队

跨层追踪 NFS 请求并检测异常，先离线筛选配置，再根据线上负载调整参数。


## 2024

<a name="p14"></a>

### [IOMP System · 用户态线程调度](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)

🥈 二等奖　 · 　`内核与硬件`　 · 　队伍 · 叉子联合平行线

在 LLVM OpenMP 中改进工作窃取和线程弹性扩展策略，让空闲线程分担繁忙线程的任务。

<a name="p15"></a>

### [eNFSanalyzer · 云原生 NFS 诊断](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)

🥈 二等奖　 · 　`诊断与安全`　 · 　队伍 · code+7

借助 eBPF 观察云原生环境中的 NFS 访问，分析请求耗时，定位文件服务故障与性能瓶颈。

<a name="p16"></a>

### [JFUSE · 场景自适应文件系统](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)

🥈 二等奖　 · 　`文件系统`　 · 　队伍 · j2y::fans

扩展 FUSE 接口，通过 eBPF 监测负载，结合元数据缓存、直通 I/O 和自适应调度优化访问路径。

<a name="p17"></a>

### [MEMCOS · 多级内存管理](https://gitlab.eduxiji.net/T202418123993145/project2210132-239550)

🥈 二等奖　 · 　`内核与硬件`　 · 　队伍 · MEMCOS

结合 PEBS 与页表项采样识别冷热页面，按访问频率将页面放入不同层级的内存，并动态迁移。

<a name="p18"></a>

### [MemoryWatchdog · 堆异常检测](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)

🥈 二等奖　 · 　`诊断与安全`　 · 　队伍 · MemoryWatchdog

运行前静态检查堆错误，运行时减少冗余插桩。在分布式环境中先识别泄漏组件，再定位到具体进程。


## 2023

<a name="p19"></a>

### [COS · 用户态调度框架](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)

🥇 一等奖　 · 　`内核与硬件`　 · 　队伍 · COS

以 Linux CFS 为基础，将稳定的调度机制留在内核，把经常变化的线程调度策略放到用户态。

<a name="p20"></a>

### [SUMP · Linux 用户态 I/O 多路径](https://gitlab.eduxiji.net/202318123111333/project1466467-176092)

🥇 一等奖　 · 　`文件系统`　 · 　队伍 · BugMaker

基于 SPDK 在用户态管理通往存储设备的多条 I/O 路径，降低高并发访问中的中断和上下文切换开销。

<a name="p21"></a>

### [BoesFS · 文件系统沙盒](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)

🥇 一等奖　 · 　`诊断与安全`　 · 　队伍 · BoesFS

按进程隔离不受信任的函数，用 eBPF 执行访问控制和文件审计，支持运行时替换权限规则。

<a name="p22"></a>

### [wFSCK · F2FS 检查与恢复](https://gitlab.eduxiji.net/202318123111448/project1466467-176440/-/tree/main)

🥈 二等奖　 · 　`文件系统`　 · 　队伍 · 刘航志强

围绕 F2FS 的一致性检查、故障恢复与垃圾回收，优化检查工具和后台维护任务的管理。

<a name="p23"></a>

### [基于 eBPF 的网络文件系统](https://gitlab.eduxiji.net/202318123111305/project1466467-176007)

🥉 三等奖　 · 　`文件系统`　 · 　队伍 · 嘉然今天吃OS

用 eBPF 快速处理网络文件读写请求，同时过滤和拦截不符合规则的网络访问。

<a name="p24"></a>

### [AquaFS · 智能文件系统](https://gitlab.eduxiji.net/202318123111358/project1466467-176094)

🥉 三等奖　 · 　`文件系统`　 · 　队伍 · RethinkFS

基于 ZenFS 设计 RAID 分区策略，并通过自动调参优化数据在存储设备上的布局。


## 2022

<a name="p25"></a>

### [细粒度操作系统异常检测](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)

🥇 一等奖　 · 　`诊断与安全`　 · 　队伍 · LMY

通过 eBPF 采集系统运行信息，结合多种检测算法识别异常行为，为排查系统故障提供线索。

<a name="p26"></a>

### [UBIFS · 智能闪存文件系统](https://gitlab.eduxiji.net/why/project788067-124640)

🥈 二等奖　 · 　`文件系统`　 · 　队伍 · 编译通过求求了

根据数据冷热程度、剩余空间和设备寿命调整压缩与纠错编码策略，兼顾空间利用率和数据可靠性。

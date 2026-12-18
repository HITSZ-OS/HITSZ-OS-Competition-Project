# 按技术方向浏览

[返回历年获奖情况](README.md)

每个项目按主要解决的问题归入一个方向。点击年份查看同届其他作品，点击项目名访问 GitLab。

## 内核与硬件

线程调度、多级内存、加速器与实时控制 · 6 项

**[XiUOS · 机器人关节控制](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695)** · [2026](README.md#2026) · 一等奖

将裁剪后的 XiUOS 部署到机器人关节，让关节在本地执行控制指令，并在出现异常时自主保护。

**[UXSched · AI 加速器调度](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)** · [2026](README.md#2026) · 三等奖

在用户态拦截并切分计算任务，依据优先级和剩余时间安排执行顺序，同时协调多个进程的显存使用。

**[eOMP · OpenMP 扩展调度](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602)** · [2025](README.md#2025) · 二等奖

扩展任务分发策略，改进嵌套并行中的工作窃取与负载均衡，处理多个应用混合运行时的资源竞争。

**[IOMP System · 用户态线程调度](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)** · [2024](README.md#2024) · 二等奖

在 LLVM OpenMP 中改进工作窃取和线程弹性扩展策略，让空闲线程分担繁忙线程的任务。

**[MEMCOS · 多级内存管理](https://gitlab.eduxiji.net/T202418123993145/project2210132-239550)** · [2024](README.md#2024) · 二等奖

结合 PEBS 与页表项采样识别冷热页面，按访问频率将页面放入不同层级的内存，并动态迁移。

**[COS · 用户态调度框架](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)** · [2023](README.md#2023) · 一等奖

以 Linux CFS 为基础，将稳定的调度机制留在内核，把经常变化的线程调度策略放到用户态。


## 文件系统

存储与 I/O、多路径、崩溃恢复及一致性 · 8 项

**[RustOS · 强一致性 EXT4](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504)** · [2026](README.md#2026) · 二等奖

在 Asterinas 上原生实现 EXT4，通过 JBD2 日志恢复崩溃前的操作，并验证并发读写的一致性。

**[eFUSE · 用户态文件系统加速](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645)** · [2025](README.md#2025) · 一等奖

用 eBPF Map 在内核缓存文件内容和元数据，结合并发调度选择读写路径，减少请求往返用户态的开销。

**[JFUSE · 场景自适应文件系统](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)** · [2024](README.md#2024) · 二等奖

扩展 FUSE 接口，通过 eBPF 监测负载，结合元数据缓存、直通 I/O 和自适应调度优化访问路径。

**[SUMP · Linux 用户态 I/O 多路径](https://gitlab.eduxiji.net/202318123111333/project1466467-176092)** · [2023](README.md#2023) · 一等奖

基于 SPDK 在用户态管理通往存储设备的多条 I/O 路径，降低高并发访问中的中断和上下文切换开销。

**[wFSCK · F2FS 检查与恢复](https://gitlab.eduxiji.net/202318123111448/project1466467-176440/-/tree/main)** · [2023](README.md#2023) · 二等奖

围绕 F2FS 的一致性检查、故障恢复与垃圾回收，优化检查工具和后台维护任务的管理。

**[基于 eBPF 的网络文件系统](https://gitlab.eduxiji.net/202318123111305/project1466467-176007)** · [2023](README.md#2023) · 三等奖

用 eBPF 快速处理网络文件读写请求，同时过滤和拦截不符合规则的网络访问。

**[AquaFS · 智能文件系统](https://gitlab.eduxiji.net/202318123111358/project1466467-176094)** · [2023](README.md#2023) · 三等奖

基于 ZenFS 设计 RAID 分区策略，并通过自动调参优化数据在存储设备上的布局。

**[UBIFS · 智能闪存文件系统](https://gitlab.eduxiji.net/why/project788067-124640)** · [2022](README.md#2022) · 二等奖

根据数据冷热程度、剩余空间和设备寿命调整压缩与纠错编码策略，兼顾空间利用率和数据可靠性。


## 诊断与安全

可观测性、内存检测、访问控制与调优 · 7 项

**[Memory Is All You Check · 内存异常检测](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017)** · [2025](README.md#2025) · 一等奖

开发阶段用符号执行发现隐患，测试阶段结合静态与动态分析，部署后通过 eBPF 采样预测内存泄漏。

**[NeuTrace（NeuTracer）· AI 性能追踪](https://gitlab.eduxiji.net/T202518123995967/project2721707-303300)** · [2025](README.md#2025) · 二等奖

用 eBPF 追踪 llama.cpp、vLLM 等框架的运行过程，分析 GPU 显存泄漏、碎片化及神经元异常。

**[nfsdig · NFS 观测与调优](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682)** · [2025](README.md#2025) · 三等奖

跨层追踪 NFS 请求并检测异常，先离线筛选配置，再根据线上负载调整参数。

**[eNFSanalyzer · 云原生 NFS 诊断](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)** · [2024](README.md#2024) · 二等奖

借助 eBPF 观察云原生环境中的 NFS 访问，分析请求耗时，定位文件服务故障与性能瓶颈。

**[MemoryWatchdog · 堆异常检测](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)** · [2024](README.md#2024) · 二等奖

运行前静态检查堆错误，运行时减少冗余插桩。在分布式环境中先识别泄漏组件，再定位到具体进程。

**[BoesFS · 文件系统沙盒](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)** · [2023](README.md#2023) · 一等奖

按进程隔离不受信任的函数，用 eBPF 执行访问控制和文件审计，支持运行时替换权限规则。

**[细粒度操作系统异常检测](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)** · [2022](README.md#2022) · 一等奖

通过 eBPF 采集系统运行信息，结合多种检测算法识别异常行为，为排查系统故障提供线索。


## AI 系统

端侧推理、智能体、机器人通信与代码迁移 · 5 项

**[FlexKV-OS（Flex-OS）· 端侧推理内存优化](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)** · [2026](README.md#2026) · 一等奖

统一管理 Dense、MoE 模型权重与 KV Cache。预测即将激活的专家，结合恢复代价决定哪些缓存可以回收。

**[ROS 2 · DDS 实时通信](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940)** · [2026](README.md#2026) · 二等奖

针对高频感知数据和低延迟控制指令共用通信链路的场景，动态调整 QoS，并结合实时内核验证通信时延。

**[xPipeANN · 智能体外存向量检索](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)** · [2026](README.md#2026) · 三等奖

面向内存受限的智能体长期记忆，结合 io_uring 和用户态读缓存优化向量检索，用预写日志支持增量写入。

**[KFC-agent · 内核故障修复](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140)** · [2025](README.md#2025) · 一等奖

利用大语言模型分析 kdump 崩溃转储，生成修复建议，并通过持续学习复用以往的故障处理经验。

**[RustForgeAI · C 到 Rust 自动转译](https://gitlab.eduxiji.net/T202518123995576/project2721707-301638)** · [2025](README.md#2025) · 三等奖

将大语言模型用于系统代码迁移，由智能体读取 C 源码并生成对应的 Rust 实现。


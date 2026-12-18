[2024 年](../)　 / 　[内核与硬件](../../../#技术方向)　 / 　[历年项目](../../../)

# IOMP System 用户态线程调度

**2024 年全国总决赛二等奖**　　叉子联合平行线<br>
**参赛队员**　黄俊杰、羊柯伍、陈希峻

[原始仓库](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)　[技术报告（45 页）](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544/-/blob/openmp/Document.pdf)　[工作窃取测试](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544/-/blob/openmp/assets/workStealingBoxplot.png)

并行任务执行时间差异较大时，最慢的线程往往决定整段程序的完成时间。团队在 LLVM OpenMP 中改进任务分发与工作窃取，让空闲线程分担剩余工作，并通过计算资源调度系统协调线程资源，研究不同并行负载下的弹性扩展方式。

## 核心流程

```mermaid
flowchart LR
    A["并行任务"] --> B["CRSS 核心分配"]
    B --> C["线程本地队列"]
    C --> D["选择窃取来源"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

CRSS 先规避已经繁忙的核心，线程空闲后再通过 Best Victim 策略寻找合适的工作来源。两个机制分别处理初始分配和运行时不均衡。

## 实验与验证

**Best Victim 工作窃取与 LLVM OpenMP 对照**

在团队选用的测试负载上，性能约提升 9.55%。另有 64 核模拟环境下的资源分发实验。

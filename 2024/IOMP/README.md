# 项目：IOMP System 用户态线程调度

**关键成果：** 2024 年全国总决赛二等奖<br>
**队伍：** 叉子联合平行线<br>
**队员：** 黄俊杰、羊柯伍、陈希峻<br>
**赛题：** [proj317：高效用户态线程调度](https://github.com/oscomp/proj317--efficient-user-level-threads-scheduling-and-mapping)

并行任务执行时间差异较大时，最慢的线程往往决定整段程序的完成时间。团队在 LLVM OpenMP 中改进任务分发与工作窃取，让空闲线程分担剩余工作，并通过计算资源调度系统协调线程资源，研究不同并行负载下的弹性扩展方式。

**关键词：** `OpenMP` `工作窃取` `负载均衡`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)

## 初始分配与运行时再平衡

![OpenMP 线程分发策略流程，技术报告第 13 页图 4](architecture.png)

CRSS 先规避已经繁忙的核心，线程空闲后再通过 Best Victim 策略寻找合适的工作来源。两个机制分别处理初始分配和运行时不均衡。

一组任务启动时，部分核心可能已被其他程序占用。即使初始分配避开了这些核心，运行期间也可能出现少数线程积压大量剩余任务的情况。前一个问题取决于任务被分给谁，后一个问题取决于空闲线程接下来从哪个线程的队列中获取任务。

## 实验与验证

**Best Victim 工作窃取与 LLVM OpenMP 对照**

在团队选用的测试负载上，性能约提升 9.55%。另有 64 核模拟环境下的资源分发实验。

## 项目资料

- [技术报告（45 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544/-/blob/openmp/assets/workStealingBoxplot.png)

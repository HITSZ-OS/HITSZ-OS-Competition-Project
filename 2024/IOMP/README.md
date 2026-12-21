# IOMP System 用户态线程调度

**2024 年全国总决赛二等奖**<br>
**队伍：** 叉子联合平行线<br>
**队员：** 黄俊杰、羊柯伍、陈希峻

并行任务执行时间差异较大时，最慢的线程往往决定整段程序的完成时间。团队在 LLVM OpenMP 中改进任务分发与工作窃取，让空闲线程分担剩余工作，并通过计算资源调度系统协调线程资源，研究不同并行负载下的弹性扩展方式。

**关键词：** `OpenMP` `工作窃取` `负载均衡`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544)

## 项目资料

- [技术报告（45 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202418123993141/project2210132-239544/-/blob/openmp/assets/workStealingBoxplot.png)
- [OpenMP 线程分发策略流程，技术报告第 13 页图 4](architecture.png)

# eOMP OpenMP 扩展调度

**2025 年全国总决赛二等奖**<br>
**队伍：** 分久必合<br>
**队员：** 吴比乐、林慧燕、马奕斌

并行循环的迭代开销不均时，固定分块容易让一部分线程提前空闲。eOMP 在 LLVM OpenMP 中扩展循环分发策略，改进嵌套并行和任务窃取机制。团队还利用 eBPF 观察线程运行和 CPU 核心状态，分析不同策略对多应用混合负载的影响。

**关键词：** `LLVM` `OpenMP` `循环调度` `嵌套并行`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602)

## 项目资料

- [技术报告（89 页）](report.pdf)
- [幻灯片源文件](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602/-/blob/main/typ/pre.typ)
- [eOMP 设计架构，技术报告第 23 页图 11](architecture.png)

> [决赛材料领取说明](https://gitlab.eduxiji.net/T202518123995806/project2721707-302602#决赛文件)中列有幻灯片和视频的网盘入口。

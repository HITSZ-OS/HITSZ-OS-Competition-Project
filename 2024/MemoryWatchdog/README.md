# MemoryWatchdog 堆异常检测

**2024 年全国总决赛二等奖**<br>
**队伍：** MemoryWatchdog<br>
**队员：** 李羿廷、孔维志、俞郅吉

堆异常检测需要在发现错误和控制运行开销之间取舍。MemoryWatchdog 在程序运行前做静态检查，运行时减少重复插桩。对于分布式应用，系统先用分桶统计找出具有泄漏特征的组件，再缩小到具体进程，减少逐个进程排查的工作量。

**关键词：** `堆内存` `静态分析` `运行时插桩`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（103 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/ThresholdBar.png)
- [原图来源](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/arch_2_stage.png)

> 选用决赛第二阶段技术报告。

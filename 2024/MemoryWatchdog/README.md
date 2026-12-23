# 项目：MemoryWatchdog 堆异常检测

**关键成果：** 2024 年全国总决赛二等奖<br>
**队伍：** MemoryWatchdog<br>
**队员：** 李羿廷、孔维志、俞郅吉<br>
**赛题：** [proj248：Heap 异常检测工具](https://github.com/oscomp/proj248-heap_detection)

堆异常检测需要在发现错误和控制运行开销之间取舍。MemoryWatchdog 在程序运行前做静态检查，运行时减少重复插桩。对于分布式应用，系统先用分桶统计找出具有泄漏特征的组件，再缩小到具体进程，减少逐个进程排查的工作量。

**关键词：** `堆内存` `静态分析` `运行时插桩`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)

## 插桩位置与检测覆盖

![MemoryWatchdog 项目图式](architecture.png)

代价模型按阈值决定保留哪些检测指令。降低运行开销时需要同步检查检错能力，避免只根据运行速度选择阈值。

当一段循环反复访问同一堆对象时，每轮都执行相似的边界检查会累积额外耗时。若循环中对象可能被释放或访问范围发生变化，省略检查又可能漏报。评估插桩策略时，可以对照保留的检查点和实际触发的错误来判断取舍。

## 实验与验证

**SPEC 的 11 个负载，Threshold 设为 0.2**

相对 ASan，运行时开销平均减少 35.32%。其中 hmmer 的开销减少 58.38%，高于整组平均值。

## 项目资料

- [技术报告（103 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/ThresholdBar.png)
- [原图来源](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/arch_2_stage.png)

> 选用决赛第二阶段技术报告。

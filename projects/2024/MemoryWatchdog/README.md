[2024 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# MemoryWatchdog 堆异常检测

**2024 年全国总决赛二等奖**　　MemoryWatchdog<br>
**参赛队员**　李羿廷、孔维志、俞郅吉

[GitLab 原仓库](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)　[技术报告（103 页）](report.pdf)　[实验资料](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/ThresholdBar.png)

堆异常检测需要在发现错误和控制运行开销之间取舍。MemoryWatchdog 在程序运行前做静态检查，运行时减少重复插桩。对于分布式应用，系统先用分桶统计找出具有泄漏特征的组件，再缩小到具体进程，减少逐个进程排查的工作量。

## 系统架构

![MemoryWatchdog 原项目图示](architecture.png)

<sub>[查看原图](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/arch_2_stage.png)</sub>

代价模型按阈值决定保留哪些检测指令。降低运行开销时需要同步检查检错能力，避免只根据运行速度选择阈值。

## 实验与验证

**SPEC 的 11 个负载，Threshold 设为 0.2**

相对 ASan，运行时开销平均减少 35.32%。其中 hmmer 的开销减少 58.38%，高于整组平均值。

> 选用决赛第二阶段技术报告。

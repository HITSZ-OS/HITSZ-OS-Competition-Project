[2024 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# MemoryWatchdog 堆异常检测

**2024 年全国总决赛二等奖**　　MemoryWatchdog<br>
**参赛队员**　李羿廷、孔维志、俞郅吉

[原始仓库](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639)　[技术报告（103 页）](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/doc/MemoryWatchdog%E5%86%B3%E8%B5%9B%E7%AC%AC%E4%BA%8C%E9%98%B6%E6%AE%B5%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%20.pdf)　[设计图](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/arch_2_stage.png)　[实验资料](https://gitlab.eduxiji.net/T202418123993179/project2210132-239639/-/blob/main/pic/ThresholdBar.png)

堆异常检测需要在发现错误和控制运行开销之间取舍。MemoryWatchdog 在程序运行前做静态检查，运行时减少重复插桩。对于分布式应用，系统先用分桶统计找出具有泄漏特征的组件，再缩小到具体进程，减少逐个进程排查的工作量。

## 核心流程

```mermaid
flowchart LR
    A["程序静态检查"] --> B["冗余插桩消除"]
    B --> C["分桶统计"]
    C --> D["泄漏进程定位"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

代价模型按阈值决定保留哪些检测指令。降低运行开销时需要同步检查检错能力，避免只根据运行速度选择阈值。

## 实验与验证

**SPEC 的 11 个负载，Threshold 设为 0.2**

相对 ASan，运行时开销平均减少 35.32%。其中 hmmer 的开销减少 58.38%，高于整组平均值。

> 选用决赛第二阶段技术报告。

[2022 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# OSdetector 进程级异常检测

**2022 年全国总决赛一等奖**　　LMY<br>
**参赛队员**　满洋、于伯淳、李怡凯

[原始仓库](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)　[技术报告（77 页）](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/%E9%A1%B9%E7%9B%AE%E6%96%87%E6%A1%A3.pdf)　[设计图](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/images/struct.png)　[目标完成情况](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/images/obj.png)

OSdetector 以单个进程为观测对象，通过 eBPF 周期性记录 CPU 使用率、内存占用、网络流量和系统调用。采集模块按配置保存时间序列，分析模块再调用多种异常检测算法并将结果绘成图表，帮助开发者对照不同指标定位异常出现的时段。

## 核心流程

```mermaid
flowchart LR
    A["目标进程"] --> B["eBPF 周期采集"]
    B --> C["时序异常检测"]
    C --> D["异常图表输出"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

采集模块和检测算法通过时序文件解耦。同一批采样数据可用于比较多种方法，排查时可把异常时段与系统调用变化对齐。

## 实验与验证

**按异常窗口计算 F1 分数**

JumpStarter 的三个数据集得分分别为 80.50%、80.78% 和 96.08%。同一时间窗口内的异常按事件统计，不能直接与逐点判定的结果比较。

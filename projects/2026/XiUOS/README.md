[2026 年](../)　 / 　[内核与硬件](../../../#技术方向)　 / 　[历年项目](../../../)

# XiUOS 机器人关节控制

**2026 年全国总决赛一等奖**　　故障机器人<br>
**参赛队员**　陈浩、王鹏杰、王英基

[原始仓库](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695)　[决赛一阶段报告（58 页）](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/docs/%E5%9F%BA%E4%BA%8EXiUOS%E7%9A%84%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD%E5%B0%8F%E8%84%91%E5%AE%9E%E7%8E%B0%E6%96%B9%E6%A1%88%E6%8E%A2%E7%B4%A2%20%E5%86%B3%E8%B5%9B%E4%B8%80%E9%98%B6%E6%AE%B5%E6%96%87%E6%A1%A3.pdf)　[答辩稿（28 页）](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/docs/%E5%9F%BA%E4%BA%8EXiUOS%E7%9A%84%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD%E2%80%9C%E5%B0%8F%E8%84%91%E2%80%9D%E5%AE%9E%E7%8E%B0%E6%96%B9%E6%A1%88%E6%8E%A2%E7%B4%A2%E7%AD%94%E8%BE%A9PPT.pdf)　[设计图](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/pics/architecture.png)　[实验资料](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/pics/unit_tests.png)　[答辩视频](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/docs/%E7%AD%94%E8%BE%A9%E8%A7%86%E9%A2%91.mp4)

团队将 XiUOS 移植到 STM32G474 微控制器，让机器人关节在本地完成电机控制。系统同步采集电流和编码器信号，通过磁场定向控制调节电机电流与转速，并适配 Kuavo 人形机器人手臂的 CAN 通信协议，使关节能够接收上位机指令、执行动作并处理异常。

## 核心流程

```mermaid
flowchart LR
    A["编码器与电流采样"] --> B["定时器中断"]
    B --> C["FOC 电流环与速度环"]
    C --> D["电机驱动输出"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

对时序敏感的控制循环放在硬件中断中。上电校准、CAN 注册和故障恢复交给 XiUOS 任务，避免占用控制周期。

## 实验与验证

**x86 主机上的 14 项控制算法单元测试**

FastSinCos 最大误差为 1.7 × 10⁻⁵，低于 10⁻⁴ 的设计阈值。该测试衡量计算精度，不能直接推断实机关节的时延。

> 报告为决赛第一阶段版本，另列答辩稿与汇报视频。

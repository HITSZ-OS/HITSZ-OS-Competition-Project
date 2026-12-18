[2026 年](../)　 / 　[内核与硬件](../../../#技术方向)　 / 　[历年项目](../../../)

# XiUOS 机器人关节控制

**2026 年全国总决赛一等奖**　　故障机器人<br>
**参赛队员**　陈浩、王鹏杰、王英基

[GitLab 原仓库](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695)　[决赛一阶段报告（58 页）](report.pdf)　[答辩稿 PDF](slides.pdf)　[答辩视频](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/docs/%E7%AD%94%E8%BE%A9%E8%A7%86%E9%A2%91.mp4)　[实验资料](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/pics/unit_tests.png)

团队将 XiUOS 移植到 STM32G474 微控制器，让机器人关节在本地完成电机控制。系统同步采集电流和编码器信号，通过磁场定向控制调节电机电流与转速，并适配 Kuavo 人形机器人手臂的 CAN 通信协议，使关节能够接收上位机指令、执行动作并处理异常。

## 系统架构

![XiUOS 原项目图示](architecture.png)

<sub>[查看原图](https://gitlab.eduxiji.net/T2026181239911012/project3136859-388695/-/blob/main/pics/architecture.png)</sub>

对时序敏感的控制循环放在硬件中断中。上电校准、CAN 注册和故障恢复交给 XiUOS 任务，避免占用控制周期。

## 实验与验证

**x86 主机上的 14 项控制算法单元测试**

FastSinCos 最大误差为 1.7 × 10⁻⁵，低于 10⁻⁴ 的设计阈值。该测试衡量计算精度，不能直接推断实机关节的时延。

> 报告为决赛第一阶段版本，另列答辩稿与汇报视频。

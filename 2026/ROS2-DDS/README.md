# 项目：ROS 2 DDS 实时通信

**关键成果：** 2026 年全国总决赛二等奖<br>
**队伍：** herun<br>
**队员：** 周毅铭、蓝天蔚、李明峰<br>
**赛题：** [ROS2 实时通信场景下的 DDS 调优与验证](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/README.md)

机器人需要持续接收高频传感器数据，同时及时响应控制指令。团队按消息类型设计不同的服务质量（QoS）策略，调整 Fast DDS 传输配置，并结合实时内核优化通信路径。通过在混合负载下采集时延和抖动数据，比较不同配置对控制消息的影响。

**关键词：** `ROS 2` `Fast DDS` `QoS` `实时通信`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940)

## 消息新鲜度与连续性

![ROS2-DDS 项目图式](architecture.png)

速度指令只需保留最新一条，惯导消息则更重视连续性。团队为两类话题分别配置队列深度和可靠性。

假设控制节点刚发出停止指令，队列前端却还积压着多条旧的速度指令。逐条补发会让机器人更晚收到停止指令。对惯导数据而言，跳过中间样本又可能影响连续运动的估计。这两种需求解释了为什么要按话题分别调参。

## 实验与验证

**限带宽与丢包干扰下的 /imu 话题**

调整 QoS 后丢包率从 8.775% 降到 5.063%。继续叠加 DDS 参数调优时，部分话题反而出现回退。

## 项目资料

- [技术报告（70 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/%E8%A7%86%E9%A2%91/%E5%8A%A8%E6%80%81FastDDS%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [实验资料](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/image/ppt_network_task.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/image/overview.png)

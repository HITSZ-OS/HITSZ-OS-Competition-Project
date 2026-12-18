[2026 年](../)　 / 　[AI 系统](../../../#技术方向)　 / 　[历年项目](../../../)

# ROS 2 DDS 实时通信

**2026 年全国总决赛二等奖**　　herun<br>
**参赛队员**　周毅铭、蓝天蔚、李明峰

[原始仓库](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940)　[技术报告（70 页）](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/%E6%96%87%E6%A1%A3/%E5%86%B3%E8%B5%9B%C2%B7ROS2%E5%AE%9E%E6%97%B6%E9%80%9A%E4%BF%A1%E5%9C%BA%E6%99%AF%E4%B8%8B%E7%9A%84DDS%E8%B0%83%E4%BC%98%E4%B8%8E%E9%AA%8C%E8%AF%81.pdf)　[答辩稿（25 页）](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/%E7%AD%94%E8%BE%A9%E6%9D%90%E6%96%99/%E5%86%B3%E8%B5%9B%C2%B7ROS2_DDS_Optimization_Presentation_ordered.pptx)　[设计图](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/image/overview.png)　[实验资料](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/image/ppt_network_task.png)　[演示视频](https://gitlab.eduxiji.net/T2026181239911181/project3136859-388940/-/blob/main/%E8%A7%86%E9%A2%91/%E5%8A%A8%E6%80%81FastDDS%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)

机器人需要持续接收高频传感器数据，同时及时响应控制指令。团队按消息类型设计不同的服务质量（QoS）策略，调整 Fast DDS 传输配置，并结合实时内核优化通信路径。通过在混合负载下采集时延和抖动数据，比较不同配置对控制消息的影响。

## 核心流程

```mermaid
flowchart LR
    A["感知与控制话题"] --> B["按话题设置 QoS"]
    B --> C["Fast DDS 传输"]
    C --> D["订阅端时延与丢包统计"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

速度指令只需保留最新一条，惯导消息则更重视连续性。团队为两类话题分别配置队列深度和可靠性。

## 实验与验证

**限带宽与丢包干扰下的 /imu 话题**

调整 QoS 后丢包率从 8.775% 降到 5.063%。继续叠加 DDS 参数调优时，部分话题反而出现回退。

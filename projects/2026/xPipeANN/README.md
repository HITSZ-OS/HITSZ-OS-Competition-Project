[2026 年](../)　 / 　[AI 系统](../../../#技术方向)　 / 　[历年项目](../../../)

# xPipeANN 智能体外存向量检索

**2026 年全国总决赛三等奖**　　名字起什么队<br>
**参赛队员**　温非凡、孙昊、徐枭朋

[原始仓库](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)　[技术报告（53 页）](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/docs/reports/report_full.pdf)　[答辩稿（38 页）](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/docs/xPipeANN_%E5%86%B3%E8%B5%9B%E7%AD%94%E8%BE%A9%E6%B1%87%E6%8A%A5.pdf)　[设计图](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/images/xpipeann-architecture.png)　[实验资料](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/images/benchmark-latency-io-recall.png)　[演示视频](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/docs/xPipeANN_demo.mp4)

随着智能体长期记忆增长，向量和索引逐渐超出内存容量。xPipeANN 将大部分数据保留在 SSD 上，在鲲鹏 ARM64 平台适配 PipeANN，通过 io_uring 批量提交读取请求，并用用户态缓存减少重复访问。新增记忆先写入预写日志，支持检索过程中持续更新数据。

## 核心流程

```mermaid
flowchart LR
    A["向量查询"] --> B["外存图索引"]
    B --> C["读缓存与 io_uring"]
    C --> D["候选排序与返回"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

查询路径减少 SSD 随机读取，更新路径通过预写日志保留新增数据。比较不同缓存方案时还要观察召回率和尾延迟。

## 实验与验证

**SIFT100K，R64/PQ64，单线程重复三次**

吞吐量为 1,683.58 ± 2.44 QPS，P99 延迟为 1,011.00 ± 10.15 微秒，每次查询平均约 9.97 次 I/O。

> 决赛材料使用 ChronoRecall 名称。底层检索引擎为 xPipeANN，上层记忆服务在答辩中也称 Recaller。

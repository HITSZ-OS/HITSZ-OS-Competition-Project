# 项目：xPipeANN 智能体外存向量检索

**关键成果：** 2026 年全国总决赛三等奖<br>
**队伍：** 名字起什么队<br>
**队员：** 温非凡、孙昊、徐枭朋<br>
**赛题：** [proj47：面向 Agent 记忆的向量检索系统 I/O 优化](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/README.md)

随着智能体长期记忆增长，向量和索引逐渐超出内存容量。xPipeANN 将大部分数据保留在 SSD 上，在鲲鹏 ARM64 平台适配 PipeANN，通过 io_uring 批量提交读取请求，并用用户态缓存减少重复访问。新增记忆先写入预写日志，支持检索过程中持续更新数据。

**关键词：** `向量检索` `外存索引` `io uring` `智能体记忆`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)

## 检索与记忆更新

![xPipeANN 项目图式](architecture.png)

查询路径减少 SSD 随机读取，更新路径通过预写日志保留新增数据。比较不同缓存方案时还要观察召回率和尾延迟。

一次检索可能需要沿索引访问多个候选向量。如果每次访问都单独等待磁盘返回，等待时间会沿搜索路径累积。把已知的读取请求合并提交，再复用缓存中的热点数据，可以减少等待轮次。对新增记忆，还需检查写入后何时可以被检索到。

## 实验与验证

**SIFT100K，R64/PQ64，单线程重复三次**

吞吐量为 1,683.58 ± 2.44 QPS，P99 延迟为 1,011.00 ± 10.15 微秒，每次查询平均约 9.97 次 I/O。

## 项目资料

- [技术报告（53 页）](report.pdf)
- [答辩稿 PDF](slides.pdf)
- [演示视频](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/docs/xPipeANN_demo.mp4)
- [实验资料](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/images/benchmark-latency-io-recall.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/images/xpipeann-architecture.png)

> 决赛材料使用 ChronoRecall 名称。底层检索引擎为 xPipeANN，上层记忆服务在答辩中也称 Recaller。

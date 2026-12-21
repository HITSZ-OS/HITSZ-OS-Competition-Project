# xPipeANN 智能体外存向量检索

**2026 年全国总决赛三等奖**<br>
**队伍：** 名字起什么队<br>
**队员：** 温非凡、孙昊、徐枭朋

随着智能体长期记忆增长，向量和索引逐渐超出内存容量。xPipeANN 将大部分数据保留在 SSD 上，在鲲鹏 ARM64 平台适配 PipeANN，通过 io_uring 批量提交读取请求，并用用户态缓存减少重复访问。新增记忆先写入预写日志，支持检索过程中持续更新数据。

**关键词：** `向量检索` `外存索引` `io uring` `智能体记忆`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（53 页）](report.pdf)
- [答辩稿 PDF](slides.pdf)
- [演示视频](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/docs/xPipeANN_demo.mp4)
- [实验资料](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/images/benchmark-latency-io-recall.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239911255/project3136859-389009/-/blob/main/images/xpipeann-architecture.png)

> 决赛材料使用 ChronoRecall 名称。底层检索引擎为 xPipeANN，上层记忆服务在答辩中也称 Recaller。

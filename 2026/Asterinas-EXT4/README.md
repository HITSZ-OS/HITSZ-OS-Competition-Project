# Asterinas 原生 EXT4 文件系统

**2026 年全国总决赛二等奖**<br>
**队伍：** 日志写了吗<br>
**队员：** 俞杰、梁丙煜、王毅航

在 Asterinas 中接入原生 EXT4，让应用通过统一的虚拟文件系统接口访问磁盘上的文件和目录。项目重点处理两类一致性问题。一类是多个线程同时读写时如何保持数据与元数据同步，另一类是意外断电后如何通过 JBD2 日志恢复文件系统。团队分别设计了并发读写和崩溃恢复测试。

**关键词：** `EXT4` `虚拟文件系统` `JBD2` `崩溃恢复`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（76 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/%E5%8A%9F%E8%83%BD%E5%B1%95%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [实验资料](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/docs/image/concurrent-write-throughput.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/docs/image/architecture-overview-v2.png)

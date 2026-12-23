# 项目：Asterinas 原生 EXT4 文件系统

**关键成果：** 2026 年全国总决赛二等奖<br>
**队伍：** 日志写了吗<br>
**队员：** 俞杰、梁丙煜、王毅航<br>
**赛题：** [proj8：面向 RustOS 的高性能强一致性文件系统研究](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/README.md)

在 Asterinas 中接入原生 EXT4，让应用通过统一的虚拟文件系统接口访问磁盘上的文件和目录。项目重点处理两类一致性问题。一类是多个线程同时读写时如何保持数据与元数据同步，另一类是意外断电后如何通过 JBD2 日志恢复文件系统。团队分别设计了并发读写和崩溃恢复测试。

**关键词：** `EXT4` `虚拟文件系统` `JBD2` `崩溃恢复`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504)

## 文件写入与崩溃恢复

![Asterinas-EXT4 项目图式](architecture.png)

并发写入与断电恢复分别覆盖运行中和重启后的正确性。日志提交顺序决定哪些修改能在重启后恢复。

例如，向文件末尾追加数据可能同时改变文件长度和磁盘块分配记录。如果只更新其中一项就突然断电，重启后两者可能相互矛盾。分析 JBD2 恢复流程时，可以沿着这次追加操作，追踪相关元数据何时写入日志、何时提交以及何时需要重放。

## 实验与验证

**同一文件并发写入，fio 的 numjobs 从 2 增至 4**

吞吐量分别为 1,380 和 2,446 MB/s，相当于对应 Linux EXT4 基线的 103% 和 111%。

## 项目资料

- [技术报告（76 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/%E5%8A%9F%E8%83%BD%E5%B1%95%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [实验资料](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/docs/image/concurrent-write-throughput.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239910902/project3136859-388504/-/blob/main/docs/image/architecture-overview-v2.png)

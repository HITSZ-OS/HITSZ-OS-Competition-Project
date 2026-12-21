# JFUSE 场景自适应文件系统

**2024 年全国总决赛二等奖**<br>
**队伍：** j2y::fans<br>
**队员：** 王柣骁、慎乐阳、林泽矩

不同工作负载对 FUSE 的需求差异很大。目录遍历会频繁查询元数据，大文件读写则更关注数据传输开销。JFUSE 扩展 FUSE 框架接口，使用 eBPF 监测访问行为，并按场景选择元数据缓存、直通 I/O 和请求调度策略。

**关键词：** `FUSE` `元数据` `负载自适应`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（74 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/assets/benchmark_0730.png)
- [原图来源](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/assets/arch.png)

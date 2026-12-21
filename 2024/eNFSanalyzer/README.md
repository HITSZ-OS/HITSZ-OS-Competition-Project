# eNFSanalyzer 云原生 NFS 诊断

**2024 年全国总决赛二等奖**<br>
**队伍：** code+7<br>
**队员：** 卿正宇、李冠达、林颀聪

在云原生环境中，应用感知到的文件访问延迟往往跨越容器、内核和网络。eNFSanalyzer 使用 eBPF 采集 NFS 请求的性能数据，结合运行环境分析各阶段耗时。开发者可以从异常请求入手，定位故障环节，再比较调整前后的访问表现。

**关键词：** `云原生` `NFS` `eBPF` `延迟分析`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（99 页）](report.pdf)
- [演示视频](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [原图来源](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/images/framework.png)

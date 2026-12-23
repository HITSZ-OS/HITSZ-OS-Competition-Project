# 项目：eNFSanalyzer 云原生 NFS 诊断

**关键成果：** 2024 年全国总决赛二等奖<br>
**队伍：** code+7<br>
**队员：** 卿正宇、李冠达、林颀聪<br>
**赛题：** [proj293：基于 eBPF 的 NFS 文件系统故障分析](https://github.com/oscomp/proj293-Fault-Analysis-of-NFS-File-System-Based-on-eBPF)

在云原生环境中，应用感知到的文件访问延迟往往跨越容器、内核和网络。eNFSanalyzer 使用 eBPF 采集 NFS 请求的性能数据，结合运行环境分析各阶段耗时。开发者可以从异常请求入手，定位故障环节，再比较调整前后的访问表现。

**关键词：** `云原生` `NFS` `eBPF` `延迟分析`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)

## 验证慢请求的归因

![eNFSanalyzer 项目图式](architecture.png)

单次读请求总耗时不能直接说明慢在哪里。团队主动改变网络延迟，观察工具是否能够跟随瓶颈变化修正判断。

假设容器中的应用读文件变慢，应用层只能看到整个调用耗时增加。将同一请求在客户端和网络上的时间分别列出，再人为增加一段已知的网络延迟，就能检查工具是否把新增耗时归到了正确的环节。

## 实验与验证

**向读请求额外注入 0、3、6、9 和 12 ms 网络时延**

增加 0 或 3 ms 时，工具判断客户端系统开销占主导。增至 6、9 和 12 ms 时，判断转为网络开销占主导。

## 项目资料

- [技术报告（99 页）](report.pdf)
- [演示视频](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [原图来源](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/images/framework.png)

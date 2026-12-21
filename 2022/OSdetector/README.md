# OSdetector 进程级异常检测

**2022 年全国总决赛一等奖**<br>
**队伍：** LMY<br>
**队员：** 满洋、于伯淳、李怡凯

OSdetector 以单个进程为观测对象，通过 eBPF 周期性记录 CPU 使用率、内存占用、网络流量和系统调用。采集模块按配置保存时间序列，分析模块再调用多种异常检测算法并将结果绘成图表，帮助开发者对照不同指标定位异常出现的时段。

**关键词：** `eBPF` `系统调用` `时间序列` `异常检测`

[项目原gitlab仓库](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（77 页）](report.pdf)
- [目标完成情况](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/images/obj.png)
- [原图来源](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/images/struct.png)

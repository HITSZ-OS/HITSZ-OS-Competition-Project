# 项目：OSdetector 进程级异常检测

**关键成果：** 2022 年全国总决赛一等奖<br>
**队伍：** LMY<br>
**队员：** 满洋、于伯淳、李怡凯<br>
**赛题：** [proj120：实现智能的操作系统异常检测](https://github.com/oscomp/proj120-anomaly-detection-for-os)

OSdetector 以单个进程为观测对象，通过 eBPF 周期性记录 CPU 使用率、内存占用、网络流量和系统调用。采集模块按配置保存时间序列，分析模块再调用多种异常检测算法并将结果绘成图表，帮助开发者对照不同指标定位异常出现的时段。

**关键词：** `eBPF` `系统调用` `时间序列` `异常检测`

[项目原gitlab仓库](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730)

## 从采样点定位异常时段

![OSdetector 项目图式](architecture.png)

采集模块和检测算法通过时序文件解耦。同一批采样数据可用于比较多种方法，排查时可把异常时段与系统调用变化对齐。

某个进程短时间内频繁发起系统调用，可能连续触发多个异常采样点。按点统计时，这些记录会分别计数。按时间窗口统计时，更关心检测器是否识别出这一次异常事件。查看曲线时还可以对照同一时段的 CPU 和网络变化。

## 实验与验证

**按异常窗口计算 F1 分数**

JumpStarter 的三个数据集得分分别为 80.50%、80.78% 和 96.08%。同一时间窗口内的异常按事件统计，不能直接与逐点判定的结果比较。

## 项目资料

- [技术报告（77 页）](report.pdf)
- [目标完成情况](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/images/obj.png)
- [原图来源](https://gitlab.eduxiji.net/CH3CHOHCH3/project788067-124730/-/blob/master/images/struct.png)

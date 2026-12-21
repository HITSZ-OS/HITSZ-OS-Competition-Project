# COS 用户态调度框架

**2023 年全国总决赛一等奖**<br>
**队伍：** COS<br>
**队员：** 段子豪、黄雯萱、谢岸峰

如果每次调整线程调度策略都要修改内核，策略试验和部署的成本会很高。COS 以 Linux 完全公平调度器（CFS）为基础，把稳定的执行机制留在内核，将可变策略交给用户态。团队通过改变干扰线程数量，比较任务委派的平均时延和最大时延。

**关键词：** `Linux` `CFS` `用户态调度`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)

## 项目资料

- [项目图式](architecture.jpg)
- [技术报告（47 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/video/%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [实验资料](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/README-img/td1.jpg)
- [原图来源](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/README-img/%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84.jpg)

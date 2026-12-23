# 项目：COS 用户态调度框架

**关键成果：** 2023 年全国总决赛一等奖<br>
**队伍：** COS<br>
**队员：** 段子豪、黄雯萱、谢岸峰<br>
**赛题：** [proj134：基于 CFS 的用户态调度框架](https://github.com/oscomp/proj134-CFS-based-userspace-scheduler)

如果每次调整线程调度策略都要修改内核，策略试验和部署的成本会很高。COS 以 Linux 完全公平调度器（CFS）为基础，把稳定的执行机制留在内核，将可变策略交给用户态。团队通过改变干扰线程数量，比较任务委派的平均时延和最大时延。

**关键词：** `Linux` `CFS` `用户态调度`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)

## 从调度决策到线程执行

![COS 项目图式](architecture.jpg)

易变的调度策略放在用户态，内核负责落实任务委派。评估时既看线程多久开始运行，也看引入干扰线程后最慢请求受到的影响。

一次线程调度可以拆成两个时刻，用户态策略选定目标核心，以及线程真正开始在该核心上运行。两者之间的等待反映任务委派的成本。应用还可能受锁竞争和其他线程干扰，因此需要另测请求完成时间。

## 实验与验证

**任务委派机制测试**

团队记录的线程调度至目标 CPU 并开始运行的延迟为 10 至 100 微秒。应用级尾延迟另以 RocksDB 测试衡量。

## 项目资料

- [技术报告（47 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/video/%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)
- [实验资料](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/README-img/td1.jpg)
- [原图来源](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/README-img/%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84.jpg)

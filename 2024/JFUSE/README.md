# 项目：JFUSE 场景自适应文件系统

**关键成果：** 2024 年全国总决赛二等奖<br>
**队伍：** j2y::fans<br>
**队员：** 王柣骁、慎乐阳、林泽矩<br>
**赛题：** [proj289：基于内核态/用户态 eBPF 实现高性能用户态文件系统功能](https://github.com/oscomp/proj289-High-performance-user-mode-file-system)

不同工作负载对 FUSE 的需求差异很大。目录遍历会频繁查询元数据，大文件读写则更关注数据传输开销。JFUSE 扩展 FUSE 框架接口，使用 eBPF 监测访问行为，并按场景选择元数据缓存、直通 I/O 和请求调度策略。

**关键词：** `FUSE` `元数据` `负载自适应`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)

## 元数据与文件内容的访问路径

![JFUSE 项目图式](architecture.png)

目录操作和大文件访问的瓶颈不同。项目将监测结果用于选择处理路径，并用系统调用次数和耗时解释性能变化。

创建大量空文件时，系统几乎不传输文件内容，却要反复处理目录项与属性更新。顺序读取大文件时，单次传输的数据量又会显著影响总耗时。分别测量这两类操作，可以看出优化究竟减少了请求次数，还是降低了单次处理成本。

## 实验与验证

**CREATE 元数据操作，每秒完成的请求数**

传统 FUSE 为 9,993.59，优化后为 14,995.15，约提升 50%。该结果针对文件创建操作。

## 项目资料

- [技术报告（74 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/assets/benchmark_0730.png)
- [原图来源](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/assets/arch.png)

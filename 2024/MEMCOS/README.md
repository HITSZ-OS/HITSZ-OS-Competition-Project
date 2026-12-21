# MEMCOS 多级内存管理

**2024 年全国总决赛二等奖**<br>
**队伍：** MEMCOS<br>
**队员：** 张洛源、钟家堯、段子豪

多级内存系统需要决定哪些页面值得放在容量有限的高速内存中。MEMCOS 从 Intel PEBS 硬件采样入手，引入基于页表项的访问检测，按照近期访问情况划分冷热页面。随着工作负载变化，系统调整页面所在的内存层级，在访问延迟和迁移开销之间取舍。

**关键词：** `多级内存` `PEBS` `页面迁移`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202418123993145/project2210132-239550)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（62 页）](report.pdf)
- [原图来源](https://gitlab.eduxiji.net/T202418123993145/project2210132-239550/-/blob/main/assets/overview-2.png)

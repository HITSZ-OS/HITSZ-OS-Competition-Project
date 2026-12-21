# SUMP Linux 用户态 I/O 多路径

**2023 年全国总决赛一等奖**<br>
**队伍：** BugMaker<br>
**队员：** 孙铎、赖嘉欣、俞文博

云环境中，计算节点可以通过多条网络路径访问同一块远端磁盘。SUMP 在用户态接管 SPDK 创建的连接，将多条物理路径聚合为应用可见的一条逻辑路径。应用无需修改原有 SPDK 代码，即可利用冗余链路分担请求，并在部分路径故障时继续访问存储。

**关键词：** `SPDK` `多路径 I/O` `远程存储`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111333/project1466467-176092)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（57 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/202318123111333/project1466467-176092/-/blob/main/assets/fig7-%E7%94%A8%E6%88%B7%E6%80%81%E5%86%85%E6%A0%B8%E6%80%81%E5%AF%B9%E6%AF%941-1-100-100MBps%E9%99%90%E9%80%9F.png)
- [原图来源](https://gitlab.eduxiji.net/202318123111333/project1466467-176092/-/blob/main/docs/assets/fig11-general_framework.png)

> 团队另提供[在线技术文档](https://d-sun-cs.github.io/bugmaker-proj113)。

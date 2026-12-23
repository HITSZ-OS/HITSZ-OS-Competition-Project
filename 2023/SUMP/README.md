# 项目：SUMP Linux 用户态 I/O 多路径

**关键成果：** 2023 年全国总决赛一等奖<br>
**队伍：** BugMaker<br>
**队员：** 孙铎、赖嘉欣、俞文博<br>
**赛题：** [proj113：基于 SPDK 实现 Linux 用户态 IO 多路径软件](https://github.com/oscomp/proj113-spdk-based-io-multi-path)

云环境中，计算节点可以通过多条网络路径访问同一块远端磁盘。SUMP 在用户态接管 SPDK 创建的连接，将多条物理路径聚合为应用可见的一条逻辑路径。应用无需修改原有 SPDK 代码，即可利用冗余链路分担请求，并在部分路径故障时继续访问存储。

**关键词：** `SPDK` `多路径 I/O` `远程存储`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111333/project1466467-176092)

## 多条存储路径上的请求分配

![SUMP 项目图式](architecture.png)

应用看到一个逻辑设备，底层可以通过多条物理路径访问同一块盘。团队在相同的负载均衡算法下比较用户态和内核态实现。

当两条链路的带宽不同，平均分配请求可能使慢链路积压，而快链路提前空闲。观察各条路径上尚未完成的请求数，可以帮助判断下一次 I/O 应该交给哪条路径，也能解释为什么实验中要固定负载均衡算法。

## 实验与验证

**iSCSI 协议，四条带宽受限且不均衡的路径**

使用相同 NVMe 磁盘、I/O 规模和队列深度算法时，团队报告用户态方案相对内核态多路径性能提升约 30%。

## 项目资料

- [技术报告（57 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/202318123111333/project1466467-176092/-/blob/main/assets/fig7-%E7%94%A8%E6%88%B7%E6%80%81%E5%86%85%E6%A0%B8%E6%80%81%E5%AF%B9%E6%AF%941-1-100-100MBps%E9%99%90%E9%80%9F.png)
- [原图来源](https://gitlab.eduxiji.net/202318123111333/project1466467-176092/-/blob/main/docs/assets/fig11-general_framework.png)

> 团队另提供[在线技术文档](https://d-sun-cs.github.io/bugmaker-proj113)。

[2023 年](../)　 / 　[文件系统](../../../#技术方向)　 / 　[历年项目](../../../)

# wFSCK F2FS 检查与恢复

**2023 年全国总决赛二等奖**　　刘航志强<br>
**参赛队员**　刘航、刘强、孙志航

[原始仓库](https://gitlab.eduxiji.net/202318123111448/project1466467-176440)　[技术报告（86 页）](https://gitlab.eduxiji.net/202318123111448/project1466467-176440/-/blob/main/wFSCK%E5%86%B3%E8%B5%9B%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3.pdf)　[答辩稿领取说明](https://gitlab.eduxiji.net/202318123111448/project1466467-176440/-/blob/main/ppt/readme.md)　[设计图](https://gitlab.eduxiji.net/202318123111448/project1466467-176440/-/blob/main/img/%E6%9E%B6%E6%9E%84.png)　[实验资料](https://gitlab.eduxiji.net/202318123111448/project1466467-176440/-/blob/main/img/wfsck%E5%8A%A8%E6%80%81%E8%B0%83%E6%95%B4%E7%BA%BF%E7%A8%8B%E6%80%A7%E8%83%BD%E6%B5%8B%E8%AF%95.png)

大容量磁盘上的文件系统检查可能耗时较长，还会与前台应用争用资源。wFSCK 将并行检查机制移植到 fsck.f2fs，根据可用资源调整工作线程数，并复用检查时收集的元数据信息。团队还分析了 F2FS 前台垃圾回收中的无效操作，减少不必要的数据整理。

## 核心流程

```mermaid
flowchart LR
    A["F2FS 元数据"] --> B["并行扫描"]
    B --> C["动态调整线程数"]
    C --> D["修复与复用检查信息"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

前台程序和检查工具会争用 CPU。团队按系统负载调整工作线程数，同时记录可在后续挂载时复用的信息。

## 实验与验证

**与 stress 并行运行，对比固定与动态线程数**

动态调整减轻了检查任务对前台压力程序的影响，团队测得 wFSCK 自身性能下降不超过 5%。

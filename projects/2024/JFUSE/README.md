[2024 年](../)　 / 　[文件系统](../../../#技术方向)　 / 　[历年项目](../../../)

# JFUSE 场景自适应文件系统

**2024 年全国总决赛二等奖**　　j2y::fans<br>
**参赛队员**　王柣骁、慎乐阳、林泽矩

[原始仓库](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491)　[技术报告（74 页）](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/JFUSE%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%EF%BC%88%E5%86%B3%E8%B5%9B%E6%96%87%E6%A1%A3%EF%BC%89.pdf)　[设计图](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/assets/arch.png)　[实验资料](https://gitlab.eduxiji.net/T202418123993127/project2210132-239491/-/blob/main/assets/benchmark_0730.png)

不同工作负载对 FUSE 的需求差异很大。目录遍历会频繁查询元数据，大文件读写则更关注数据传输开销。JFUSE 扩展 FUSE 框架接口，使用 eBPF 监测访问行为，并按场景选择元数据缓存、直通 I/O 和请求调度策略。

## 核心流程

```mermaid
flowchart LR
    A["文件访问"] --> B["FUSE 扩展接口"]
    B --> C["负载监测与决策"]
    C --> D["元数据缓存或直通 I/O"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

目录操作和大文件访问的瓶颈不同。项目将监测结果用于选择处理路径，并用系统调用次数和耗时解释性能变化。

## 实验与验证

**CREATE 元数据操作，每秒完成的请求数**

传统 FUSE 为 9,993.59，优化后为 14,995.15，约提升 50%。该结果针对文件创建操作。

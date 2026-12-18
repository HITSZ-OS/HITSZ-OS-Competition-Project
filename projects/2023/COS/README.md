[2023 年](../)　 / 　[内核与硬件](../../../#技术方向)　 / 　[历年项目](../../../)

# COS 用户态调度框架

**2023 年全国总决赛一等奖**　　COS<br>
**参赛队员**　段子豪、黄雯萱、谢岸峰

[原始仓库](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler)　[技术报告（47 页）](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/doc/%E5%86%B3%E8%B5%9B%E9%A1%B9%E7%9B%AE%E6%96%87%E6%A1%A3.pdf)　[答辩稿（46 页）](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/doc/2023COS%E5%86%B3%E8%B5%9B%E7%AD%94%E8%BE%A9.pptx)　[设计图](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/README-img/%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84.jpg)　[实验资料](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/README-img/td1.jpg)　[演示视频](https://gitlab.eduxiji.net/202318123111334/proj134-cfs-based-userspace-scheduler/-/blob/main/video/%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)

如果每次调整线程调度策略都要修改内核，策略试验和部署的成本会很高。COS 以 Linux 完全公平调度器（CFS）为基础，把稳定的执行机制留在内核，将可变策略交给用户态。团队通过改变干扰线程数量，比较任务委派的平均时延和最大时延。

## 核心流程

```mermaid
flowchart LR
    A["待调度线程"] --> B["用户态策略决策"]
    B --> C["内核任务委派"]
    C --> D["目标 CPU 执行"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

易变的调度策略放在用户态，内核负责落实任务委派。评估时既看线程多久开始运行，也看引入干扰线程后最慢请求受到的影响。

## 实验与验证

**任务委派机制测试**

团队记录的线程调度至目标 CPU 并开始运行的延迟为 10 至 100 微秒。应用级尾延迟另以 RocksDB 测试衡量。

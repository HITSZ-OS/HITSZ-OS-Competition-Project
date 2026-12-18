[2025 年](../)　 / 　[文件系统](../../../#技术方向)　 / 　[历年项目](../../../)

# eFUSE 用户态文件系统加速

**2025 年全国总决赛一等奖**　　FastPoke<br>
**参赛队员**　许辰涛、冯可逸、赵胜杰

[原始仓库](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645)　[技术报告（61 页）](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/eFUSE%E5%86%B3%E8%B5%9B%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3.pdf)　[设计图](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/images/13.efuse%E7%BB%93%E6%9E%84%E5%9B%BE%E5%86%B3%E8%B5%9B%E7%89%88.png)　[实验资料](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/images/%E5%86%B3%E8%B5%9B%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C%E5%9B%BE1.png)　[演示视频](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/eFuse%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91_%E5%86%B3%E8%B5%9B.mp4)

传统 FUSE 请求需要在内核和用户态文件系统进程之间往返，频繁的小文件访问会放大这部分开销。eFUSE 将文件元数据和内容缓存在内核的 eBPF Map 中，让符合条件的请求走内核快速路径。对于仍需用户态处理的请求，系统结合多核并发调度分配工作。

## 核心流程

```mermaid
flowchart LR
    A["FUSE 请求"] --> B["eBPF 路径选择"]
    B --> C["缓存或直通处理"]
    C --> D["完成请求或转用户态"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

频繁访问的小文件适合利用内核缓存；对缓存命中率较低的读请求，直通路径可以减少往返开销。多核请求队列进一步缓解排队。

## 实验与验证

**对比原始 FUSE，分别测试单文件小块随机读和多文件混合读写**

团队报告单文件负载性能提升约 1.5 至 2 倍，多文件负载提升约 3 至 4 倍。不同访问模式下收益差异明显。

> 原说明列出的答辩文件未在当前分支找到，以下提供决赛演示。

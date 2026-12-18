[2025 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# nfsdig NFS 观测与调优

**2025 年全国总决赛三等奖**　　啥啥都队<br>
**参赛队员**　林义武、朱泽恩、邢瑞龙

[原始仓库](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682)　[技术报告（189 页）](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/NFSDIG%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E5%86%B3%E8%B5%9B%EF%BC%89.pdf)　[设计图](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/doc/images/all_nfsdig.png)　[实验资料](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/doc/images/capes_comparison_throughput.png)　[演示视频](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/NFSDIG%E5%8A%9F%E8%83%BD%E5%B1%95%E7%A4%BA%E8%A7%86%E9%A2%91%EF%BC%88%E5%86%B3%E8%B5%9B%EF%BC%89.mp4)

一次 NFS 访问变慢，原因可能出在客户端、网络或服务端。nfsdig 通过 eBPF 关联各层的请求事件，重建访问路径并检测异常。调优模块先在离线环境中筛选参数组合，再根据线上负载变化调整配置，让故障定位和参数选择共享同一套观测数据。

## 核心流程

```mermaid
flowchart LR
    A["NFS 访问事件"] --> B["异常检测与跟踪"]
    B --> C["离线贝叶斯寻优"]
    C --> D["在线负载识别与调参"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

离线阶段为各类负载建立参数库。在线阶段先判断负载类型，再切换配置，减少直接在运行系统上反复试错的成本。

## 实验与验证

**参赛团队的真实负载测试，默认配置为基线**

吞吐量提升 35%，延时降低 40%。复用配置时需重新核对请求大小、并发度和读写比例。

> 原说明列出的幻灯片未在当前分支找到，可通过演示视频查看实际操作。

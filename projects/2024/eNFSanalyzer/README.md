[2024 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# eNFSanalyzer 云原生 NFS 诊断

**2024 年全国总决赛二等奖**　　code+7<br>
**参赛队员**　卿正宇、李冠达、林颀聪

[原始仓库](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264)　[技术报告（99 页）](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/eNFSanalyzer%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E5%86%B3%E8%B5%9B%EF%BC%89.pdf)　[设计图](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/images/framework.png)　[演示视频](https://gitlab.eduxiji.net/T202418123993099/project2210132-239264/-/blob/main/%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91.mp4)

在云原生环境中，应用感知到的文件访问延迟往往跨越容器、内核和网络。eNFSanalyzer 使用 eBPF 采集 NFS 请求的性能数据，结合运行环境分析各阶段耗时。开发者可以从异常请求入手，定位故障环节，再比较调整前后的访问表现。

## 核心流程

```mermaid
flowchart LR
    A["NFS 读请求"] --> B["eBPF 分段计时"]
    B --> C["客户端与网络耗时比较"]
    C --> D["瓶颈定位"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

单次读请求总耗时不能直接说明慢在哪里。团队主动改变网络延迟，观察工具是否能够跟随瓶颈变化修正判断。

## 实验与验证

**向读请求额外注入 0、3、6、9 和 12 ms 网络时延**

增加 0 或 3 ms 时，工具判断客户端系统开销占主导；增至 6、9 和 12 ms 时，判断转为网络开销占主导。

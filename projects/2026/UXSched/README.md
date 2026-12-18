[2026 年](../)　 / 　[内核与硬件](../../../#技术方向)　 / 　[历年项目](../../../)

# UXSched AI 加速器调度

**2026 年全国总决赛三等奖**　　芯想事成<br>
**参赛队员**　成奕可、曾淼、张予儒

[原始仓库](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)　[技术报告（104 页）](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/UXSched_%E5%BC%80%E5%8F%91%E8%80%85%E6%96%87%E6%A1%A3_%E5%86%B3%E8%B5%9B.pdf)　[答辩稿（31 页）](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/UXSched%EF%BC%88%E5%86%B3%E8%B5%9B%EF%BC%89-%E5%93%88%E5%B0%94%E6%BB%A8%E5%B7%A5%E4%B8%9A%E5%A4%A7%E5%AD%A6%EF%BC%88%E6%B7%B1%E5%9C%B3%EF%BC%89_%E6%9C%80%E7%BB%88%E7%89%88.pdf)　[设计图](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/uxsched-architecture-final.png)　[实验资料](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/a100_cutlass_finecut_p99.png)

训练和推理进程共用加速器时，长时间运行的计算任务可能阻塞紧急请求。即使任务暂停，它占用的显存也未必及时释放。UXSched 在用户态拦截 CUDA、Ascend 等接口调用，将计算切分成更小的调度单元，结合优先级和截止时间安排执行，并协调暂停与恢复时的显存使用。

## 核心流程

```mermaid
flowchart LR
    A["CUDA 或 Ascend 调用"] --> B["XShim 拦截"]
    B --> C["FineCut 切分与调度"]
    C --> D["设备执行与显存协调"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

长任务进入硬件队列后难以让位。FineCut 缩短不可抢占区间，SchedUM 处理任务暂停后仍驻留的显存。

## 实验与验证

**三类混合负载，高优先级任务的 P99 延迟**

相对原生调度下降 43.7% 至 73.6%。相对已有的 UXSched Lv1 调度，降幅为 5.3% 至 15.6%。

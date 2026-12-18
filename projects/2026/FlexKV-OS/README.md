[2026 年](../)　 / 　[AI 系统](../../../#技术方向)　 / 　[历年项目](../../../)

# FlexKV-OS 端侧推理内存优化

**2026 年全国总决赛一等奖**　　一起去爬梧桐山<br>
**参赛队员**　苏安炫、李思甜

[原始仓库](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)　[技术报告（78 页）](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/docs/%E5%8F%82%E8%B5%9B%E6%96%87%E6%A1%A3.pdf)　[答辩稿（36 页）](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/docs/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E5%8A%9F%E8%83%BD%E8%B5%9B.pptx)　[设计图](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/flow/main.png)　[实验资料](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/test/fig01_repack_optimization.png)

端侧推理时，模型权重、历史上下文缓存和预取数据会争用同一块物理内存。FlexKV-OS 为稠密模型和混合专家模型统一分配内存，预测即将激活的专家，保留重新加载风险较高的权重。内存吃紧时，系统根据恢复代价回收 KV Cache，并动态调整预取窗口。

## 核心流程

```mermaid
flowchart LR
    A["推理内存请求"] --> B["统一内存预算"]
    B --> C["权重驻留与 KV 回收"]
    C --> D["按需恢复和预取"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

权重、KV Cache 与预取共享内存预算。保留高代价权重能减少重载，但会压缩可用上下文空间，因此需要联合决策。

## 实验与验证

**Dense 模型，combined_auto 对比原生 llama.cpp**

峰值常驻内存从 2,801.96 MB 降至 2,597.89 MB，减少 204.07 MB，降幅 7.28%。

> 答辩稿标题使用 Flex-OS，项目仓库使用 FlexKV-OS。

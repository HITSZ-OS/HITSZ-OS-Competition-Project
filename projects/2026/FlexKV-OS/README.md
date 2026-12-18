[2026 年](../)　 / 　[AI 系统](../../../#技术方向)　 / 　[历年项目](../../../)

# FlexKV-OS 端侧推理内存优化

**2026 年全国总决赛一等奖**　　一起去爬梧桐山<br>
**参赛队员**　苏安炫、李思甜

[GitLab 原仓库](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)　[技术报告（78 页）](report.pdf)　[答辩稿 PPTX](slides.pptx)　[实验资料](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/test/fig01_repack_optimization.png)

端侧推理时，模型权重、历史上下文缓存和预取数据会争用同一块物理内存。FlexKV-OS 为稠密模型和混合专家模型统一分配内存，预测即将激活的专家，保留重新加载风险较高的权重。内存吃紧时，系统根据恢复代价回收 KV Cache，并动态调整预取窗口。

## 系统架构

![FlexKV-OS 原项目图示](architecture.png)

<sub>[查看原图](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/flow/main.png)</sub>

权重、KV Cache 与预取共享内存预算。保留高代价权重能减少重载，但会压缩可用上下文空间，因此需要联合决策。

## 实验与验证

**Dense 模型，combined_auto 对比原生 llama.cpp**

峰值常驻内存从 2,801.96 MB 降至 2,597.89 MB，减少 204.07 MB，降幅 7.28%。

> 答辩稿标题使用 Flex-OS，项目仓库使用 FlexKV-OS。

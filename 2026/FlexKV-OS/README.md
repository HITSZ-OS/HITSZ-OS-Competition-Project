# FlexKV-OS 端侧推理内存优化

**2026 年全国总决赛一等奖**<br>
**队伍：** 一起去爬梧桐山<br>
**队员：** 苏安炫、李思甜

端侧推理时，模型权重、历史上下文缓存和预取数据会争用同一块物理内存。FlexKV-OS 为稠密模型和混合专家模型统一分配内存，预测即将激活的专家，保留重新加载风险较高的权重。内存吃紧时，系统根据恢复代价回收 KV Cache，并动态调整预取窗口。

**关键词：** `端侧推理` `混合专家模型` `KV Cache` `内存回收`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（78 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [实验资料](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/test/fig01_repack_optimization.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/flow/main.png)

> 答辩稿标题使用 Flex-OS，项目仓库使用 FlexKV-OS。

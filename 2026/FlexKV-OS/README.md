# 项目：FlexKV-OS 端侧推理内存优化

**关键成果：** 2026 年全国总决赛一等奖<br>
**队伍：** 一起去爬梧桐山<br>
**队员：** 苏安炫、李思甜<br>
**赛题：** [proj59：内存受限环境的大语言模型推理优化](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/README.md)

端侧推理时，模型权重、历史上下文缓存和预取数据会争用同一块物理内存。FlexKV-OS 为稠密模型和混合专家模型统一分配内存，预测即将激活的专家，保留重新加载风险较高的权重。内存吃紧时，系统根据恢复代价回收 KV Cache，并动态调整预取窗口。

**关键词：** `端侧推理` `混合专家模型` `KV Cache` `内存回收`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161)

## 长对话中的内存分配

![FlexKV-OS 项目图式](architecture.png)

权重、KV Cache 与预取共享内存预算。保留高代价权重能减少重载，但会压缩可用上下文空间，因此需要联合决策。

以连续生成多轮回答为例，历史上下文会不断占用新的缓存空间。此时若提前载入过多专家权重，下一轮就可能需要重新计算被挤出的上下文。判断预取是否划算，需要把等待权重载入的时间与恢复上下文的时间放在一起比较。

## 实验与验证

**Dense 模型，combined_auto 对比原生 llama.cpp**

峰值常驻内存从 2,801.96 MB 降至 2,597.89 MB，减少 204.07 MB，降幅 7.28%。

## 项目资料

- [技术报告（78 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [实验资料](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/test/fig01_repack_optimization.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239911430/project3136859-389161/-/blob/merge-test/figures/flow/main.png)

> 答辩稿标题使用 Flex-OS，项目仓库使用 FlexKV-OS。

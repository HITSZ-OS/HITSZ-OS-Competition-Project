# UXSched AI 加速器调度

**2026 年全国总决赛三等奖**<br>
**队伍：** 芯想事成<br>
**队员：** 成奕可、曾淼、张予儒

训练和推理进程共用加速器时，长时间运行的计算任务可能阻塞紧急请求。即使任务暂停，它占用的显存也未必及时释放。UXSched 在用户态拦截 CUDA、Ascend 等接口调用，将计算切分成更小的调度单元，结合优先级和截止时间安排执行，并协调暂停与恢复时的显存使用。

**关键词：** `异构计算` `加速器调度` `显存管理`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（104 页）](report.pdf)
- [答辩稿 PDF](slides.pdf)
- [实验资料](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/a100_cutlass_finecut_p99.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/uxsched-architecture-final.png)

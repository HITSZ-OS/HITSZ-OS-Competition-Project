[2026 年](../)　 / 　[内核与硬件](../../../#技术方向)　 / 　[历年项目](../../../)

# UXSched AI 加速器调度

**2026 年全国总决赛三等奖**　　芯想事成<br>
**参赛队员**　成奕可、曾淼、张予儒

[GitLab 原仓库](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)　[技术报告（104 页）](report.pdf)　[答辩稿 PDF](slides.pdf)　[实验资料](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/a100_cutlass_finecut_p99.png)

训练和推理进程共用加速器时，长时间运行的计算任务可能阻塞紧急请求。即使任务暂停，它占用的显存也未必及时释放。UXSched 在用户态拦截 CUDA、Ascend 等接口调用，将计算切分成更小的调度单元，结合优先级和截止时间安排执行，并协调暂停与恢复时的显存使用。

## 系统架构

![UXSched 原项目图示](architecture.png)

<sub>[查看原图](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/uxsched-architecture-final.png)</sub>

长任务进入硬件队列后难以让位。FineCut 缩短不可抢占区间，SchedUM 处理任务暂停后仍驻留的显存。

## 实验与验证

**三类混合负载，高优先级任务的 P99 延迟**

相对原生调度下降 43.7% 至 73.6%。相对已有的 UXSched Lv1 调度，降幅为 5.3% 至 15.6%。

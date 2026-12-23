# 项目：UXSched AI 加速器调度

**关键成果：** 2026 年全国总决赛三等奖<br>
**队伍：** 芯想事成<br>
**队员：** 成奕可、曾淼、张予儒<br>
**赛题：** [proj3：基于用户态拦截的加速器卡内进程调度](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/README.md)

训练和推理进程共用加速器时，长时间运行的计算任务可能阻塞紧急请求。即使任务暂停，它占用的显存也未必及时释放。UXSched 在用户态拦截 CUDA、Ascend 等接口调用，将计算切分成更小的调度单元，结合优先级和截止时间安排执行，并协调暂停与恢复时的显存使用。

**关键词：** `异构计算` `加速器调度` `显存管理`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518)

## 紧急推理请求如何插队

![UXSched 项目图式](architecture.png)

长任务进入硬件队列后难以让位。FineCut 缩短不可抢占区间，SchedUM 处理任务暂停后仍驻留的显存。

当后台训练占满加速器时，前台推理请求要等到可切换的位置才能执行。即使算力已经让出，推理任务仍可能因显存不足而继续等待。要解释一次长尾延迟，就需要分别观察计算切换和显存可用的时间点。

## 实验与验证

**三类混合负载，高优先级任务的 P99 延迟**

相对原生调度下降 43.7% 至 73.6%。相对已有的 UXSched Lv1 调度，降幅为 5.3% 至 15.6%。

## 项目资料

- [技术报告（104 页）](report.pdf)
- [答辩稿 PDF](slides.pdf)
- [实验资料](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/a100_cutlass_finecut_p99.png)
- [原图来源](https://gitlab.eduxiji.net/T2026181239910916/project3136859-388518/-/blob/main/docs/img/uxsched-architecture-final.png)

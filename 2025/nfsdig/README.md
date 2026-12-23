# 项目：nfsdig NFS 观测与调优

**关键成果：** 2025 年全国总决赛三等奖<br>
**队伍：** 啥啥都队<br>
**队员：** 林义武、朱泽恩、邢瑞龙<br>
**赛题：** [proj293：基于 eBPF 的 NFS 文件系统故障分析](https://github.com/oscomp/proj293-Fault-Analysis-of-NFS-File-System-Based-on-eBPF)

一次 NFS 访问变慢，原因可能出在客户端、网络或服务端。nfsdig 通过 eBPF 关联各层的请求事件，重建访问路径并检测异常。调优模块先在离线环境中筛选参数组合，再根据线上负载变化调整配置，让故障定位和参数选择共享同一套观测数据。

**关键词：** `NFS` `eBPF` `请求追踪`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682)

## 从请求追踪到参数选择

![nfsdig 项目图式](architecture.png)

离线阶段为各类负载建立参数库。在线阶段先判断负载类型，再切换配置，减少直接在运行系统上反复试错的成本。

同样是吞吐量下降，小块随机读和大块顺序写可能需要完全不同的调整。把慢请求按客户端处理、网络传输和服务端执行拆开后，才能判断哪个环节值得优先调整，再用同类负载验证参数是否有效。

## 实验与验证

**参赛团队的真实负载测试，默认配置为基线**

吞吐量提升 35%，延时降低 40%。复用配置时需重新核对请求大小、并发度和读写比例。

## 项目资料

- [技术报告（189 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/NFSDIG%E5%8A%9F%E8%83%BD%E5%B1%95%E7%A4%BA%E8%A7%86%E9%A2%91%EF%BC%88%E5%86%B3%E8%B5%9B%EF%BC%89.mp4)
- [实验资料](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/doc/images/capes_comparison_throughput.png)
- [原图来源](https://gitlab.eduxiji.net/T202518123995601/project2721707-301682/-/blob/master/doc/images/all_nfsdig.png)

> 答辩稿取自团队参赛仓库的历史提交 `a8a6f3e4`，现场使用的版本可能有所不同。

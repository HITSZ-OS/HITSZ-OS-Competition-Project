# 项目：eFUSE 用户态文件系统加速

**关键成果：** 2025 年全国总决赛一等奖<br>
**队伍：** FastPoke<br>
**队员：** 许辰涛、冯可逸、赵胜杰<br>
**赛题：** [proj289：基于内核态/用户态 eBPF 实现高性能用户态文件系统功能](https://github.com/oscomp/proj289-High-performance-user-mode-file-system)

传统 FUSE 请求需要在内核和用户态文件系统进程之间往返，频繁的小文件访问会放大这部分开销。eFUSE 将文件元数据和内容缓存在内核的 eBPF Map 中，让符合条件的请求走内核快速路径。对于仍需用户态处理的请求，系统结合多核并发调度分配工作。

**关键词：** `FUSE` `eBPF` `内核缓存`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645)

## 同一文件的两次读取

![eFUSE 项目图式](architecture.png)

频繁访问的小文件适合利用内核缓存。对缓存命中率较低的读请求，直通路径可以减少往返开销。多核请求队列进一步缓解排队。

第一次读取时，文件内容可能仍需由用户态进程提供。再次访问同一数据块时，如果内核中的缓存仍然有效，请求就有机会在内核中完成。比较这两次读取经过的路径，可以分辨收益来自减少跨态往返，还是来自缩短队列等待。

## 实验与验证

**对比原始 FUSE，分别测试单文件小块随机读和多文件混合读写**

团队报告单文件负载性能提升约 1.5 至 2 倍，多文件负载提升约 3 至 4 倍。不同访问模式下收益差异明显。

## 项目资料

- [技术报告（61 页）](report.pdf)
- [答辩稿 PPTX](slides.pptx)
- [演示视频](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/eFuse%E6%BC%94%E7%A4%BA%E8%A7%86%E9%A2%91_%E5%86%B3%E8%B5%9B.mp4)
- [实验资料](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/images/%E5%86%B3%E8%B5%9B%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C%E5%9B%BE1.png)
- [原图来源](https://gitlab.eduxiji.net/T202518123995581/project2721707-301645/-/blob/main/images/13.efuse%E7%BB%93%E6%9E%84%E5%9B%BE%E5%86%B3%E8%B5%9B%E7%89%88.png)

> 答辩稿取自团队参赛仓库的历史提交 `dbd44c21`，现场使用的版本可能有所不同。

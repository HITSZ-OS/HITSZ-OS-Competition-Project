# 基于 eBPF 的网络文件系统

**2023 年全国总决赛三等奖**<br>
**队伍：** 嘉然今天吃OS<br>
**队员：** 黄振业、肖楚轩、吴若彬

网络文件服务需要在处理读写请求的同时检查访问权限。项目在网络收发路径上部署 eBPF 程序，提取请求参数并执行访问控制规则。常见请求可由快速处理逻辑响应，不符合规则的访问会被拦截并记录，便于追溯异常操作。

**关键词：** `eBPF` `网络文件系统` `访问控制`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111305/project1466467-176007)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（104 页）](report.pdf)
- [演示视频](https://gitlab.eduxiji.net/202318123111305/project1466467-176007/-/blob/master/videos/%E6%80%A7%E8%83%BD%E6%BC%94%E7%A4%BA%28bgm%29.mp4)
- [原图来源](https://gitlab.eduxiji.net/202318123111305/project1466467-176007/-/blob/master/assets/%E5%86%B3%E8%B5%9B%E9%A1%B9%E7%9B%AE%E6%A1%86%E6%9E%B6.png)

> 项目在决赛报告中使用 kNFS 名称。

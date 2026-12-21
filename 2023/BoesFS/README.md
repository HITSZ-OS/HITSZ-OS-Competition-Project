# BoesFS 文件系统沙盒

**2023 年全国总决赛一等奖**<br>
**队伍：** BoesFS<br>
**队员：** 杨大荣、林颀聪、孙赫辰

在无服务器计算场景中，不同函数需要访问的文件范围各不相同。BoesFS 利用命名空间隔离进程，在文件访问路径上运行 eBPF 程序，按访问控制列表或角色检查权限。管理者可以通过 eBPF Map 动态替换规则，记录访问行为并拒绝越权请求。

**关键词：** `无服务器计算` `eBPF` `文件访问控制`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（221 页）](report.pdf)
- [答辩稿 PDF](slides.pdf)
- [实验资料](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/images/%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C.png)
- [原图来源](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/images/BoesFS%E6%9E%B6%E6%9E%84.png)

> 答辩稿为静态 PDF，内嵌演示请看[原始幻灯片](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/boesfs%2B%E5%93%88%E5%B0%94%E6%BB%A8%E5%B7%A5%E4%B8%9A%E5%A4%A7%E5%AD%A6%EF%BC%88%E6%B7%B1%E5%9C%B3%EF%BC%89.pptx)。

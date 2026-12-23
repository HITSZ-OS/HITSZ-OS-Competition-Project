# 项目：BoesFS 文件系统沙盒

**关键成果：** 2023 年全国总决赛一等奖<br>
**队伍：** BoesFS<br>
**队员：** 杨大荣、林颀聪、孙赫辰<br>
**赛题：** [proj201：使用 eBPF 进行 serverless 场景下或 FUSE 文件系统的增强和性能优化](https://github.com/oscomp/proj201-ebpf-optimize)

在无服务器计算场景中，不同函数需要访问的文件范围各不相同。BoesFS 利用命名空间隔离进程，在文件访问路径上运行 eBPF 程序，按访问控制列表或角色检查权限。管理者可以通过 eBPF Map 动态替换规则，记录访问行为并拒绝越权请求。

**关键词：** `无服务器计算` `eBPF` `文件访问控制`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)

## 文件操作的权限判定

![BoesFS 项目图式](architecture.png)

命名空间限定隔离范围，权限规则决定进程可执行的文件操作。将规则放入 Map 后，策略更新无需重新编译整个沙盒。

例如，两个函数都需要读取同一份配置，但只有一个函数可以写入结果目录。分析一次写请求时，需要先确定发起进程所在的隔离环境，再结合目标路径和操作类型查找规则。这样可以分别验证允许读取和拒绝越权写入的行为。

## 实验与验证

**沙盒开启前后的多维性能测试**

团队报告 BoesFS 的性能开销约为 5% 至 7%。访问控制正确性另通过权限规则测试检查。

## 项目资料

- [技术报告（221 页）](report.pdf)
- [答辩稿 PDF](slides.pdf)
- [实验资料](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/images/%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C.png)
- [原图来源](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/images/BoesFS%E6%9E%B6%E6%9E%84.png)

> 答辩稿为静态 PDF，内嵌演示请看[原始幻灯片](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/boesfs%2B%E5%93%88%E5%B0%94%E6%BB%A8%E5%B7%A5%E4%B8%9A%E5%A4%A7%E5%AD%A6%EF%BC%88%E6%B7%B1%E5%9C%B3%EF%BC%89.pptx)。

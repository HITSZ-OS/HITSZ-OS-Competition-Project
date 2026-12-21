# Memory Is All You Check 内存异常检测

**2025 年全国总决赛一等奖**<br>
**队伍：** 我重生了这一世我要夺回属于我的OS赛冠军<br>
**队员：** 李紫剑、冯锦坤、郑旭晖

同一类内存错误在开发、测试和线上运行时能获得的线索并不相同。团队在开发阶段用符号执行检查潜在错误，在测试阶段利用静态分析结果减少运行时插桩，部署后再通过 eBPF 采样跟踪内存变化，识别可能持续增长的泄漏。

**关键词：** `内存安全` `符号执行` `静态分析`

[项目原gitlab仓库](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017)

## 项目资料

- [项目图式](architecture.png)
- [技术报告（108 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017/-/blob/main/image/dynamic_flowchart/all_benchmarks_performance.png)
- [原图来源](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017/-/blob/main/image/%E6%96%B0%E6%9E%B6%E6%9E%84.png)

> 队伍说明答辩稿另行提交，当前分支未收录。

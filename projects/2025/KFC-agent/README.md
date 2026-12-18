[2025 年](../)　 / 　[AI 系统](../../../#技术方向)　 / 　[历年项目](../../../)

# KFC-agent 内核故障修复

**2025 年全国总决赛一等奖**　　黑天鹅<br>
**参赛队员**　覃煜淮、岳亮、周健毅

[GitLab 原仓库](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140)　[技术报告（95 页）](report.pdf)　[答辩稿 PDF](slides.pdf)　[实验资料](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140/-/blob/main/pics/all_result-v2.png)

面对内核崩溃转储，开发者通常需要在调用栈、内核源码和历史修复记录之间反复查证。KFC-agent 在挂载 Linux 源码的容器中运行，让大模型分步追踪故障、查阅代码并提交补丁。智能体保留过往分析经验，为后续相似故障提供参考。

## 系统架构

![KFC-agent 原项目图示](architecture.png)

<sub>[查看原图](https://gitlab.eduxiji.net/T202518123995935/project2721707-303140/-/blob/main/pics/architecture.png)</sub>

崩溃栈上的文件不一定是实际修改点。智能体可以在隔离环境中反复查询调用关系和源码，根据工具返回的信息调整下一步操作。

## 实验与验证

**kbench，DeepSeek-V3，每题 4 个候选补丁**

团队报告的执行成功率为 60.22%，相同设置下 kGym 为 6.45%。执行成功并不等于补丁已经完全修复缺陷。

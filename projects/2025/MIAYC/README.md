[2025 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# Memory Is All You Check 内存异常检测

**2025 年全国总决赛一等奖**　　我重生了这一世我要夺回属于我的OS赛冠军<br>
**参赛队员**　李紫剑、冯锦坤、郑旭晖

[原始仓库](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017)　[技术报告（108 页）](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017/-/blob/main/MIAYC%E5%86%B3%E8%B5%9B%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3.pdf)　[设计图](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017/-/blob/main/image/%E6%96%B0%E6%9E%B6%E6%9E%84.png)　[实验资料](https://gitlab.eduxiji.net/T202518123996325/project2721707-304017/-/blob/main/image/dynamic_flowchart/all_benchmarks_performance.png)

同一类内存错误在开发、测试和线上运行时能获得的线索并不相同。团队在开发阶段用符号执行检查潜在错误，在测试阶段利用静态分析结果减少运行时插桩，部署后再通过 eBPF 采样跟踪内存变化，识别可能持续增长的泄漏。

## 核心流程

```mermaid
flowchart LR
    A["LLVM IR"] --> B["静态分析与风险标记"]
    B --> C["按风险插桩"]
    C --> D["线上 eBPF 采样"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

静态分析将风险信息传给动态检测器，动态阶段合并冗余检查。部署阶段改用采样，控制持续观测的成本。

## 实验与验证

**Juliet 内存错误测试集，动态检测器对比原始 ASan**

团队报告插桩数量减少 80%，同时准确率下降 5%。两项指标共同体现检测覆盖和运行开销之间的取舍。

> 队伍说明答辩稿另行提交，当前分支未收录。

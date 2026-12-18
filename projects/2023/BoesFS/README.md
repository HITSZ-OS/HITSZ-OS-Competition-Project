[2023 年](../)　 / 　[诊断与安全](../../../#技术方向)　 / 　[历年项目](../../../)

# BoesFS 文件系统沙盒

**2023 年全国总决赛一等奖**　　BoesFS<br>
**参赛队员**　杨大荣、林颀聪、孙赫辰

[原始仓库](https://gitlab.eduxiji.net/202318123111316/project1466467-176078)　[技术报告（221 页）](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/BoesFS%E8%AE%BE%E8%AE%A1%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E5%86%B3%E8%B5%9B%EF%BC%89.pdf)　[答辩稿（47 页）](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/boesfs%2B%E5%93%88%E5%B0%94%E6%BB%A8%E5%B7%A5%E4%B8%9A%E5%A4%A7%E5%AD%A6%EF%BC%88%E6%B7%B1%E5%9C%B3%EF%BC%89.pptx)　[设计图](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/images/BoesFS%E6%9E%B6%E6%9E%84.png)　[访问控制测试](https://gitlab.eduxiji.net/202318123111316/project1466467-176078/-/blob/main/images/%E8%AE%BF%E9%97%AE%E6%8E%A7%E5%88%B6%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C.png)

在无服务器计算场景中，不同函数需要访问的文件范围各不相同。BoesFS 利用命名空间隔离进程，在文件访问路径上运行 eBPF 程序，按访问控制列表或角色检查权限。管理者可以通过 eBPF Map 动态替换规则，记录访问行为并拒绝越权请求。

## 核心流程

```mermaid
flowchart LR
    A["函数进程"] --> B["命名空间隔离"]
    B --> C["eBPF 规则检查"]
    C --> D["放行或拒绝并审计"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

命名空间限定隔离范围，权限规则决定进程可执行的文件操作。将规则放入 Map 后，策略更新无需重新编译整个沙盒。

## 实验与验证

**沙盒开启前后的多维性能测试**

团队报告 BoesFS 的性能开销约为 5% 至 7%。访问控制正确性另通过权限规则测试检查。

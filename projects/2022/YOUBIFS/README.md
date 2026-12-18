[2022 年](../)　 / 　[文件系统](../../../#技术方向)　 / 　[历年项目](../../../)

# YOUBIFS 智能闪存文件系统

**2022 年全国总决赛二等奖**　　编译通过求求了<br>
**参赛队员**　黄浩、庞力源、董言昕

[原始仓库](https://gitlab.eduxiji.net/why/project788067-124640)　[技术报告（103 页）](https://gitlab.eduxiji.net/why/project788067-124640/-/blob/master/YOUBIFS%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3.pdf)　[答辩稿（36 页）](https://gitlab.eduxiji.net/why/project788067-124640/-/blob/master/Records/Report/%E5%8A%9F%E8%83%BD%E8%B5%9B%E9%81%932%E7%BB%84%E5%86%B3%E8%B5%9BPPT.pptx)　[设计图](https://gitlab.eduxiji.net/why/project788067-124640/-/blob/master/images/%E9%A1%B9%E7%9B%AE%E6%A1%86%E5%9B%BE.png)　[演示视频](https://gitlab.eduxiji.net/why/project788067-124640/-/blob/master/%E5%86%B3%E8%B5%9B%E8%A7%86%E9%A2%91%E6%BC%94%E7%A4%BA.mp4)

闪存设备的磨损程度会随使用时间变化，不同数据的可压缩性也有很大差异。YOUBIFS 在 UBIFS 上增加预压缩判断，动态调整压缩等级，并结合数据冷热与设备寿命选择纠错强度。团队通过注入不同数量的位错误，验证自适应纠错机制的恢复能力。

## 核心流程

```mermaid
flowchart LR
    A["数据写入"] --> B["预压缩判断"]
    B --> C["按冷热与寿命选择纠错强度"]
    C --> D["闪存存储"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

难以压缩的数据会消耗额外 CPU 时间，统一采用高强度纠错也会增加访问成本。团队分别根据可压缩性和设备磨损程度选择策略。

## 实验与验证

**人为注入 5、12、30 和 60 位错误**

团队报告四组测试中的自适应纠错均正常工作。实验针对指定的错误注入条件，实际设备还受磨损和错误分布影响。

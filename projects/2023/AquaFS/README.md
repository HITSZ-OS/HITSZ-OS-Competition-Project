[2023 年](../)　 / 　[文件系统](../../../#技术方向)　 / 　[历年项目](../../../)

# AquaFS 智能文件系统

**2023 年全国总决赛三等奖**　　RethinkFS<br>
**参赛队员**　李羿廷、梁鑫嵘

[原始仓库](https://gitlab.eduxiji.net/202318123111358/project1466467-176094)　[技术报告（81 页）](https://gitlab.eduxiji.net/202318123111358/project1466467-176094/-/blob/main/%E5%86%B3%E8%B5%9B%E6%8A%A5%E5%91%8A.pdf)　[架构说明](https://gitlab.eduxiji.net/202318123111358/project1466467-176094/-/blob/main/docs/%E7%A0%94%E7%A9%B6%E6%96%B9%E5%90%91/%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84.md)　[实验资料](https://gitlab.eduxiji.net/202318123111358/project1466467-176094/-/blob/main/README.assets/RAID5.png)

分区命名空间固态硬盘（ZNS SSD）对数据写入顺序有特殊要求。AquaFS 以 ZenFS 为原型，将存储管理功能拆分为独立模块，引入 RAID 分区策略，在数据冗余与额外写入量之间取舍。团队还设计了自动调参模块，探索不同访问负载下的数据布局。

## 核心流程

```mermaid
flowchart LR
    A["RocksDB 请求"] --> B["AquaFS 插件"]
    B --> C["分区与 RAID 布局"]
    C --> D["ZNS 存储设备"]
    classDef accent fill:#075577,color:#fff,stroke:#075577
    class C accent
```

将 RAID 策略放到分区层后，不同数据可以采用不同布局。团队分别检查正常状态下的读写和存储区域离线后的恢复。

## 实验与验证

**全盘及分区 RAID 模式下的 RocksDB 读写**

两种布局均通过读写测试。团队还将一个 zone 置为离线，验证了项目实现中的恢复逻辑。

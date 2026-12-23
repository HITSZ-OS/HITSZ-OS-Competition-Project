# 项目：AquaFS 智能文件系统

**关键成果：** 2023 年全国总决赛三等奖<br>
**队伍：** RethinkFS<br>
**队员：** 李羿廷、梁鑫嵘<br>
**赛题：** [proj117：实现一个更智能的 Flash 文件系统](https://github.com/oscomp/proj117-smart-flash-fs)

分区命名空间固态硬盘（ZNS SSD）对数据写入顺序有特殊要求。AquaFS 以 ZenFS 为原型，将存储管理功能拆分为独立模块，引入 RAID 分区策略，在数据冗余与额外写入量之间取舍。团队还设计了自动调参模块，探索不同访问负载下的数据布局。

**关键词：** `ZNS SSD` `ZenFS` `RAID`

[项目原gitlab仓库](https://gitlab.eduxiji.net/202318123111358/project1466467-176094)

## 分区布局与故障恢复

![AquaFS 整体架构，技术报告第 39 页图 21](architecture.png)

将 RAID 策略放到分区层后，不同数据可以采用不同布局。团队分别检查正常状态下的读写和存储区域离线后的恢复。

以一个存储区域离线为例，恢复过程需要先辨认哪些数据受到影响，再根据所在分区的冗余布局寻找可用数据。比较全盘和分区两种方案时，既要检查正常读写，也要验证失去一个区域后数据能否恢复。

## 实验与验证

**全盘及分区 RAID 模式下的 RocksDB 读写**

两种布局均通过读写测试。团队还将一个 zone 置为离线，验证了项目实现中的恢复逻辑。

## 项目资料

- [技术报告（81 页）](report.pdf)
- [实验资料](https://gitlab.eduxiji.net/202318123111358/project1466467-176094/-/blob/main/README.assets/RAID5.png)
- [设计说明](https://gitlab.eduxiji.net/202318123111358/project1466467-176094/-/blob/main/docs/%E7%A0%94%E7%A9%B6%E6%96%B9%E5%90%91/%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84.md)

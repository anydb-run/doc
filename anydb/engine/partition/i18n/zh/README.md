# anydb_partition

anydb 的声明式分区与物化视图层。

`RANGE`、`LIST`、`HASH` 与多层子分区共用一份分区目录。每个分区拥有独立的 `phys_table_id`，`DROP PARTITION` 只需销毁一个物理区间，耗时与历史行数无关。

分区裁剪不依赖 TiKV 尚未实现的 `TypePartitionTableScan`：规划器先按谓词裁剪，再把命中分区展开为有界并发的 `Append`。范围路由是连续边界上的二分查找，列表路由是一次规范化元组查找，哈希路由是一次取模查找。

跨分区 `UPDATE` 在源、目标物理表不同时禁止一阶段提交，统一走一条 Percolator 事务。物化视图支持原子换表全量刷新，以及基于唯一键外连接的最小集合并发刷新；CDC 增量维护只接受代数可维护的查询，并用 `SYS_IVM_LEASE` 单写者租约围栏多节点刷新。

## 使用

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // 命中一个分区时只发一次扫描；命中上万分区时窗口仍不超过预算。
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## 接口

### 分区目录

- `SchemeCfg`、`PartitionScheme::new`：声明分区键、策略与根表身份；构造时校验边界宽度、类型与重叠。
- `PartitionMeta`：分区名、逻辑表号、物理表号、可选的 `TierPolicy` 覆盖与生命周期状态。
- `PartitionDirectory::route`：按每一层的分区键路由到叶子分区，供 `INSERT`/`UPDATE` 使用。
- `PartitionDirectory::prune`：按 `PartPred` 裁剪，返回按范围顺序排列的叶子列表；`Detached` 分区自动排除。
- `PartitionDirectory::attach`、`create_default`：新增分区前扫描 `DEFAULT` 分区的存量行，命中新边界或显式分区时拒绝。
- `PartitionDirectory::set_tier_policy`：按分区覆盖表级策略；`Hash` 分区拒绝基于范围的自动分层。
- `begin_detach`、`poll_detach`、`drop_partition`：两阶段摘除；先拒绝新写入并等待该分区及其子树下每个叶子物理表的旧事务排空，再销毁这些物理表，失败后可重复调用。
- `PartitionDirectory::publication_identity`：`publish_via_partition_root` 为真时逻辑表号取根表，物理表号始终指向叶子分区。

### 扇出与有序早停

- `FanoutBudget`：包装 `kv/flow` 的自适应窗口，`max_in_flight` 决定单窗并发上限。
- `AppendPlan::execute`：按窗口提交扫描，宿主在窗口内并发执行，窗口数随分区数线性增长，同时在途扫描数保持有界。
- `OrderedAppendPlan`：当 `ORDER BY` 以完整范围分区键开头且没有残余过滤谓词时，按分区顺序扫描并提前终止；默认分区、非范围策略或非对齐排序自动退回普通 `Append`。短页未耗尽会被视为宿主违约。

### 跨分区行移动

- `MovePlan`：源/目标路径、两层分区键、旧行与新行及其索引项、需要复检的唯一约束。
- `move_row`：锁定旧行并校验其值与计划中的旧行一致，删除旧行与索引，校验目标边界与唯一约束，插入新行与索引，按 PostgreSQL 顺序触发 `BEFORE UPDATE`、`BEFORE/AFTER DELETE`、`BEFORE/AFTER INSERT` 与 `RETURNING`；`BEFORE UPDATE` 事件同时携带 OLD 与 NEW 值。锁定值不一致时返回 `40001`，避免移动已被并发修改的行。
- 源、目标物理表不同时 `MoveTxnReq::forbid_one_pc` 恒为真；后端仍返回一阶段提交时报错。
- `MoveHost`：事务内加锁、读写行与索引、唯一性探测、触发器的 `!Send` 宿主角。

### 物化视图

- `MatView::new_without_data`：创建未填充视图；此时并发刷新返回 `55000`，全量刷新会标记为已填充。
- `refresh_full`：原子交换 `phys_table_id`，随后一次 `unsafe_destroy_range` 回收旧表。
- `refresh_concurrently`：要求视图已填充且存在非部分、简单列的唯一索引，且快照表不能就是当前可见表；按唯一键做 `IS NOT DISTINCT FROM` 外匹配，只提交 `DELETE`/`UPDATE`/`INSERT` 的最小集合。宿主须以同一快照读取两份数据，并用 `expected_phys_table_id` 拒绝过期差异。
- `validate_concurrent`：未填充或无合适唯一索引时返回 `55000`。
- `MatViewHost`：换表、快照扫描与单事务差异应用的宿主角。

### 增量维护与租约

- `ViewShape::eligibility`：接受单表过滤投影、有界 PK/FK 内连接与 `COUNT`/`SUM`/`AVG`；拒绝 `MIN`、`MAX`、`DISTINCT`、窗口函数。
- `action_for`：可维护视图的增删改返回 `Delta`；`TRUNCATE`、`ALTER` 以及不可维护视图一律回退 `FullRefresh`。
- `ivm_lease_key`：租约行位于 `SYS_IVM_LEASE`，键为租户、数据库与视图。
- `acquire`、`renew`、`mark_applied`、`release`：比较并写；`acquire` 拒绝 `LEASE_NO_OWNER` 哨兵（返回 `22023`），过期租约以更高 epoch 接管，旧写者在下一次写入时被围栏。delta 应用与 `applied_ts` 推进必须在同一宿主事务内完成，或由 delta 自身保证幂等。

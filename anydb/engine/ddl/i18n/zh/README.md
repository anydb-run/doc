# anydb_ddl

anydb 的在线 DDL 与物化视图刷新层。

`DdlJob` 按 `hash64(org_id)` 分散到 `SYS_DDL_JOB` 的多个分片，不同组织的 `CREATE`、`ALTER`、`DROP` 各走各的键，没有全局锁，也没有热点行。

`TRUNCATE` 在一个目录事务里分配新的物理表号，`DROP TABLE` 在同一事务里摘除表描述，退休的物理区间（行与全部二级索引条目）写入 GC 队列。区间销毁由 `GcQueue::drain` 与 `GcQueue::advance_and_drain`（也通过 `anydb_runtime::runtime::advance_gc` 暴露）驱动：仅当 GC 安全点越过 `drop_ts` 后才调用 `KvStore::delete_range`，因此前台耗时与表大小无关。

`CREATE INDEX` 按 `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` 四阶段推进：`WriteOnly` 起新写入维护索引，`WriteReorg` 期间按有界事务回填存量行，只有 `Public` 对优化器可见，每个阶段的进度都写入 `SYS_DDL_JOB`。

`ADD COLUMN DEFAULT <常量>` 只更新 `ColumnMeta::default_val` 并递增 `table_version`；读取端按默认值补列，无需扫描。`random()`、序列等易变默认值改为有界批次回填。

`ALTER TABLE` 只重写目录描述与 OID 映射，禁止改变物理表号；改变物理身份必须使用 `TRUNCATE`。

表闪回（`DdlExecutor::flashback_shared`）以排他持久表锁围栏并发 DML，并在数据与系统两个 keyspace 上以每次调用唯一的 GC Barrier 固定 `target_ts` 的安全点；回读安全点确认生效后，用有界差异事务恢复行与全部二级索引。`target_ts` 必须早于当前时间且不低于 GC 安全点。

物化视图支持原子换表全量刷新，以及基于唯一键外连接的并发刷新。并发刷新按唯一键分页读取两侧快照，按有界事务提交最小差异，不把任一快照整体读入内存。CDC 增量维护只接受代数可维护的查询，并用 `SYS_IVM_LEASE` 单写者租约围栏多节点刷新。

所有目录写入与其 `commit_ts` 同事务提交，CDC 观察到的结构变更与 DML 严格按提交顺序排列。

## 使用

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_mock_kv::spi::MemKvStore;

async fn demo(
  store: MemKvStore,
  queue: DdlQueue<MemKvStore>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(store, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // 同一组织的 DDL 串行，其他分片不受影响。
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## 接口

### 分片队列

- `DdlQueue::new`、`shard_of`：按组织散列到固定分片。
- `DdlQueue::submit`、`next`、`pending`、`complete`：写入、读取与删除分片内的任务。
- `DdlQueue::try_lease`：租用单个分片；不同分片可以同时被租用。

### 表重建与回收

- `DdlExecutor::truncate_table`：分配新的物理表号，递增 `table_version`，返回覆盖退休物理区间的 GC 任务。
- `DdlExecutor::drop_table`：摘除表描述与 OID 映射，并登记全部区间。
- `DdlExecutor::alter_table`：递增表版本并原子重写描述与 OID 映射；物理身份变化会被拒绝。
- `DdlExecutor::create_index`：在线建索引，返回最终描述、回填行数、`job_id` 与分片；失败时把任务标记为 `Failed`，已提交的阶段可据此续跑。
- `DdlOutcome.reset_byte_li` / `ResetTableByte`：`DROP`、`TRUNCATE` 在提交时清零对应表的逻辑字节计数，计费侧无需等待漂移对账。
- `GcQueue::enqueue`、`drain`、`advance_and_drain`：仅在安全点越过 `drop_ts` 后删除区间。
- `GcQueue::acquire_lease`：通过目录行的比较并写获取或续租；并发竞争时只有一个核心成功，过期租约用更高 `lease_epoch` 围栏。
- `prefix_next`、`table_range`：无溢出的区间上界，`i64::MAX` 时结束于 `b'u'`。

### 列与恢复

- `DdlExecutor::add_column`：常量默认值直接写目录；易变默认值返回 `BackfillJob`。
- 索引回填用 `loser_tree` 按键和值归并有序段。每段只需保留当前候选项，相同条目按段顺序输出。
- `DdlExecutor::run_backfill`：在表区间上按批次重写存量行；请求带 `not_fill_cache` 与 `internal_ddl` 来源，写冲突时缩小批次重试，循环间协作让出调度，整体受 `TimeoutBudget` 约束。
- `DdlExecutor::flashback_shared`：以排他持久表锁围栏并发 DML，用唯一 GC Barrier 固定 `target_ts` 的安全点，并以有界差异事务恢复行与全部二级索引。
- `load_table`：按目录对象键读取最新表描述。

### 物化视图与增量维护

- `MatView`：视图标识、名称、可见物理表、单调刷新代数、是否已填充与候选唯一索引列表；`MatView::new` 创建已填充视图，`MatView::new_without_data` 创建未填充视图。
- `UniqueIndex`、`UniqueIndexSpec`：并发刷新所需的唯一索引描述；只有有效、非部分、非延迟、非表达式的简单列唯一索引可用于差异匹配。
- `validate_concurrent`：拒绝未填充视图或缺少合适唯一索引的并发刷新，返回 `55000`。
- `refresh_full`：原子交换 `phys_table_id`，把旧表区间交给 `DestroyHost` 延迟回收，并推进刷新代数。
- `refresh_concurrently`：按唯一键分页读取新旧快照，以有界事务提交最小差异；`begin_refresh` 先占用按视图的刷新围栏，第二个并发刷新直接收到 `RefreshEpochChanged`，中途失败则释放围栏并标记视图需要全量重载，避免可见表停留在无标记的半刷新状态。
- `MatViewHost`：换表、共享读时间戳、分页快照扫描、单事务差异应用、刷新围栏占用与失败释放的宿主角；差异应用必须校验 `expected_phys_table_id` 与 `expected_refresh_epoch`。
- `ViewShape`、`action_for`：判断查询是否可增量维护；单表过滤投影、有界主外键内连接与 `COUNT`/`SUM`/`AVG` 生成 `Delta`，其余情况回退全量刷新。
- `ivm_lease_key`：增量维护租约位于 `SYS_IVM_LEASE`，键由组织、数据库与视图组成。
- `acquire`、`renew`、`mark_applied`、`release`：以比较并写维护租约；`acquire` 拒绝零所有者哨兵（返回 `22023`），过期租约以更高 epoch 接管，旧写者在下一次写入时被围栏。

### 在事务中修改列类型

`prepare_type_change` 检查表身份、版本、列顺序与状态，并生成调度租约的条件变更。调用方在改写行的同一事务中读取表描述和租约，提交时一起写入目录、模式版本及变更记录。仍有效的租约会阻止改列。没有租约时也须校验其缺失状态，防止调度任务在检查后抢先启动。

同一语句可以追加无需后台任务的公开列。需要后台回填或退列的操作另有生命周期，不得将其当成普通的列类型替换。

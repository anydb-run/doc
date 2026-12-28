# anydb_autoid

anydb 的自适应自增 ID 分配与有界内存窗口。

每条序列在内存保留一段已领取的 ID，普通插入不再访问 KV 存储；窗口耗尽时才用一次条件更新领取下一段。步长从 8 起步，若在 1 分钟内耗尽则翻倍，空闲超时后按实际用量收缩，既让批量插入保持少量 RPC，也把重启或驱逐后的空洞压到很小。

窗口存放在固定容量的 LRU 中，单核最多常驻 `65536` 条序列，因此组织数量增长不会推高堆内存。

## 使用

以下示例结合测试支撑夹具中的内存存储 `MemAutoIdStore` 演示有界窗口与回退接口：

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 冲突重试未消费的最后一个 ID 时原位回收，不留空洞。
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // 多行 INSERT 一次领取连续区间。
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` 由调用方传入，测试可精确控制 TTL 边界；生产环境用单调毫秒时钟。

## 接口

### 窗口与步长

- `AutoIdKey`：由 `AutoIdKey::system(kind, org_id, db_id)` 或 `AutoIdKey::column(org_id, db_id, table_id, col_id)` 构造；列序列把 31 位表号与 32 位列号编码进 `seq_id`，系统标识域用最高位标记。`from_raw(org_id, db_id, seq_id)` 从 `SYS_AUTOID` 解出的三元组重建同一个键。
- `AutoIdKind`：`Int2` / `Int4` / `Int8` 对应 SQL 序列；`Oid`、`PhysTable`、`Org`、`Database`、`Schema`、`Table`、`Scope`、`View`、`Sequence`、`RowId`、`GinDoc`、`GcTask`、`DdlJob` 对应集群全局标识域。
- `AutoIdCfg`：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- 冷启动 `step = 8`；窗口在 TTL 内耗尽则 `step = (step * 2).min(max_step)`。
- TTL 过期但窗口未耗尽时丢弃剩余 ID：未消费或空闲超过两个 TTL 重置为 8；已消费过半保持原步长，避免阈值附近振荡；否则按 `used.next_power_of_two()` 收缩一级。
- 每次领取都按 `type_max - current` 钳制，绝不超过列类型上限；真正耗尽后返回 `AutoIdErr::Overflow`，SQLSTATE 为 `22003`。

### 有界缓存

- `BoundedAutoIdCache`：`hio_slab::Slab` 槽位、侵入式 `u32` 双向链表与 `ihash::HashMap` 索引；命中、插入、淘汰均为 O(1)。
- 注册 `hio::try_register_reclaim`，内存压力时裁到半容量；`reclaim(target_cnt)` 可主动裁剪。
- `sweep_expired(now_ms)` 清理空闲窗口；`invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` 用于 DROP 与远端 DDL 失效，`clear()` 清空全量缓存。
- 同一热键的并发分配经本地 `SingleFlight` 合并为一次存储 RPC，等待者共享新窗口。

### 批量与生命周期

- `alloc_batch(key, kind, count, now_ms)`：缓存余量足够时直接切分；不足时按 `step.max(count.next_power_of_two()).max(count)` 单次领取，保证返回连续区间且严格递增；类型余量不足时返回 `Overflow`，并保留缓存中剩余 ID 供单行分配。
- `try_rollback_last(key, allocated_id)`：仅当该 ID 仍是本地窗口最后一个已交付值时回退 `next`，供 `ON CONFLICT` 重试使用。
- `rebase(key, kind, min_next_val, now_ms)`：单调推进存储水位，并用返回水位同步本地窗口；显式 `INSERT`、`setval`、`RESTART` 之后不会碰撞。本地窗口末端同步抬高到水位，到达类型上限后不再发起无谓的存储请求。

### 存储

- 键为 `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`。
- `KvAutoIdStore`：在 `SYS_AUTOID` 上按同一 `start_ts` 先读后写，缺失行使用 `Assertion::NotExist`，存在行使用 `Assertion::Exist`；冲突后按 1–16 毫秒的有界抖动退避重试，最多 16 轮，耗尽返回 `40001`。
- `AutoIdStore::fetch_add`：把调用方的语句 `TimeoutBudget` 传入读、预写与提交，在每轮开始前检查截止时间，超时返回 `57014`。
- `MemAutoIdStore`（位于 `tests/support/mod.rs`）：单线程内存测试实现，供单元测试与确定性退避验证使用；`pause_next_fetch()` 是仅测试夹具暴露的注入钩子。
- `SysIdAllocator`：在同一个自适应窗口缓存之上提供表、模式、视图、序列、OID、行号、GIN 文档号、GC 任务号与 DDL 作业号分配；所有无状态节点共享同一水位行。

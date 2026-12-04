# anydb_catalog

anydb 的无限 `u64` 目录、双模式物理布局与毫秒级失效。

`TenantId -> DatabaseId -> SchemaId -> TableId` 四级命名空间没有上限，元数据存放在 `phys_table_id` 为 `1..=1023` 的保留系统表里，按需点查单个对象，常驻内存只与热点表数量相关。

目录同时支持两种物理形态：Mode A 让多个逻辑表共享一个模板物理表，用全局唯一的 `scope_id` 做前导隔离；Mode B 为每张表分配独立的 `phys_table_id`。DDL 提交后由 CDC 元数据流广播定长失效消息，各 SQL 核精确淘汰单条缓存，不做全量重建。

## 使用

```rust
use anydb_base::{DatabaseId, TenantId};
use anydb_catalog::{CatalogCache, ShardedIdAllocator, TableMeta};

async fn create_table(tikv: &impl anydb_kv::KvClient) -> anydb_catalog::Result<i64> {
  // 每个核绑定自己的分片，标识严格不交。
  let alloc = ShardedIdAllocator::new(3)?;
  let phys = alloc.next_phys_table_id(tikv).await?;

  // 用户 OID 从 16384 起，每个数据库独立计数。
  let _oid = alloc
    .next_oid(tikv, TenantId::new(7), DatabaseId::new(9))
    .await?;
  Ok(phys)
}

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

## 接口

### 命名空间与系统表

- `SYS_META_DB`、`SYS_META_SCHEMA`、`SYS_META_OBJ`：按 `(tenant, database, schema, table)` 组织点查行。
- `SYS_META_OID`：`(tenant, database, oid) -> obj_key` 反向查找；`1..=16383` 固定留给内置引导对象，用户对象从 `16384` 开始。
- `SYS_ID_GEN`：分片标识水位。
- 元数据/CDC 区间收窄为 `[SYS_META_DB, 64)`：`SYS_SSI_EPOCH=7`、`SYS_DDL_JOB=8`、`SYS_COLD_MANIFEST=9`、`SYS_NOTIFY_LOG=10`、`SYS_REPL_SLOT=11`、`SYS_REPL_SNAPSHOT=12`、`SYS_IVM_LEASE=13`、`SYS_META_ROLE=14`；`is_meta_key` 只认这一段。
- 非 CDC 系统区 `[128, 1024)`：`SYS_USAGE_CURRENT=128`、`SYS_USAGE_BUCKET=129`、`SYS_USAGE_TABLE=130`、`SYS_USAGE_LEASE=131`、`SYS_STATS=132`、`SYS_AUTOID=133`；`is_system_key` 覆盖整段，键编解码以 `tenant_id_be || db_id_be || ... || node_id` 结尾，支持无锁按节点更新。
- `SYS_AUTOID`：自增窗口水位，键为 `(tenant, database, seq)`；`autoid_tenant_prefix` / `autoid_tenant_end` 给出按租户清理的精确区间。
- `SYS_GC_LEASE`：每 Keyspace GC 协调者的租约。`Catalog::compare_and_put_gc_lease` 以同一 `start_ts` 的先读后写做比较并写，缺失行走 `Assertion::NotExist`，防止两个核心同时抢占同一租约。

所有系统表都遵循 `b't' || encode_i64(id) || b"_r"`，可直接使用 TiKV 事务、Row v2 与 CDC。目录写入优先使用一阶段提交；当 `one_pc_commit_ts` 非零时不再补发 `Commit`。两阶段提交取 `tso` 与 `min_commit_ts` 的较大值，提交失败会尽力回滚锁，避免残留事务；标识水位冲突则在有限轮次内重试。

### 双模式物理布局

- `TableMeta::scope_id` 为 `Some` 时是 Mode A：前导 `Datum::U64` 编码为 `[0x04, u64_be(scope_id)]`，`scope_range` 给出 `[scope, scope + 1)` 的精确边界。
- `scope_id` 为 `None` 时是 Mode B：`phys_table_id` 位于 `1024..=i64::MAX`。
- `ShardedIdAllocator` 以 `(seq << 10) | shard_id` 生成标识，一次预领 256 个；分片耗尽返回错误，不会回绕。水位更新遇到并发冲突时按固定上限重试，每次使用新的 `start_ts`。

### 缓存与失效

- `BoundedLru`：`hio_slab::Slab` 槽位加侵入式双向链表，命中、插入、淘汰均为 O(1)；通过 `hio::try_register_reclaim` 在空闲或退出时回收一半槽位。
- `OidWindowMap`：每库 OID 窗口同样采用 `Slab` + 侵入式 LRU + `ihash` 索引，默认容量 `65536` 并带空闲 TTL；`reclaim(target_cnt)` 可在内存压力下立即裁剪，租户总数不再影响目录常驻内存。
- `CatalogInvalidation`：只含五个 `u64` 的 `Copy` 消息，可经 `hio` mesh 跨核广播；`CatalogCache::apply_invalidation` 只淘汰目标表。
- `MetaStream::invalidation`：把 `[t{1}_r, t{1024}_r)` 内的 CDC 事件投影为失效消息。

### 元数据模型

- `TableMeta`：`pg_oid`、`phys_table_id`、`scope_id`、`temporary`、`unlogged`、`replica_identity`、`relallfrozen`、`table_version`、列、约束与索引。
- `ColumnMeta`：`col_id >= 1`，`default_val` 支持 Row v2 零重写补列，`attgenerated` 区分普通、存储生成与虚拟生成列。
- `ConstraintMeta`：支持 PostgreSQL 17+ 的一等 `NOT NULL` 约束（`contype = 'n'`）以及 `conenforced`、`conperiod`。
- `IndexMeta`：保存序号表达式字节、`nulls_not_distinct`、`INCLUDE` 列与在线状态。
- `TenantMeta`：`timeout_ceiling` 是租户顶层权威，`max_conn` 限制租户连接数（`0` 为不限），`require_tls` 按租户强制 TLS。
- `DatabaseMeta`：除库名、所有者与排序信息外，新增 `timeout_ceiling` 与 `max_conn`，写入时不得宽于所属租户。
- `RoleMeta`：按 `(tenant_id, role_id)` 存储、`(tenant_id, name)` 建名称索引；包含 `scope`、`allowed_db_id`、登录与建库/建角色/审计/复制标志、`conn_limit`、`rolvaliduntil`、SCRAM 校验子与 `timeout_ceiling`。不同租户可各自拥有 `app`、`readonly` 等同名角色。
- `Catalog::update_tenant` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：写入时校验子层不宽于租户，越界返回 SQLSTATE `42501`，同租户同名角色返回 `42710`；创建与改名以不存在断言保证名称索引唯一，删除与改名同步维护名称索引。
- `TableMeta.tier_policy`：冷热分层与写策略，旧值升级后为 `HOT_ONLY`。
- `DatabaseMeta`：补齐 `db_id`、`owner_role_id`、`datlocale`、`datlocprovider`、`encoding`、`collate`、`ctype`。
- 编码格式升为 `FORMAT_V3`：`TenantMeta` 追加 `max_conn`，`DatabaseMeta` 追加 `timeout_ceiling` 与 `max_conn`，并新增角色、名称索引与成员标志编解码；解码仍接受 `FORMAT_V1`、`FORMAT_V2` 并补默认值。

# anydb_catalog

anydb 的无限 `u64` 目录、双模式物理布局与毫秒级失效。

`TenantId -> DatabaseId -> SchemaId -> TableId` 四级命名空间没有上限，元数据存放在 `phys_table_id` 为 `1..=1023` 的保留系统表里，按需点查单个对象，常驻内存只与热点表数量相关。

目录同时支持两种物理形态：Mode A 让多个逻辑表共享一个模板物理表，用全局唯一的 `scope_id` 做前导隔离；Mode B 为每张表分配独立的 `phys_table_id`。DDL 提交后由 CDC 元数据流广播定长失效消息，各 SQL 核精确淘汰单条缓存，不做全量重建。

## 使用

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

全局标识统一由 `anydb_autoid::SysIdAllocator` 分配，目录层不再持有本地分配器。

## 接口

### 命名空间与系统表

- `SYS_META_DB`、`SYS_META_SCHEMA`、`SYS_META_OBJ`：按 `(tenant, database, schema, table)` 组织点查行。
- `SYS_META_OID`：`(tenant, database, oid) -> obj_key` 反向查找；`1..=16383` 固定留给内置引导对象，用户对象从 `16384` 开始。
- CDC 元数据区间为 `[SYS_META_DB, 64)`，包含库、模式、对象、反向 OID、角色表与租户系统表；`meta_stream_range` 用九字节表前缀作边界，同时覆盖 `_r` 行空间与 `_i` 索引空间。
- 协调表位于 `[64, 71]`：`SYS_SCHEMA_VER=64`、`SYS_SCHEMA_DIFF=65`、`SYS_NODE_LEASE=66`、`SYS_DDL_LEASE=67`、`SYS_ADVISORY_LOCK=68`、`SYS_SUB_LEASE=69`、`SYS_CANCEL_SIGNAL=70`、`SYS_CONN_LEASE=71`；高频的 `SYS_SSI_EPOCH=72`。它们都不进入 CDC 元数据流。
- 非 CDC 系统区 `[128, 1024)`：`SYS_USAGE_CURRENT=128`、`SYS_USAGE_BUCKET=129`、`SYS_USAGE_TABLE=130`、`SYS_USAGE_LEASE=131`、`SYS_STATS=132`、`SYS_AUTOID=133`；`is_system_key` 覆盖整段，键编解码以 `tenant_id_be || db_id_be || ... || node_id` 结尾，支持无锁按节点更新。
- `SYS_AUTOID`：自增窗口水位，键为 `(tenant, database, seq)`；`autoid_tenant_prefix` / `autoid_tenant_end` 给出按租户清理的精确区间。
- `SYS_GC_LEASE`：每 Keyspace GC 协调者的租约。持有者是 128 位进程唯一标识，过期时间取 PD TSO 物理毫秒；`Catalog::acquire_gc_lease` 用同一个 `start_ts` 完成读取、过期判定与 CAS 写入，缺失行走 `Assertion::NotExist`。
- `SYS_NODE_LEASE`：节点心跳，记录节点编号、租约持有者、已应用的 schema 版本与最老活跃事务 `start_ts`。

所有系统表都遵循 `b't' || encode_i64(id) || b"_r"`，可直接使用 TiKV 事务、Row v2 与 CDC。目录与自增层共用同一个提交内核：单区域且键数不超过上限时尝试一阶段提交；命中 `already_committed_ts` 直接成功；一阶段未决时只读探测主键状态；进入第二阶段后不再对副键发回滚。

### 双模式物理布局

- `TableMeta::scope_id` 为 `Some` 时是 Mode A：前导 `Datum::U64` 编码为 `[0x04, u64_be(scope_id)]`，`scope_range` 给出 `[scope, scope + 1)` 的精确边界。
- `scope_id` 为 `None` 时是 Mode B：`phys_table_id` 位于 `1024..=i64::MAX`。
- 物理表、模式、视图、序列、OID、行号、GIN 文档号、GC 任务号与 DDL 作业号统一由 `anydb_autoid` 的无状态单调窗口分配，所有计算节点共享同一水位行。

### 缓存与失效

- `BoundedLru`：`hio_slab::Slab` 槽位加侵入式双向链表，命中、插入、淘汰均为 O(1)；槽位表与索引按需增长，空闲回收时裁剪并释放容器。
- `CatalogCache` 保存 `Rc<TableMeta>` 与方言扩展，命中零拷贝；`get_cached` 直接返回共享条目。
- `CatalogInvalidation`：只含五个 `u64` 的 `Copy` 消息，可经 `hio` mesh 跨核广播；`table_id == 0` 表示清空整个缓存，其余只淘汰目标表。`apply_invalidation` 只借用 `&self`。
- `MetaStream::invalidation`：把九字节元数据区间内的 CDC 事件投影为失效消息，非元数据键零分配跳过。

### 元数据模型

- `TableMeta`：`pg_oid`、`phys_table_id`、`scope_id`、`temporary`、`unlogged`、`replica_identity`、`relallfrozen`、`table_version`、列、约束与索引。
- `ColumnMeta`：`col_id >= 1`，`default_val` 支持 Row v2 零重写补列，`attgenerated` 区分普通、存储生成与虚拟生成列。
- `ConstraintMeta`：支持 PostgreSQL 17+ 的一等 `NOT NULL` 约束（`contype = 'n'`）以及 `conenforced`、`conperiod`。
- `IndexMeta`：保存序号表达式字节、`nulls_not_distinct`、`INCLUDE` 列与在线状态。
- `TenantMeta`：`timeout_ceiling` 是租户顶层权威，`max_conn` 限制租户连接数（`0` 为不限），`require_tls` 按租户强制 TLS。
- `DatabaseMeta`：除库名、所有者与排序信息外，新增 `timeout_ceiling` 与 `max_conn`，写入时不得宽于所属租户。
- `RoleMeta`：按 `(tenant_id, role_id)` 存储、`(tenant_id, name)` 建名称索引；包含 `scope`、`allowed_db_id`、登录与建库/建角色/审计/复制标志、`conn_limit`、`rolvaliduntil`、SCRAM 校验子与 `timeout_ceiling`。不同租户可各自拥有 `app`、`readonly` 等同名角色。
- `Catalog::update_tenant` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：写入时校验子层不宽于租户，越界返回 SQLSTATE `42501`，同租户同名角色返回 `42710`；创建与改名以不存在断言保证名称索引唯一，删除与改名同步维护名称索引。
- `TableMeta.tier_policy`：冷热分层与写策略，默认 `HOT_ONLY`。
- `DatabaseMeta`：补齐 `db_id`、`owner_role_id`、`datlocale`、`datlocprovider`、`encoding`、`collate`、`ctype`。
- 编码只有一种规范紧凑格式：固定核心字段后接可选方言 TLV 尾。数组列同时保留具体 `*Array` 与 `AnyArray + elem_type` 两种表示，`elem_type` 无损往返。
- 所有复合写操作在同一 `start_ts` 内完成读取校验与预写；`register_table` 写入前记录观察到的失效水位，提交后按新鲜度回填缓存。

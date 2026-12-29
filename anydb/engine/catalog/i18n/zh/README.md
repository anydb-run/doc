# anydb_catalog

anydb 的无限 `u64` 目录、单轨 `phys_table_id` 物理布局与毫秒级失效。

`OrgId -> DatabaseId -> SchemaId -> TableId` 四级命名空间没有上限。元数据存放在保留系统表中，其 `phys_table_id` 范围为 `1..=1023`。单个对象按需点查，常驻内存只与热点表数量相关。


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

- `SYS_META_DB`、`SYS_META_SCHEMA`、`SYS_META_OBJ`：按 `(org, database, schema, table)` 组织点查行。
- `SYS_META_OID`：`(org, database, oid) -> obj_key` 反向查找。`1..=16383` 固定留给内置引导对象，用户对象从 `16384` 开始。
- CDC 元数据区间为 `[SYS_META_DB, 64)`，包含库、模式、对象、反向 OID、角色表与组织系统表。`meta_stream_range` 用九字节表前缀作边界，同时覆盖 `_r` 行空间与 `_i` 索引空间。
- 协调表位于 `[64, 96)`：`SYS_SCHEMA_VER=64`、`SYS_SCHEMA_DIFF=65`、`SYS_NODE_LEASE=66`、`SYS_DDL_LEASE=67`、`SYS_ADVISORY_LOCK=68`、`SYS_SUB_LEASE=69`、`SYS_CANCEL_SIGNAL=70`、`SYS_GC_LEASE=73`、`SYS_DDL_JOB=74`、`SYS_COLD_MANIFEST=75`、`SYS_NOTIFY_LOG=76`、`SYS_IVM_LEASE=77`、`SYS_REPL_SLOT=78`、`SYS_REPL_SNAPSHOT=79`。它们都不进入 CDC 元数据流。
- 非 CDC 系统区：运行时表占 `[128, 192)`，包含 `SYS_STATS=132`、`SYS_AUTOID=133`、`SYS_GC_TASK=134`、`SYS_HNSW_INTENT=135`；用量表占 `[192, 256)`，包含 `SYS_USAGE_RAW_HOURLY=198`、`SYS_USAGE_DB_SUMMARY=201`、`SYS_USAGE_META_LEDGER=202`、`SYS_USAGE_USER_SUMMARY=203`、`SYS_USAGE_ORG_SUMMARY=204`，以及开区间终点 `SYS_USAGE_TABLE_END=205`。`is_system_key` 覆盖整段。键编解码以 `org_id_be || db_id_be || ... || node_id` 结尾，支持无锁按节点更新。
- 用量表在 `anydb_usage` 中使用时间优先布局：`SYS_USAGE_RAW_HOURLY` 的键为 `hour || org || db || user || node || epoch`，`SYS_USAGE_META_LEDGER` 为 `hour || org || db || node || epoch`，`SYS_USAGE_DB_SUMMARY` 为 `org || db`，`SYS_USAGE_USER_SUMMARY` 为 `org || user || month`，`SYS_USAGE_ORG_SUMMARY` 为 `org || month`。
- `SYS_AUTOID`：自增窗口水位，键为 `(org, database, seq)`。`autoid_org_prefix` / `autoid_org_end` 给出按组织清理的精确区间。
- `SYS_GC_LEASE`：每 Keyspace GC 协调者的租约。持有者是 128 位进程唯一标识，过期时间取 TSO 物理毫秒；`Catalog::acquire_gc_lease` 用同一个 `start_ts` 完成读取、过期判定与 CAS 写入，缺失行走 `Assertion::NotExist`。
- `SYS_NODE_LEASE`：节点心跳，记录节点编号、租约持有者、已应用的 schema 版本与最老活跃事务 `start_ts`。

所有系统表都遵循 `b't' || encode_i64(id) || b"_r"`，可直接使用 KV 事务、Row v2 与 CDC。目录与自增层共用同一个提交内核：单分片且键数不超过上限时尝试一阶段提交；命中 `already_committed_ts` 直接成功；一阶段未决时只读探测主键状态；进入第二阶段后不再对副键发回滚。

### 物理布局

- 每张表、每个二级索引与每个 GC 区间都只通过 `phys_table_id` 寻址，没有模板表模式或 `scope_id` 分支。物理表、模式、视图、序列、OID、行号、GIN 文档号、GC 任务号与 DDL 作业号统一由 `anydb_autoid` 的无状态单调窗口分配，所有计算节点共享同一水位行。

### 缓存与失效

- `BoundedLru`：`hio_slab::Slab` 槽位加侵入式双向链表，命中、插入、淘汰均为 O(1)；槽位表与索引按需增长，空闲回收时裁剪并释放容器。
- `CatalogCache` 保存 `Rc<TableMeta>` 与方言扩展，命中零拷贝；`get_cached` 直接返回共享条目。
- `CatalogInvalidation`：只含五个 `u64` 的 `Copy` 消息，可经 `hio` mesh 跨核广播；`table_id == 0` 表示清空整个缓存，其余只淘汰目标表。`apply_invalidation` 只借用 `&self`。
- `MetaStream::invalidation`：把九字节元数据区间内的 CDC 事件投影为失效消息，非元数据键零分配跳过。

### 元数据模型

- `ColumnMeta`：`col_id >= 1`，`default_val` 支持 Row v2 零重写补列，`attgenerated` 区分普通、存储生成与虚拟生成列。
- `ConstraintMeta`：支持 PostgreSQL 17+ 的一等 `NOT NULL` 约束（`contype = 'n'`）以及 `conenforced`、`conperiod`。
- `ForeignKeyMeta.parent_oid` 保存分区外键的直接父约束编号，本地外键留空。父子约束可分别改名。分离分区时，子表外键转为本地约束，目录在同一事务中发布父表与子表各自的变更记录。
- `IndexMeta`：保存序号表达式字节、`nulls_not_distinct`、`INCLUDE` 列与在线状态。
- `OrgMeta`：`timeout_ceiling` 是组织级权威上限，`max_conn` 限制组织连接数（`0` 为不限），`require_tls` 按组织强制 TLS。
- `DatabaseMeta`：除库名、所有者与排序信息外，还包含 `timeout_ceiling` 与 `max_conn`，写入时不得超过所属组织的限制。
- `RoleMeta`：按 `(org_id, role_id)` 存储、`(org_id, name)` 建名称索引；包含 `scope`、`allowed_db_id`、登录与建库/建角色/审计/复制标志、`conn_limit`、`rolvaliduntil`、SCRAM 校验子与 `timeout_ceiling`。不同组织可各自拥有 `app`、`readonly` 等同名角色。
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`：写入时校验子层上限不超过组织上限，越界返回 SQLSTATE `42501`，同组织同名角色返回 `42710`；创建与改名以不存在断言保证名称索引唯一，删除与改名同步维护名称索引。
- `TableMeta`：携带 `org_id`、`db_id`、`schema_id`、`table_id`、`name`、`pg_oid`、`phys_table_id`、`temporary`、`unlogged`、`replica_identity`、`replica_identity_index_id`、`relallfrozen`、`table_version`、`identity_col`、`column_li`、`constraint_li`、`foreign_key_li`、`index_li`、`tier_policy`、`rls`、`force_rls` 与 `owner`；`phys_table_id` 是唯一物理地址，`tier_policy` 默认 `HOT_ONLY`。
- `DatabaseMeta`：补齐 `db_id`、`owner_role_id`、`datlocale`、`datlocprovider`、`encoding`、`collate`、`ctype`。
- 编码只有一种规范紧凑格式：固定核心字段后接可选方言 TLV 尾。数组列同时保留具体 `*Array` 与 `AnyArray + elem_type` 两种表示，`elem_type` 无损往返。
- 所有复合写操作在同一 `start_ts` 内完成读取校验与预写；`register_table` 写入前记录观察到的失效水位，提交后按新鲜度回填缓存。

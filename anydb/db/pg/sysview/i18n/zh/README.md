# anydb_sysview

PostgreSQL 19 的虚拟系统目录：实时合成 `pg_catalog` 与 `information_schema`，不落盘、不复制、不等待同步。

它解决多组织场景下系统表膨胀的问题：一百万张表不会产生一百万行物理目录，客户端看到的对象始终与当前目录一致。

## 扫描

`VirtualSysTableScan` 按块流式输出行。枚举时内存恒定；谓词 `oid = X`、`attrelid = X` 或 `(relnamespace, relname)` 会被解析为一次 `SYS_META_OID` 点查，不会遍历整个命名空间。

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth` 的 `RoleScope` 决定物理可见域：库级角色只读当前库，组织管理员读整个组织，集群超级用户跨组织。跨组织隔离不依赖 SQL `WHERE`。

静态字典在编译期生成：`pg_type`、`pg_proc`、`pg_operator`、`pg_am`、`pg_cast`、`pg_language`、`pg_collation`、`pg_tablespace` 等，查询不分配堆内存。

## 目录覆盖

- 核心目录包含 PG 17/18/19 列演进：`pg_constraint.contype = 'n'`、`conenforced`、`conperiod`、`pg_database.datlocale`、`pg_class.relallfrozen`、`pg_class.relrowsecurity` 反映表的行安全开关、`pg_attribute.attgenerated`，以及隐式 `tableoid`、`xmin`。
- 序列、约束、默认值、策略与触发器的 OID 由同一张快照级分配表按固定顺序生成：FNV-1a 种子加线性探测，先保留已存储 OID，多个对象永不重号。
- `pg_auth_members` 显示角色成员关系及其授权选项。`pg_has_role` 按问题选择路径。比如将 bob 加入 readers，设置 `INHERIT FALSE, SET TRUE`，则 `MEMBER` 和 `SET` 为真，`USAGE` 为假。
- `has_database_privilege` 按目标库检查管理接口的连接授权和 SQL 授权。能连接 blog 并不意味着能在 blog 建临时表。即使同一账号还获准连接另一个库，也要分别判断每个库的 `CONNECT` 和 `TEMPORARY`。
- `pg_roles` 列出角色，`pg_user` 只列出能登录的账号，两者的密码列都显示 `********`。`pg_group` 列出不能登录的角色，`grolist` 包含所有直接成员的 OID，不受继承或角色切换选项影响。
- `pg_shadow` 和 `pg_authid` 只向超级用户返回行。角色快照不含密码校验值，因此这两个视图的密码列均为 `NULL`。
- `pg_db_role_setting` 按数据库和角色列出超时上限、默认角色和 `search_path`。角色视图中的 `rolconfig` 和 `useconfig` 仅显示适用于所有数据库的角色设置。
- `pg_database.datconnlimit` 反映数据库连接上限，`0`（继承/不限）映射为 `-1`。
- 监控视图覆盖 pgAdmin 4 仪表盘与对象树：`pg_stat_activity`、`pg_stat_gssapi`、`pg_stat_ssl`、`pg_stat_database`、`pg_stat_all_tables`、`pg_statio_all_*`、`pg_statio_all_sequences`、`pg_stat_replication`、`pg_stat_subscription`、`pg_stat_subscription_stats` 等。`rolbypassrls` 反映角色的真实 `BYPASSRLS` 属性，超级用户回退为真。
- 全套 `information_schema`：`tables`、`columns`、`views`、`schemata`、`table_constraints`、`key_column_usage`、`routines`、`parameters`、`triggers`、`sequences` 等。
- `pg_trigger` 由外键生成内部触发器行，`pg_policy`/`pg_policies` 投影策略命令、宽松或限制模式与角色列表，`pg_policies.schemaname` 由表所属模式解析；`information_schema.triggers` 与 `information_schema.sequences` 由表与序列目录实时合成。

## 计费视图

`pg_stat_org_usage`（9001）到 `pg_billing_current`（9005）是只读虚拟视图，每组织零存储。

`storage_byte_sec` 使用 `u128` 与延迟结转：空闲库不写空桶，读取时用当前逻辑大小乘以经过的秒数。`pg_stat_org_usage` 把同一组织的全部可见库聚合成一行；`pg_billing_current` 的 `storage_gb_month`、`storage_gib_month` 同样基于结转后的字节秒计算。

## 系统函数

`SysFuncEval` 评估 `version()`、`current_database()`、`current_setting()`、`set_config()`、`format_type()`、`pg_get_expr()`、`pg_get_viewdef()`、`pg_get_triggerdef()`、`pg_get_ruledef()`、`pg_get_partkeydef()`、`pg_get_partbounddef()`、`pg_size_pretty()`、权限与描述函数等。触发器、规则与分区描述符通过 `MetaSource` 的可选方法按 OID 查询，索引与约束查找覆盖会话的可见作用域（组织管理员与集群超级用户可跨库），缺失时返回未找到错误。`pg_get_viewdef` 同时接受视图 OID；`pg_database_size` 在当前可见库中查找，并计入索引字节。`set_config` 的修改在同一会话内可见。

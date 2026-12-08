# anydb_pg_err

PostgreSQL 19 诊断、SQLSTATE 目录，以及 `db/pg/*` 共享的类型与内建函数元数据。

## 模块结构

- `pg_err`：`PgDiag` 是 PostgreSQL 线路诊断载荷，别名到共享的 `anydb_base::SqlDiag`。
- `pg_err_gen`：生成的 SQLSTATE 常量、条件名与消息模板，对外暴露 `SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition` 与 `lookup_errmsg_sqlstate`。
- `oid`：`OidMap` 维护 `pg_type` 的 OID 与数组 OID，是整个工作区唯一的 PostgreSQL 类型编号来源。
- `pg_type`：`PgTypeMeta` 统一给出每个类型的 `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray` 与 `typelem`，同时提供扩展类型名映射和类型名解析。
- `builtin`：内建函数名总表，供绑定器、反解析器与 `pg_proc` 字典共同查询。

## 特性

默认特性为空。`errmsg-lookup` 只有在工具或测试需要按 SQLSTATE 反查 PostgreSQL 消息模板时才启用，生产镜像默认不携带该表：

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 类型元数据

`OidMap` 与 `PgTypeMeta` 由 `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql` 与 `db/pg/sysview` 共用。`pg_type` 目录行、行描述的 `typlen`、逻辑复制的扩展类型公告都从这里取值，避免各层各自维护一份数字表。

扩展类型覆盖 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob` 与 `clob`，标量与一维数组的 OID 都落在 `OidMap::EXT_BASE` 之后的保留区间。

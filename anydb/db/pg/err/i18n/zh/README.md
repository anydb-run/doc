# anydb_pg_err

PostgreSQL 19 诊断信息、SQLSTATE 目录，以及 `db/pg/*` 下的共享类型与内置函数元数据。

## 模块结构

- `pg_err`：`PgDiag` 是 PostgreSQL 连接的诊断负载，别名为共享的 `anydb_base::SqlDiag`。
- `pg_err_gen`：生成的 SQLSTATE 常量、条件名称和消息模板；提供 `SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition` 和 `lookup_errmsg_sqlstate`。
- `oid`：`OidMap` 维护来自 `pg_type` 的 OID 和数组 OID，作为整个工作区中 PostgreSQL 类型编号的唯一来源。
- `pg_type`：`PgTypeMeta` 统一提供每种类型的 `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray` 和 `typelem`，同时提供扩展类型名称映射与类型名称解析。
- `builtin`：内置函数名称的完整注册表，供绑定器、反解析器和 `pg_proc` 字典共享。

## 功能

默认不启用任何功能。`errmsg-lookup` 仅在工具或测试需要通过 SQLSTATE 反向查找 PostgreSQL 消息模板时启用；生产镜像默认不包含此表：

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 类型元数据

`OidMap` 和 `PgTypeMeta` 被 `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql` 和 `db/pg/sysview` 共享。`pg_type` 目录行和行描述中的 `typlen` 值，以及逻辑复制的扩展类型声明，均源自此处，以避免各层各自维护数值表。

扩展类型包括 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob` 和 `clob`。标量和一维数组的 OID 均位于 `OidMap::EXT_BASE` 之后的保留范围内。

# anydb_sql_dialect

面向 PostgreSQL、MariaDB 与 Oracle 的编译期零成本 SQL 方言策略 trait 底座，用于在不引入虚表或重复代码的情况下共享 `sql/plan` 与 `sql/exec`。

## 核心方言策略

- 标识符大小写与引号规则：`PgDialect`（未加引号折叠小写）、`MariaDbDialect`（保留/大小写策略）、`OracleDialect`（未加引号折叠大写）。
- 空值与连接语义：区分 Oracle `'' == NULL`、`CONCAT('a', NULL)` 与默认排序空值位置（`NULLS FIRST` / `NULLS LAST`）。
- 命名空间与 DDL 事务行为：区分三级（`Db.Schema.Table`）、二级（`Db.Table`）与用户即 Schema（`User.Table`），以及 DDL 事务回滚或隐式提交策略。
- TiKV 下推安全守卫与错误码映射：按方言校验算子下推语义一致性，并将内部 `anydb_base::Error` 映射为各协议原生错误码。

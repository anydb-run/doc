# anydb_sql_dialect

面向 PostgreSQL、MariaDB 与 Oracle 的编译期零成本 SQL 方言策略 trait 底座，用于在不引入虚表或重复代码的情况下共享 `sql/plan` 与 `sql/exec`。

## 连接默认值

`SqlDialect::WIRE_FOREIGN_KEY_CHECKS` 指定协议连接的默认外键策略。通用默认值为开启，AnyDB 的 PG 协议默认关闭。协议实现解析启动参数并将结果保存在该连接。其他数据库可以使用自己的变量名和默认值。共享目录和缓存计划不保存连接选项。

## 核心方言策略

- 标识符大小写与引号规则：`PgDialect`（未加引号折叠小写）、`MariaDbDialect`（保留/大小写策略）、`OracleDialect`（未加引号折叠大写）。
- 空值与连接语义：区分 Oracle `'' == NULL`、`CONCAT('a', NULL)` 与默认排序空值位置（`NULLS FIRST` / `NULLS LAST`）。
- 命名空间与 DDL 事务行为：区分三级（`Db.Schema.Table`）、二级（`Db.Table`）与用户即 Schema（`User.Table`），以及 DDL 事务回滚或隐式提交策略。
- 错误码映射与保留字：`map_error` 把引擎无关的 `anydb_base::Error` 映射为各协议的线传诊断（`DialectDiag`），`is_reserved_keyword` 判定哪些裸标识符必须加引号。除零与数值溢出策略、字面量转义与聚合结果类型同样由 trait 携带。

## 会话变量

`SessionVarStore<D>` 按事务本地、会话、组织/数据库、服务端四层解析变量，变量名统一折叠为小写。

`SET LOCAL` 只写事务层，提交或回滚都会丢弃；事务内的普通 `SET` 在回滚时撤销，并支持保存点回滚到建立时的状态。`SET LOCAL ... TO DEFAULT` 用墓碑隐藏本地层与会话层，避免事务开始前的会话值泄漏到事务内。

`VarValue` 保留布尔、整数、浮点、文本、有序文本列表、MariaDB `sql_mode` 位集与可移植事务设置等类型；`sql_mode()`、`div_by_zero_mode()` 与 `txn_setting()` 直接返回类型化结果，无需再次解析文本。`TxnSetting` 只承载隔离级别、只读标记与锁等待上限，完整存储配置仍由存储层持有。

# anydb_sql_ir

PostgreSQL、MariaDB 与 Oracle 共用的 SQL 中间表示。各协议解析器把本方言的语法收敛成同一棵语句树，后续绑定、优化与执行只面对这一套节点。

除 `anydb_base::SqlType` 外，本 crate 不依赖任何数据库协议层，也不依赖 `pg/*` 与 `db/*`。

## 解决的问题

三种方言的 DDL、`MERGE`、`SHOW` 和类型拼写差异很大，但进入规划器后需要的语义高度重合。把差异留在解析器，规划器就不必为每种方言复制一套节点和分支；新增方言也只需补一个前端。

## 接口

- `SqlParserSpi`：静态分派的解析契约，`parse_sql` 返回 `Vec<IrStmt>`；`parse_sql::<P>` 在编译期选择方言前端，不使用虚表。
- `IrStmt`：语句入口，包含 `Select`、`Insert`、`Update`、`Delete`、`Merge`、`Ddl`、`Show` 与 `Transaction`。
- `SelectStmt`：查询体，覆盖 CTE、连接、过滤、分组、排序、分页与集合运算。
- `IrExpr`：表达式树，覆盖字面量、列引用、参数、函数调用、类型转换、`CASE`、子查询与行列构造。
- `Ident` 与 `ObjectName`：保留引号状态与多级命名空间。
- `DdlStmt`：建表、改表、索引、视图、序列与截断。
- `TypeName`：在 `SqlType` 之外保留方言原文与类型修饰，例如 `varchar(32)` 的长度。
- `ShowStmt`：区分单变量查询与各类对象列表。
- `SetStmt`、`SetValue`、`SetScope` 与 `VarAssignment`：保留 `SET` 的写入层级、表达式值与 `DEFAULT`/`RESET` 区别，供会话变量存储直接消费。
- `UseStmt`、`CommentStmt`/`CommentTarget` 与 `SynonymStmt`：切换当前库、注释目标对象，以及 `CREATE`/`DROP SYNONYM` 的类型化节点。
- `OracleMarker`、`HierarchyQuery`、`ConnectByClause`、`OuterJoinMark` 与 `PriorOperand`：Oracle 专有子句的强类型载体，绑定器不再识别 `$oracle_*` 函数名。
- `ParseGuard` 与 `TokenCursor`：各前端共享的递归深度与表达式节点预算，零值回落到默认上限。

## 设计要点

语句节点使用拥有所有权的字符串与向量，解析结束后不借用源文本，便于跨阶段缓存。

`IrStmt` 的大节点统一装箱，避免枚举尺寸被最大的查询体撑大。

错误类型集中在 `Error`，解析器只需报告位置与原因，不携带协议专属错误码；协议码由方言层在边界处映射。

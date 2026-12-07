# anydb_parser

PostgreSQL 19 SQL 前端：单次扫描的 DFA 词法器、扁平 `AstArena` 与递归下降解析器。

覆盖查询、DML、DDL、权限、事务、诊断语句、多租户扩展与逻辑复制命令，并提供 `i8`..`u128` 扩展整数类型、`$n` 与 `:name` 参数。

标识符与字面量直接借用源码，关键字通过编译期 `phf` 表分类；语句、表达式和子句节点存放在连续节点池中，用 `StmtId`、`ExprAstId` 与 `NodeList` 寻址，单个节点不产生 `Box` 或嵌套 `Vec`。

## 使用

解析查询并检查 CTE 与集合运算：

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // 解析递归 CTE
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

解析 DML 并检查冲突处理与 `RETURNING`：

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 多行 VALUES、ON CONFLICT 与 RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

只解析表达式时使用 `parse_expression`：

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 扩展类型与命名参数
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## 语句覆盖

查询与数据操作：

- `SELECT`：`WITH [RECURSIVE]`、集合运算、分组集、窗口、`ORDER BY`/`LIMIT`/`FETCH`、行锁、`FROM` 函数、`WITH ORDINALITY` 与 `ROWS FROM`。
- 向量算子 `<->`、`<=>`、`<#>`、`<+>` 按通用算子优先级解析，可用于目标列、`WHERE` 与 `ORDER BY`。
- `INSERT`：多行 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 语法门禁：缺 `RETURNING`、缺仲裁目标或 `RETURNING WITH` 别名冲突均在解析期返回 `42601`；仅改写一侧时，显式别名与另一侧默认的 `old`/`new` 重名同样报错。
- `UPDATE`：`SET` 赋值、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、连接源、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/路径/`PROGRAM`、查询源与全部选项形式。

DDL 与权限：

- `CREATE/ALTER/DROP TENANT`、`USE TENANT`，以及 `SET`/`SHOW`/`RESET` 的 `tenant` 等会话参数。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 列约束、表约束、主外键、`CHECK`、`DEFAULT`、`GENERATED ... AS (...)` 的 `STORED`/`VIRTUAL`、`UNIQUE NULLS [NOT] DISTINCT`、标识列。
- `INDEX` 的 `UNIQUE`、`CONCURRENTLY`、`INCLUDE`、部分索引与访问方法，含 `hnsw`/`ivfflat` 的 `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` 算子类。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（列清单与 `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：连接串、发布列表、`REFRESH`、`ENABLE`/`DISABLE` 与选项。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行级安全：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

控制与诊断：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `EXPLAIN` 的 `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` 与 `FORMAT` 选项，以及 `DO $$ ... $$`。
- 结构化工具语句：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

未逐一建模的 PostgreSQL 语句（如 `REINDEX`）在括号配对校验通过后以 `Stmt::Generic` 保留关键字与范围；未知词或数字开头的非法语句直接报错。

walsender 复制文本协议由独立入口解析，不经过 SQL 词法器，覆盖 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT` 与 `START_REPLICATION`。

## 接口

### 入口

- `parse`：解析 `;` 分隔的多条语句，返回 `Parsed`（`AstArena` 与顶层 `StmtId` 列表）。
- `parse_with`：按 `ParseOpt` 解析多条语句，可调小递归深度上限。
- `parse_expression`：解析单个表达式，返回 arena 与 `ExprAstId`。
- `parse_expression_with`：按 `ParseOpt` 解析单个表达式。
- `parse_replication_cmd`：解析一条 walsender 复制命令，返回 `ReplicationCmd`。
- `Lexer`：逐个产出 `Token`。
- `lookup`：查询编译期关键字表。

### 节点池

- `AstArena`：单一节点池与子节点链接池；`push`、`push_expr`、`push_stmt`、`push_list`。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` 索引句柄；`Span` 记录字节区间。
- `NodeList`：连续子节点区间，`list_slice`、`list_iter` 无需分配。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseTenant`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` 与 `Generic`。

### 表达式

- `Expr`：列引用、字面量、参数、一元/二元运算、`IS` 系列谓词、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、强转、下标、字段选择、函数调用、`CASE`、数组、行构造、子查询、`EXISTS`、`COLLATE`、`AT TIME ZONE`、`DEFAULT`。
- `TypeName`：限定名、类型修饰、数组维度与解析后的 `SqlType`。

### 诊断

- `Error`：类别、消息、行、列与字节偏移；`sqlstate` 返回 `42601`、`54001` 或 `22025`，`to_pg_diag` 附带线上位置。
- 嵌套深度超过 `ParseOpt::max_depth`（默认 192，零值恢复默认）返回 `stack depth limit exceeded`。

## 回归门禁

集成测试读取 `tool/pg_manifest.json` 中的全部 Tier-1 套件，对 `pg/src/test/regress/sql` 的语句逐条解析。

仅跳过 `expected` 标记为错误的负例，以及 psql 变量展开（`:name`）与 `\p`/`\r` 查询缓冲区等不发送到服务端的夹具片段；其余全部 Tier-1 语句零解析失败。

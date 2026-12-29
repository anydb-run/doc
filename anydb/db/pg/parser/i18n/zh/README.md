# anydb_parser

PostgreSQL 19 SQL 前端：单遍 DFA 词法器、扁平 `AstArena` 以及递归下降解析器。

覆盖查询、DML、DDL、权限、事务、诊断语句、多组织扩展及逻辑复制命令，支持从 `i8` 到 `u128` 的扩展整数类型以及 `$n` / `:name` 参数。

标识符和字面量直接从源代码借用；关键字通过编译期 `phf` 表进行分类。语句、表达式和子句节点驻留在一个连续的节点池中，通过 `StmtId`、`ExprAstId` 和 `NodeList` 寻址；单个节点不会分配 `Box` 或嵌套 `Vec`。

## 用法

解析查询并检查 CTE 和集合操作：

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

解析 DML 并检查冲突处理及 `RETURNING`：

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 多行 VALUES、ON CONFLICT 及 RETURNING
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

仅解析表达式时使用 `parse_expression`：

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 扩展类型和命名参数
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

- `SELECT`：`WITH [RECURSIVE]`、集合操作、分组集、窗口、`ORDER BY`/`LIMIT`/`FETCH`、行锁定、`FROM` 函数、`WITH ORDINALITY` 及 `ROWS FROM`。
- 向量运算符 `<->`、`<=>`、`<#>`、`<+>` 按通用运算符优先级解析，可出现在目标列、`WHERE` 及 `ORDER BY` 中。
- `INSERT`：多行 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 语法门控：缺失 `RETURNING`、缺失仲裁目标，或 `RETURNING WITH` 别名冲突，均会在解析阶段返回 `42601`；当仅重写一侧时，与另一侧默认的 `old`/`new` 发生冲突的显式别名同样会触发错误。
- `UPDATE`：`SET` 赋值、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、连接源、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/路径/`PROGRAM`、查询数据源，以及所有选项形式。

DDL 与权限：

- `CREATE/ALTER/DROP ORG`、`USE ORG`，以及通过 `SET`/`SHOW`/`RESET` 设置的会话参数（如 `org`）。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 列约束、表约束、主键/外键、`CHECK`、`DEFAULT`、带 `STORED`/`VIRTUAL` 的 `GENERATED ... AS (...)`、`UNIQUE NULLS [NOT] DISTINCT`，以及标识列。
- 带 `UNIQUE`、`CONCURRENTLY`、`INCLUDE` 的 `INDEX`，部分索引，以及访问方法（包括 `hnsw`/`ivfflat` 的 `vector_l2_ops`、`vector_cosine_ops` 和 `vector_ip_ops` 操作符类）。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（列列表及 `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：连接字符串、发布列表、`REFRESH`、`ENABLE`/`DISABLE`，以及选项。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行级安全：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

控制与诊断：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- 带 `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]` 及 `FORMAT` 选项的 `EXPLAIN`，以及 `DO $$ ... $$`。
- 实用语句：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

`REINDEX` 解析为 `Stmt::Reindex`。索引、表和模式必须指定目标，数据库和系统目录允许省略目标。客户端应在发送前展开 psql 变量。

未单独建模的语句通过括号匹配检查后，以关键字和作用域保留为 `Stmt::Generic`。以未知单词或数字开头的无效语句会被拒绝。

walsender 文本复制协议通过专用入口点进行解析，该入口点绕过 SQL 词法分析器，涵盖 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT` 和 `START_REPLICATION`。

## 接口

### 入口点

- `parse`：解析多个以 `;` 分隔的语句，返回一个 `Parsed`（包含一个 `AstArena` 及顶层 `StmtId` 列表）。
- `parse_with`：根据 `ParseOpt` 解析多个语句；可以降低递归深度限制。
- `parse_expression`：解析单个表达式，返回 arena 和一个 `ExprAstId`。
- `parse_expression_with`：根据 `ParseOpt` 解析单个表达式。
- `parse_replication_cmd`：解析 walsender 复制命令，返回一个 `ReplicationCmd`。
- `Lexer`：逐个输出 `Token`。
- `lookup`：查询编译期关键字表。

### 节点池

- `AstArena`：单一节点池与子节点链接池；提供 `push`、`push_expr`、`push_stmt`、`push_list` 方法。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` 索引句柄；`Span` 记录字节范围。
- `NodeList`：连续子节点范围；`list_slice` 和 `list_iter` 无需内存分配。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` 和 `Generic`。

### 表达式

- `Expr`：列引用、字面量、参数、一元/二元运算、`IS` 族谓词、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、类型转换、下标、字段选择、函数调用、`CASE`、数组、行构造器、子查询、`EXISTS`、`COLLATE`、`AT TIME ZONE` 和 `DEFAULT`。
- `TypeName`：限定名称、类型修饰符、数组维度以及解析后的 `SqlType`。

### 诊断

- `Error`：类别、消息、行号、列号及字节偏移；`sqlstate` 返回 `42601`、`54001` 或 `22025`；`to_pg_diag` 包含位置信息。
- 语句、表达式、类型名和限定名共用字节偏移上限。输入超过 `u32::MAX` 字节时，解析器在分词前返回错误。
- 若嵌套深度超过 `ParseOpt::max_depth`（默认值 192；零值恢复默认值），则返回 `stack depth limit exceeded`。

## 回归门控

集成测试从 `tool/pg_manifest.json` 加载所有第一层测试套件，并逐条解析 `pg/src/test/regress/sql` 中的每条语句。

仅跳过在 `expected` 中标记为错误的负面示例，以及永远不会发送到服务器的 fixture 片段（如 psql 变量展开（`:name`）和 `\p`/`\r` 查询缓冲区命令）；其余所有第一层语句必须解析通过，零失败。

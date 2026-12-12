# anydb_parser

PostgreSQL 19 SQL 前端：單次掃描的 DFA 詞法器、扁平 `AstArena` 與遞歸下降解析器。

涵蓋查詢、DML、DDL、權限、事務、診斷語句、多租戶擴展與邏輯複製命令，並提供 `i8`..`u128` 擴展整數類型、`$n` 與 `:name` 參數。

識別子與字面量直接借用原始碼，關鍵字透過編譯期 `phf` 表分類；語句、表達式與子句節點存放於連續節點池中，以 `StmtId`、`ExprAstId` 與 `NodeList` 定位，單一節點不產生 `Box` 或嵌套 `Vec`。

## 使用

解析查詢並檢查 CTE 與集合運算：

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // 解析遞歸 CTE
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

解析 DML 並檢查衝突處理與 `RETURNING`：

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // 多行 VALUES、ON CONFLICT 與 RETURNING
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

僅解析表達式時使用 `parse_expression`：

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 擴展類型與命名參數
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## 語句涵蓋範圍

查詢與資料操作：

- `SELECT`：`WITH [RECURSIVE]`、集合運算、分組集、視窗、`ORDER BY`/`LIMIT`/`FETCH`、行鎖定、`FROM` 函數、`WITH ORDINALITY` 與 `ROWS FROM`。
- 向量運算子 `<->`、`<=>`、`<#>`、`<+>` 依照通用運算子優先順序解析，可用於目標欄位、`WHERE` 與 `ORDER BY`。
- `INSERT`：多行 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 語法閘門：缺少 `RETURNING`、缺少仲裁目標或 `RETURNING WITH` 別名衝突，均在解析階段回傳 `42601`；僅改寫其中一側時，顯式別名與另一側預設的 `old`/`new` 同名同樣會報錯。
- `UPDATE`：`SET` 賦值、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、連接來源、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/路徑/`PROGRAM`、查詢來源與所有選項形式。

DDL 與權限：

- `CREATE/ALTER/DROP TENANT`、`USE TENANT`，以及 `SET`/`SHOW`/`RESET` 的 `tenant` 等會話參數。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 欄位約束、表格約束、主鍵與外鍵、`CHECK`、`DEFAULT`、`GENERATED ... AS (...)` 的 `STORED`/`VIRTUAL`、`UNIQUE NULLS [NOT] DISTINCT`、識別欄位。
- `INDEX` 的 `UNIQUE`、`CONCURRENTLY`、`INCLUDE`、部分索引與存取方法，包含 `hnsw`/`ivfflat` 的 `vector_l2_ops`、`vector_cosine_ops`、`vector_ip_ops` 運算子類別。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（欄位清單與 `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：連線字串、發布清單、`REFRESH`、`ENABLE`/`DISABLE` 與選項。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行階層安全性：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

控制與診斷：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `EXPLAIN` 的 `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` 與 `FORMAT` 選項，以及 `DO $$ ... $$`。
- 結構化工具語句：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

未逐一模型化的 PostgreSQL 語句（如 `REINDEX`）在括號配對校驗通過後以 `Stmt::Generic` 保留關鍵字與範圍；未知詞或數字開頭的非法語句直接報錯。

walsender 複製文字協議由獨立入口解析，不經過 SQL 詞法器，涵蓋 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT` 與 `START_REPLICATION`。

## 介面

### 入口

- `parse`：解析以 `;` 分隔的多條語句，回傳 `Parsed`（`AstArena` 與頂層 `StmtId` 列表）。
- `parse_with`：依 `ParseOpt` 解析多條語句，可調低遞迴深度上限。
- `parse_expression`：解析單一運算式，回傳 arena 與 `ExprAstId`。
- `parse_expression_with`：依 `ParseOpt` 解析單一運算式。
- `parse_replication_cmd`：解析一條 walsender 複製命令，回傳 `ReplicationCmd`。
- `Lexer`：逐個產出 `Token`。
- `lookup`：查詢編譯期關鍵字表。

### 節點池

- `AstArena`：單一節點池與子節點連結池；`push`、`push_expr`、`push_stmt`、`push_list`。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` 索引句柄；`Span` 記錄位元組區間。
- `NodeList`：連續子節點區間，`list_slice`、`list_iter` 無需分配。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseTenant`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` 與 `Generic`。

### 運算式

- `Expr`：欄位引用、字面量、參數、一元/二元運算、`IS` 系列謂詞、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、強型轉換、下標、欄位選擇、函數呼叫、`CASE`、陣列、行構造、子查詢、`EXISTS`、`COLLATE`、`AT TIME ZONE`、`DEFAULT`。
- `TypeName`：限定名、型別修飾、陣列維度與解析後的 `SqlType`。

### 診斷

- `Error`：類別、訊息、行、欄與位元組偏移；`sqlstate` 回傳 `42601`、`54001` 或 `22025`，`to_pg_diag` 附帶線上位置。
- 巢狀深度超過 `ParseOpt::max_depth`（預設 192，零值恢復預設）時回傳 `stack depth limit exceeded`。

## 回歸門控

整合測試讀取 `tool/pg_manifest.json` 中的全部 Tier-1 套件，對 `pg/src/test/regress/sql` 的語句逐條解析。

僅跳過 `expected` 標記為錯誤的負例，以及 psql 變數展開（`:name`）與 `\p`/`\r` 查詢緩衝區等不傳送至伺服器的 fixture 片段；其餘全部 Tier-1 語句零解析失敗。

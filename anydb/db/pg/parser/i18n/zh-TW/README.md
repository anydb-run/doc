# anydb_parser

PostgreSQL 19 SQL 前端：單趟 DFA 詞法分析器、扁平的 `AstArena`，以及遞迴下降解析器。

涵蓋查詢、DML、DDL、權限、交易、診斷語句、多組織擴充以及邏輯複製指令，並支援 `i8`..`u128` 的擴充整數型別與 `$n` / `:name` 參數。

識別符與字面值直接借用自原始碼；關鍵字透過編譯時 `phf` 表格進行分類。語句、表達式與子句節點存放於由 `StmtId`、`ExprAstId` 與 `NodeList` 位址索引的連續節點池中；任何單一節點均不分配 `Box` 或巢狀 `Vec`。

## 使用方式

解析查詢並檢視 CTE 與集合運算：

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // 解析遞迴 CTE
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

解析 DML 並檢視衝突處理與 `RETURNING`：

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

僅需解析表達式時，使用 `parse_expression`：

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 擴充型別與具名參數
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

- `SELECT`：`WITH [RECURSIVE]`、集合運算、分組集、視窗、`ORDER BY`/`LIMIT`/`FETCH`、列鎖定、`FROM` 函式、`WITH ORDINALITY` 以及 `ROWS FROM`。
- 向量運算子 `<->`、`<=>`、`<#>`、`<+>` 依通用運算子優先順序解析，可出現於目標欄、`WHERE` 與 `ORDER BY` 中。
- `INSERT`：多筆資料 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 語法閘控：缺少 `RETURNING`、缺少仲裁目標，或 `RETURNING WITH` 別名衝突，皆會在解析階段回傳 `42601`；當僅有一側被重寫時，若顯式別名與另一側預設的 `old`/`new` 產生衝突，同樣會觸發錯誤。
- `UPDATE`：`SET` 賦值、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、連接來源、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/路徑/`PROGRAM`、查詢來源，以及所有選項形式。

DDL 與權限：

- `CREATE/ALTER/DROP ORG`、`USE ORG`，以及透過 `SET`/`SHOW`/`RESET` 設定的 `org` 等工作階段參數。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 欄位約束、表格約束、主鍵/外鍵、`CHECK`、`DEFAULT`、搭配 `STORED`/`VIRTUAL` 的 `GENERATED ... AS (...)`、`UNIQUE NULLS [NOT] DISTINCT`，以及識別欄位。
- `INDEX` 搭配 `UNIQUE`、`CONCURRENTLY`、`INCLUDE`、部分索引與存取方法，包含 `hnsw`/`ivfflat` 的 `vector_l2_ops`、`vector_cosine_ops` 與 `vector_ip_ops` 運算子類別。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（欄位清單與 `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：連線字串、發布清單、`REFRESH`、`ENABLE`/`DISABLE` 與相關選項。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行階層安全性：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

控制與診斷：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- `EXPLAIN` 搭配 `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` 與 `FORMAT` 選項，以及 `DO $$ ... $$`。
- 工具語句：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

未逐一模型化的 PostgreSQL 陳述式（例如 `REINDEX`）在通過括號配對驗證後，仍以 `Stmt::Generic` 的形式保留其關鍵詞與作用域；以未知單詞或數字開頭的無效陳述式將被拒絕並判定為錯誤。

walsender 文字複製協定透過專門的入口點進行解析，該入口點繞過 SQL 詞法分析器，涵蓋 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT` 及 `START_REPLICATION`。

## 介面

### 入口點

- `parse`：解析以 `;` 分隔的多個陳述式，並回傳一個 `Parsed`（包含 `AstArena` 及一組頂層 `StmtId` 清單）。
- `parse_with`：依據 `ParseOpt` 解析多個陳述式；可降低遞迴深度上限。
- `parse_expression`：解析單一運算式，並回傳 arena 及一個 `ExprAstId`。
- `parse_expression_with`：依據 `ParseOpt` 解析單一運算式。
- `parse_replication_cmd`：解析 walsender 複製命令，並回傳一個 `ReplicationCmd`。
- `Lexer`：逐一輸出 `Token`。
- `lookup`：查詢編譯時的關鍵詞表格。

### 節點池

- `AstArena`：單一節點池與子節點連結池；`push`、`push_expr`、`push_stmt`、`push_list`。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` 索引句柄；`Span` 記錄一個位元組範圍。
- `NodeList`：連續的子節點範圍；`list_slice` 與 `list_iter` 不需要記憶體配置。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` 及 `Generic`。

### 運算式

- `Expr`：欄位引用、常值、參數、單目／二元運算、`IS` 家族條件、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、類型轉換、下標、欄位選擇、函式呼叫、`CASE`、陣列、列建構子、子查詢、`EXISTS`、`COLLATE`、`AT TIME ZONE` 及 `DEFAULT`。
- `TypeName`：限定名稱、類型修飾詞、陣列維度，以及解析後的 `SqlType`。

### 診斷

- `Error`：類別、訊息、行、欄及位元組偏移；`sqlstate` 回傳 `42601`、`54001` 或 `22025`；`to_pg_diag` 包含輸入位置。
- 若巢狀深度超過 `ParseOpt::max_depth`（預設值為 192；設定為 0 則恢復預設值），則回傳 `stack depth limit exceeded`。

## 回歸測試閘門

整合測試會從 `tool/pg_manifest.json` 載入所有 Tier-1 測試套件，並逐一解析 `pg/src/test/regress/sql` 中的每一條陳述。

僅有在 `expected` 中被標記為錯誤的負向範例，以及從不傳送至伺服器的測試數據片段——例如 psql 變數展開（`:name`）與 `\p`/`\r` 查詢緩衝區指令——會被跳過；其餘所有 Tier-1 陳述必須以零失敗完成解析。

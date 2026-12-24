# anydb_parser

PostgreSQL 19 SQL 前端：單遍 DFA 詞法分析器、扁平 `AstArena` 以及遞迴下降解析器。

涵蓋查詢、DML、DDL、權限、事務、診斷語句、多組織擴展及邏輯複製命令，支援從 `i8` 到 `u128` 的擴展整數型別以及 `$n` / `:name` 參數。

識別子與字面量直接從原始碼借用；關鍵字透過編譯期 `phf` 表進行分類。語句、運算式與子句節點駐留於一個連續的節點池中，透過 `StmtId`、`ExprAstId` 和 `NodeList` 尋址；單一節點不會分配 `Box` 或巢狀 `Vec`。

## 用法

解析查詢並檢查 CTE 和集合運算：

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

解析 DML 並檢查衝突處理及 `RETURNING`：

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

僅解析運算式時使用 `parse_expression`：

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // 擴展型別與命名參數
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

- `SELECT`：`WITH [RECURSIVE]`、集合運算、分組集、視窗、`ORDER BY`/`LIMIT`/`FETCH`、列鎖定、`FROM` 函數、`WITH ORDINALITY` 及 `ROWS FROM`。
- 向量運算子 `<->`、`<=>`、`<#>`、`<+>` 依通用運算子優先順序解析，可出現於目標欄、`WHERE` 及 `ORDER BY` 中。
- `INSERT`：多筆資料 `VALUES`、`INSERT ... SELECT`、`DEFAULT VALUES`、`OVERRIDING`、`ON CONFLICT ... DO UPDATE/NOTHING/SELECT`、`DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`、`RETURNING [WITH (OLD AS ..., NEW AS ...)]`。
- PG 19 `DO SELECT` 語法閘控：缺少 `RETURNING`、缺少仲裁目標，或 `RETURNING WITH` 別名衝突，均會在解析階段回傳 `42601`；當僅重寫一側時，與另一側預設的 `old`/`new` 發生衝突的顯式別名同樣會觸發錯誤。
- `UPDATE`：`SET` 賦值、`FROM`、`WHERE CURRENT OF`、`RETURNING`。
- `DELETE`：`USING`、`WHERE CURRENT OF`、`RETURNING`。
- `MERGE`：`WHEN MATCHED`、`WHEN NOT MATCHED [BY SOURCE]`、連接來源、`RETURNING`。
- `COPY`：`FROM`/`TO`、`STDIN`/`STDOUT`/路徑/`PROGRAM`、查詢

DDL 與權限：

- `CREATE/ALTER/DROP ORG`、`USE ORG`，以及透過 `SET`/`SHOW`/`RESET` 設定的會話參數（如 `org`）。
- `CREATE/ALTER/DROP DATABASE`、`SCHEMA`、`TABLE`、`INDEX`、`VIEW`、`MATERIALIZED VIEW`、`SEQUENCE`、`TYPE`、`DOMAIN`、`ROLE`、`USER`。
- 欄位約束、表約束、主鍵/外鍵、`CHECK`、`DEFAULT`、帶 `STORED`/`VIRTUAL` 的 `GENERATED ... AS (...)`、`UNIQUE NULLS [NOT] DISTINCT`，以及識別欄位。
- 帶 `UNIQUE`、`CONCURRENTLY`、`INCLUDE` 的 `INDEX`、部分索引，以及存取方法（包括 `hnsw`/`ivfflat` 的 `vector_l2_ops`、`vector_cosine_ops` 和 `vector_ip_ops` 運算子類別）。
- `CREATE/ALTER/DROP PUBLICATION`：`FOR ALL TABLES`、`FOR TABLE`（欄位清單及 `WHERE`）、`FOR TABLES IN SCHEMA`。
- `CREATE/ALTER/DROP SUBSCRIPTION`：連線字串、發布清單、`REFRESH`、`ENABLE`/`DISABLE`，以及選項。
- `GRANT`/`REVOKE`、`TRUNCATE`、`COMMENT ON`、`LISTEN`/`NOTIFY`。
- 行階層安全性：`ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`、`CREATE/ALTER/DROP POLICY`。
- `CREATE/DROP TRIGGER`、`CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`。

控制與診斷：

- `BEGIN`/`START TRANSACTION`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE`、`ROLLBACK TO`。
- `PREPARE`/`EXECUTE`/`DEALLOCATE`、`SET`/`SHOW`/`RESET`。
- 帶 `ANALYZE`、`BUFFERS`、`VERBOSE`、`COSTS`、`SETTINGS`、`WAL`、`TIMING`、`SUMMARY`、`MEMORY`、`SERIALIZE [TEXT|BINARY]`、`TIKV` 及 `FORMAT` 選項的 `EXPLAIN`，以及 `DO $$ ... $$`。
- 實用語句：`VACUUM`、`ANALYZE`/`ANALYSE`、`CALL`、`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`、`UNLISTEN`、`DISCARD`。

未被單獨建模的 PostgreSQL 語句（例如 `REINDEX`）在通過括號配對驗證後，會以其關鍵字和作用域保留為 `Stmt::Generic`；以未知單詞或數字開頭的無效語句將被視為錯誤而遭拒絕。

walsender 文字複製協定透過專用入口點進行解析，該入口點繞過 SQL 詞法分析器，涵蓋 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT` 和 `START_REPLICATION`。

## 介面

### 入口點

- `parse`：解析多個以 `;` 分隔的語句，回傳一個 `Parsed`（包含一個 `AstArena` 及頂層 `StmtId` 清單）。
- `parse_with`：根據 `ParseOpt` 解析多個語句；可降低遞迴深度限制。
- `parse_expression`：解析單一表達式，回傳 arena 和一個 `ExprAstId`。
- `parse_expression_with`：根據 `ParseOpt` 解析單一表達式。
- `parse_replication_cmd`：解析 walsender 複製命令，回傳一個 `ReplicationCmd`。
- `Lexer`：逐一輸出 `Token`。
- `lookup`：查詢編譯時的關鍵詞表格。

### 節點池

- `AstArena`：單一節點池與子節點連結池；提供 `push`、`push_expr`、`push_stmt`、`push_list` 方法。
- `StmtId`、`ExprAstId`、`NodeId`：`u32` 索引句柄；`Span` 記錄位元組範圍。
- `NodeList`：連續子節點範圍；`list_slice` 和 `list_iter` 無需記憶體配置。
- `Stmt`：`Select`、`Insert`、`Update`、`Delete`、`Merge`、`Copy`、`Create`、`Alter`、`Drop`、`Grant`、`Truncate`、`Comment`、`Transaction`、`Prepare`、`Execute`、`Deallocate`、`Set`、`Show`、`Reset`、`Explain`、`Do`、`UseOrg`、`Vacuum`、`Analyze`、`Call`、`RefreshMaterializedView`、`Unlisten`、`Discard`、`Listen`、`Notify` 與 `Generic`。

### 運算式

- `Expr`：欄位引用、字面量、參數、一元/二元運算、`IS` 族謂詞、`BETWEEN`、`IN`、`LIKE`、`SIMILAR TO`、`OVERLAPS`、類型轉換、下標、欄位選擇、函數呼叫、`CASE`、陣列、行建構子、子查詢、`EXISTS`、`COLLATE`、`AT TIME ZONE` 與 `DEFAULT`。
- `TypeName`：限定名稱、類型修飾符、陣列維度以及解析後的 `SqlType`。

### 診斷

- `Error`：類別、訊息、行號、欄號及位元組偏移；`sqlstate` 回傳 `42601`、`54001` 或 `22025`；`to_pg_diag` 包含位置資訊。
- 若巢狀深度超過 `ParseOpt::max_depth`（預設值 192；零值恢復為預設值），則回傳 `stack depth limit exceeded`。

## 回歸閘門

整合測試從 `tool/pg_manifest.json` 載入所有第一階測試套件，並逐一解析 `pg/src/test/regress/sql` 中的每條語句。

僅跳過在 `expected` 中標記為錯誤的反面範例，以及永遠不會傳送至伺服器的 fixture 片段（如 psql 變數展開（`:name`）和 `\p`/`\r` 查詢緩衝區命令）；其餘所有第一階語句必須通過解析，零失敗。

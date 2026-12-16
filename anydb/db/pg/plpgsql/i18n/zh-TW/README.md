# anydb_plpgsql

PostgreSQL 19 的 PL/pgSQL 編譯器、解譯器與例外次交易引擎。

將 `CREATE FUNCTION`、`CREATE PROCEDURE` 與匿名 `DO` 區塊編譯為索引化 IR，並由所有者的 `hio` 反應器執行；變數槽位在編譯時編號，執行時透過 `Vec<OwnedDatum>` 以索引直接讀取，無須名稱查尋。

## 使用方式

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // 每個核心一個快取；命中時直接重用已編譯的 IR。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("已快取");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 實際執行器將 prepare/execute 連結至 TiKV 交易與目錄。
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## 功能

- 參數與回傳：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、純量、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 流程控制：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、動態 `EXECUTE ... USING`。
- 例外處理：進入含 `EXCEPTION` 的區塊時會壓入隱含儲存點；捕捉後，僅該區塊內產生的寫入與新增的悲觀鎖會被回滾，區域變數予以保留，交易仍可繼續使用（不會進入 `25P02` 狀態），且 `GET STACKED DIAGNOSTICS` 已填入相關資訊。
- 交易控制：僅最上層的非原子 `CALL procedure()` 允許 `COMMIT`/`ROLLBACK`；明確交易、一般函數、觸發器及 `EXCEPTION` 區塊會回傳 `2D000`。跨越 `COMMIT` 的 `FOR rec IN SELECT` 游標會於迴圈開始時被具體化。
- `LANGUAGE sql` 內聯分析：`InlineEligibility` 會檢查揮發性、重複求值、`STRICT` 對齊、`SECURITY DEFINER`、函數級 `SET` 以及遞迴呼叫循環。

## 語義

- `DECLARE ... CONSTANT` 必須具有初始值；對常數的指派在編譯時期即被拒絕；將 `NULL` 寫入 `NOT NULL` 變數會引發 `22004`。
- `GET CURRENT DIAGNOSTICS` 僅接受 `ROW_COUNT`；`GET STACKED DIAGNOSTICS` 接受例外欄位，且在無活躍處理常式時會引發 `0Z002`。
- `AND` / `OR` 依 SQL 三值邏輯進行短路評估，因此 `false AND expr` 不會對 `expr` 求值。
- 進入區塊會重置其所宣告的插槽；迴圈內的 `DECLARE` 區塊在每次迭代時皆以空變數起始。
- `END` 標籤必須與其所屬區塊或迴圈的標籤相符；巢狀區塊必須以分號結尾。
- 具有 `OUT` 參數的 `RETURNS SETOF record` 函數透過 `RETURN NEXT;` 回傳列；具有 `OUT` 參數的純量函數在執行到達末尾時回傳輸出列。

## 設計

`PlSqlHost` 是一個零開銷的 `!Send` trait；呼叫端在單一核心內透過靜態分派將其實例傳遞出去。直譯器僅將 SQL 文字與參數交給宿主，表達式中的函數呼叫與型別轉換亦經宿主轉發，因此此層不依賴目錄或型別 I/O。

`LoweredRoutine` 是將編譯輸出降低為 `anydb_sql_vm` 後凍結的進入點：它儲存常式名稱與共用虛擬機器中的進入區塊，`run` 在呼叫核心上依 PostgreSQL 表達式語義執行。編譯表示法可持續演化，而呼叫端僅依賴此唯一簽名。

`EXCEPTION` 的保存點深度透過 `PlSqlHost::savepoint_depth` 暴露；當深度大於零時，`TableStore` 會延遲樂觀的 `kv_flush`，以避免使已持久化的金鑰在本地無法彈出。

函數快取以 OID 或原始文字雜湊作為索引，並透過侵入式鏈結串列維護 LRU 清單；查詢、提升與逐出皆為 `O(1)`。

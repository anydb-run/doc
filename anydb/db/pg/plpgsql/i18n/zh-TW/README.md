# anydb_plpgsql

PostgreSQL 19 的 PL/pgSQL 編譯器、解釋器及異常子事務引擎。

它將 `CREATE FUNCTION`、`CREATE PROCEDURE` 及匿名 `DO` 塊編譯為索引化中間表示（IR），該 IR 運行於所屬的 `hio` 反應器上；變量槽位在編譯時編號，運行時通過 `Vec<OwnedDatum>` 直接按索引讀取，無需名稱查找。

## 用法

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

  // 每個核心一個快取；命中時直接復用已編譯的 IR。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("已快取");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 實際執行器將 prepare/execute 對接到 TiKV 事務和目錄。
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

## 功能特性

- 參數與返回值：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、標量、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 流程控制：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、動態 `EXECUTE ... USING`。
- 異常處理：進入帶有 `EXCEPTION` 的塊時推送隱式保存點；捕獲後，僅回滾該塊內執行的寫入操作和新悲觀鎖，局部變量得以保留，事務保持可用（不會進入 `25P02` 狀態），並填充 `GET STACKED DIAGNOSTICS`。
- 事務控制：僅頂層非原子 `CALL procedure()` 允許 `COMMIT`/`ROLLBACK`；顯式事務、普通函數、觸發器和 `EXCEPTION` 塊均返回 `2D000`。跨 `COMMIT` 的 `FOR rec IN SELECT` 游標在循環開始時物化。
- `LANGUAGE sql` 內聯分析：`InlineEligibility` 檢查易變性、重複求值、`STRICT` 對齊、`SECURITY DEFINER`、函數級 `SET` 以及遞迴調用環。

## 語義

- `DECLARE ... CONSTANT` 必須具有初始值；對常量的賦值在編譯時被拒絕；向 `NOT NULL` 變量寫入 `NULL` 會觸發 `22004`。
- `GET CURRENT DIAGNOSTICS` 僅接受 `ROW_COUNT`；`GET STACKED DIAGNOSTICS` 接受異常字段，且當不存在活躍處理器時拋出 `0Z002`。
- `AND` / `OR` 遵循 SQL 三值邏輯進行短路求值，因此 `false AND expr` 不會對 `expr` 求值。
- 進入塊時重置其聲明的變量槽；循環內的 `DECLARE` 塊在每次迭代開始時變量均為空。
- `END` 標籤必須與其所在塊或循環的標籤匹配；嵌套塊必須以分號結束。
- 帶有 `OUT` 參數的 `RETURNS SETOF record` 函數通過 `RETURN NEXT;` 返回行；帶有 `OUT` 參數的標量函數在執行到達末尾時返回輸出行。

## 設計

`PlSqlHost` 是零開銷的 `!Send` trait；調用方在單個核心內通過靜態分派傳遞。解釋器僅將 SQL 文本和參數傳遞給宿主，表達式中的函數調用和類型轉換也經由宿主完成，因此該層不依賴目錄或類型 I/O。

`LoweredRoutine` 是將編譯輸出降低至 `anydb_sql_vm` 後的凍結入口點：它存儲例程名稱和共享虛擬機的入口塊，`run` 在調用核心上以 PostgreSQL 表達式語義執行。編譯表示可以繼續演進，而調用方僅依賴此單一簽名。

`EXCEPTION` 的保存點深度通過 `PlSqlHost::savepoint_depth` 暴露；當深度大於零時，`TableStore` 延遲樂觀 `kv_flush`，以避免使已持久化的鍵無法在本地彈出。

函數快取按 OID 或源文本哈希索引，並通過侵入式鏈表維護 LRU 列表；查找、提升和逐出均為 `O(1)`。

# anydb_plpgsql

PostgreSQL 19 的 PL/pgSQL 编译器、解释器与异常子事务引擎。

它會將 `CREATE FUNCTION`、`CREATE PROCEDURE` 與匿名 `DO` 區塊編譯成帶索引的 IR，並在所屬的 `hio` 反應堆上執行；變量槽在編譯期編號，執行時直接使用 `Vec<OwnedDatum>` 下標讀取，不會進行名稱搜尋。

## 使用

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

  // 每個核心一個快取；命中後直接複用已編譯的 IR。
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// 真實執行器會將 prepare/execute 連接到 TiKV 事務與目錄上。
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

- 參數與傳回值：`IN`、`OUT`、`INOUT`、`VARIADIC`、`DEFAULT`、標量、`RETURNS TABLE`、`RETURNS SETOF`、`RETURN NEXT`、`RETURN QUERY`。
- 控制流程：`DECLARE ... BEGIN ... END`、`IF/ELSIF/ELSE`、`CASE`、`LOOP`、`WHILE`、`FOR i IN ...`、`FOR rec IN SELECT ...`、`EXIT`/`CONTINUE`、`RAISE`、動態 `EXECUTE ... USING`。
- 異常：進入包含 `EXCEPTION` 的區塊時，會壓入隱式保存點；捕獲後只會回滾該區塊的寫入與新增的悲觀鎖，局部變量則予以保留，事務仍可繼續使用（不會進入 `25P02`），並填入 `GET STACKED DIAGNOSTICS`。
- 事務控制：只有頂層非原子的 `CALL procedure()` 允許 `COMMIT`/`ROLLBACK`；顯式事務、一般函數、觸發器以及 `EXCEPTION` 區塊內會傳回 `2D000`。跨 `COMMIT` 的 `FOR rec IN SELECT` 游標在進入迴圈時已實物化。
- `LANGUAGE sql` 內聯分析：`InlineEligibility` 會檢查易變性、重複求值、`STRICT` 對齊、`SECURITY DEFINER`、函數階層的 `SET` 以及遞歸呼叫迴圈。

## 語義

- `DECLARE ... CONSTANT` 必須指定初始值；對常量的賦值會在編譯期拒絕；向 `NOT NULL` 變量寫入 `NULL` 時會回報 `22004`。
- `GET CURRENT DIAGNOSTICS` 只接受 `ROW_COUNT`；`GET STACKED DIAGNOSTICS` 則接受異常欄位，若沒有正在處理的處理器，就會回報 `0Z002`。
- `AND` / `OR` 會依照 SQL 的三值邏輯進行短路計算，因此 `false AND expr` 不會對 `expr` 求值。
- 進入區塊時會重置該區塊所宣告的槽位；迴圈內的 `DECLARE` 區塊每次迭代都會從空的變量狀態開始。
- `END` 標籤必須與區塊或迴圈的標籤一致；嵌套區塊結尾必須使用分號。
- 具有 `OUT` 參數的 `RETURNS SETOF record` 函數會使用 `RETURN NEXT;` 傳回列；具有 `OUT` 參數的標量函數執行到結尾時會傳回輸出列。

## 設計

`PlSqlHost` 是一種零開銷的 `!Send` trait，呼叫方會在單一核心內部以靜態分發的方式傳入。解釋器只會將 SQL 文字與參數交付給宿主；表達式中的函數呼叫與類型轉換也同樣由宿主處理，因此這裡不依賴目錄與類型 I/O。

`LoweredRoutine` 是將編譯產物降維至 `anydb_sql_vm` 的凍結入口：它會儲存例程名稱與共用虛擬機的入口區塊，`run` 則以 PostgreSQL 表達式的語義在呼叫核心上執行。編譯表示仍可持續演進，而呼叫方僅依賴這個簽名。

`EXCEPTION` 的保存點深度會透過 `PlSqlHost::savepoint_depth` 公開；當深度大於零時，`TableStore` 會延後樂觀的 `kv_flush`，以避免已寫入磁盤的鍵無法在本地端彈出。

函數快取會以 OID 或原始文字雜湊作為索引，並使用侵入式鏈表維護 LRU；搜尋、提升與淘汰的複雜度皆為 `O(1)`。

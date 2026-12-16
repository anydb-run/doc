# anydb_pg_err

PostgreSQL 19 診斷資訊、SQLSTATE 目錄，以及 `db/pg/*` 下的共用類型與內建函數原資料。

## 模組結構

- `pg_err`：`PgDiag` 為 PostgreSQL 連線的診斷載體，別名指向共用的 `anydb_base::SqlDiag`。
- `pg_err_gen`：產生的 SQLSTATE 常數、條件名稱與訊息範本；公開 `SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition` 與 `lookup_errmsg_sqlstate`。
- `oid`：`OidMap` 維護 `pg_type` 中的 OID 與陣列 OID，作為整個工作區 PostgreSQL 類型數字的單一來源。
- `pg_type`：`PgTypeMeta` 統一提供各类型的 `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray` 與 `typelem`，同時提供擴充類型名稱對應與類型名稱解析。
- `builtin`：內建函數名稱的完整註冊表，供綁定器、反解析器與 `pg_proc` 字典共用。

## 功能

預設情況下未啟用任何功能。`errmsg-lookup` 僅在工具或測試需要依 SQLSTATE 反查 PostgreSQL 訊息範本時才啟用；生產映像預設不包含此表格：

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 類型原資料

`OidMap` 與 `PgTypeMeta` 由 `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql` 與 `db/pg/sysview` 共用。`pg_type` 目錄列與列描述中的 `typlen` 值，以及邏輯複製的擴充類型宣告，皆由此處取得，以避免各層各自維護數字表格。

擴充類型涵蓋 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob` 與 `clob`。標量與一維陣列的 OID 均位於 `OidMap::EXT_BASE` 之後的保留範圍內。

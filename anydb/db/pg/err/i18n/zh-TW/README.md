# anydb_pg_err

PostgreSQL 19 診斷、SQLSTATE 目錄，以及 `db/pg/*` 共享的類型與內建函數元數據。

## 模組結構

- `pg_err`：`PgDiag` 是 PostgreSQL 線路診斷載荷，別名指向共享的 `anydb_base::SqlDiag`。
- `pg_err_gen`：生成的 SQLSTATE 常量、條件名與訊息範本，對外公開 `SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition` 與 `lookup_errmsg_sqlstate`。
- `oid`：`OidMap` 維護 `pg_type` 的 OID 與陣列 OID，是整個工作區唯一的 PostgreSQL 類型編號來源。
- `pg_type`：`PgTypeMeta` 統一提供每個類型的 `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray` 與 `typelem`，同時提供擴展類型名稱映射與類型名稱解析。
- `builtin`：內建函數名稱總表，供綁定器、反解析器與 `pg_proc` 字典共同查詢。

## 特性

預設特性為空。`errmsg-lookup` 只有在工具或測試需要根據 SQLSTATE 反查 PostgreSQL 訊息範本時才會啟用，生產映像預設不內含該表：

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 類型元數據

`OidMap` 與 `PgTypeMeta` 由 `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql` 與 `db/pg/sysview` 共用。`pg_type` 目錄列、列描述的 `typlen`、邏輯複製的擴展類型宣告都從這裡取值，避免各層各自維護一份數字表。

擴展類型涵蓋 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob` 與 `clob`，標量與一維陣列的 OID 都落在 `OidMap::EXT_BASE` 之後的保留區間。

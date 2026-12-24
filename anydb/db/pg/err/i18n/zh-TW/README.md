# anydb_pg_err

PostgreSQL 19 診斷資訊、SQLSTATE 目錄，以及 `db/pg/*` 下的共用型別與內建函數中繼資料。

## 模組結構

- `pg_err`：`PgDiag` 是 PostgreSQL 連結的診斷負載，別名為共用的 `anydb_base::SqlDiag`。
- `pg_err_gen`：產生的 SQLSTATE 常數、條件名稱與訊息範本；提供 `SQLSTATE_*`、`lookup_sqlstate`、`lookup_condition` 和 `lookup_errmsg_sqlstate`。
- `oid`：`OidMap` 維護來自 `pg_type` 的 OID 與陣列 OID，作為整個工作區中 PostgreSQL 型別編號的唯一來源。
- `pg_type`：`PgTypeMeta` 統一提供每種型別的 `oid`、`typname`、`typlen`、`typalign`、`typbyval`、`typarray` 和 `typelem`，同時提供擴展型別名稱對應與型別名稱解析。
- `builtin`：內建函數名稱的完整註冊表，供綁定器、反解析器和 `pg_proc` 字典共用。

## 功能

預設不啟用任何功能。`errmsg-lookup` 僅在工具或測試需要透過 SQLSTATE 反向查尋 PostgreSQL 訊息範本時啟用；生產映像預設不包含此表：

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## 類型原資料

`OidMap` 和 `PgTypeMeta` 被 `db/pg/proto`、`db/pg/repl`、`db/pg/binder`、`db/pg/deparse`、`db/pg/plpgsql` 和 `db/pg/sysview` 共用。`pg_type` 目錄行與行描述中的 `typlen` 值，以及邏輯複製的擴展型別宣告，均源自此處，以避免各層各自維護數值表。

擴展型別包括 `i8`、`u8`、`u16`、`u32`、`u64`、`i128`、`u128`、`vector`、`year`、`set64`、`binary_float`、`binary_double`、`raw`、`blob` 和 `clob`。標量與一維陣列的 OID 均位於 `OidMap::EXT_BASE` 之後的保留範圍內。

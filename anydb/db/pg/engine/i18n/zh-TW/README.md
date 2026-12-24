# anydb_pg_engine

內嵌式 PostgreSQL 19 引擎。它將目錄、會話、DDL、DML、例程、二級狀態與邏輯複製整合為一個由線協定伺服器驅動的靜態模組。

## 解決的問題

PostgreSQL 的執行堆疊遠比線協定本身龐大。將引擎與協定伺服器混入同一個應用層 crate，會迫使其他引擎也必須連結此解析器與執行器，導致應用層不斷膨脹、難以審計。

本 crate 僅保留 PostgreSQL 引擎部分：

- 目錄持久化、組織目錄與描述符快取
- 會話執行：完整的 `parser -> plan -> exec -> sysview -> gen` 流水線
- DDL、DML、分區、索引、觸發器及 PL/pgSQL 例程
- 二級狀態（HNSW、GIN、全文搜尋、溢寫）
- 雙向邏輯複製以及外掛擴充主機

協定無關的 Keyspace、目錄變更訂閱、GC 及設定來自 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)；線協定伺服器來自 `anydb_pg_server`。

## 用法

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` 接入真實的組織認證、入站複製、`pgoutput` 出站及線協定伺服器類型；應用層可直接註冊——無需暫代程式碼。

## 功能

- 未啟用任何功能：引擎核心
- `mock`：啟用內嵌式 TiKV/PD 模擬器，用於測試與單節點除錯
- `pg_abi`：連結原生 C 擴充主機
- `builtin_all` 及各獨立擴展功能（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：啟用內建擴展

`mock` 在發布構建中被排除。

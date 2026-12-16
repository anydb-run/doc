# anydb_pg_engine

內置 PostgreSQL 19 引擎。它將目錄、會話、DDL、DML、例程、第二階層狀態以及邏輯複製整合成一個由線路協議伺服器驅動的靜態模組。

## 它解決的問題

PostgreSQL 的執行堆疊遠大於線路協議本身。將引擎與協議伺服器合併到單一應用層套件中，會迫使其他引擎必須連結這個解析器和執行器，導致應用層膨脹到難以審計的程度。

本套件僅保留 PostgreSQL 引擎部分：

- 目錄持久化、組織目錄以及描述子快取
- 會話執行：完整的 `parser -> plan -> exec -> sysview -> gen` 流程
- DDL、DML、分區、索引、觸發器以及 PL/pgSQL 例程
- 第二階層狀態（HNSW、GIN、全文搜尋、溢位）
- 雙向邏輯複製以及外掛擴充主機

與協議無關的 Keyspace、目錄變更訂閱、GC 和設定來自 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)；線路協議伺服器則來自 `anydb_pg_server`。

## 使用方法

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` 會組建完整的組織認證、入站複製、`pgoutput` 出站以及線路協議伺服器類型；應用層可直接註冊它——不需要任何模擬存根。

## 功能

- 未啟用任何功能：引擎核心
- `mock`：啟用內置 TiKV/PD 模擬器，用於測試和單節點除錯
- `pg_abi`：連結原生 C 擴充主機
- `builtin_all` 和個別擴充功能（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：啟用內置擴充功能

`mock` 不會包含在發布版本中。

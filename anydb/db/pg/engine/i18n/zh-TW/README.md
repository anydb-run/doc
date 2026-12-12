# anydb_pg_engine

行程內 PostgreSQL 19 引擎。它把目錄、會話、DDL、DML、例程、二層狀態與邏輯複製組裝成可被線協定伺服器驅動的靜態模組。

## 它解決什麼問題

PostgreSQL 的執行棧遠大於線協定本身。把引擎與協定伺服器混在一個應用層包裡，會讓其他引擎被迫連結這套解析器與執行器，也讓應用層膨脹到難以審查。

本 crate 只保留 PostgreSQL 引擎部分：

- 目錄持久化、租戶目錄與描述子快取
- 會話執行 `parser -> plan -> exec -> sysview -> gen` 全鏈路
- DDL、DML、分區、索引、觸發器與 PL/pgSQL 例程
- 二層狀態（HNSW、GIN、全文檢索、溢寫）
- 雙向邏輯複製與外掛擴充宿主

協定無關的 Keyspace、目錄變更訂閱、GC 與配置來自 [`anydb_runtime`](https://crates.io/crates/anydb_runtime)；線協定伺服器來自 `anydb_pg_server`。

## 使用方式

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` 綁定真實的租戶認證、入站複製、`pgoutput` 出站與線協定伺服器型別，應用層直接註冊，無需佔位實作。

## 特性

- 空特性：引擎本體
- `mock`：啟用行程內 TiKV/PD 模擬器，供測試與單機調試
- `pg_abi`：連結原生 C 擴充宿主
- `builtin_all` 與單項擴充特性（`pg_trgm`、`pgcrypto`、`uuid_ossp`、`citext`、`unaccent`、`fuzzystrmatch`、`pgvector`、`hstore`）：啟用內建擴充

`mock` 不會進入發布構建。

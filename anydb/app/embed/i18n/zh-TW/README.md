# anydb

`anydb` 是 anydb 的嵌入式引擎 crate：在行程內組裝「一個 Infra/CDC/GC 核 + N 個 SQL 工作核」，直接調用 catalog、執行器與 TiKV 客戶端，跳過 PostgreSQL Wire 編解碼。

它解決兩類問題：

- 應用或測試需要在同一行程裡運行真實的多租戶 SQL 引擎，不引入網路與協定開銷；
- 守護程序 `anydbd` 需要一塊可複用的運行時底座：選核、綁定、跨核失效廣播、計費匯聚與優雅關停都集中在這裡。

## 快速開始

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 再加 1 個 Infra 核，共 3 核
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` 在當前執行緒只有一個實例槽位。重複建立會回傳 `Error::DuplicateInstance`，首實例析構後可以重新建立。

## 核心類型

- `AnyDbInstance`：擁有 Infra 核與 `worker_core_cnt` 個工作核；負責選核、有序 CDC 失效廣播、計費與控制佇列。
- `SessionHandle`：`!Send` 的嵌入式 SQL 句柄，綁定當前 reactor。語句經 `anydb_parser -> anydb_plan -> anydb_exec` 執行，虛擬表由 `anydb_sysview` 合成，`EXPLAIN` 由 `anydb_gen` 渲染；支援多表 JOIN、`WHERE`、聚合、窗口函數、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、顯式事務與擴展協定參數。
- `PgTenantAuth`：基於 `TenantPlane` 的登入解析與連線准入，按 TLS SNI、`tenant` 參數、`user@tenant`、預設租戶的順序路由，並透過 `SYS_CONN_LEASE` 在租戶/庫/角色三層執行連線數上限。
- `EmbedSqlSession`：實作 `SqlSessionSpi`，供 `pg/server` 在 PG Wire 連線上直接驅動。
- `EmbedReplBackend`：實作 `pg/repl` 的 `ReplBackend`；槽位與快照水位透過樂觀 Percolator 事務做原子 compare-and-put，變更流來自同一 keyspace 的 CDC。
- `UsageFlushMsg`：`Copy` 計費切片，經 `hio::chan` 從工作核送往 Infra 核。

## 特性門控

`pg` 特性啟用完整的 SQL 執行鏈、Tier-2、全文檢索與分區能力，並拉取 `sql/*`、`anydb_fts`、`anydb_partition` 等相依；`mariadb`、`oracle`、`valkey` 目前只註冊各自的 `EngineModuleSpi` 描述子，不引入 SQL 棧。

僅需非 PostgreSQL 引擎時可使用 `--no-default-features --features valkey`（或 `mariadb`、`oracle`）：嵌入層只暴露設定、模組描述、運行時指標與計費切片，`AnyDbInstance`、`EmbedSqlSession` 等 SQL 類型不參與編譯。

## 設定

`AnyDbConfig` 涵蓋 keyspace、選核、work_mem、TiKV 9 調優、gRPC 壓縮、AutoID 快取、TLS、計費刷寫與冷層佔位。`pd_endpoint_li` 為空時使用行程內確定性 mock 叢集；非空時連線 PD、解析或建立 keyspace、發現 store 並建立真實 TiKV 客戶端。

`tls_mode_explicit` 記錄模式是否由操作者顯式給出：只有推斷出的模式會在證書齊全時提升為 `allow`，顯式 `disabled` 保持不變。`auto_create_keyspace` 控制 keyspace 缺失時是否建立。

關鍵約束：

- `default_tenant_timeout` 只是 `CREATE TENANT` 的建立期模板，預設 `0` 表示不限；運行期沒有任何全域逾時硬上限。
- 工作階段逾時按租戶、庫、角色、工作階段四層取非零最小值，`SET ... = 0` 或超大值都無法突破上層非零上限。
- `autoid` 預設 `max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` 預設 `None`。

## 語句執行語義

- 一條 `SimpleQuery` 可以包含多條語句：`execute_simple` 按解析器給出的語句邊界逐條執行，回傳每條語句的輸出，並在第一條失敗處停止。顯式事務中的失敗會回滾當前事務並進入 `Failed` 狀態。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` 在當前事務內維護儲存點深度，事務外使用回傳 `25P01`；`BEGIN ISOLATION LEVEL ...` 按請求的隔離層級開啟事務，串列化事務的寫偏斜在提交時由謂詞校驗拒絕並回傳 `40001`。
- 掛起的 Portal 在首次 `Execute` 時物化全部行並快取；後續 `Execute` 只按偏移切片，不會重播 DML。逾時在綁定之前檢查。
- 資料修改型 CTE 先執行 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`，把回傳行物化為 `VALUES` 關係後再執行主語句；不支援沒有 `RETURNING` 的修改型 CTE。隱式事務下整個語句在同一事務內提交。
- SQL 游標由 `DECLARE ... CURSOR FOR` 在事務內實體化，`FETCH`/`MOVE` 支援 `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` 與 `BACKWARD`，`CLOSE` 關閉單一或全部游標；提交或回滾時關閉非持有游標，`WITH HOLD` 傳回 `0A000`。
- `now()`、`current_timestamp` 等語句時間在同一語句的所有行與表達式之間保持一致。
- 非 `RETURNING` 的 DML 仍會依實際影響行數產生 `INSERT 0 N`、`UPDATE N`、`DELETE N`。
- `ON CONFLICT DO UPDATE` 從衝突行出發只覆蓋 `SET` 欄位，`EXCLUDED` 與目標表欄位可同時參與表達式；開啟 `anydb.on_conflict_defer_autoid` 時，先偵測主鍵與唯一索引衝突，再分配 AutoID，寫入失敗會回退最後一次分配。同一命令內第二次命中相同衝突目標時傳回 `21000`，`DO UPDATE`、`DO SELECT` 與 `MERGE` 各自攜帶 PostgreSQL 原文提示。

## Tier-2 功能

`SessionHandle` 在規劃器之前處理一組擴充語句：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` 與無參數的 `SELECT func()` 由 `anydb_plpgsql` 編譯執行。目前主機只執行控制流程、賦值、`RAISE` 與表達式，函數體內內嵌 SQL 會傳回 `0A000`。
- `CREATE TRIGGER` / `DROP TRIGGER` 會登記 `anydb_trigger` 的描述元，`INSERT`/`UPDATE`/`DELETE` 前後會依事件各觸發一次語句階段的 `BEFORE`/`AFTER` 觸發器；簡單查詢與擴充查詢協議共用同一條觸發路徑，行階與 transition table 觸發仍需要執行器的行流水線。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` 會建立 `anydb_partition` 目錄，`partition_for(table, key)` 會傳回命中的實體分區。
- `to_tsvector(...) @@ to_tsquery(...)` 直接由 `anydb_fts` 求值，參數以頂層逗號切分，字串內部的逗號不會拆開；`LISTEN`/`UNLISTEN`/`NOTIFY` 會透過引擎內部的會話監聽表分發，由 `take_notification_li()` 取出並遞送。`NOTIFY` 只在事務提交時遞送，回滾或語句失敗時會捨棄暫存項目。`rls_visible(table, cmd, ...)` 使用 `RlsPolicy`/`RlsPlan` 判斷行可見性。

## 拓撲與關閉

`new()` 透過 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` 選取核心；`pin_cpu_li` 非空時會使用 `Placement::PinList`。受限容器拒絕綁定 CPU 時，會保留已選取的核心並記錄一次明確警報。

`run_topology()` 使用 `hio::run_each` 啟動實際的 `N + 1` 個綁定執行緒：每個執行緒內部會呼叫 `pin_verify`，Infra 核心會收集各工作核心的 `CoreState`，將 `ChangeWatcher` 拆出的接收端點交還給對應的工作核心，壓實計費切片，並在真實叢集上推進 GC 安全點。各工作核心會各自建立引擎，並執行呼叫方提供的工作迴圈。

Infra 核心獨佔有序 catalog CDC 流水線、GC 協調與計費壓實；工作核心之間不共享可寫業務狀態。`CdcPipeline` 將已提交的變更投影為精簡的 `InvalidationKey`，`ChangeWatcher` 則依提交順序遞送至每個工作核心的 catalog、租戶、AutoID 與分區失效處理器；當工作核心的環形隊列滿載時，會合併為一次完整失效，恢復後再遞送，不會靜默遺失封包。嵌入式單執行緒組裝與 `run_topology` 使用同一組 `ChangeWatcher` 端點。

單例槽位是進程級原子標記：同一進程中的第二個實例會傳回 `Error::DuplicateInstance`，第一個實例析構後會釋放該標記。`shutdown()` 會停止接收工作並釋放該標記；不會產生殘留句柄。

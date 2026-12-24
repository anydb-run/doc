# anydb

`anydb` 是 anydb 的嵌入式引擎 crate：它在行程內組裝「一個 Infra/CDC/GC 核心 + N 個 SQL 工作核心」，直接呼叫目錄、執行器與 TiKV 用戶端，繞過 PostgreSQL Wire 的編碼/解碼。

它解決兩類問題：

- 應用或測試需要在同一行程中執行一個真實的多租戶 SQL 引擎，且無需承擔網路或協定開銷；
- `anydbd` 守護行程需要一個可重複使用的執行期基座：核心選擇、繫結、跨核心失效廣播、計費聚合以及優雅關機均集中於此。

## 快速入門

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 增加 1 個 Infra 核心，共 3 個核心
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` 每個執行緒僅有一個實例槽位。重複建立將傳回 `Error::DuplicateInstance`；首個實例被釋放後方可重新建立。

## 核心類型

- `AnyDbInstance`：擁有 Infra 核心和 `worker_core_cnt` 個工作核心；負責核心選擇、有序 CDC 失效廣播、計費及控制佇列。
- `SessionHandle`：繫結到目前 Reactor 的 `!Send` 嵌入式 SQL 句柄。語句透過 `anydb_parser -> anydb_plan -> anydb_exec` 執行；虛擬表由 `anydb_sysview` 合成，`EXPLAIN` 由 `anydb_gen` 渲染。支援多表 JOIN、`WHERE`、聚合、視窗函式、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、顯式交易及擴充協定參數。
- `PgOrgAuth`：基於 `OrgPlane` 的登入解析與連線准入，依 TLS SNI、`org` 參數、`user@org`、預設租戶的順序路由，並透過 `SYS_CONN_LEASE` 在租戶/資料庫/角色層級強制執行連線限制。
- `EmbedSqlSession`：實作 `SqlSessionSpi`，使 `pg/server` 可直接透過 PG Wire 連線驅動。
- `EmbedReplBackend`：實作 `pg/repl` 中的 `ReplBackend`；槽位與快照水位線使用樂觀 Percolator 交易實作原子的比較並置（CAS），變更流源自同一鍵空間的 CDC。
- `UsageFlushMsg`：由工作核心透過 `hio::chan` 傳送至 Infra 核心的 `Copy` 計費切片。

## 功能開關

`pg` 功能可啟用完整的 SQL 執行鏈、Tier-2、全文搜尋及分割區功能，並引入 `sql/*`、`anydb_fts` 和 `anydb_partition` 等相依項目；而 `mariadb`、`oracle` 和 `valkey` 目前僅註冊其各自的 `EngineModuleSpi` 描述元，不會引入 SQL 堆疊。

當僅需非 PostgreSQL 引擎時，請使用 `--no-default-features --features valkey`（或 `mariadb`、`oracle`）：此時內嵌層僅暴露設定、模組描述元、執行期指標及計費切片，而 `AnyDbInstance` 和 `EmbedSqlSession` 等 SQL 型別則不會被編譯進來。

## 組態

`AnyDbConfig` 涵蓋鍵空間、核心選擇、工作記憶體、TiKV 9 調校、gRPC 壓縮、AutoID 快取、TLS、計費刷寫以及冷儲存佔位符。當 `pd_endpoint_li` 為空時，將使用處理程序內的確定性模擬叢集；當非空時，則會連線至 PD、解析或建立鍵空間、探索儲存節點並建立真實的 TiKV 用戶端。

`tls_mode_explicit` 用於記錄該模式是否由操作員明確指定：當憑證可用時，僅推斷出的模式會被提升為 `allow`，而明確指定的 `disabled` 則保持不變。`auto_create_keyspace` 用於控制是否在鍵空間不存在時自動建立。

鍵約束：

- `default_org_timeout` 僅作為 `CREATE ORG` 建立時的範本；預設的 `0` 表示無限制。執行期不存在全域逾時硬上限。
- 工作階段逾時由組織、資料庫、角色及工作階段各層級中非零的最小值決定；`SET ... = 0` 或過大的值無法覆寫非零的上層層級上限。
- `autoid` 預設值：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` 預設為 `None`。

## 語句執行語義

- `SimpleQuery` 可包含多條語句：`execute_simple` 依解析器提供的邊界逐條執行這些語句，傳回每條語句的輸出，並在首個失敗處停止。明確交易內的失敗將回滾目前交易並進入 `Failed` 狀態。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` 在目前交易內維護儲存點深度；在交易外使用它們將傳回 `25P01`。`BEGIN ISOLATION LEVEL ...` 以要求的隔離層級開啟交易；可序列化交易中的寫入偏差在提交時透過述詞驗證被拒絕，並傳回 `40001`。
- 待處理的 Portal 在首次 `Execute` 時具象化並快取所有資料列；後續 `Execute` 呼叫僅依位移截取結果，不重播 DML。逾時在繫結前進行檢查。
- 資料修改 CTE 先執行 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`，將傳回的資料列具象化為 `VALUES` 關聯，然後執行主語句；不含 `RETURNING` 的修改型 CTE 不受支援。在隱式交易下，整條語句在同一交易中提交。
- SQL 游標透過 `DECLARE ... CURSOR FOR` 在事務內實體化。`FETCH`/`MOVE` 支援 `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` 和 `BACKWARD`。`CLOSE` 會關閉單一游標或所有游標。未持有的游標在提交或回滾時會關閉。`WITH HOLD` 會傳回 `0A000`。
- 語句時間戳（例如 `now()` 和 `current_timestamp`）在同一語句內的所有行與表達式之間會保持一致。
- 不含 `RETURNING` 的 DML 仍會根據實際影響的行數產生 `INSERT 0 N`、`UPDATE N` 和 `DELETE N`。
- `ON CONFLICT DO UPDATE` 只會用衝突行的值覆寫 `SET` 子句中的欄位。`EXCLUDED` 與目標表的欄位都可以參與表達式計算。啟用 `anydb.on_conflict_defer_autoid` 時，會先偵測主鍵和唯一索引衝突，再分配 AutoID。寫入失敗會回滾最近一次 AutoID 分配。同一命令中第二次命中相同的衝突目標會傳回 `21000`。`DO UPDATE`、`DO SELECT` 和 `MERGE` 各自會附帶 PostgreSQL 原生的錯誤訊息。

## 第二階層功能

`SessionHandle` 會在規劃器之前處理一組擴充語句：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` 以及無參數的 `SELECT func()` 會由 `anydb_plpgsql` 編譯並執行。目前的宿主只會執行控制流程、賦值、`RAISE` 和表達式。嵌入在函數主體中的 SQL 會傳回 `0A000`。
- `CREATE TRIGGER`/`DROP TRIGGER` 會為 `anydb_trigger` 註冊描述子。在 `INSERT`/`UPDATE`/`DELETE` 之前和之後，語句階層的 `BEFORE`/`AFTER` 觸發器會針對每個事件觸發一次。簡單查詢協定和擴充查詢協定會共用相同的觸發器路徑。行階層觸發器和過渡表觸發器仍需要執行器的行流水線支援。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` 會建立一個 `anydb_partition` 目錄。`partition_for(table, key)` 會傳回相符的實體分區。
- `to_tsvector(...) @@ to_tsquery(...)` 會由 `anydb_fts` 直接求值。參數會以頂階逗號分隔，字串內部的逗號不會被視為分隔符。`LISTEN`/`UNLISTEN`/`NOTIFY` 會透過引擎的會話監聽表進行分發。`take_notification_li()` 會擷取並遞送通知。`NOTIFY` 只會在天數提交時遞送。回滾或語句失敗時會捨棄尚未處理的項目。`rls_visible(table, cmd, ...)` 會使用 `RlsPolicy`/`RlsPlan` 判斷行的可見性。

## 拓撲與關閉

`new()` 會透過 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` 選擇核心。當 `pin_cpu_li` 非空時，會使用 `Placement::PinList`。如果受限容器中的 CPU 綁定被拒絕，系統會保留已選的核心，並記錄一條明確的警告日誌。

`run_topology()` 會使用 `hio::run_each` 啟動實際的 `N + 1` 個綁定執行緒。每個執行緒內部會呼叫 `pin_verify`。基礎設施核心會從所有工作核心收集 `CoreState`，將 `ChangeWatcher` 拆分的接收端點交還給對應的工作核心，完成計費切片，並在真實叢集上推進 GC 安全點。每個工作核心會建立自己的引擎，並執行呼叫方提供的工作迴圈。

基礎設施核心獨佔有序目錄的 CDC 管線、GC 協調與帳單結算。工作核心之間不會共用可寫入的業務狀態。`CdcPipeline` 會將已提交的變更投影為精簡的 `InvalidationKey` 條目。`ChangeWatcher` 會按照提交順序，將這些條目分發給各工作核心的目錄、組織、AutoID 和分區失效處理器。當某個工作核心的環形隊列滿時，更新會被合併成一次完整失效通知，並在恢復後交付，不會靜默遺失。嵌入式單執行緒組譯碼與 `run_topology` 會共用相同的 `ChangeWatcher` 端點。

單例插槽是進程階層的原子標誌。在同一個進程中建立第二個實例時，會傳回 `Error::DuplicateInstance`。第一個實例釋放後，該標誌也會隨之解除。`shutdown()` 會停止接收任務並釋放該標誌，不會產生任何殘留句柄。

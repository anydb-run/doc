# anydb

`anydb` 是 anydb 的嵌入式引擎 crate：在進程內組建「一個 Infra/CDC/GC 核心 + N 個 SQL 工作核心」，直接調用目錄、執行器與 TiKV 客戶端，繞過 PostgreSQL Wire 編碼/解碼。

它解決兩類問題：

- 應用程式或測試需在與同進程中運行真實的多租戶 SQL 引擎，且不產生網路或協定開銷；
- `anydbd` 守護程序需要可重用的執行時基礎架構：核心選取、綁定、跨核心無效化廣播、計費彙總與優雅關閉皆集中於此。

## 快速入門

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 新增 1 個 Infra 核心，共 3 個核心
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` 每個執行緒僅有一個實例槽位。重複建立會回傳 `Error::DuplicateInstance`；首次實例釋放後可重新建立。

## 核心類型

- `AnyDbInstance`：擁有 Infra 核心與 `worker_core_cnt` 個工作核心；負責核心選取、有序 CDC 無效化廣播、計費與控制佇列。
- `SessionHandle`：與目前反應器綁定的 `!Send` 嵌入式 SQL 句柄。語句透過 `anydb_parser -> anydb_plan -> anydb_exec` 執行；虛擬表由 `anydb_sysview` 合成，`EXPLAIN` 由 `anydb_gen` 呈現。支援多表 JOIN、`WHERE`、彙總、視窗函數、`ORDER BY`、`MERGE`、`COPY ... TO`、`UPDATE`、`DELETE`、`ON CONFLICT`、顯式事務與擴充協定參數。
- `PgOrgAuth`：基於 `OrgPlane` 的登入解析與連線准入，依 TLS SNI、`org` 參數、`user@org`、預設租戶的順序路由，並透過 `SYS_CONN_LEASE` 在租戶/資料庫/角色層級強制連線限制。
- `EmbedSqlSession`：實作 `SqlSessionSpi`，使 `pg/server` 可直接透過 PG Wire 連線驅動。
- `EmbedReplBackend`：實作 `pg/repl` 中的 `ReplBackend`；槽位與快照水位標記使用樂觀 Percolator 事務進行原子比較並置入，變更串流來自相同鍵空間的 CDC。
- `UsageFlushMsg`：由工作核心透過 `hio::chan` 傳送至 Infra 核心的 `Copy` 計費切片。

## 功能閘

`pg` 功能會啟用完整的 SQL 執行鏈、Tier-2、全文搜尋與分區功能，並引入 `sql/*`、`anydb_fts` 和 `anydb_partition` 等依賴；`mariadb`、`oracle` 和 `valkey` 目前僅註冊各自的 `EngineModuleSpi` 描述符，而不會引入 SQL 堆疊。

當只需要非 PostgreSQL 引擎時，請使用 `--no-default-features --features valkey`（或 `mariadb`、`oracle`）：此時嵌入式層只會提供組態、模組描述符、執行時指標與計費切片，而 `AnyDbInstance` 和 `EmbedSqlSession` 等 SQL 類型則不會被編入。

## 組態

`AnyDbConfig` 涵蓋鍵空間、核心選擇、work_mem、TiKV 9 調校、gRPC 壓縮、AutoID 快取、TLS、計費匯出與冷層佔位符。當 `pd_endpoint_li` 為空時，會使用程序內的確定性模擬叢集；當非空時，則會連線至 PD、解析或建立鍵空間、發現儲存節點，並建立真實的 TiKV 客戶端。

`tls_mode_explicit` 會記錄該模式是否由操作人員明確指定：僅當憑證可用時，推斷出的模式才升級為 `allow`，而明確設定的 `disabled` 則維持不變。`auto_create_keyspace` 則控制當鍵空間不存在時是否自動建立。

鍵限制：

- `default_org_timeout` 僅是 `CREATE ORG` 建立時的範本；預設值 `0` 表示無限制。執行時並無全域性的硬性超時上限。
- 會話超時由組織、資料庫、角色與會話層級中非零的最小值決定；`SET ... = 0` 或過大的值無法覆蓋較高層級的非零上限。
- `autoid` 預設值：`max_entry = 65536`、`ttl_ms = 60000`、`min_step = 8`、`max_step = 32768`、`max_step_i32 = 4096`。
- `cold_store` 預設為 `None`。

## 語句執行語義

- 一個 `SimpleQuery` 可包含多條陳述式：`execute_simple` 會依解析器提供的邊界逐一執行這些陳述式，回傳每條陳述式的輸出，並在首次失敗時停止。明確交易內的失敗會回滾目前交易並進入 `Failed` 狀態。`SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` 會在目前交易內維護存檔點深度；在交易外使用這些指令會回傳 `25P01`。`BEGIN ISOLATION LEVEL ...` 會以要求的隔離層級啟動交易；可序列化交易中的寫偏斜會在提交時經謂詞驗證而被拒絕，並回傳 `40001`。
- 掛起状态的 Portal 在首次 `Execute` 時會具體化並快取所有列；後續的 `Execute` 調用僅依偏移量進行切片，不會重新執行 DML。超時檢查在綁定之前進行。
- 資料修改型 CTE 會先執行 `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`，將回傳的列具體化為 `VALUES` 關係式，再執行主陳述式；不帶 `RETURNING` 的修改型 CTE 不受支援。在隱式交易下，整條陳述式在同一筆交易中提交。
- SQL 游標透過 `DECLARE ... CURSOR FOR` 在交易內具體化。`FETCH`/`MOVE` 支援 `NEXT`、`PRIOR`、`FIRST`、`LAST`、`ALL`、`FORWARD` 及 `BACKWARD`。`CLOSE` 可關閉單一游標或全部游標。非持有型游標會在提交或回滾時關閉。`WITH HOLD` 回傳 `0A000`。
- 陳述式時間戳記（如 `now()` 與 `current_timestamp`）在同一陳述式的所有列與表達式中保持一致。
- 不帶 `RETURNING` 的 DML 仍會依實際受影響的列數產生 `INSERT 0 N`、`UPDATE N` 及 `DELETE N`。
- `ON CONFLICT DO UPDATE` 僅從衝突列覆寫 `SET` 欄位。`EXCLUDED` 與目標表的欄位皆可參與表達式。啟用 `anydb.on_conflict_defer_autoid` 時，會先偵測主鍵與唯一索引衝突，再分配 AutoID。寫入失敗時會回滾最後一次 AutoID 分配。同一指令中第二次命中相同衝突目標時回傳 `21000`。`DO UPDATE`、`DO SELECT` 及 `MERGE` 各自攜帶原生的 PostgreSQL 錯誤訊息。

## 第二階能力

`SessionHandle` 在規劃器之前處理一組擴展陳述式：

- `DO $$ ... $$`、`CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`、`DROP [FUNCTION|PROCEDURE] [IF EXISTS]`、`CALL` 以及無參數的 `SELECT func()` 皆由 `anydb_plpgsql` 進行編譯與執行。目前主機僅執行控制流程、賦值、`RAISE` 與運算式。函式主體內嵌的 SQL 會回傳 `0A000`。
- `CREATE TRIGGER`／`DROP TRIGGER` 為 `anydb_trigger` 註冊描述子。在 `INSERT`／`UPDATE`／`DELETE` 前後，語句層級的 `BEFORE`／`AFTER` 觸發器每次事件僅觸發一次。簡易與延伸查詢協定共用相同的觸發器路徑。列層級與過渡表觸發器仍需執行器的列管線支援。
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` 會建立一個 `anydb_partition` 目錄。`partition_for(table, key)` 回傳對應的實體分區。
- `to_tsvector(...) @@ to_tsquery(...)` 由 `anydb_fts` 直接求值。參數依頂層逗號分割。字串內的逗號不會被分割。`LISTEN`／`UNLISTEN`／`NOTIFY` 透過引擎的會話監聽表進行調度。`take_notification_li()` 取得並遞送通知。`NOTIFY` 僅在交易提交時遞送。掛起的項目會在回滾或語句失敗時被丟棄。`rls_visible(table, cmd, ...)` 依據 `RlsPolicy`／`RlsPlan` 判斷列可見性。

## 拓撲與關閉

`new()` 透過 `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` 選取核心。當 `pin_cpu_li` 非空時，使用 `Placement::PinList`。若 CPU 繫結在受限容器中遭拒，則保留已選取的核心並記錄一則明確的警告。

`run_topology()` 使用 `hio::run_each` 啟動實際的 `N + 1` 個繫結執行緒。每個執行緒內部會呼叫 `pin_verify`。Infra 核心從所有工作者核心收集 `CoreState`，將自 `ChangeWatcher` 分割出的接收端點交給對應的工作者核心，完成計費切片，並在實際叢集上推進 GC 安全點。每個工作者核心建立各自的引擎並執行由呼叫端提供的工作迴圈。

Infra 核心獨有有序目錄 CDC 流水線、GC 協調以及帳單結算最終化功能。工作核心之間不共享可寫業務狀態。`CdcPipeline` 會將已提交的變更投影為精簡的 `InvalidationKey` 條目。`ChangeWatcher` 會依提交順序將這些條目傳遞至各工作核心的目錄、組織、AutoID 及分區失效處理程式。當工作核心的環形佇列滿載時，更新會合併為單一完整失效通知，並在恢復後傳遞，不會靜默遺失。內嵌的單執行緒組件與 `run_topology` 共用相同的 `ChangeWatcher` 端點。

Singleton 插槽是程序層級的原子旗標。在同一程序中建立第二個實例時，會回傳 `Error::DuplicateInstance`。第一個實例被釋放後，該旗標即遭釋放。`shutdown()` 會停止接受工作並釋放旗標，不會產生任何殘留句柄。

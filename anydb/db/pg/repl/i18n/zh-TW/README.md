# anydb_pg_repl

標準 PostgreSQL 19 與 TiKV 之間的雙向邏輯複製。

出站方向將 TiKV CDC 轉換成 `pgoutput` v1–v4，未改動的 PostgreSQL 19 從庫可以直接對 `anydb` 執行 `CREATE SUBSCRIPTION`。

入站方向消費標準主庫，保留未變化的 TOAST 欄位，並為每筆寫入加註標記，避免出站 CDC 將寫入彈回主庫。

## 出站

`LsnTsoCodec` 將一個 TiKV 提交時間戳映射成三個 PostgreSQL 位置：

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

該映射在 TSO 低 59 位上構成全序。啟動時以 `assert_commit_ts` 拒絕超出視窗的時間戳。

`PrimaryKeepalive.wal_end` 不超過 `(min_unflushed_commit_ts - 1) << 1`，心跳不會確認尚未送達從庫的事務。

`ReplHandlerSpi` 處理 `IDENTIFY_SYSTEM`、`TIMELINE_HISTORY`、`CREATE_REPLICATION_SLOT`、`DROP_REPLICATION_SLOT`、`READ_REPLICATION_SLOT` 與 `START_REPLICATION ... LOGICAL`。`systemid` 取 `hash64(pd_cluster_id, keyspace_id)`，不暴露 PD 識別資訊。

`START_REPLICATION` 的 `streaming`、`two_phase` 與 `messages` 選項原樣進入 `StreamSetup` 與發布流。`streaming` 要求 `proto_version` 至少為 2，`two_phase` 至少為 3 且槽位建立時已啟用 `two_phase`，否則傳回協議錯誤。

槽位狀態寫入 `SYS_REPL_SLOT`，租約 epoch 單調遞增。取得、確認與釋放都是針對已讀行進行 compare-and-put 寫入，兩個 worker 不可能同時贏得同一 epoch；舊 worker 會收到 `LeaseFenced`，不會覆蓋已確認位置。每次 `StandbyStatusUpdate` 都以 `confirmed_commit_ts - 1` 呼叫 PD `SetGCBarrier` 安裝 GC Barrier，標識為帶 keyspace 前綴的 `anydb_ks{id}_slot_{id}`。

`SYS_REPL_SNAPSHOT` 在叢集層級保存 `SNAPSHOT 'export' | 'use' | 'nothing'` 的記錄，落在任意核心的 `tablesync` worker 都能讀到同一個 `snapshot_ts`。匯出快照時還會註冊 PD 服務安全點，避免初始 `COPY` 完成前被 GC 回收。

## 幀

`ResolvedHeap` 將數據流與 `SYS_META_OBJ` / `SYS_DDL_JOB` 事件依 `(commit_ts, start_ts)` 合併成一條順序。

- 模式 A 的 `TRUNCATE` 在自身提交時間戳發出 `Truncate ('T')`，附上語句的 `CASCADE` 與 `RESTART IDENTITY` 選項位，登記退役的舊作用域，並屏蔽 `old_scope_id` 的延遲刪除鍵。
- 擴展類型（`i8..u128`、`vector`）在引用它的第一條 `Relation ('R')` 之前傳送 `Type ('Y')`。
- `Relation` 只設定 `0x01` 主鍵標誌；`NOT NULL` 與預設值由從庫目錄提供。
- 冷缺失的 `OldValue` 於 `commit_ts - 1` 回溯查詢；若仍缺失則報錯，絕不把更新當作插入。
- v4 中止記錄攜帶 24 位元組的 `abort_lsn` / `abort_time`。
- 事務逐行產出，每行之間會清空傳送佇列，單條流最多緩衝 64 MiB（`ReplConfig::max_buffer_len`）。

## 入站

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` 接受 `disable`、`allow`、`prefer`、`require`、`verify-ca` 與 `verify-full`。

`PgReplSubscriber` 依次執行 `IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、初始 `COPY` 與 `START_REPLICATION ... (origin 'none', proto_version '4')`。`applied_lsn` 給出最後落盤的提交位點，呼叫方可持久化並在重連後傳給 `resume_from`。

`InboundState` 將收到的訊息應用到 `InboundSink`。`Origin` 記錄最新上游來源位點並消費，`Message` 被消費但不改變狀態，`BeginPrepare` 開啟兩階段事務，`Prepare` 再交給 `InboundSink::prepare`。遇到 `'u'` 欄位時先讀取 TiKV 目前行再寫回原值，絕不寫成 `NULL`。

落盤鉤子同時收到 `session_replication_role = replica`，引擎為每筆事務打上 `REPL_INBOUND_SOURCE = 1`，配合出站 `filter_loop` 形成雙向零迴圈。

## 後端邊界

`ReplBackend` 是唯一的儲存契約。部署層以 keyspace 客戶端、目錄快取與 PD 客戶端實作它；`pg/repl` 位於 `pg/server` 之下，僅依賴 `pg/spi`。

`PgReplService` 實作 `ReplHandlerSpi`，連線仍由伺服器端持有，由它依 PostgreSQL 19 `tablesync` 的要求混合路由 SQL 與複製指令。

## 限制

- 拒絕物理複製指令（`BASE_BACKUP`、`UPLOAD_MANIFEST`）。
- `REPLICA IDENTITY NOTHING` 的表上的 `DELETE` 會被拒絕：`pgoutput` 無法給出鍵元組。
- `prefer` 先走 TLS，僅在服務端拒絕升級時回退明文；`allow` 先走明文，服務端拒絕明文時改用 TLS 重試。認證失敗不會重試。
- 引擎與後端解耦；TiKV 適配器與 PostgreSQL 19 容器端到端測試屬於部署與整合層。

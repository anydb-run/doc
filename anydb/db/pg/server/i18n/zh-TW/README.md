# anydb_pg_server

anydb 的 PostgreSQL 19 會話狀態機：認證登入、SQL 與複製協定分流、五類超時、閒置連線停放。

## 解決什麼問題

`pg/net` 只負責收發位元組與 TLS 握手，引擎只公開 SQL 與複製介面，兩者之間還缺一層協定狀態機。本 crate 補齊這層：它將 `StartupMessage` 解析為登入請求，經租戶路由完成 SCRAM-SHA-256 認證，再把後續封包按語法分派給 `SqlSessionSpi` 或 `ReplHandlerSpi`。

會話始終留在接受連線的那個 `hio` 核心上。執行期間沒有跨核心鎖、原子計數或共享會話狀態；閒置連線連任務與定時器都不保留。

## 架構

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> 租戶、資料庫、角色原數據
      |
      +-- SqlSessionSpi      簡單查詢、擴展查詢、執行與回滾
      +-- ReplHandlerSpi     replication=database 命令與 CopyBoth 流
```

`Server<S, R, A>` 針對三個 SPI 的泛型：`S` 執行 SQL，`R` 處理複製，`A` 解析登入原數據並校驗連線配額。另外由 `SessionOpenSpi` 在認證成功後建立 `S` 與 `R` 實例。

`Server::stat()` 傳回本核心的 `ServerStat`，其中 `active()` 是註冊中的會話數，`idle()` 是停放連線數；兩者都是 `Cell` 計數，同一 reactor 上的管理端可直接讀取。

## 優雅中斷

`stop` 命中後接受任務退出，`Server::run` 依次：

1. 從閒置表中取出每個連線，傳送 `FATAL 57P01`（`terminating connection due to administrator command`）後關閉並釋放槽位；
2. 在 `ServerCfg::shutdown_grace`（預設 30 秒）內等待活躍會話完成；
3. 超時後對仍註冊的會話呼叫 `CancelRegistry::abort_all`，讓執行器回滾；
4. 會話在兩幀之間等待時也會監聽中斷記號，因此中斷或取消能喚醒讀取並先回滾；仍阻塞的會話再由任務句柄取消，確保中斷不會無限等待。

## 使用

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// 每個核心構造一次；CancelCfg 可選，用於跨核 CancelRequest。
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // listener 由呼叫方用 net 設定綁定，見 examples 與整合測試。
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` 將 `Disabled` 變成「無憑證、`SSLRequest` 回 `N`」，將 `Require` 的拒絕延後到啟動封包階段，從而能向客戶端傳回 `28000` 而不是直接中斷。

## 啟動與登入

`StartupMessage` 支援 `user`、`database`、`options`、`tenant` 與 `replication=database`。

主版本必須為 3；次版本高於 3.2 時回落到 3.2，並先傳送 `NegotiateProtocolVersion`。以 `_pq_.` 開頭的未知啟動參數同樣透過該訊息回報，客戶端據此判斷哪些協定擴展未被接受。

租戶來源按優先順序解析：

1. TLS SNI 的 `<tenant>.domain`；
2. `options -c tenant=...` 或 `-c anydb.tenant=...`；
3. 複合角色名 `<role>@<tenant>`；
4. 單租戶或嵌入式部署設定的預設租戶。

`EngineAuthSpi` 按 `(tenant_id, name)` 傳回租戶隔離的角色、資料庫與超時上限；隨後校驗 `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)`，超出則傳回 `53300`。

認證固定使用 SCRAM-SHA-256，校驗子來自角色的 `TenantRole.credential`。角色的 `rolvaliduntil`（`TenantRole.valid_until_us`）已過期時同樣以 `28P01` 拒絕，客戶端無法據此區分密碼錯誤與憑證過期。成功後按 PG 19 順序傳送 `server_version=19.0`、`server_version_num=190000`、編碼、`DateStyle`、`TimeZone`、`integer_datetimes`、`standard_conforming_strings` 與 `is_superuser`，再傳送 `BackendKeyData` 與第一個 `ReadyForQuery`。

`SessionIdentity` 在認證時一次寫入，並以 `Rc<SessionIdentity>` 在活動會話與停放會話之間共享；其中的資料庫名是裸名，與目錄中的 `pg_database.datname` 一致。

## 查詢協定

簡單查詢按頂層分號拆分，拆分使用 `anydb_parser` 的字法分析器，因此引號、美元引用、註解與轉逸字串中的分號不會誤拆。單條出錯即停止後續語句。

擴展查詢支援 `Parse`、`Bind`、`Describe`、`Execute`、`Close`、`Flush` 與 `Sync`。出錯後忽略封包直到 `Sync`；`Execute` 達到 `max_row` 時傳回 `PortalSuspended`。

`SET TRANSACTION SNAPSHOT '<id>'` 在事務區塊外傳回 `25001`，在事務內交給執行器關聯全叢集快照。

## 複製分流

`replication=database` 連線不整條交給複製層。每個簡單查詢片段都先判斷是否為複製命令：`IDENTIFY_SYSTEM`、`CREATE_REPLICATION_SLOT`、`START_REPLICATION` 等進入 `ReplHandlerSpi`，其餘仍然是 SQL。同一個連線可依序執行 `BEGIN`、`COPY ... TO STDOUT` 與 `START_REPLICATION`，適配 PG 19 的 `CreateSubscription` 與 tablesync。

`START_REPLICATION` 傳回的流依 `CopyBothResponse`、`CopyData`、`CopyDone` 與 `CommandComplete` 編碼，同時讀取訂閱端傳來的 `StandbyStatusUpdate`。

## 超時

五個 GUC 都由 `EffectiveTimeout::resolve(session, tenant, database, role)` 計算，每層取最小非零值。`0` 只表示該層未設，不能關閉上層上限；沒有全域執行階段硬性上限。

| GUC | SQLSTATE | 級別 |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR，僅在實際鎖等待期間計時，與 statement 同時到期時優先 |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

超時、取消與中斷都會先觸發 `AbortToken`，再呼叫 `abort_and_rollback()` 釋放悲觀鎖與未提交事務。

租戶、資料庫與角色的上限在登入時寫入不可變 `SessionIdentity`；每次 `SET` 後依這些上限重新求解。已認證連線若要感知事後下調的元資料上限，需要重新登入。

會話也公開 `anydb.on_conflict_defer_autoid`（預設 `on`），由 `SET`、`SHOW`、`RESET` 直接回應。

## 閒置連線

會話在 `ReadyForQuery('I')` 且讀寫緩衝為空時脫水：

- socket 與精簡的 `PgIdleSession` 一起停入 `anydb_net::IdleConnPool`；該結構上限 112 位元組，認證資訊以 `Rc<SessionIdentity>` 共享，不複製身分；
- 停放連線不保留執行器任務、定時器或活動取消註冊，只在 `IdleCancel` 中保留中斷來源與定長金鑰；
- `GucDelta` 與 `PrepTable` 以 `Box` 按需持有；深休眠時序列化為 `DehydratedOverlay`，恢復時再解碼；
- 每秒一次粗粒度掃描執行 `idle_session_timeout`，命中後重新取回連線並傳送 `FATAL 57P05`；
- 連線再次可讀時從閒置集合取回，重新開啟執行器、恢復 GUC 與命名預備語句，然後繼續處理封包。取回與關閉路徑沿用監聽器的 `StreamCfg`，不再退回預設設定。

本機 socket 沒有停放路徑，因此 `ServerCfg.idle_park` 對它自動關閉，會話保持活躍。

## 取消

活躍連線在 `CancelRegistry` 中保存金鑰的定長 MAC。協定 3.0 使用 4 位元組金鑰，協定 3.2 使用衍生出的 16 位元組金鑰，校驗全部為常數時間。

閒置連線不保留 `CancelRegistry` 項，只保留一個含中斷來源與定長金鑰的停放項：`CancelRequest` 到達後依 `pid`、`conn_epoch` 與協定版本重新衍生並比較。取消經 `CancelHub` 投送至連線所屬核，喚醒等待中的語句；停放的連線在下次掃描時收到 `57014` 並關閉。

## 傳輸安全

- `Disabled`：無憑證，`SSLRequest` 回 `N`，接受明文。
- `Allow`：同一監聽同時接受明文與 TLS，支援 PG 17 直接 TLS 的 `0x16` 起始與核心 TLS 卸載。
- `Require`：明文啟動傳回 `28000`；租戶的 `require_tls` 也傳回 `28000`。

SNI 由傳輸整合方在 `serve_conn` 時傳入。`pg/net` 目前的監聽器不公開 SNI，生產入口使用預設租戶或 `options`/複合角色名完成路由；測試直接傳入 SNI 覆蓋優先序。

## 測試

整合測試用真實迴圈 TCP 與 TLS 連線，並實作三個 SPI 的模擬執行器：

- 啟動、參數突發、`user@tenant`、`options`、SNI、SCRAM 與 `28P01`；
- 多語句遇錯停止、完整 `ErrorResponse` 欄位、擴展查詢 `'E'` 狀態與 `Sync` 恢復、`PortalSuspended`；
- `replication=database` 同連線混合 SQL 與複製命令；
- 五個超時、租戶上限與零值繞過、FATAL 關閉；
- `CancelRequest` 的活躍與停放兩條路徑、錯誤金鑰、3.0 與 3.2；
- `IdleTcpSet` 停放/取回、GUC 與預備語句恢復、深休眠頁序列化；
- TLS 升級、直接 TLS 與 `Disabled` 回 `N`。

執行：

```text
cargo nextest run -p anydb_pg_server
```

# anydb_pg_net

anydb 的網路存取層：每個 hio 工作核心都會獨立監聽 TCP 和 Unix 域套接字，完成 PostgreSQL 啟動協商與 TLS 升級，並提供可複用的封幀流、跨核心取消路由以及優雅關機能力。

基於 [hio](https://atomgit.com/net3/hio) 的單核心執行時；熱路徑在執行緒之間不共享任何狀態。關機由訊號監聽與零緩衝區關閉廣播驅動——不需週期性輪詢。

## 功能

- 每個核心透過 `bind_reused` 監聽相同的 TCP 位址；核心會將連線分發到各核心的佇列。同一介面也支援形如 `/tmp/.s.PGSQL.<port>` 的本機套接字。
- 啟動封包接受主版本 3 的任意次版本；高於 3.2 的次版本會交由伺服器回退處理，伺服器將送出 `NegotiateProtocolVersion`。傳輸層不會提前拒絕。
- `SSLRequest` 會就地升級為 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)；連線共享各核心的 `NetCore::shared_pool()` 緩衝區池。
- 當首個位元組為 `0x16` 時，即為直接 TLS（`sslnegotiation=direct`）：先窺探（peek），使這些位元組保留在核心接收佇列中；TLS 層直接讀取 ClientHello，無需拼接前綴或等待 `SSLRequest`。
- 開啟 `hio` 的 `tls` 特性後，流量走 kTLS：握手完成即把流量金鑰交給核心，並清零使用者態 TLS 狀態；核心在記錄邊界（對端 `close_notify`）回報的 `-EIO` 會被歸一為乾淨的 EOF。
- `NetCfg::tls_mode` 提供 `Disabled`、`Allow` 和 `Require`：未設定憑證時，`Allow` 降級為 `Disabled`，從而支援零憑證啟動；對於明文 `StartupMessage`，`Require` 會回傳 SQLSTATE `28000`。
- TLS 憑證透過 `TlsAcceptorSlot` 按核心熱替換；SIGHUP 觸發重新讀取檔案，而進行中的握手則繼續使用舊憑證。
- `PgStream` 僅在首次讀取時從緩衝區池借用一個 4 KiB 區塊；一般封幀不會被複製。閒置時不持有任何讀寫緩衝區；閒置等待只包覆 `AsyncReadable::readable()`，超時不會取消正在進行的 `io.read`。
- 明文連線和 kTLS 連線都可以透過 `into_idle` 脫水為 `IdleState`，並停放於 `hio::idle::IdleTcpSet`；`from_idle` 會恢復後續讀取，並在緩衝區仍有位元組時回傳 `WouldBlock`。首次明文讀取會經過 `recv_managed()`。
- `CancelHub` 透過 `pid % core_cnt` 將 `CancelReq` 路由至會話核心；`CancelRegistry` 僅儲存 16 位元組帶金鑰 MAC，而 `derive_cancel_secret` 從 `pid`、連線代次和協定版本中無狀態地派生金鑰。
- `Shutdown` 由 `watch_shutdown_with` 及 `hio::chan` 關閉廣播喚醒；`wait()` 不使用輪詢間隔。
- 客戶端統一的 `connect_tcp`（Happy Eyeballs v2）與 `connect_uds` 撥號邏輯；`PgReplClient` 提供出站邏輯複製連線。

## 用法

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// 在啟動封包之後，回映每一個協定框架。
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 無待讀資料時立即回寫，避免延遲確認。
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

對於多核心執行時，請使用 `#[hio::main(core_cnt = 2, mode = "each")]`；每個核心執行相同的綁定邏輯以共享位址。完整範例請參見 `examples/echo.rs`。

## API

### 監聽

- `Listener::bind_tcp`：透過 `bind_reused` 綁定 TCP；多個核心可綁定相同位址。
- `Listener::bind_uds`：綁定 Unix 域套接字；`uds_path(port)` 產生 PostgreSQL 預設路徑。
- `Listener::accept`：接受連線並視需要完成 `SSLRequest`/TLS 協商，回傳 `Incoming::Conn` 或 `Incoming::Cancel`。
- `Listener::serve`：依序處理各會話；並發會話統一分派至 `anydb_net::CoreServer`。
- `NetCfg`：設定封幀通道、TLS、`TlsMode`、取消路由、啟動超時及 `TCP_NODELAY`（預設啟用）；`tcp_defer_accept`、`keep_alive`、`tcp_user_timeout` 分別對應 `TCP_DEFER_ACCEPT`、`TCP_KEEP*`、`TCP_USER_TIMEOUT`，預設均關閉——若後端不支援某選項，僅記錄偵錯日誌而不中斷連線接受；`effective_tls_mode` 回報實際生效的策略。
- 監聽器不設定 `SO_RCVBUF`/`SO_SNDBUF`；接收與傳送緩衝區交由核心自動調優。

### 工作階段

- `Conn::read_startup`：讀取啟動封包資料。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`：帶型別封幀的 I/O。
- `PgStream::buffered_in`：已緩衝但尚未處理的請求位元組數。
- `PgStream::pending_out`：等待刷出的回應位元組數。
- `Conn::into_idle` / `Conn::from_idle`：擷取並恢復閒置連線狀態；當傳送或接收緩衝區仍有殘留資料時，`PgStream::into_idle` 回傳 `Error::IdleWouldBlock`。

### TLS

- `TlsMode::{Disabled, Allow, Require}`：明文、混合與強制 TLS；`Require` 拒絕明文啟動並映射為 `28000`。
- `TlsSource::pem` / `der`: 憑證來源，支援 PEM 檔案或執行時產生的 DER。
- `TlsAcceptorSlot::new` / `with_pool`：為此核心建立 TLS 接收端，共用緩衝區池。
- `TlsAcceptorSlot::reload` / `install`：重新載入或取代憑證。
- `TlsAcceptorSlot::arm_reload`：收到 SIGHUP 時自動熱替換。

### 取消與關閉

- `CancelReq`：固定大小的 POD，包含 pid、金鑰長度及 256 位元組的金鑰緩衝區；`new` 驗證 4 至 256 位元組，`secret_slice` 傳回有效字首。
- `CancelHub::new`：為每個核心建立無鎖收件匣。
- `CancelHub::pid_for` / `owner_of` / `route`：依 pid 分配、定位並路由完整的 `CancelReq`；`route_u32` 相容舊版零金鑰呼叫。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：在本核心註冊會話，採用常數時間驗證；項目僅儲存 16 位元組 MAC；`register_u32` 相容舊版呼叫。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：無狀態地從 `pid`、`conn_epoch` 及協定版本衍生出 `CancelKey`；閒置會話無需儲存金鑰。
- `is_ktls_close_notify`：在 kTLS 記錄邊界處偵測 `EIO`。
- `serve_cancel`：在會話所在的核心處理取消請求；驗證失敗不會觸發 `AbortToken`。
- `Shutdown`：複製共用的 SIGINT/SIGTERM 閂鎖與關閉廣播；`wait` 以事件驅動方式阻塞，`trigger` 手動觸發。

### 客戶端

- `connect_tcp`：Happy Eyeballs v2，先解析主機名以支援雙位址族，再交錯建立連線。
- `connect_uds`：連線本機套接字。
- `dial`：根據 `Endpoint` 均勻選取。
- `ReplCfg`、`PgReplClient`：以 `replication=database` 啟動，採用 SCRAM-SHA-256 認證，可選用使用者空間 TLS（不含金鑰擷取）；`start_replication` 傳送 `START_REPLICATION` 並消費至 `CopyBothResponse`，隨後交換 `XLogData`、`PrimaryKeepalive` 與 `StandbyStatusUpdate`；`stream_mut` 允許其他複製命令共用同一幀通道。

## 設計亮點

讀取緩衝區從 `BufPool` 租用：首段固定為 4 KiB，若幀在一兩次讀取內抵達則直接借用，無需逐幀複製。超出 64 KiB 池上限的幀會退回堆積緩衝區，容量以當前大小為基礎倍增成長，讀取的攤還複雜度為 O(n)；完全消費後，超過 4 個讀取段的緩衝區將被釋放。寫入緩衝區在刷新後立即歸還，閒置連線不保留任何使用者空間緩衝區。

寫入以幀為單位批次處理。當批次超出首段容量時，會開啟第二段，而非將首段整體複製至更大的緩衝區；刷新操作透過 `hio_buf::IoPair` 將兩段一併交給單一的 `writev`，因此管線式回應通常只需一次系統呼叫。

TLS 設定由 rustls 以 `Arc` 持有——這是本 crate 中唯一的共用邊界；連線建立後，每個核心僅保留 `Rc<TlsAcceptor>` 與 `Rc<BufPool>`。

取消請求可能落在任意核心上；`CancelHub` 僅憑 pid 選擇收件匣，不引入任何鎖。目標核心以常數時間比較驗證 16 位元組 MAC 或衍生金鑰，僅在驗證通過後才由該核心的 `AbortSource` 通知會話。

直接 TLS 使用 `MSG_PEEK` 探測單一字

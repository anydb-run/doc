# anydb_pg_net

anydb 的網路存取層：每個 hio 工作核心獨立監聽 TCP 與 Unix 網域套接字，完成 PostgreSQL 啟動協商與 TLS 升級，並提供可重複使用的封裝串流、跨核心取消路由與優雅關閉。

基於 [hio](https://atomgit.com/net3/hio) 的單核心執行環境；熱路徑在各執行緒之間不共享任何狀態。關閉動作由訊號監聽與零緩衝區關閉廣播驅動，不會進行週期性輪詢。

## 功能

- 每個核心透過 `bind_reused` 監聽相同的 TCP 位址；核心將連線分發至各核心的佇列。相同介面也支援格式為 `/tmp/.s.PGSQL.<port>` 的本機端套接字。
- 啟動封包接受主版本 3 的任何次版本；次版本高於 3.2 時會轉交給伺服器進行降階處理，由伺服器發送 `NegotiateProtocolVersion`。傳輸層不會在早期階段拒絕連線。
- `SSLRequest` 會原地升級為 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)；連線共享各核心的 `NetCore::shared_pool()` 緩衝區池。
- 當第一個位元組為 `0x16` 時，即表示已啟用直接 TLS（`sslnegotiation=direct`）：先進行探測，使位元組保留在核心的接收佇列中；TLS 層會直接讀取 ClientHello，不需前綴拼接，也無需等待 `SSLRequest`。
- 啟用 `hio` 的 `tls` 功能後，流量會經過 kTLS：握手完成後，流量金鑰轉交給核心，使用者空間的 TLS 狀態則被清零；核心在記錄邊界（對端 `close_notify`）時回報的 `-EIO` 會被正規化為乾淨的 EOF。
- `NetCfg::tls_mode` 提供 `Disabled`、`Allow` 與 `Require` 三種模式：未設定憑證時，`Allow` 會降階為 `Disabled`，以支援無憑證啟動；`Require` 會針對純文字 `StartupMessage` 回傳 SQLSTATE `28000`。
- TLS 憑證可透過 `TlsAcceptorSlot` 在各核心上進行熱替換；SIGHUP 會觸發重新讀取檔案，而進行中的握手則繼續使用舊憑證。
- `PgStream` 僅在首次讀取時從緩衝區池借用一個 4 KiB 區塊；一般封包不會被複製。閒置時不會保留任何讀寫緩衝區；閒置等待只會包圍 `AsyncReadable::readable()`，超時也不會取消進行中的 `io.read`。
- 純文字與 kTLS 連線皆可透過 `into_idle` 脫水至 `IdleState`，並停泊在 `hio::idle::IdleTcpSet` 中；`from_idle` 會恢復後續讀取，當緩衝區中仍有位元組時則回傳 `WouldBlock`。首次純文字讀取會經過 `recv_managed()`。
- `CancelHub` 將 `CancelReq` 路由至由 `pid % core_cnt` 指定的會話核心；`CancelRegistry` 僅儲存 16 位元組的鍵控 MAC，而 `derive_cancel_secret` 從 `pid`、連線生成次數與協定版本無狀態地衍生金鑰。
- `Shutdown` 由 `watch_shutdown_with` 與 `hio::chan` 關閉廣播喚醒；`wait()` 不使用輪詢間隔。
- 客戶端統一了 `connect_tcp`（Happy Eyeballs v2）與 `connect_uds` 的撥號流程；`PgReplClient` 提供出站邏輯複製連線。

## 使用方式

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
    // 當沒有未讀取資料時立即回寫，避免延遲 ACK。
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

對於多核心執行環境，請使用 `#[hio::main(core_cnt = 2, mode = "each")]`；每個核心皆執行相同的綁定邏輯以共用該位址。完整範例請參閱 `examples/echo.rs`。

## API

### 監聽

- `Listener::bind_tcp`：透過 `bind_reused` 綁定 TCP；多個核心可以綁定相同的位址。
- `Listener::bind_uds`：綁定 Unix 領域套接字；`uds_path(port)` 會產生 PostgreSQL 預設路徑。
- `Listener::accept`：接受連線並視需要完成 `SSLRequest`/TLS 協商，回傳 `Incoming::Conn` 或 `Incoming::Cancel`。
- `Listener::serve`：以同步方式處理每個會話；並行會話會均勻分派至 `anydb_net::CoreServer`。
- `NetCfg`：設定框架通道、TLS、`TlsMode`、中斷路由、啟動超時以及 `TCP_NODELAY`（預設啟用）；`tcp_defer_accept`、`keep_alive` 與 `tcp_user_timeout` 分別對應 `TCP_DEFER_ACCEPT`、`TCP_KEEP*` 與 `TCP_USER_TIMEOUT`，且預設皆為關閉——若後端不支援某項選項，系統會記錄除錯日誌但不中斷接受連線；`effective_tls_mode` 回報實際執行的強制政策。
- 監聽器不會設定 `SO_RCVBUF`/`SO_SNDBUF`；接收與傳送緩衝區交由核心自動調整。

### 工作階段

- `Conn::read_startup`: 讀取啟動封包。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: 有型封包的 I/O 操作。
- `PgStream::buffered_in`: 已緩衝但尚未消費的請求位元組數。
- `PgStream::pending_out`: 待刷出的回應位元組數。
- `Conn::into_idle` / `Conn::from_idle`: 序列化與還原閒置連線；當傳送或接收緩衝區仍有殘留資料時，`PgStream::into_idle` 會回傳 `Error::IdleWouldBlock`。

### TLS

- `TlsMode::{Disabled, Allow, Require}`: 純文字、混合與強制 TLS；`Require` 會拒絕純文字啟動，並對應至 `28000`。
- `TlsSource::pem` / `der`: 憑證來源，支援 PEM 檔案或執行時產生的 DER。
- `TlsAcceptorSlot::new` / `with_pool`: 為此核心建立接受器，並共用緩衝區池。
- `TlsAcceptorSlot::reload` / `install`: 重新載入或取代憑證。
- `TlsAcceptorSlot::arm_reload`: 收到 SIGHUP 時自動熱替換。

### 取消與關閉

- `CancelReq`: 固定大小的 POD，包含 pid、金鑰長度與 256 位元組的金鑰緩衝區；`new` 驗證 4 到 256 位元組，`secret_slice` 回傳有效的字首。
- `CancelHub::new`: 為每個核心建立無鎖收件匣。
- `CancelHub::pid_for` / `owner_of` / `route`: 依 pid 分配、定位並轉發完整的 `CancelReq`；`route_u32` 與舊版的零金鑰呼叫相容。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: 在此核心以恆定時間驗證註冊工作階段；條目僅儲存 16 位元組的 MAC；`register_u32` 與舊版呼叫相容。
- `CancelRegistry::register_derived` / `derive_cancel_secret`: 無狀態地由 `pid`、`conn_epoch` 與協定版本衍生 `CancelKey`；閒置工作階段無需儲存金鑰。
- `is_ktls_close_notify`: 在 kTLS 記錄邊界偵測 `EIO`。
- `serve_cancel`: 在工作階段所在的核心消費取消請求；驗證失敗不會觸發 `AbortToken`。
- `Shutdown`: 複製共用的 SIGINT/SIGTERM 閂鎖與關閉廣播；`wait` 以事件驅動方式阻塞，`trigger` 則手動觸發。

### 客戶端

- `connect_tcp`: Happy Eyeballs v2，先解析主機名稱以支援雙位址族，再交錯建立連線。
- `connect_uds`: 連線至本機 socket。
- `dial`: 依 `Endpoint` 均勻選擇。
- `ReplCfg`、`PgReplClient`：以 `replication=database` 啟動，採用 SCRAM-SHA-256 驗證，可選用使用者空間 TLS（不進行金鑰擷取）；`start_replication` 會送出 `START_REPLICATION` 並消費至多 `CopyBothResponse`，接著交換 `XLogData`、`PrimaryKeepalive` 與 `StandbyStatusUpdate`；`stream_mut` 讓其他複製命令可重用同一個訊框通道。

## 設計重點

讀取緩衝區租借自 `BufPool`：第一個區塊固定為 4 KiB，當訊框在一或兩次讀取內抵達時，會直接借用而無須逐訊框複製。超過 64 KiB 池上限的訊框會退回使用堆積緩衝區，容量依目前大小加倍，讀取攤銷為 O(n)；完全消費後，超過 4 個讀取區塊的緩衝區會被釋放。寫入緩衝區在 flush 後立即歸還，閒置連線不持有任何使用者空間緩衝區。

寫入會依訊框批次處理。當批次超過第一個區段的容量時，會開啟第二個區段，而不是將整個第一個區段複製到更大的緩衝區；flush 會透過 `hio_buf::IoPair` 將兩個區段交給單一 `writev`，因此管線化回應通常只會產生一次系統呼叫。

TLS 設定由 rustls 置於 `Arc` 之後持有——這是此 crate 中唯一的共享邊界；連線建立後，每個核心僅保留 `Rc<TlsAcceptor>` 與 `Rc<BufPool>`。

取消請求可能落到任一核心；`CancelHub` 僅依 pid 選擇收件匣，不引入任何鎖。目標核心會以常數時間比較驗證 16 位元組 MAC 或衍生金鑰，且僅在驗證通過後，該核心的 `AbortSource` 才會通知工作階段。

直接 TLS 使用 `MSG_PEEK` 探測單一位元組而不消費接收佇列；握手、驗證與複製訊框全都重用同一個 `PgStream` 與每核心緩衝區池。

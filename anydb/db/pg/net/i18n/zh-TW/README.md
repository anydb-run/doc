# anydb_pg_net

anydb 的網路存取層：每個 hio 工作核心獨立監聽 TCP 與 Unix 領域套接字，完成 PostgreSQL 啟動協商與 TLS 升級，並提供可複用的分幀流、跨核心取消路由與優雅關機。

基於 [hio](https://atomgit.com/net3/hio) 的單核心執行緒，熱路徑不跨執行緒共享狀態。關機由訊號 watch 與零緩衝關閉廣播驅動，沒有定時輪詢。

## 功能

- 每個核心使用 `bind_reused` 監聽相同的 TCP 位址，核心將連線分發到各核心佇列；相同的介面也支援 `/tmp/.s.PGSQL.<port>` 形式的本機套接字。
- 啟動封包接受主版本 3 的任意次版本；高於 3.2 的次版本會交由伺服器端回落並傳送 `NegotiateProtocolVersion`，傳輸層不會預先拒絕。
- `SSLRequest` 原地升級為 [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)，連線共享本核心 `NetCore::shared_pool()` 緩衝池。
- 首個位元組為 `0x16` 時，按直接 TLS（`sslnegotiation=direct`）處理：先以 peek 偵測，位元組保留在核心接收佇列中，TLS 層直接讀取 ClientHello，不需要拼接前綴或等待 `SSLRequest`。
- 啟用 `hio` 的 `tls` 功能後會走 kTLS：握手完成後即把流量金鑰交給核心，使用者空間的 TLS 狀態歸零；核心在記錄邊界回報的 `-EIO`（對端 `close_notify`）會統一視為正常的 EOF。
- `NetCfg::tls_mode` 提供 `Disabled`、`Allow`、`Require`：未設定憑證時 `Allow` 會退化成 `Disabled`，可無憑證啟動；`Require` 對純文字 `StartupMessage` 會回傳 SQLSTATE `28000`。
- TLS 憑證透過 `TlsAcceptorSlot` 單核心熱替換，SIGHUP 會觸發重新讀取檔案，進行中的握手會繼續使用舊憑證。
- `PgStream` 首次讀取時才會從緩衝池借出 4 KiB 區塊，正常幀不會複製；閒置時不持有讀寫緩衝，閒置等待只包住 `AsyncReadable::readable()`，超時不會取消進行中的 `io.read`。
- 純文字與 kTLS 連線可用 `into_idle` 脫水為 `IdleState`，park 進 `hio::idle::IdleTcpSet`；`from_idle` 恢復後續讀取，仍有緩衝位元組時會回傳 `WouldBlock`。純文字首次讀取會走 `recv_managed()`。
- `CancelHub` 按 `pid % core_cnt` 將 `CancelReq` 路由到會話所在的核心；`CancelRegistry` 只保留 16 位元組 keyed MAC，`derive_cancel_secret` 可按 `pid`、連線代際與協定版本無狀態地派生金鑰。
- `Shutdown` 由 `watch_shutdown_with` 與 `hio::chan` 關閉廣播喚醒，`wait()` 不設定輪詢間隔。
- 客戶端統一使用 `connect_tcp`（Happy Eyeballs v2）與 `connect_uds` 撥號；`PgReplClient` 提供出站邏輯複製連線。

## 使用

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// 回顯啟動封包之後的每個協定幀。
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // 沒有待讀請求時立即寫回，避免延遲 ACK。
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

多核心執行時使用 `#[hio::main(core_cnt = 2, mode = "each")]`，每個核心執行相同的綁定邏輯即可複用位址。完整範例見 `examples/echo.rs`。

## 介面

### 監聽

- `Listener::bind_tcp`：使用 `bind_reused` 綁定 TCP，多個核心可綁定相同的位址。
- `Listener::bind_uds`：綁定 Unix 領域套接字；`uds_path(port)` 會提供 PostgreSQL 預設路徑。
- `Listener::accept`：接受連線並按需完成 `SSLRequest`/TLS 協商，回傳 `Incoming::Conn` 或 `Incoming::Cancel`。
- `Listener::serve`：內聯處理每個會話；並發會話統一交由 `anydb_net::CoreServer` 調度。
- `NetCfg`：設定幀通道、TLS、`TlsMode`、取消路由、啟動超時與 `TCP_NODELAY`（預設開啟）；`tcp_defer_accept`、`keep_alive` 與 `tcp_user_timeout` 分別對應 `TCP_DEFER_ACCEPT`、`TCP_KEEP*` 與 `TCP_USER_TIMEOUT`，預設關閉，若後端不支援相關選項，只會記錄除錯日誌而不會中斷接受；`effective_tls_mode` 會顯示實際執行的策略。
- 監聽不設定 `SO_RCVBUF`/`SO_SNDBUF`，將收送緩衝交由核心自動調優。

### 會話

- `Conn::read_startup`：讀取啟動封包。
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`：類型化的幀讀寫。
- `PgStream::buffered_in`：已緩衝但尚未消耗的請求位元組數。
- `PgStream::pending_out`：等待 flush 的回應位元組數。
- `Conn::into_idle` / `Conn::from_idle`：閒置連線的脫水與恢復；`PgStream::into_idle` 在仍有收送緩衝時會回傳 `Error::IdleWouldBlock`。

### TLS

- `TlsMode::{Disabled, Allow, Require}`：純文字、混合與強制 TLS；`Require` 會拒絕純文字啟動並對應 `28000`。
- `TlsSource::pem` / `der`：憑證來源，支援 PEM 檔案或執行時產生的 DER。
- `TlsAcceptorSlot::new` / `with_pool`：建立本核 acceptor，並共用緩衝池。
- `TlsAcceptorSlot::reload` / `install`：重新讀取或取代憑證。
- `TlsAcceptorSlot::arm_reload`：透過 SIGHUP 自動熱替換。

### 取消與關機

- `CancelReq`：固定長度 POD，攜帶 pid、金鑰長度與 256 位元組金鑰緩衝區；`new` 會驗證 4 至 256 位元組，`secret_slice` 則擷取有效字首。
- `CancelHub::new`：為每個核建立無鎖收件匣。
- `CancelHub::pid_for` / `owner_of` / `route`：依 pid 分配、定位並路由完整的 `CancelReq`；`route_u32` 與舊版零金鑰呼叫相容。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：本核會話註冊與常時驗證，項目僅儲存 16 位元組 MAC；`register_u32` 與舊版呼叫相容。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：根據 `pid`、`conn_epoch` 與協定版本無狀態衍生 `CancelKey`，閒置會話無需儲存金鑰。
- `is_ktls_close_notify`：識別 kTLS 記錄邊界的 `EIO`。
- `serve_cancel`：在會話所在的核處理取消請求，驗證失敗不會觸發 `AbortToken`。
- `Shutdown`：複製共用的 SIGINT/SIGTERM 閂鎖與關閉廣播；`wait` 以事件驅動方式等待，`trigger` 則手動觸發。

### 客戶端

- `connect_tcp`：Happy Eyeballs v2，先針對名稱進行雙棧解析，再交錯競速。
- `connect_uds`：本機套接字撥號。
- `dial`：根據 `Endpoint` 統一選擇。
- `ReplCfg`、`PgReplClient`：以 `replication=database` 啟動，並進行 SCRAM-SHA-256 驗證；可選在用戶態使用 TLS（不啟用金鑰擷取）。`start_replication` 會傳送 `START_REPLICATION`，並持續讀取至 `CopyBothResponse`，之後收發 `XLogData`、`PrimaryKeepalive` 與 `StandbyStatusUpdate`；`stream_mut` 供其他複製命令複用同一個框架通道。

## 設計重點

讀取緩衝區從 `BufPool` 租借：第一區塊固定為 4 KiB，若一個框架在一到兩次讀取內到達，就直接借用，不會產生逐框架拷貝。超過 64 KiB 池上限的框架會改用堆緩衝區，容量以目前大小翻倍，讀取時間為攤還 O(n)；完全消費後，超過 4 個讀取區塊的緩衝區會被釋放，寫入緩衝區則在 flush 後立即歸還，閒置連線不會佔用用戶態緩衝區。

寫入側以框架為單位批量累積。批次超過第一段容量時會另開第二段，不會再把第一段整體複製到更大的緩衝區；flush 時會以 `hio_buf::IoPair` 將兩段資料交給一次 `writev`，流水線回應通常只會產生一次系統呼叫。

TLS 設定由 rustls 以 `Arc` 持有，這是本 crate 唯一的共用邊界；連線建立後，每個核只保留 `Rc<TlsAcceptor>` 與 `Rc<BufPool>`。

取消請求可能落到任意一個核，`CancelHub` 只會根據 pid 選擇收件匣，不引入鎖；目標核會以常時比較的方式驗證 16 位元組 MAC 或衍生金鑰，通過後才由本核的 `AbortSource` 通知會話。

直接使用 TLS 時會以 `MSG_PEEK` 只偵測一個位元組，不會消耗接收佇列；握手、驗證與複製框架都共用同一套 `PgStream` 與各核緩衝池。

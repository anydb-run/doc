# anydb_pg_net

anydb හි නෙටවර්ක් ප්‍රවේශ ස්තරය: hio කාර්ය core foreach independently TCP සහ Unix domain sockets listen කරයි, PostgreSQL startup negotiation සහ TLS upgrade සම්පූර්ණ කරයි, reusable framed streams, cross-core cancel routing සහ graceful shutdown functionality ලබා දේ.

[hio](https://atomgit.com/net3/hio) මත පදනම් වූ single-core runtime; hot path එකේ threads අතර shared state නොමැත. Shutdown signal listening සහ zero-buffer close broadcast මගින් සක්‍රිය වේ——periodic polling අවශ්‍ය නොවේ.

## විශේෂාංග

- foreach core `bind_reused` මගින් identical TCP address listen කරයි; kernel connections foreach core queues වෙත dispatch කරයි. identical interface `/tmp/.s.PGSQL.<port>` වැනි local socket support කරයි.
- Startup packet major version 3 any minor version පිළිගනී; 3.2 ඉහත minor versions server fallback වෙත යොමු කරන අතර, server `NegotiateProtocolVersion` පරිදි යවයි. Transport layer early rejection නොකරයි.
- `SSLRequest` [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) වෙත in-place upgrade කරයි; connection foreach core `NetCore::shared_pool()` buffer pool share කරයි.
- First byte `0x16` නම්, direct TLS (`sslnegotiation=direct`): first peek කරයි, these bytes kernel receive queue තුළ maintain වේ; TLS layer ClientHello direct read කරයි, prefix concatenation සහ `SSLRequest` expectation අවශ්‍ය නොවේ.
- `hio` හි `tls` feature activate කළ විට, traffic kTLS traverses: handshake complete වූ විට traffic keys kernel වෙත hand off කරයි, user-space TLS state zero clear කරයි; kernel record boundary (peer `close_notify`) හි report කරන `-EIO` clean EOF ලෙස normalize කරයි.
- `NetCfg::tls_mode` `Disabled`, `Allow` සහ `Require` ලබා දේ: certificate configure නොවූ විට, `Allow` `Disabled` වෙත degrade වන අතර, zero-certificate startup support කරයි; plaintext `StartupMessage` විට, `Require` SQLSTATE `28000` return කරයි.
- TLS certificates `TlsAcceptorSlot` මගින් per-core hot-swap කරයි; SIGHUP file re-read trigger කරයි, whereas in-progress handshakes continue with old certificate.
- `PgStream` first read විටම buffer pool හි 4 KiB block borrow කරයි; normal frames copy නොවේ. Idle stateේ read/write buffers නොමැත; idle wait `AsyncReadable::readable()` පමණක් wrap කරයි, timeout ongoing `io.read` cancel නොකරයි.
- Plain connections සහ kTLS connections `into_idle` මගින් `IdleState` වෙත dehydrate කර `hio::idle::IdleTcpSet` තුළ park කරයි; `from_idle` subsequent reads resume කරයි, buffer තුළ bytes තිබේ නම් `WouldBlock` return කරයි. First plain read `recv_managed()` traverses.
- `CancelHub` `pid % core_cnt` මගින් `CancelReq` session core වෙත route කරයි; `CancelRegistry` 16-byte keyed MAC පමණක් store කරයි, whereas `derive_cancel_secret` `pid`, connection generation සහ protocol version වලින් statelessly derive කරයි.
- `Shutdown` `watch_shutdown_with` සහ `hio::chan` close broadcast මගින් wake කරයි; `wait()` polling interval use නොකරයි.
- Client `connect_tcp` (Happy Eyeballs v2) සහ `connect_uds` dialing logic unify කරයි; `PgReplClient` outbound logical replication connection ලබා දේ.

## භාවිතය

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// startup packet-ට පසු protocol frame සියල්ල පිනිවිදාරිතාවය කරයි.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Pending read data නොමැති විට immediate write back කරයි, delayed confirmation prevent කරයි.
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

Multi-core runtime විට `#[hio::main(core_cnt = 2, mode = "each")]` use කරන්න; foreach core identical binding logic execute කර address share කරයි. Complete example සඳහා `examples/echo.rs` බලන්න.

## API

### සවන් දීම

- `Listener::bind_tcp`: `bind_reused` මගින් TCP bind කරයි; multiple cores identical address bind කළ හැක.
- `Listener::bind_uds`: Unix domain socket bind කරයි; `uds_path(port)` PostgreSQL default path generate කරයි.
- `Listener::accept`: සම්බන්ධතාවයක් පිළිගෙන අවශ්‍ය නම් `SSLRequest`/TLS කූටන්දීතරය සම්පූර්ණ කර, `Incoming::Conn` හෝ `Incoming::Cancel` ආපසු ලබා දෙයි.
- `Listener::serve`: foreach session sequential process කරයි; concurrent sessions `anydb_net::CoreServer` වෙත unified dispatch කරයි.
- `NetCfg`: frame channel, TLS, `TlsMode`, cancel routing, startup timeout සහ `TCP_NODELAY` (default enabled) configure කරයි; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` වලට respectively correspond, default all disabled——backend support නොවන option එකක් සඳහා, debug log record පමණක් කර connection accept interrupt නොකරයි; `effective_tls_mode` actual effective policy report කරයි.
- Listener `SO_RCVBUF`/`SO_SNDBUF` set නොකරයි; receive සහ send buffers kernel auto-tuning වෙත යොමු කරයි.

### සැසි

- `Conn::read_startup`: startup packet read කරයි.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: වර්ගගත ෆ්‍රේම් I/O.
- `PgStream::buffered_in`: buffered නමුන් yet unprocessed request byte count.
- `PgStream::pending_out`: flush expectationේ response byte count.
- `Conn::into_idle` / `Conn::from_idle`: idle connection state extract සහ resume කරයි; send හෝ receive buffer තුළ residual data තිබේ නම්, `PgStream::into_idle` `Error::IdleWouldBlock` return කරයි.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, mixed සහ enforced TLS; `Require` plaintext startup reject කර `28000` වෙත map කරයි.
- `TlsSource::pem` / `der`: සහතික මූලාශ්‍රය; PEM ගොනු හෝ ක්‍රියාකාලීනව නිර්මාණය කරන DER සඳහා සහාය දක්වයි.
- `TlsAcceptorSlot::new` / `with_pool`：මෙම core සඳහා TLS acceptor එකක් නිර්මාණය කර, buffer pool බෙදා ගනී.
- `TlsAcceptorSlot::reload` / `install`：සර්ටිෆිකේට් නැවත load කරන හෝ replace කරයි.
- `TlsAcceptorSlot::arm_reload`：SIGHUP ලැබුණු විට ස්වයංක්‍රීය hot-swap සිදු කරයි.

### Cancellation සහ Shutdown

- `CancelReq`：fixed-size POD; pid, key length සහ 256-byte key buffer අඩංගු වේ. `new` 4 සිට 256 byte දක්වා validate කරයි, `secret_slice` වලංගු prefix එක ආපහු ලබා දෙයි.
- `CancelHub::new`：සෑම core එකකටම lock-free inbox එකක් නිර්මාණය කරයි.
- `CancelHub::pid_for` / `owner_of` / `route`：pid අනුව assign, locate සහ සම්පූර්ණ `CancelReq` route කරයි; `route_u32` පැරණි zero-key invoke එකට compatible වේ.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：මෙම core හි session register කරන අතර, constant-time verification භාවිතා කරයි; entry 16-byte MAC එකක් පමණක් ගබඩා කරයි; `register_u32` පැරණි invoke එකට compatible වේ.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：stateless ලෙස `pid`, `conn_epoch` සහ protocol version වලින් `CancelKey` derive කරයි; idle sessions වලට key ගබඩා කිරීම අවශ්‍ය නොවේ.
- `is_ktls_close_notify`：kTLS record boundary අතරතුර `EIO` detect කරයි.
- `serve_cancel`：session පිහිටා ඇති core හි cancel request process කරයි; verification අසාර්ථක වුණත් `AbortToken` trigger නොකරයි.
- `Shutdown`：shared SIGINT/SIGTERM latch සහ shutdown broadcast clone කරයි; `wait` event-driven පරිදි block වේ, `trigger` manually trigger කරයි.

### පාරිභෝගිකයා

- `connect_tcp`：Happy Eyeballs v2, dual-stack සඳහා host name resolve කර, ඉන්පසු interleaved ලෙස connections සිදු කරයි.
- `connect_uds`：local socket එකකට connect කරයි.
- `dial`：`Endpoint` මතයෙන් uniform ලෙස තෝරා ගනී.
- `ReplCfg`, `PgReplClient`：`replication=database` ට start කර, SCRAM-SHA-256 authentication භාවිතා කරයි; user-space TLS (key extraction නොමැති) විකල්ප ලෙස ලැබේ; `start_replication` `START_REPLICATION` යවන අතර `CopyBothResponse` දක්වා consume කරයි, ඉන්පසු `XLogData`, `PrimaryKeepalive` සහ `StandbyStatusUpdate` exchange කරයි; `stream_mut` අනෙකුත් replication command එකට same frame channel reuse කිරීමට ඉඩ දෙයි.

## නිර්මාණ ශිල්පීය අවස්ථා

Read buffers `BufPool` වලින් lease කරයි: පළමු block 4 KiB ලෙස fixed වන අතර, frame එක 1–2 read ට ඇතුල් වුවහොත් කෙලින්ම borrow කරන අතර, frame-by-frame copy අවශ්‍ය නොවේ. 64 KiB pool ceiling ඉක්මවූ frames heap buffer වලට fallback වන අතර, capacity current size මත double වී වර්ධනය වේ; read amortized complexity O(n) වේ. සම්පූර්ණයෙන් consume වූ පසු, 4 read blocks ඉක්මවූ buffer release කරයි. Write buffer flush වූ පසු කෙලින්ම return කරන අතර, idle connection වල user-space buffer ඕනෑම එකක් retain නොකරයි.

Writing frame-wise batch ලෙස process කරයි. Batch එක initial segment capacity ඉක්මවුවහොත්, දෙවන segment විවෘත කරන අතර, initial segment එක විශාල buffer එකකට සම්පූර්ණයෙන් copy නොකරයි; flush `hio_buf::IoPair` හරහා segments දෙකම single `writev` එකකට hand-off කරයි, එබැවින් pipelined responses සාමාන්‍යයෙන් syscall එකක් පමණක් අවශ්‍ය වේ.

TLS configuration rustls විසින් `Arc` මගින් retain කරයි — මෙය මෙම crate හි එකම shared boundary වේ; connection සිදු වූ පසු, සෑම core එකකම `Rc<TlsAcceptor>` සහ `Rc<BufPool>` පමණක් retain කරයි.

Cancel requests ඕනෑම core එකකට ලැබිය හැක; `CancelHub` pid මතයෙන් inbox තෝරා ගනී, lock ඕනෑම එකක් introduce නොකරයි. Target core 16-byte MAC හෝ derived key එක constant-time comparison මගින් verify කරන අතර, verification සාර්ථක වූ පසු පමණක් එම core හි `AbortSource` වලින් session notify කරයි.

Direct TLS `MSG_PEEK` භාවිතයෙන් single byte peek කරන අතර, receive queue consume නොකරයි; handshake, authentication සහ replication frames සියල්ලම identical `PgStream` සහ per-core buffer pool reuse කරයි.

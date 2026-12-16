# anydb_pg_net

anydb හි ජාල ප්‍රවේශ ස්තරය: එක් එක් hio වර්කර් කෝර් එක TCP සහ Unix ඩොමේන් සොකට්වලට ස්වාධීනව සවන් දෙයි, PostgreSQL ආරම්භක සාකච්ඡාව සහ TLS අප්ග්‍රේඩ් සම්පූර්ණ කරයි, නැවත භාවිත කළ හැකි ෆ්‍රේම් කළ ස්ට්‍රීම්, කෝර් අතර කැන්සල් රූටින්, සහ සුමට අවසන් කිරීම සපයයි.

[hio](https://atomgit.com/net3/hio) මත පදනම් වූ එක-කෝර් රන්ටයිම්; හොට් පාථ තන්තු අතර කිසිදු තත්ත්වයක් බෙදාගනී නැත. අවසන් කිරීම සංඥා නිරීක්ෂණ සහ ශුන්‍ය-බුෆර් සමුදා ප්‍රචාරණය මඟින් පාලනය වේ—කාලෝචිත පෝලින් කිරීමක් නැත.

## විශේෂාංග

- එක් එක් කෝර් එක `bind_reused` හරහා එකම TCP ලිපිනයට සවන් දෙයි; කර්නල් සම්බන්ධතා කෝර්-ප්‍රාමාණික පෝලිම් වෙත බෙදා හරියි. එම අතුරුමුහුණත `/tmp/.s.PGSQL.<port>` ආකාරයේ ස්ථානීය සොකට් ද සහාය කරයි.
- ආරම්භක පැකට් එක ප්‍රධාන අනුවාදය 3 හි ඕනෑම උප-අනුවාදයක් පිළිගනී; 3.2 ඉක්මවූ උප-අනුවාද පසුබැසීම සඳහා සර්වර් වෙත භාර දේ, එය `NegotiateProtocolVersion` යවයි. ප්‍රවාහන ස්තරය මුල් අවධියේදී ප්‍රතික්ෂේප නොකරයි.
- `SSLRequest` එම තැනම [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) වෙත අප්ග්‍රේඩ් වේ; සම්බන්ධතා කෝර්-ප්‍රාමාණික `NetCore::shared_pool()` බුෆර් පොළ බෙදාගනී.
- පළමු බයට් එක `0x16` වන විට, සෘජු TLS (`sslnegotiation=direct`) ක්‍රියාත්මක වේ: බයට් කර්නල් පිළිගැනීමේ පෝලිමේ රඳා පැවැත්ම සඳහා මුලින්ම පෙරදැකීම සිදු කරයි; TLS ස්තරය පූර්වපද සම්බන්ධ කිරීමකින් තොරව හෝ `SSLRequest` බලා සිටීමකින් තොරව ClientHello කෙළින්ම කියවයි.
- `hio` හි `tls` විශේෂාංගය සක්‍රිය වූ විට, ට්‍රැෆික් kTLS හරහා ගමන් කරයි: හැන්ඩ්ෂේක් සම්පූර්ණ වූ පසු ට්‍රැෆික් යතුරු කර්නල් වෙත භාර දී පරිශීලක-අවකාශ TLS තත්ත්වය ශුන්‍ය කරනු ලැබේ; රෙකෝර්ඩ් සීමාවලදී (සහකරු `close_notify`) කර්නල් විසින් වාර්තා වන `-EIO` පිරිසිදු EOF එකක් ලෙස සමානකරනු ලැබේ.
- `NetCfg::tls_mode` හි `Disabled`, `Allow`, සහ `Require` ඇත: සහතිකයක් සකසා නැති විට `Allow` `Disabled` වෙත පහත වැටී, සහතික රහිත ආරම්භයක් සභාවිතා කරයි; `Require` ප්ලේන්ටෙක්ස්ට් `StartupMessage` සඳහා SQLSTATE `28000` ආපසු දෙයි.
- TLS සහතික `TlsAcceptorSlot` හරහා කෝර්-ප්‍රාමාණිකව හොට්-ස්වැප් කරයි; SIGHUP ගොනුව නැවත කියවීමක් ආරම්භ කරන අතර, දැනට සිදුවෙමින් පවතින හැන්ඩ්ෂේක් පැරණි සහතිකය සමඟ දිගටම ඉදිරියට යයි.
- `PgStream` බුෆර් පොළෙන් 4 KiB බ්ලොක් එකක් ණයට ගන්නේ පළමු කියවීමේදී පමණි; සාමාන්‍ය ෆ්‍රේම් පිටපත් නොකරයි. නිෂ්ක්‍රියව සිටින විට කියවීම්/ලිවීම් බුෆර් රඳවා නොගනී; නිෂ්ක්‍රිය බලා සිටීම `AsyncReadable::readable()` අට පමණක් වටයි, සහ කාලසීමාවක් දැනට සිදුවෙමින් පවතින `io.read` කිසිවිටෙක අවලංගු නොකරයි.
- ප්ලේන්ටෙක්ස්ට් සහ kTLS සම්බන්ධතා දෙකම `into_idle` හරහා `IdleState` වෙත ඩිහයිඩ්‍රේට් කර `hio::idle::IdleTcpSet` තුළ නවත්විය හැක; `from_idle` පසුකාලීන කියවීම් යළි ආරම්භ කර, බුෆර් කළ බයට් රඳා පවතින විට `WouldBlock` ආපසු දෙයි. පළමු ප්ලේන්ටෙක්ස්ට් කියවීම `recv_managed()` හරහා සිදු වේ.
- `CancelHub` මගින් `CancelReq` `pid % core_cnt` මගින් session හි core වෙත යැවේ; `CancelRegistry` මගින් 16-byte keyed MAC එකක් පමණක් ගබඩා කරයි, සහ `derive_cancel_secret` මගින් keys statelessly `pid`, connection generation, සහ protocol version වලින් උපයනවිල් කරයි.
- `Shutdown` `watch_shutdown_with` සහ `hio::chan` close broadcast මගින් දිගේ; `wait()` polling interval භාවිතා නොකරයි.
- client `connect_tcp` (Happy Eyeballs v2) සහ `connect_uds` dialing එකාකාරීකරණය කරයි; `PgReplClient` outbound logical replication connections ලබා දේ.

## පාවිච්චි කරන්න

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
    // කියවීම් බලා සිටින විටි නොමැති විට අමුරුදු ලිවීම, delayed ACK වලින් වැළකීම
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

multi-core runtimes සඳහා, `#[hio::main(core_cnt = 2, mode = "each")]` භාවිතා කරන්න; core එක එක bind logic එකම එම ලිපිනය හුවමාරුව සිදු කරයි. සම්පූර්ණ උදාහරණයක් සඳහා `examples/echo.rs` බලන්න.

## API

### සවන් දීම

- `Listener::bind_tcp`: `bind_reused` මගින් TCP බයන්ඩ් කරයි; cores බොහෝ ගණනකට එම ලිපිනය බයන්ඩ් කළ හැක.
- `Listener::bind_uds`: Unix domain socket එකක් බයන්ඩ් කරයි; `uds_path(port)` PostgreSQL default path ලබා දේ.
- `Listener::accept`: සම්බන්ධතාවයක් පිළිගෙන අවශ්‍ය නම් `SSLRequest`/TLS කූටන්දීතරය සම්පූර්ණ කර, `Incoming::Conn` හෝ `Incoming::Cancel` ආපසු ලබා දෙයි.
- `Listener::serve`: සෑම සැසියක්ම අන්තර්ගතව ප්‍රතිකරණය කරයි; සමකාලීන සැසි ඒකාකාරව `anydb_net::CoreServer` වෙත යොමු කෙරේ.
- `NetCfg`: ෆ්‍රේම් නාලිකා, TLS, `TlsMode`, අවලංගු මාර්ගගත කිරීම, ආරම්භක කාලසීමාව සහ `TCP_NODELAY` (සාමාන්‍යයෙන් සක්‍රිය) වැනි සැකසුම් සකසයි; `tcp_defer_accept`, `keep_alive` සහ `tcp_user_timeout` පිළිවෙළින් `TCP_DEFER_ACCEPT`, `TCP_KEEP*` සහ `TCP_USER_TIMEOUT` වෙත සම්බන්ධ වන අතර, සියල්ල සාමාන්‍යයෙන් අක්‍රිය වේ—පසුබිම් පද්ධතිය විකල්පයක් සඳහා සහාය නොදක්වන විට, පිළිගැනීම් අඩාල නොකර දීර්භ ලොග් එකක් සටහන් කෙරේ; `effective_tls_mode` සැබෑ ක්‍රියාත්මක කිරීමේ ප්‍රතිපත්තිය වාර්තා කරයි.
- සවන්කරුවන් `SO_RCVBUF`/`SO_SNDBUF` සකස් නොකරයි; ලැබීම සහ යැවීමේ බෆර් කර්නලයේ ස්වයංක්‍රීය සැකසුමට භාර දී ඇත.

### සැසි

- `Conn::read_startup`: ආරම්භක පැකටය කියවයි.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: වර්ග-නිර්වචිත ෆ්‍රේම් I/O.
- `PgStream::buffered_in`: බෆර් කර ඇති නමුත් තවමත් පරිභෝජනය නොකළ ඉල්ලීම් බයිට් සංඛ්‍යාව.
- `PgStream::pending_out`: ෆ්ලෂ් කිරීමට බලා සිටින ප්‍රතිචාර බයිට් සංඛ්‍යාව.
- `Conn::into_idle` / `Conn::from_idle`: නිෂ්ක්‍රිය සම්බන්ධතා වියළීම සහ පুনරුත්ථාපනය; `PgStream::into_idle` යැවීම හෝ ලැබීමේ බෆර් තවමත් පවතින විට `Error::IdleWouldBlock` ආපසු දෙයි.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ප්ලේන් ටෙක්ස්ට්, මිශ්‍ර සහ අනිවාර්ය TLS; `Require` ප්ලේන් ටෙක්ස්ට් ආරම්භක ක්‍රියාවලිය ප්‍රතික්ෂේප කර `28000` වෙත සිතියම්ගත කරයි.
- `TlsSource::pem` / `der`: සහතික මූලාශ්‍රය; PEM ගොනු හෝ ක්‍රියාකාලීනව නිර්මාණය කරන DER සඳහා සහාය දක්වයි.
- `TlsAcceptorSlot::new` / `with_pool`: බෆර් පුලයක් බෙදාගනිමින් මෙම කෝරය සඳහා පිළිගන්නෙකු නිර්මාණය කිරීම.
- `TlsAcceptorSlot::reload` / `install`: සහතිකය නැවත උත්පාදනය හෝ ප්‍රතිස්ථාපනය කිරීම.
- `TlsAcceptorSlot::arm_reload`: SIGHUP විට ස්වයංක්‍රීය හොට්-ප්‍රතිස්ථාපනය.

### අවලංගු කිරීම සහ වසා දැමීම

- `CancelReq`: pid එකක්, යතුරු දිග සහ බයිට් 256 යතුරු බෆරයක් පිළිගන්නා නියත-ප්‍රමාණයේ POD එකක්; `new` බයිට් 4 සිට 256 දක්වා වලංගු කරයි, `secret_slice` වලංගු පෙරහැර ආපසු දෙයි.
- `CancelHub::new`: සෑම කෝරයක් සඳහාම ලොක්-රහිත ඉන්බොක්ස් එකක් නිර්මාණය කිරීම.
- `CancelHub::pid_for` / `owner_of` / `route`: pid අනුව සම්පූර්ණ `CancelReq` එකක් වෙන් කිරීම, සොයාගැනීම සහ මාර්ගගත කිරීම; `route_u32` පැරණි ශුන්‍ය-යතුරු කැඳවීම් සමඟ අනුකූල වේ.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: නියත-කාලීන වලංගුකරණයක් සමඟ මෙම කෝරය මත සැසියක් ලියාපදිංචි කිරීම; ඇතුළත් වීම් බයිට් 16 MAC එකක් පමණක් ගබඩා කරයි; `register_u32` පැරණි කැඳවීම් සමඟ අනුකූල වේ.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`, `conn_epoch` සහ ප්‍රොටෝකෝල අනුවාදයෙන් තත්ත්ව-රහිතව `CancelKey` එකක් ව්‍යුත්පන්න කිරීම; නිෂ්ක්‍රිය සැසිවලට යතුරු ගබඩා කිරීම අවශ්‍ය නොවේ.
- `is_ktls_close_notify`: kTLS වාර්තා සීමාවලදී `EIO` හඳුනාගැනීම.
- `serve_cancel`: සැසිය පිහිටි කෝරය මත අවලංගු කිරීම් ඉල්ලීම් පරිභෝජනය කිරීම; වලංගුකරණ අසාර්ථකතා `AbortToken` ක්‍රියාත්මක නොකරයි.
- `Shutdown`: බෙදාගත් SIGINT/SIGTERM ලැච් එක සහ වසා දැමීමේ ප්‍රචාරණය ක්ලෝන් කිරීම; `wait` සිදුවීම්-ප්‍රේරිතව බ්ලොක් කරයි, `trigger` අතින් ආරම්භ කරයි.

### පාරිභෝගිකයා

- `connect_tcp`: Happy Eyeballs v2, ද්වි-ස්ටැක් සඳහා මුලින්ම ධරාවන නාමය විසඳා, ඉන්පසු සම්බන්ධතා අන්තර්ක්‍රමණය කරයි.
- `connect_uds`: ස්ථානීය සොකට් එකක් සමඟ සම්බන්ධ වීම.
- `dial`: `Endpoint` මත පදනම්ව ඒකාකාරව තෝරාගැනීම.
- `ReplCfg`, `PgReplClient`: `replication=database` ආරම්භකයෙන්, SCRAM-SHA-256 සත්‍යාපනය සහ විකල්‍ය user-space TLS (key extraction නොම) සමඟ ආරම්භ වේ; `start_replication` → `START_REPLICATION` යවන අතර `CopyBothResponse` දක්වා consume කරන අතර, පසුව `XLogData`, `PrimaryKeepalive`, සහ `StandbyStatusUpdate` හුවමාරු කරයි; `stream_mut` → අනෙකුත් replication commands එකම frame channel නැවත භාවිතයට ඉඩ සලසයි.

## නිර්මාණ ඉහළ ලක්ෂණ

Read buffers `BufPool` සිට leased වේ: පළමු block එක 4 KiB ලෙස fixed වන අතර, frame එකක් reads 1-2ක් තුළ අවතීර්ණ වන විට එය per-frame copying නොම බorrow කරනු ලැබේ. 64 KiB pool limit ඉක්මවන frames heap buffer ට fallback වන අතර, capacity එක අදාල size අනුව doubling වන අතර reads amortized O(n) වේ; සම්පූර්ණ consumption පසු, read blocks 4ක් ඉක්මවන buffers release කරනු ලැබේ. Write buffers flush පසුව වහාම ආපසු ලබා දෙන අතර, idle connections user-space buffers රඳවා නොගනී.

Writes frame එකකට batch වේ. Batch එක මුල්ම segment capacity ඉක්මවන විට, මුල්ම segment සම්පූර්ණයෙන් විශාල buffer එකකට copy කිරීම වෙනුවට දෙවන segment එකක් open කරනු ලැබේ; flush දෙපළම segments `hio_buf::IoPair` හරහා single `writev` ට hand කරන අතර, pipelined responses සාමාන්‍යයෙන් system call එකක් පමණක් ප්‍රතිඵල දැක්වේ.

TLS configurations rustls එක `Arc` පිටුපස දරන අතර—මෙම crate හි shared boundary එකකි; connection එකක් setup වූ පසු, core එක් එකක `Rc<TlsAcceptor>` සහ `Rc<BufPool>` පමණක් ඉතිරි වේ.

Cancellation requests core එක් එකකට ඔබැදිය හැක; `CancelHub` pid එකෙන් පමණක් inbox එකක් select කරන අතර, locks නොමාතෘකා කරයි. Target core එක constant-time comparison හරහා 16-byte MAC හෝ derived key validate කරන අතර, validation පසුව පමණක් මෙම core හි `AbortSource` session ට notify කරයි.

Direct TLS `MSG_PEEK` භාවිතයෙන් receive queue consume නොකර byte එකක් probe කරන අතර; handshakes, authentication, සහ replication frames සියල්ල එකම `PgStream` සහ per-core buffer pool නැවත භාවිතා කරයි.

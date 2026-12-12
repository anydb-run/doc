# anydb_pg_net

የanydb ማገናኛ ሥሪት፡ እያንዳንዱ hio ሥራ ጥንዳ በራሱ TCP እና Unix domain socket ላይ ጠብቆ ይጠቀማል፣ PostgreSQL ጅምር ውይይት እና TLS ማሻሻያን ያጽናል፣ ተመሻላች frame streams፣ በጥንዳዎች መካከል cancel routing እና ጥገና ያለው ማቆም ይሰጣል።

በ[hio](https://atomgit.com/net3/hio) ላይ የተመሰረተ ነጠላ-ጥንዳ runtime፣ hot path በ thread መካከል ሁኔታን አያጋራም። ማቆም በ signal watch እና zero-buffer close broadcast ይሰራል፣ ተደጋጋሚ polling የለም።

## ባሪያዎች

- እያንዳንዱ ጥንዳ `bind_reused` በመጠቀም በተመሳሳይ TCP address ላይ ይጠቀማል፣ kernel ንኡስ ግንኙነቶችን ወደ እያንዳንዱ ጥንዳ queue ይከፋፍላል፤ ተመሳሳይ interface የ `/tmp/.s.PGSQL.<port>` ቅጥት local socketን ይጠቀማል።
- ጅምር packet የ main version 3 ማንኛውንም minor version ይቀበላል፤ ከ 3.2 በላይ minor version ወደ server fallback ይልካል እና `NegotiateProtocolVersion` ይላል፣ transport layer በፊት አያገርምም።
- `SSLRequest` በአካባቢው ሆኖ ወደ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ይሻሻላል፣ ግንኙነቱ ከአካባቢው `NetCore::shared_pool()` buffer pool ጋር ይጋራል።
- የመጀመሪያ ባይታው `0x16` ከሆነ በ direct TLS (`sslnegotiation=direct`) መልኩ ይተካል፡ ቀዳሚ peek ፍለጋ፣ ባይቶች በ kernel reception queue ውስጥ ይቀራሉ፣ TLS layer በቀጥታ ClientHelloን ያነብባል፣ prefix ማያያዝ ወይም `SSLRequest` ማጠቃለል አያስፈልግም።
- `hio` የ `tls` feature ቢታገፍ kTLS ይከተላል፡ handshake ተጠናቆ ቢያገኘ traffic key ወደ kernel ይላል፣ user-space TLS state ወደ ዜሮ ይመለሳል፤ kernel በ record boundary የሚያደርሰው `-EIO` (peer `close_notify`) ለተለመደ EOF ይቀናጠፋል።
- `NetCfg::tls_mode` `Disabled`፣ `Allow`፣ `Require` ይሰጣል፡ certificate ባልተገኘበት ጊዜ `Allow` ወደ `Disabled` ይተካል፣ በዜሮ certificate መጀመር ይቻላል፤ `Require` ለ plain-text `StartupMessage` SQLSTATE `28000` ይመልሳል።
- TLS certificate በ `TlsAcceptorSlot` ከነጠላ ጥንዳ በhot-swap ይቀያየራል፣ SIGHUP ፋይል እንደገና ለመንበብ ያነጣጥራል፣ በግብ ያለው handshake ጥሩን certificate ይቀጥላል።
- `PgStream` በመጀመሪያ መነባብስ ጊዜ ከ buffer pool 4 KiB blockን ይጠይቃል፣ ጠቀሜታ frame ባይቶች ይቀዳምራሉ፤ በእንቅፋት ላይ read/write buffer አይይዝም፣ idle wait `AsyncReadable::readable()`ን ብቻ ይጠቀማል፣ timeout ከግብ ያለው `io.read` አይሰርዝም።
- Plain-text እና kTLS ግንኙነቶች በ `into_idle` ወደ `IdleState` ይፈጭላሉ፣ በ `hio::idle::IdleTcpSet` ይቆጠባሉ፤ `from_idle` ተጨማሪ reading ይገጥማል፣ ካሉ buffer ባይቶች ሲኖሩ `WouldBlock` ይመልሳል። Plain-text የመጀመሪያ reading `recv_managed()` ይገታል።
- `CancelHub` በ `pid % core_cnt` መሠረት `CancelReq`ን ወደ session ያለበት ጥንዳ ይላል፤ `CancelRegistry` 16 byte keyed MAC ብቻ ይይዛል፣ `derive_cancel_secret` በ `pid`፣ connection generation እና protocol version stateless key derivation ያደርጋል።
- `Shutdown` በ `watch_shutdown_with` እና `hio::chan` close broadcast ይነቃል፣ `wait()` polling interval አይገባም።
- Client በአንድነት `connect_tcp` (Happy Eyeballs v2) እና `connect_uds` dialing ይጠቀማል፤ `PgReplClient` outbound logical replication connection ይሰጣል።

## መጠቀም

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// ጅምር packet ያለፈውን እያንዳንዱ protocol frame ይመልሳል።
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // የተጠበቀ reading request ስላልቀረ ከፊት ይመልሳል፣ ACK ቅዳሴን ይቀንሳል።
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

Multi-core runtime `#[hio::main(core_cnt = 2, mode = "each")]` ይጠቀማል፣ እያንዳንዱ ጥንዳ ተመሳሳይ binding logicን ቢሥራ address reuse ይጠቅማል። ሙሉ ምሳሌ ከ `examples/echo.rs` ይታያል።

## ኢንተርፌስ

### ማጥበቅ

- `Listener::bind_tcp`፡ `bind_reused` TCPን ይጠቀማል፣ ብዙ ጥንዳዎች በተመሳሳይ address ላይ ይጠቀማሉ።
- `Listener::bind_uds`፡ Unix domain socketን ይጠቀማል፤ `uds_path(port)` የPostgreSQL ዋና ሞገድ መስመርን ይሰጣል።
- `Listener::accept`፡ ግንኙነትን ይቀበላል እና በእንቅፋት `SSLRequest`/TLS negotiationን ያጸፍሳል፣ `Incoming::Conn` ወይም `Incoming::Cancel` ይመልሳል።
- `Listener::serve`፡ እያንዳንዱ sessionን በ inline ይቆጣጠራል፤ concurrent sessions በአንድነት ወደ `anydb_net::CoreServer` scheduling ይላሉ።
- `NetCfg`፡ frame channel፣ TLS፣ `TlsMode`፣ cancel routing፣ startup timeout እና `TCP_NODELAY` (በሥርዓት ላይ) ይጠቀማል፤ `tcp_defer_accept`፣ `keep_alive` እና `tcp_user_timeout` በቅደም ተከተል `TCP_DEFER_ACCEPT`፣ `TCP_KEEP*` እና `TCP_USER_TIMEOUT`ን ይጠቀማሉ፣ በሥርዓት በድብቅ ናቸው፣ backend ከማግኘት ጊዜ debug log ብቻ ይጽላል እንጂ accepting አያቋርጥም፤ `effective_tls_mode` ዋና የሚሆነውን policy ይሰጣል።
- Listening `SO_RCVBUF`/`SO_SNDBUF` አይገባም፣ receive/send bufferን ለ kernel automatic tuning ይሰጣል።

### ማገናኛ

- `Conn::read_startup`፡ ጅምር packetን ያነብባል።
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`፡ type-ገልጻ frame read/write።
- `PgStream::buffered_in`፡ ተጠቃጥቆ ባልተጠቀመ request bytes ብዛት።
- `PgStream::pending_out`፡ flush በሚጠብቅ response bytes ብዛት።
- `Conn::into_idle` / `Conn::from_idle`፡ idle connection dehydration እና recovery፤ `PgStream::into_idle` የ read/write buffer ሲኖር `Error::IdleWouldBlock` ይመልሳል።

### TLS

- `TlsMode::{Disabled, Allow, Require}`፡ plain-text፣ mixed እና forced TLS፤ `Require` plain-text startupን ይገድላል እና `28000` ይጠቀማል።
- `TlsSource::pem` / `der`፡ የሴርቲፍኬት ምንጭ፣ የPEM ፋይል ወይም በሩጫ ጊዜ የሚፈጠር DER ይደግፋል።
- `TlsAcceptorSlot::new` / `with_pool`፡ ይህን ኮር acceptor ይገነባል፣ የቡፈር ፑልን ያጋራል።
- `TlsAcceptorSlot::reload` / `install`፡ ሴርቲፍኬቱን እንደገና ያንብባል ወይም ይተካል።
- `TlsAcceptorSlot::arm_reload`፡ በSIGHUP በራስ-ሰር በሙቅ ይተካል።

### ማሰረዝ እና ማጥፋት

- `CancelReq`፡ ቋሚ ርዝመት ያለው POD ሲሆን pid፣ የስውር ቁልፍ ርዝመት እና 256 ባይት የስውር ቁልፍ ቡፈር ይይዛል፤ `new` ከ4 እስከ 256 ባይት ያሉን ይፈትሻል፣ `secret_slice` ደግሞ ተገቢውን ቅድመ-መለኪያ ይወስዳል።
- `CancelHub::new`፡ ለእያንዳንዱ ኮር ሎክ-ነፃ የመቀበያ ሳጥን ይገነባል።
- `CancelHub::pid_for` / `owner_of` / `route`፡ በpid መሠረት ሙሉውን `CancelReq` ይመድባል፣ ይወስናል እና ያመራል፤ `route_u32` ከቀድሞው ዜሮ-ስውር-ቁልፍ ጥሪዎች ጋር ይጣጣማል።
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`፡ በዚህ ኮር ስሪት መመዝገብና በረጅም-ጊዜ ማረጋገጥ ያከናውናል፤ መግለጫው 16 ባይት MAC ብቻ ይቀመጣል፤ `register_u32` ከቀድሞው ጥሪዎች ጋር ይጣጣማል።
- `CancelRegistry::register_derived` / `derive_cancel_secret`፡ በ`pid`፣ `conn_epoch` እና የፕሮቶኮል ስሪት መሠረት ሁኔታ-አልባ ለ`CancelKey` ይፈጥራል፤ ዝምተኛ ስሪቶች ስውር ቁልፍን መቀመጥ አያስፈልጋቸውም።
- `is_ktls_close_notify`፡ በkTLS ሪኮርድ ወሰን ላይ የሚታየውን `EIO` ይለይታል።
- `serve_cancel`፡ የማሰረዝ ጥሪዎችን በስሪቱ የሚገኝበት ኮር ይፈጽማል፤ ማረጋገጥ ካልተሳካ `AbortToken` አይነሳም።
- `Shutdown`፡ የተጋሩትን SIGINT/SIGTERM ላች እና የመዝጊያ ማስተላለፊያ ይቅዳል፤ `wait` በኢቨንት የሚመራ ማጠበቂያ ሲሆን `trigger` ደግሞ በእጅ ይነሳል።

### ደንበኞች

- `connect_tcp`፡ Happy Eyeballs v2፤ ስሙን መጀመሪያ በሁለቱም ስታክ ይፈትሻል፣ ከዚያም በተዳቀቀ መንገድ ይወዳደራል።
- `connect_uds`፡ የአካባቢ ሶኬት ይገናኛል።
- `dial`፡ በ`Endpoint` መሠረት አንድ አማራጭ ይመርጣል።
- `ReplCfg`፣ `PgReplClient`፡ በ`replication=database` ይጀምራሉ፣ SCRAM-SHA-256 ማረጋገጫ ይጠቀማሉ፤ በተጨማሪም የተጠቃሚ ሁነታ TLSን መምረጥ ይቻላል (የስውር ቁልፍ ማውጣትን ሳይነቃ)፤ `start_replication` `START_REPLICATION`ን ይልካል እስከ `CopyBothResponse` ድረስ ይፈጽማል፣ ከዚያም `XLogData`፣ `PrimaryKeepalive` እና `StandbyStatusUpdate`ን ይለዋወጣል፤ `stream_mut` ሌሎች የምትክ አዘዞች ተመሳሳይ የፍሬም መተላለፊያን እንዲጠቀሙ ያስችላል።

## የንድፍ ዋና ነጥቦች

የማንበቢያ ቡፈሩ ከ`BufPool` ይቀረጻል፤ የመጀመሪያው ቁራጭ ቋሚ 4 KiB ነው፣ አንድ ፍሬም በአንድ ወይም ሁለት የማንበቢያ ምት ውስጥ ከደረሰ በቀጥታ ይቀረጻል፣ ስለዚህ በፍሬም ደረጃ የመቅዳት ሂደት አይኖርም። ከ64 KiB የፑል ወሰን በላይ ለሆነ ፍሬም ወደ ሂፕ ቡፈር ይመለሳል፤ አቅሙ በአሁኑ መጠን ሁለት እጥፍ ይሆናል፣ ማንበቢያውም በመከፋፈል O(n) ይሆናል፤ ሙሉ በሙሉ ከተጠቀመ በኋላ ከ4 የማንበቢያ ቁራጮች በላይ የሆነ ቡፈር ይለቀቃል፤ የማጽራት ቡፈሩም ከflush በኋላ ወዲያውኑ ይመለሳል፣ ዝምተኛ ግንኙነቶች በተጠቃሚ ሁነታ ቡፈር አይይዙም።

የማጽራት ወገኑ በፍሬም ደረጃ በቡድን ይከማቻል። ቡድኑ ከመጀመሪያው ክፍል አቅም በሚበልጥ ጊዜ ሁለተኛ ክፍል ይከፈታል፣ የመጀመሪያውን ክፍል በሙሉ ወደ ትልቅ ቡፈር መቅዳት አይኖርም፤ flush በ`hio_buf::IoPair` ሁለቱን ክፍሎች በአንድ `writev` ይሰጣል፣ የመስመር-ለ-መስመር ምላሾችም በተለምዶ አንድ የስርዓት ጥሪ ብቻ ያስከትላሉ።

የTLS አወቃቀር በrustls በ`Arc` ይይዛል፤ ይህ በዚህ crate ውስጥ ብቸኛው የጋራ ወሰን ነው፤ ግንኙነት ከተመሠረተ በኋላ እያንዳንዱ ኮር `Rc<TlsAcceptor>` እና `Rc<BufPool>` ብቻ ይይዛል።

የማሰረዝ ጥሪዎች ለማንኛውም ኮር ሊደርሱ ይችላሉ፤ `CancelHub` የመቀበያ ሳጥኑን በpid ብቻ ይመርጣል፣ ሎክ አያስገባም፤ የዒላማው ኮር 16 ባይት MACን ወይም የተፈጠረውን ስውር ቁልፍ በረጅም-ጊዜ ማነጻጸር ያከናውናል፤ ማረጋገጡ ከተሳካ በኋላ የዚያ ኮር `AbortSource` ስሪቱን ያሳውቃል።

ቀጥተኛ TLS `MSG_PEEK`ን በመጠቀም አንድ ባይት ብቻ ይመረምራል፣ የመቀበያ ተራን አይጠቀምም፤ የእጅ-መግባቢያ፣ ማረጋገጫ እና የምትክ ፍሬሞች ሁሉ ተመሳሳይ `PgStream`ን እና በኮር የተከፋፈሉ የቡፈር ፑሎችን ይጠቀማሉ።

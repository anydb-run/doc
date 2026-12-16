# anydb_pg_net

የanydb የአውታራት ተዋጽኦ ሥሪት፡ እያንዳንዱ hio ሰራተኛ ኮር በዘፋቅሪነት በTCP እና Unix domain ሶኬቶች ላይ ይጠባል፣ የPostgreSQL መነሻ ውይይትን እና የTLS ማሻሻልን ያጠናጥቃል፣ ተመሳሳይ የተገባለፉ ግንኙነቶችን፣ በኮሮች መካከል የሚፈጽሙ ማቋረጫ መስመሮችን፣ እና ተገዢ ማቋረጥ ይሰጣል።

በ[hio](https://atomgit.com/net3/hio) ላይ የተመሰረተ የአንድ-ኮር ሪአንታይም፤ ሙቅ መንገዶች በጥቅሎች መካከል ምንም ሁኔታ አይለማመዱም። ማቋረጥ በሲግናል ጠቆች እና በዜሮ-ቦፍር ማቋረጥ ማሳደድ ይተከዋል—ዘፈቃዶች በሆኑ ጊዜ ዝማኔ የላቸውም።

## ባህሪያት

- እያንዳንዱ ኮር በ`bind_reused` በተመሳሳይ TCP አድራሻ ላይ ይጠባል፤ ኬርኔሉ ግንኙነቶችን ወደ ኮር-ለ-ኮር ቀርጮች ይዘጋል። ተመሳሳይ መንገድ ለ`/tmp/.s.PGSQL.<port>` አይነት ማህበራዊ ሶኬቶችን እንዲሁ ይጠብቃል።
- የመነሻ ጥብልቅ major version 3 ማንኛውንም minor version ይቀበላል፤ ከ3.2 በላይ minor versions ወደ ሰርቨር ለተጀግላ ክስፍት ይሰጣሉ፣ ሰርቨሩም `NegotiateProtocolVersion` ይላል። የመላኪያ ሥሪት ቀድሞ አይቀበልም።
- `SSLRequest` በመጥፋታ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ይሆናል፤ ግንኙነቶች ኮር-ለ-ኮር `NetCore::shared_pool()` ቦፍር ፖይል ይለማመዳሉ።
- የመጀመሪያው ባት `0x16` ከሆነ፣ ቀጥተኛ TLS (`sslnegotiation=direct`) ይሰራል፡ ባትቶቹ በኬርኔል ማግኘት ቀርጥ እንዲቀዩ በመጀመሪያ እይ፤ የTLS ሥሪት ClientHelloን ቀጥተኛ ያነባል—መቀዳት ወይም ለ`SSLRequest` መጠባበቅ ሳይሆን።
- በ`hio` `tls` ባህሪ ከተቀበለ፣ መስተዋት በkTLS ይሄዳል፡ የመቀላቀል ሂደት ሲጠናቀቅ፣ የመስተዋት ኪኮች ወደ ኬርኔል ይሰጣሉ እና የተጠቃሚ-ቦታ TLS ሁኔታ ወደ ዜሮ ይቆጠራል፤ ኬርኔሉ በመዝገብ ድንበሮች ላይ ያቀረበው `-EIO` (ሌላኛኛ `close_notify`) ወደ ንጹህ EOF ይገባል።
- `NetCfg::tls_mode` `Disabled`፣ `Allow`፣ እና `Require` ይሰጣል፡ ምንም ሰርተፌኬት ከሌለ፣ `Allow` ወደ `Disabled` ይቀንሳል፣ ዜሮ-ሰርተፌኬት መነሻ ያሰጣል፤ `Require` ለአከላ `StartupMessage` SQLSTATE `28000` ይመልሳል።
- የTLS ሰርተፌኬቶች በኮር-ለ-ኮር በ`TlsAcceptorSlot` ይቀያያሳሉ፤ SIGHUP ፋይል እንደገና እንዲነበብ ይጥብቃል፣ ከዚህ በፊት የጀመሩ መቀላቀሎች በሌላኛኛ ሰርተፌኬት ይቀጥላሉ።
- `PgStream` ከቦፍር ፖይል 4 KiB ጠቀልቅ በመጀመሪያው ማንበብ ብቻ ይቀራው፤ ተመሳሳይ ፍሬሞች አይቀድሙም። ክፍት ሲሆን የማንበብ/ማጽሓፍ ቦፍሮች አይቀጠቡም፤ የክፍት ጠብቅ `AsyncReadable::readable()` ብቻን ያጥምናል፣ ጊዜ መጥፋት ግን ከጀመረው `io.read` አይሰርዝም።
- አከላ እና kTLS ግንኙነቶች በ`into_idle` ወደ `IdleState` ሊገቡ ይችላሉ እና በ`hio::idle::IdleTcpSet` ይቆማሉ፤ `from_idle` ቀጣዩ ማንበቦችን ይገብሳል እና ከቦፍር ባትቶች ከቀሩ `WouldBlock` ይመልሳል። የመጀመሪያው የአከላ ማንበብ በ`recv_managed()` ይሄዳል።
- `CancelHub` `CancelReq`ን በ`pid % core_cnt` አማካይነት ወደ ሲንሰሩ ዋና ክፍል ይላካል፤ `CancelRegistry` 16-ባይት ቁልፍ ያለው MAC ብቻ ይቀምጣል፣ `derive_cancel_secret` ደግሞ ከ`pid`፣ ከግንኙነት ማመንጨት እና ከፕሮቶኮል ስሪት ሁኔታን ሳይጠቀም ቁልፎችን ያመነጫል።
- `Shutdown` በ`watch_shutdown_with` እና በ`hio::chan` መዝጊያ ማስተላለፍ ይነቃል፤ `wait()` ምንም የመመርመር ጊዜ ክፍተት አይጠቀምም።
- ክላየንቱ `connect_tcp` (Happy Eyeballs v2) እና `connect_uds` ዳይሊንግን ያዋሃዳል፤ `PgReplClient` ወደ ውጭ የሚሄዱ የአመክንዮ ሪፕሊኬሽን ግንኙነቶችን ይሰጣል።

## አጠቃቀም

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// ከ
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // ክፈተያ ጠባብ ሲሆን ወዲያውኑ ተመላሽ በመጻፍ ውጊን ማከረክን (delayed ACK) ያስወግዳል።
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

ለብዙ ኮር ግምባሮች፣ `#[hio::main(core_cnt = 2, mode = "each")]` ይጠቀሙ፤ እያንዳንዱ ኮር አዎንታዊ አድራሻ እንዲካፈሉ ተመሳሳይ የአገናኝ ሎጂክ ይጥራል። ሙሉ ምሳሌ ለማየት `examples/echo.rs` ይመልከቱ።

## API

### ማዳሎታት

- `Listener::bind_tcp`፡ በ`bind_reused` ወደ TCP ይገናኛል፤ ብዙ ኮሮች አንድ አድራሻን ሊገናኙ ይችላሉ።
- `Listener::bind_uds`፡ የUnix ገዢ ሶኬት ይገናኛል፤ `uds_path(port)` የPostgreSQL መጀመሪያዊ መንገድን ይሰጣል።
- `Listener::accept`፡ ግንኙነትን ይቀበላል፣ አስፈላጊ ሲሆን `SSLRequest`/TLS ስርጭትን ያጠናውቃል፣ `Incoming::Conn` ወይም `Incoming::Cancel` ይመልሳል።
- `Listener::serve`፡ እያንዳንዱን ሲሴሽን በቀጥታ ይያዛል፤ ተዋሃዶቹ ሲሴሽኖች በተመሳሳይ ሁኔታ ወደ `anydb_net::CoreServer` ይላኩባሉ።
- `NetCfg`፡ የፍሬም ቻናሎችን፣ TLSን፣ `TlsMode`ን፣ የሳርጭት መንገድን፣ የመነሻ ጊዜ-ከሻን፣ እና `TCP_NODELAY`ን (በመጀመሪያ ጥሪ ተግባር ይሆናል) ይስራጃል፤ `tcp_defer_accept`፣ `keep_alive`፣ እና `tcp_user_timeout` በተርታዋ `TCP_DEFER_ACCEPT`፣ `TCP_KEEP*`፣ እና `TCP_USER_TIMEOUT` ወደ ተመሳሳይ ትርጉም ይገናኛሉ፣ ሁሉም በመጀመሪያ ጥሪ ተግባር አይደለም—የኋላ ፋስሪው አማራጭን ካልታገፈ፣ የማስረዳ መጽሒ ይመዝገባል ነገር ግን ተቀባይነቶችን አያቋርጥም፤ `effective_tls_mode` ተግባራዊውን የመጠበቅ ፖሊሲ ይገልጻል።
- ማዳግቢያዎች `SO_RCVBUF`/`SO_SNDBUF`ን አይደረጉም፤ የቀባዩ እና የላኪያ ማጣጃዎች ለኬርነሉ የራስ-ራስ ማስተካከያ ላይ ይተላለፋሉ።

### ስብሰባዎች

- `Conn::read_startup`፡ የመነሻ ጥረትን ያነበባል።
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`፡ የተደለየ የፍሬም I/O።
- `PgStream::buffered_in`፡ በማጣጃ ውስጥ ባሉ ጥረት ባይትዎች፣ ግን ጥገት ያልተጠቀሙ።
- `PgStream::pending_out`፡ ለፍላጎት የሚጠብቁ መልስ ባይትዎች።
- `Conn::into_idle` / `Conn::from_idle`: የተበታተኑ ግንኙነቶችን ማጭመቅ እና መመልስ; `PgStream::into_idle` የመላጋት ወይም የመቀባይ ክፍሎች ሲኖሩ `Error::IdleWouldBlock` ይመልሳል።

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ልባዊ ጽሑፍ, ቅሪት, እና የተገጃጀ TLS; `Require` ልባዊ ጽሑፍ መጫን ይገድባል እና ወደ `28000` ይቀይራል።
- `TlsSource::pem` / `der`: የሰነድ አገናዝቦ, PEM ፋይሎች ወይም በማስኖር ጊዜ የሚፈጠሩ DER ይደግፋል።
- `TlsAcceptorSlot::new` / `with_pool`: ለዚህ ኮር አቅባይ ፈጣር, የጋራ ክፍል ፖል ጠቀም።
- `TlsAcceptorSlot::reload` / `install`: ሰነዱን እንደገና ማስገባት ወይም መተካት።
- `TlsAcceptorSlot::arm_reload`: በSIGHUP ላይ በራስ-ሰር ቀጣይ ሰነድ ልውውጥ።

### ማቋረጥ እና መዝጋት

- `CancelReq`: pid, የቁልፍ ርዝማት, እና 256-ባዬት የቁልፍ ክፍል የሚያካትት ጠቀል-መጠን POD; `new` ከ4 እስከ 256 ባዬት ይመረታል፣ `secret_slice` ትክክለኛውን ደንብ ይመልሳል።
- `CancelHub::new`: ለእያንዳንዱ ኮር ምስጠሪ-ለዋ ማስገባት ይፈጥራል።
- `CancelHub::pid_for` / `owner_of` / `route`: ሙሉ `CancelReq`ን በpid መያዝ, መፈለግ, እና መስተጋት; `route_u32` ከሌሎች ዜሮ-ቁልፍ ጠቋዮች ጋር ጣፋጭ ነው።
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: በዚህ ኮር ላይ ሰልሴን በቋሚ-ጊዜ ፈተና መመዝገብ; ገጻዎች 16-ባዬት MAC ብቻ ይቀምጣሉ; `register_u32` ከሌሎች ጠቋዮች ጋር ጣፋጭ ነው።
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `pid`፣ `conn_epoch`፣ እና የፕሮቶኮል ወርጋን ከሆነ ያለ-ሁኔታ `CancelKey` መፍጠር; የተበታተኑ ሰልሴዎች ቁልፎችን መቀመጥ አያስፈልጋቸውም።
- `is_ktls_close_notify`: በkTLS መዝገብ ወሰኮች ላይ `EIO` መለየት።
- `serve_cancel`: ሰልሴው ባለው ኮር ላይ የማቋረጥ ጠቋዮችን መጠቀም; ፈተና ሽግግር `AbortToken`ን አያነሳም።
- `Shutdown`: የተጋራ SIGINT/SIGTERM ማግፊያ እና የመዝጋት ምሰራት ምስኮር; `wait` በክስተት ተገዳቢ ይገናዛል፣ `trigger` በእጅ ይጀምራል።

### ተጠቃሚ

- `connect_tcp`: Happy Eyeballs v2, ለሁለት-ሥጥሮ ሰዋጭ ሆስትንዘሜን ይሞክራል፣ ከዚያ ግንኙነቶችን ይያያዛል።
- `connect_uds`: አካባቢያዊ ሶኬት ወደገባ።
- `dial`: በ`Endpoint` መሰረት በጣህ መምረጥ።
- `ReplCfg`፣ `PgReplClient`፦ `replication=database` በመጀመር፣ SCRAM-SHA-256 ማረጋገጫ፣ ከፈጥረት user-space TLS (ኪ ቁልፍ ማውጣት ሳይካሳብ)፤ `start_replication` ፕሮቶኮሉ `START_REPLICATION` ላክ፣ እስከ `CopyBothResponse` ድረስ ይቀበላል፣ ከዚያም `XLogData`፣ `PrimaryKeepalive`፣ እና `StandbyStatusUpdate` ይቀያየራል፤ `stream_mut` ሌሎች replication ማዕዛዋት በተመሳሳይ frame channel ዳግም ጠቅላታ ማድረግ ያስችላል።

## ንድ ልዩ ባህሪያት

read buffers ከ`BufPool` ይቆጠባሉ፦ የመጀመሪያው ብሎክ በ4 KiB ቀርጥቶታል፣ frame አንድ ወይም ሁለት እነቅታዎች ውስጥ ሲደርስ በቀጥታ ይቀረጳል እና per-frame ምላሽ አይኖርም። ከ64 KiB pool ወሰን ያልፉ frames heap buffer ወደ ውሃ ይመለሳሉ፣ አቅም በሚያገኛው መጠን ላይ ሁለት እጥፍ ሆኖ እነቅታዎች amortized O(n) ይወስዳሉ፤ ሙሉ ከተጠቀመ በኋላ፣ ከ4 read blocks ያልፉ buffers ይለቀቃሉ። write buffers flush ካለበኋሌ ወዲያውኛ ይመለሳሉ፣ እና idle አገናኞች user-space buffers አይይዙም።

ጽሕፈቶች በframe በባች ይጠቀሙታል። batch የመጀመሪያው segment አቅም ካልፈ፣ ሁለተኛ segment ይከፈታል፣ ከመጀመሪያውን segment ሙሉ በጣም ይበልጣል buffer ውስጥ ምላሽ ማድረግ ዘንፍ፤ flush ሁለቱንም segments በ`hio_buf::IoPair` አማካኝነት አንድ `writev` ይሰጣቸዋል፣ ስለዚህ pipelined መልሶች ብዙ ጊዜ አንድ system call ይፈጥራሉ።

TLS አቀማመጦች ከ`Arc` በኋላ rustls ይይዛቸዋል—በዚህ crate ውስጥ ያለው ያህል ክፍተት፤ አገናኝ ከተፈጠረ በኋላ፣ እያንዳንዱ core `Rc<TlsAcceptor>` እና `Rc<BufPool>` ብቻ ይይዛል።

የሚቀየሩ (cancellation) ጥላያዎች በማንኛውም core ላይ ሊደርሱ ይችላሉ፤ `CancelHub` በpid ብቻ inbox ይምረጣል፣ lock አይገባም። ዓላማ core 16-byte MAC ወይም derived key በconstant-time ማነጻጸር አማካኝነት ያረጋግጣል፣ እና ማረጋገጫ ከጠናቀቀ በኋላ በብቁም core `AbortSource` session ይነግራል።

ወጣኛ TLS `MSG_PEEK` በመጠቀም አንድ ባይት ለመፍተግ receive queue ያይጠቀም ሳይሆን ይጠቀማል፤ handshakes፣ authentication፣ እና replication frames ሁሉም ተመሳሳይ `PgStream` እና per-core buffer pool ዳግም ይጠቀማሉ።

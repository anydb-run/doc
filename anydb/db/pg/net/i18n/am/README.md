# anydb_pg_net

የ anydb የመገኛ ገጽ ሥርዓት፡ እያንዳንዱ hio ሥራ ማዕከል በራሱ TCP እና Unix ዲይማ ሶኬት ይሰጋል፣ የ PostgreSQL ጅማረ ስምምድ ግብቦት እና የ TLS ማሻሻል ያጠናቅቃል፣ እንዲሁም ተደጋፍተው ጠቀም ሊቻል የሚችሉ የፊርም ማገላላጂ፣ ከማዕከሎች በላይ የማቋረጥ መስመር እና ስጋት ጆርጅ አሟ ሥርዓት ይሰጣል።

በ [hio](https://atomgit.com/net3/hio) ላይ የተመሠረተ አንድ-ማዕከል ጊዜ ሥርዓት፤ ሙቅ መስመር በፈንታ ገጽታዎች መካከል ምንም ሁኔታ አይጋራም። ማጥፊያ በጋራ-ማጽደቂያ ማገልገያ እና ዜሮ-ቅሪት ውጭ ልወጫ አስተላላፊ ይነቃል—የሚደጋፋ ጠባብ አያስፈልግም።

## ባህሪያት

- እያንዳንዱ ማዕከል በ `bind_reused` አንድ አይነት TCP ቦታ ይሰጋል፤ ኒዬል ማገናኛዎችን ወደ እያንዳንዱ ማዕከል ማቀጣጠሪያ ያበርክታል። ተመሳሳዩ መገኛ ገጽ `/tmp/.s.PGSQL.<port>` ቅርጽ ያለው ለውሰብ ሶኬትም ይጠቅማል።
- ጅማረ ጥብስ ዋና ቅርጻ 3 የሆነ ማንኛውም ጫማ ቅርጻ ይቀበላል፤ ከ 3.2 በላይ ጫማ ቅርጻ ወደ ሰርቨር ሙሉ ወረሮ ሥራ ይላካል፣ ሰርቨርም `NegotiateProtocolVersion` ይልካል። የትራንስፊሽን ገጽታ ቀድሞ አይጠፋም።
- `SSLRequest` በራሱ ቦታ ወደ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ይሻሻላል፤ ማገናኛዎች እያንዳንዱ ማዕከል `NetCore::shared_pool()` ቅሪት ክምችት ጋር ይጋራሉ።
- ሁለተኛ ጭማቂ `0x16` ሲሆን፣ ቀጥተኛ TLS (`sslnegotiation=direct`) ነው፡ ፈርስ በማድረግ እነዚህ ጭማቂዎች በኒዬል ተቀባይ ማቀጣጠሪያ ውስጥ እንዲቀሩ ያደርጋል፤ TLS ገጽታ ClientHello በቀጥታ ያነባል፣ ድምቅ ገንዲ ወይም `SSLRequest` ለመጠባበቅ አያስፈልግም።
- `hio` `tls` ባህሪ ሲከፈት፣ ፍሰት በ kTLS ያልፋል፡ ግርግር ሲጠናቀቅ የፍሰት ቁልፍ ወደ ኒዬል ይላካል፣ የተጠቃሚ ሁኔታ TLS ሁኔታም ወደ ዜሮ ይገባል፤ ኒዬል በመዝገብ ወሰን (በካባቢ `close_notify`) የሚገልጽ `-EIO` ግልጽ EOF ይሰላል።
- `NetCfg::tls_mode` `Disabled`፣ `Allow` እና `Require` ይሰጣል፡ ስርጭት ሲያልባል፣ `Allow` ወደ `Disabled` ይወርዋል፣ በዚህም ዜሮ-ስርጭት ጅማር ይደገፋል፤ ለግልጽ `StartupMessage`፣ `Require` SQLSTATE `28000` ይመልሳል።
- TLS ስርጭት በ `TlsAcceptorSlot` በማዕከል ሙቅ ለውጥ ይሠራል፤ SIGHUP ላይ ፋይል እንደገና ለመነበብ ይነካል፣ ነገር ግን በሂደት ውስጥ ያለ ግርግር ጥራትን ያለፈ ስርጭትን ይቀጥላል።
- `PgStream` በመጀመሪያ ጊዜ ሲነበብ ብቻ ከቅሪት ክምችት 4 KiB ቆጣጣሽ ይቀራረቃል፤ ተጠቃሚ ፊርም በቀላሉ አይቻጠፍም። በትንታኝ ጊዜ ውስጥ ፍጁ በጣም-ነብብ/ክፈት-ቅሪት አይይዝም፤ የትንታኝ ጠባብ `AsyncReadable::readable()` ብቻ ያጠቃል፣ ጊዜ-አልፎ ማለት በሂደት ውስጥ ያለ `io.read` አይጠፋም።
- ግልጽ-ጽሑፍ ማገናኛ እና kTLS ማገናኛ ሁለቱም በ `into_idle` ወደ `IdleState` ፍላጭ ይሆናሉ፣ በ `hio::idle::IdleTcpSet` ውስጥም ይቀመጣሉ፤ `from_idle` ቀጣይነት ለመነበብ ያገላል፣ በቅሪት ስግምት ጭማቂ ሲኖርም `WouldBlock` ይመልሳል። የመጀመሪያ ጊዜ ግልጽ-ጽሑፍ ማንበብ በ `recv_managed()` ይያዛል።
- `CancelHub` በ `pid % core_cnt` `CancelReq` ወደ ግባዝ ማዕከል ይላካል፤ `CancelRegistry` 16 ቅጽ-ስፕሪ ገጽ-ቁልፍ MAC ብቻ ያከማቻል፣ `derive_cancel_secret` ደግሞ ከ `pid`፣ ማገናኛ ቅርጻ እና የፕሮቶኮል ቅርጻ ደገፍ-ካል-ሁኔታ ቁልፍ ያፈጣል።
- `Shutdown` በ `watch_shutdown_with` እና `hio::chan` ውጭ ልወጫ አስተላላፊ ይነቃል፤ `wait()` ጠባብ ጊዜ አይጠቀምም።
- ተጠቃሚ `connect_tcp` (Happy Eyeballs v2) እና `connect_uds` ማገናኛ ሥራን አንድ አይነት አድርጓል፤ `PgReplClient` ፈረቃ-ገቢ ለጋብ ማገናኛ ይሰጣል።

## ጥቅም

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
    // በመነበብ ውጭ-ግብጽ ሰዋ ከሌለ ወዲያ ገንዲ ይላካል፣ ትዕግ ውጭ ማረጋገጫ ለማስወገድ።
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

ለብዙ-ማዕከል ጊዜ ሥርዓት፣ `#[hio::main(core_cnt = 2, mode = "each")]` ይጠቀሙ፤ እያንዳንዱ ማዕከል ተመሳሳይ የመገጣጠሚያ ሥራ ይፈጽማል ለቦታ መጋራት። ሙሉ ምሳሌ በ `examples/echo.rs` ይገኛል።

## API

### ማዳሎታት

- `Listener::bind_tcp`፡ በ `bind_reused` TCP መገጣጠሚያ፤ ብዙ ማዕከሎች ተመሳሳይ ቦታን መገጣጠሙ ይችላሉ።
- `Listener::bind_uds`፡ Unix ዲይማ ሶኬት መገጣጠሚያ፤ `uds_path(port)` የ PostgreSQL ግባዳ-ሞት መንገድ ይፈጥራል።
- `Listener::accept`፡ ግንኙነትን ይቀበላል፣ አስፈላጊ ሲሆን `SSLRequest`/TLS ስርጭትን ያጠናውቃል፣ `Incoming::Conn` ወይም `Incoming::Cancel` ይመልሳል።
- `Listener::serve`፡ ግባዞችን በተደራጀ ቅድመ-ሥርዓት ይሠራል፤ በአንድ ጊዜ ግባዞች በአንድነት ወደ `anydb_net::CoreServer` ይላካሉ።
- `NetCfg`፡ የፊርም ቻናል፣ TLS፣ `TlsMode`፣ የማቋረጥ መስመር፣ የጅማረ ጊዜ-አልፎ እና `TCP_NODELAY` (ግባዳ-ሞት ጭስ) ማስተካከያ፤ `tcp_defer_accept`፣ `keep_alive`፣ `tcp_user_timeout` በቅድመ-ሥርዓት `TCP_DEFER_ACCEPT`፣ `TCP_KEEP*`፣ `TCP_USER_TIMEOUT` ይመሳሳያሉ፣ ግባዳ-ሞት ሁሉም ያጁቋል—ክፈት-ሰዋ ገጽታ ለአንድ ምርጫ ካልረዳች፣ የመፈተሺ ጽሑፍ ብቻ ይመዝገባል ማገናኛ ግብጽ-ሰዋን አያቆምም፤ `effective_tls_mode` በእውነት የሚሠራውን ፖሊሲ ይገልጻል።
- ማስታወሻ `SO_RCVBUF`/`SO_SNDBUF` አያስተካካል፤ የተቀባይ እና የልኬት ቅሪቶች ለኒዬል ትርፍ-ጠብቀት ተላኳል።

### ስብሰባዎች

- `Conn::read_startup`፡ የጅማረ ዴታ-ጥብስ መነበብ።
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`፡ ቅርጸ-ሰዋ ያላቸው I/O።
- `PgStream::buffered_in`፡ ቅሪት-ገባ ነው ግን እስካልተሠራው ድረስ ካለ ጥያቄ ጭማቂ ጋግጦሽ።
- `PgStream::pending_out`፡ ገንዲ-ግብጽ ለመፍጠረት የሚጠበቅ መልስ ጭማቂ ጋግጦሽ።
- `Conn::into_idle` / `Conn::from_idle`፡ የትንታኝ ማገናኛ ሁኔታ ማውጣት እና መመለስ፤ ማልካት ወይም መቀበል ቅሪት ውስጥ ቀሪ ጭማቂ ሲኖር፣ `PgStream::into_idle` `Error::IdleWouldBlock` ይመልሳል።

### TLS

- `TlsMode::{Disabled, Allow, Require}`፡ ግልጽ-ጽሑፍ፣ ውድጓድ እና ባህሪ-ተስፋጭ TLS፤ `Require` ግልጽ-ጽሑፍ ጅማር ያቃልግ ይሰጥል እና ወደ `28000` ይተላለፋል።
- `TlsSource::pem` / `der`: የሰነድ አገናዝቦ, PEM ፋይሎች ወይም በማስኖር ጊዜ የሚፈጠሩ DER ይደግፋል።
- `TlsAcceptorSlot::new` / `with_pool`፡ ለዚህ ኮር TLS ማቅበያ ይፍጠራል፣ ማከፋፈያ ቅጥያ ፖልን ይካፈላል።
- `TlsAcceptorSlot::reload` / `install`፡ ማረጋገጫዎችን እንደገና መጫን ወይም መተካት።
- `TlsAcceptorSlot::arm_reload`፡ SIGHUP ሲደርስ በራሱ ሙቅ ማጭበርባሪ ያደርጋል።

### ማሰርዝ እና መዝጊት

- `CancelReq`፡ ቋሚ መጠን ያለው POD፣ pidን፣ ቁልፍ ረጅምነትን እና 256 ባይት ቁልፍ ቅጥያን ያካትታል፤ `new` ከ4 እስከ 256 ባይት ያረጋግጣል፣ `secret_slice` ዘረፊኛ ቅድመ-ክፍልን ይመልሳል።
- `CancelHub::new`፡ ለእያንዳንዱ ኮር ምስጎት ያልባ ድርሻ ይፍጠራል።
- `CancelHub::pid_for` / `owner_of` / `route`፡ በ pid መሠረት ሙሉውን `CancelReq`ን ያሰንዳግፋል፣ ያገኛል እና ይመራል፤ `route_u32` ጥሩ ዘመን ዜሮ-ቁልፍ ጥቅሶችን ያገናዛል።
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`፡ በዚህ ኮር ክስተትን ያመዝግባል፣ ቋሚ-ጊዜ ማረጋገጫን ይጠቀማል፤ መዝገቡ 16 ባይት MAC ብቻ ይቀብላል፤ `register_u32` ጥሩ ዘመን ጥቅሶችን ያገናዛል።
- `CancelRegistry::register_derived` / `derive_cancel_secret`፡ ከ `pid`፣ `conn_epoch` እና ፕሮቶኮል ወርሽ በሥርዓት ከነካላ `CancelKey`ን ያስገኛል፤ ዘገርገር ክስተቶች ቁልፍ ማከማቻ አያስፈልጋቸውም።
- `is_ktls_close_notify`፡ በ kTLS መዝገብ ወረፋ `EIO`ን ይፈለጋል።
- `serve_cancel`፡ ማሰርዝ ጥያቄን በክስተቱ ካሉበት ኮር ላይ ያቀነባብናል፤ ማረጋገጫ ካልተሳካ `AbortToken`ን አያነቃም።
- `Shutdown`፡ ማካፈላቸውን SIGINT/SIGTERM ተዓግፎ እና የመዝጊት ማሳወቅን ያብቅ፤ `wait` በክስተት-ግፋት ሁኔታ ያጸጋጋል፣ `trigger` በእጅ ይነካል።

### ተጠቃሚ

- `connect_tcp`፡ Happy Eyeballs v2፣ ለድግል-ስታክ ድጋፍ ጆሪ ስም መግለጫ በመጀመሪያ ያደርጋል፣ ከዚያም በተደጋፋ ቅደም-ተከተል ግንኙነቶችን ይገነባል።
- `connect_uds`፡ ቦታዋይ ሶኬት ግንኙነት ይፍጠራል።
- `dial`፡ በ `Endpoint` መሠረት ተመጣጣኝ ምርጫ ያደርጋል።
- `ReplCfg`፣ `PgReplClient`፡ `replication=database` በመጠቀም ይጀምራል፣ SCRAM-SHA-256 ማረጋገጫን ይጠቀማል፣ አማራጭ የተጠቃሚ-ቦታ TLS (ቁልፍ መሳርጭት ሳይገኝ)፤ `start_replication` `START_REPLICATION`ን ያላካል እስከ `CopyBothResponse` ድረስ ያገለግላል፣ ከዚያም `XLogData`፣ `PrimaryKeepalive` እና `StandbyStatusUpdate`ን ይለዋወጣል፤ `stream_mut` ሌሎች የገፊል ትዕዛዞች አንድ አይነቱን ፍሬ መስጠጋትን እንዲጠቀሙ ይፈቅዳል።

## የዲዛይን መብራት

የመነቃቂያ ቅጥያ ከ `BufPool` ይመረቃል፡ የመጀመሪያው ቁጥብ 4 KiB ቋሚ ነው፣ ፍሬው በአንድ ወይም ሁለት የመነቃቂያ ውስጥ ሲደርስ በቀጥታ ይገባል፣ ፍሬ በፍሬ ምብላት አያስፈልግም። ከ 64 KiB ፖል ወሰን በሚገፉ ፍሬዎች ወደ ደብቅ ቅጥያ ይመለሳሉ፣ አቅም በአሁኑ መጠን ላይ ለሁለት እጥፍ ይጨምራል፣ የመነቃቂያ የተከፋፈለ ሌሎች O(n) ነው፤ ሙሉ በሙሉ ከተጠቀመ በኋላ፣ ከ 4 የመነቃቂያ ቁጥቦች በሚገፉ ቅጥያዎች ይፈደዳሉ። የመጻጻት ቅጥያ ከጣሪያ በኋላ ወዲያውኑ ይመልሳል፣ ዘገርገር ግንኙነቶች የተጠቃሚ-ቦታ ቅጥያ ምንም አይያዙ።

መጻጻት በፍሬ-ጥቅል ይቀየጠናል። ጥቅሉ የመጀመሪያውን ገጽ አቅም ካሸነፈ፣ ሁለተኛውን ገጽ ይከፈታል፣ የመጀመሪያውን ገጽ በሙሉ ወደ ትልቅ ቅጥያ ማጠፍ ሳይሆን፤ ጣሪያ ተግባር በ `hio_buf::IoPair` ሁለቱንም ገጽዎች በአንድ `writev` ያስተላልፋል፣ ስለዚህ የቀንበር ዝግግሮች በአብዛኛው በአንድ የሲስተም ጥቅሳት ይጠናቀቃሉ።

TLS አሰራር-ስርዓት በ rustls በ `Arc` ይያዛል——ይህ በዚህ ክሬት ውስጥ ያለው ብቸኛ የማካፈያ ወሰን ነው፤ ግንኙነት ከተገነባ በኋላ፣ እያንዳንዱ ኮር `Rc<TlsAcceptor>` እና `Rc<BufPool>` ብቻ ይያዛል።

ማሰርዝ ጥያቄ በማንኛውም ኮር ላይ ሊደርስ ይችላል፤ `CancelHub` በ pid ብቻ ድርሻን ይምረጣል፣ ምንም ምስጎት አያስገባም። ዓላማው ኮር በቋሚ-ጊዜ ማነጻጸር 16 ባይት MAC ወይም ከተፈጠረ ቁልፍን ያረጋግጣል፣ ማረጋገጫ ከተሳካ በኋላ ብቻ የዚህ ኮር `AbortSource` ክስተቱን ያሳወቃል።

ቀጥተኛ TLS `MSG_PEEK`ን በመጠቀም አንድ ባይትን ይፈልጋል ያለ መቀባያ ቅጥያ መፍጠር፤ ጊዝ-ግጎብ፣ ማረጋገጫ እና የገፊል ፍሬዎች ሁሉ ተመሳሳይ `PgStream` እና እያንዳንዱን ኮር ቅጥያ ፖል ይተገብራሉ።

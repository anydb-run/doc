# anydb_pg_net

Netgöngulag anydb: Hvert hio-vinnukjarni hlustar sjálfstætt á TCP- og Unix-svæðissocketa, lýkur ræsingarviðræðum PostgreSQL og TLS-uppfærslu, og veitir endurnýtanlegar rammasstreymi, hefna beining milli kjarna og mjúka lokun.

Einkjarna-rafhlaðningur byggt á [hio](https://atomgit.com/net3/hio); heitleiðin deilir engu ástandi milli þráða. Lokun er knúin af merkjahlustun og núllbúferri-lokunarsendingu — engin tíðbundin hringköllun þörf.

## Eiginleikar

- Hvert kjarni hlustar á sömu TCP-adressu með `bind_reused`; kjarninn dreifir tengingum á röðir hvers kjarna. Sama viðmót styður einnig staðbundna socketa á formi `/tmp/.s.PGSQL.<port>`.
- Ræsingarpakkinn tekur við hvaða undirútgáfu sem er af höfuðútgáfu 3; undirútgáfur hærri en 3.2 eru sent til þjóna til afturhliðunar, þjónninn sendir `NegotiateProtocolVersion`. Gagnagöngulagið hafnar ekki fyrirfram.
- `SSLRequest` er uppfært á staðnum í [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); tengingar deila búferðarpólnum `NetCore::shared_pool()` yfir kjarna.
- Þegar fyrsti bátið er `0x16` er um beina TLS að ræða (`sslnegotiation=direct`): fyrst er `peek` framkvæmt svo þessi báta haldist í móttökuröð kjarnans; TLS-lagið les `ClientHello` beint, án þess að þurfa að sameina forskeyti eða bíða eftir `SSLRequest`.
- Þegar `tls`-eiginleiki `hio` er virkjaður fer umferðin í kTLS: eftir að handahleypur er lokið eru umferðarlyklar afhentir kjarnanum og notandahlags-TLS-ástandið hreinsað; `-EIO` sem kjarninn tilkynnir við skráarmörk (mótstæðill `close_notify`) er samræmt sem hreint EOF.
- `NetCfg::tls_mode` býður `Disabled`, `Allow` og `Require`: án stilltra vottorða er `Allow` lækkað í `Disabled`, sem leyfir ræsingu án vottorða; fyrir opinn `StartupMessage` skilar `Require` SQLSTATE `28000`.
- TLS-vottorð eru skipt út á heitum kjörum eftir kjarna með `TlsAcceptorSlot`; SIGHUP veldur endurlestur skráa en yfirstandandi handahleypar halda áfram með gömlu vottorðin.
- `PgStream` lænur aðeins 4 KiB-blokk úr búferðarpólnum við fyrstu lest; venjulegir rammar eru ekki afritaðir. Í tómstundum heldur það engum lestra- eða skriftabúferrum; tómstundabíð er aðeins umlukið `AsyncReadable::readable()`, tímaútrunning afvirkjar ekki yfirstandandi `io.read`.
- Bæði opnar tengingar og kTLS-tengingar geta verið þurrkaðar yfir í `IdleState` með `into_idle` og parkeraðar á `hio::idle::IdleTcpSet`; `from_idle` endurheimtir eftirfarandi lestur og skilar `WouldBlock` ef enn eru báta í búferrunum. Fyrsti opni lesturinn fer í gegnum `recv_managed()`.
- `CancelHub` beinir `CancelReq` að sesskjarna með `pid % core_cnt`; `CancelRegistry` geymir aðeins 16 bíta lyklabundinn MAC, en `derive_cancel_secret` leiðir lykilinn af `pid`, tengingaraldri og samkomulagsútgáfu án ástands.
- `Shutdown` er vakt af `watch_shutdown_with` og lokunarsendingu `hio::chan`; `wait()` notar enga hringköllunarbil.
- Viðmótin sameinar hringingarlokið `connect_tcp` (Happy Eyeballs v2) og `connect_uds`; `PgReplClient` veitir útferðartengingar fyrir lögfruma afritun.

## Notkun

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Endurspeglar alla samskiptaramma eftir ræsingarpakkanum.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skrifaðu aftur strax þegar engin gögn bíða eftir lestur, til að forðast tafarfulla staðfestingu.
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

Fyrir fjölkjarna-rafhlaðning, notaðu `#[hio::main(core_cnt = 2, mode = "each")]`; hvert kjarni framkvæmir sömu bindingarlokið til að deila adressu. Fullkomið dæmi er í `examples/echo.rs`.

## API

### Hlustun

- `Listener::bind_tcp`: Binda TCP með `bind_reused`; fleiri kjarnar geta bundist sömu adressu.
- `Listener::bind_uds`: Binda Unix-svæðissocketa; `uds_path(port)` býr til sjálfgefna PostgreSQL-slóð.
- `Listener::accept`: tekur við tengingu og lýkur `SSLRequest`/TLS-samkomulagi að því er þarf, og skilar `Incoming::Conn` eða `Incoming::Cancel`.
- `Listener::serve`: Vinna sessir í röð; samtímis sessir eru sendir til `anydb_net::CoreServer`.
- `NetCfg`: Stilla rammakönnuð, TLS, `TlsMode`, hefna beining, ræsinguftíma og `TCP_NODELAY` (virkt sjálfgefið); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` samsvara `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`, öll lokuð sjálfgefið — ef bakendi styður ekki tiltekinn valkost er aðeins skráð skammtækniatriði án þess að stöðva tengingarmóttöku; `effective_tls_mode` tilkynnir raunverulega stefnu.
- Hlustandinn setur ekki `SO_RCVBUF`/`SO_SNDBUF`; móttöku- og sendibúferli eru látin sjálfstýrast af kjarnanum.

### Sessar

- `Conn::read_startup`: Lesa ræsingarpakka.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O fyrir tegundaðar rammas.
- `PgStream::buffered_in`: Fjöldi baita af beiðnum sem hafa verið búferruð en ekki enn vinnumiðar.
- `PgStream::pending_out`: Fjöldi baita af svörum sem bíða eftir skrifum út.
- `Conn::into_idle` / `Conn::from_idle`: Taka út og endurheimta tómstundatengingarástand; ef enn eru eftir gögn í sendi- eða móttökubúferrunum skilar `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Opirr, blandaður og skyldbundinn TLS; `Require` hafnar opnum ræsingum og vísar í `28000`.
- `TlsSource::pem` / `der`: upprunavið vottorðs, styður PEM-skrár eða DER sem myndað er við keyrslu.
- `TlsAcceptorSlot::new` / `with_pool`: Býr TLS-móttakara fyrir þennan kjarna og deilir buffurubás.
- `TlsAcceptorSlot::reload` / `install`: Hleður vottorðinu aftur eða skiptir því út.
- `TlsAcceptorSlot::arm_reload`: Þegar SIGHUP berst, skiptir vottorðinu sjálfkrafa út án þjónustuhættingar.

### Afborganir og lokun

- `CancelReq`: POD með föstu stærð, inniheldur pid, lengd lykils og 256 bíta lykilbuffur; `new` sannar stærð frá 4 til 256 bíta, `secret_slice` skilar gildu forskeyti.
- `CancelHub::new`: Býr til læsilausa innkassa fyrir hvern kjarna.
- `CancelHub::pid_for` / `owner_of` / `route`: Úthlutar, staðsetur og beinir heilri `CancelReq` út frá pid; `route_u32` er samhæft við eldri kalla án lykils.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Skráir sess á þessum kjarna með jafntímaathugun; upplýsingarnar geyma aðeins 16 bíta MAC; `register_u32` er samhæft við eldri kalla.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Afleiðir `CancelKey` án ástands út frá `pid`, `conn_epoch` og útgáfuprotókóli; óvirkir sessir þurfa ekki að geyma lykla.
- `is_ktls_close_notify`: Greinir `EIO` við skilamerki kTLS-skrár.
- `serve_cancel`: Útfærir afborganir á kjarnanum þar sem sessin er; misheppnuð sannun veldur ekki því að `AbortToken` virkjist.
- `Shutdown`: Afritar sameiginlegan SIGINT/SIGTERM-lás og lokunarboðsendingu; `wait` latur með atburðastýringu en `trigger` virkjar það handvirkt.

### Vígill

- `connect_tcp`: Happy Eyeballs v2, leysir fyrst heiti til að styðja tvíhættukerfi og byggir síðan tengingar á víxl.
- `connect_uds`: Tengist staðbundnum sokki.
- `dial`: Velur jafnt út frá `Endpoint`.
- `ReplCfg`, `PgReplClient`: Byrjar með `replication=database`, notar SCRAM-SHA-256-vottun og valfrjálgt TLS í notendahæð (án lykilútvinningar); `start_replication` sendir `START_REPLICATION` og les til `CopyBothResponse`, en skiptir síðan á `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` gerir öðrum endurtekningarfyrirspurnum kleift að endurnýja sömu rammagöngu.

## Helstu hönnunareiginleikar

Leiga lesibuffra úr `BufPool`: Fyrsta blokk er fast 4 KiB; ef ramminn berst eftir eina eða tvær lestraðgerðir er hann lánaður án þess að afrita hvern ramma fyrir sig. Rammar sem fara yfir 64 KiB hámark bússins fara yfir í bússur á stæðinu, stærð þeirra tvöfaldast miðað við núverandi stærð; útbreiddur flækistigur lestursins er O(n). Eftir að rammi hefur verið lesinn alveg upp eru bússur með fleiri en fjóra lestrarblokki leystar. Skrifbuffur eru skilaðar strax eftir hreinsun og óvirkar tengingar halda engum bússum í notendahæð.

Skrif eru teygð í hópa eftir rammum. Þegar hópurinn fer yfir getu fyrsta kaflans er annar kafli opnaður í stað þess að afrita allan fyrsta kaflann yfir í stærri bússu; við hreinsun er `hio_buf::IoPair` notað til að senda báða kaflana í einni `writev`, þannig að þráðbundin svörun krefst yfirleitt aðeins eins kerfiskalls.

TLS-stillingarnar eru haldnar með `Arc` í rustls — þetta er eina sameiginlega mörkin í þessum crate; eftir að tengingin hefur verið stofnuð heldur hver kjarna aðeins `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Afborganir geta borist á hvaða kjarna sem er; `CancelHub` velur innkassa eingöngu út frá pid án þess að nota neina læsingar. Markkjarninn sannar 16 bíta MAC eða afleiddan lykil með jafntíma samanburði og lætur `AbortSource` kjarnans tilkynna sessina aðeins ef sannunin tekst.

Bein TLS-notkun notar `MSG_PEEK` til að kanna einn bíta án þess að eyða honum úr móttökureðslunni; samskipti, vottun og endurtekningarrammar nota sömu `PgStream` og buffurubás fyrir hvern kjarna.

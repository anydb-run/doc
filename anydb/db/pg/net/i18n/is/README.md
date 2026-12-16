# anydb_pg_net

Netveraðlag AnyDB: hver hio-vinnukjarni hlustar sjálfstætt á TCP- og Unix-svæðissokkla, lýkur samningi um ræsingu PostgreSQL og TLS-uppfærslu og veitir endurnýjanlegar rammaðar streymar, afbókunarstýringu milli kjarna og rólega lokun.

Einkjarnikeyrsluumhverfi byggt á [hio](https://atomgit.com/net3/hio); heitar leiðir deila engu ástandi milli þráða. Lokun er stýrt af merkjaeftirliti og sendingu lokaunarpáls án milligeymslu—engin reglubundin könnun.

## Eiginleikar

- Hver kjarni hlustar á sömu TCP-adressu með `bind_reused`; kerfið dreifir tengingum á einkakjörfylki. Sama viðmót styður einnig staðbundna sokkla af gerðinni `/tmp/.s.PGSQL.<port>`.
- Ræsipakkinn samþykkir hvaða undirútgáfu sem er af aðalútgáfu 3; undirútgáfur yfir 3.2 eru sendar til þjónsins til varalags, sem sendir `NegotiateProtocolVersion`. Flutningslagið hafnar ekki tengingum snemma.
- `SSLRequest` uppfærast á staðnum í [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); tengingar deila buffrasetrinu `NetCore::shared_pool()` sem fylgir hverjum kjarna.
- Þegar fyrsta baitið er `0x16` er bein TLS (`sslnegotiation=direct`) í gildi: kíkt er fyrst svo baitin haldist í móttökuöð kerfisins; TLS-lagið les ClientHello beint án þess að fella saman forskeyti eða bíða eftir `SSLRequest`.
- Þegar `tls`-eiginleiki `hio` er virkjaður fer umferðin í gegnum kTLS: þegar handhlynningin er lokið eru umferðarlyklar afhentir kerfinu og TLS-ástand notendahliðarinnar er stillt á núll; `-EIO` sem kerfið tilkynnir við skilamerki skráa (peer `close_notify`) er staðlað sem hreint EOF.
- `NetCfg::tls_mode` býður upp á `Disabled`, `Allow` og `Require`: þegar ekkert vottorð er stillt niður lækkar `Allow` í `Disabled`, sem gerir ræsingu án vottorðs mögulega; `Require` skilar SQLSTATE `28000` fyrir ódulkóðað `StartupMessage`.
- TLS-vottorð eru skipt út á heitum kjarna með `TlsAcceptorSlot`; SIGHUP veldur endurlestri skráar en áhaldandi handhylningar halda áfram með gamla vottorðið.
- `PgStream` lánar 4 KiB-blokk úr buffrasetrinu aðeins við fyrsta lestur; venjulegir rammar eru ekki afritaðir. Engar lestur- eða skrifbuffrar eru haldnar þegar í hvíld; hvíldabíðin vefur aðeins um `AsyncReadable::readable()`, og tímamörk afkallar ekki `io.read` sem er í vinnslu.
- Bæði einfaldtexta- og kTLS-tengingar má fletta niður í `IdleState` með `into_idle` og geyma í `hio::idle::IdleTcpSet`; `from_idle` heldur áfram með lestra og skilar `WouldBlock` þegar buffraðir baitar eru eftir. Fyrsti einfaldtextalesturinn fer í gegnum `recv_managed()`.
- `CancelHub` beinir `CancelReq` að kjarnasætunni með `pid % core_cnt`; `CancelRegistry` geymir aðeins 16-baita MAC með lykli, og `derive_cancel_secret` leiðir út lykla án ástands úr `pid`, útgáfu tengils og samskiptareglu.
- `Shutdown` vaknar með `watch_shutdown_with` og útsendingu frá lokun `hio::chan`; `wait()` notar enga köllunartíma.
- Viðskiptavinurinn sameinar `connect_tcp` (Happy Eyeballs v2) og `connect_uds` í einum hringingaraðferð; `PgReplClient` veitir útgangstengingar fyrir rökfræðilega endursögn.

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
    // Skrifar aftur strax þegar engin lesun bíður, forðast þannig seinkað ACK.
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

Fyrir reitstýringar með fleiri kjarna, notaðu `#[hio::main(core_cnt = 2, mode = "each")]`; hver kjarni keyrir sömu bindingarlogík til að deila netfanginu. Sjá `examples/echo.rs` fyrir heildardæmi.

## API

### Hlustun

- `Listener::bind_tcp`: bindur TCP með `bind_reused`; fleiri kjarnar geta bundið sama netfang.
- `Listener::bind_uds`: bindur Unix-svæðisviðstengi; `uds_path(port)` gefur PostgreSQL-sjálfgefna slóðina.
- `Listener::accept`: tekur við tengingu og lýkur `SSLRequest`/TLS-samkomulagi að því er þarf, og skilar `Incoming::Conn` eða `Incoming::Cancel`.
- `Listener::serve`: sér um hvert set beint; samþróað set eru jafnt send til `anydb_net::CoreServer`.
- `NetCfg`: stillar rammaraufar, TLS, `TlsMode`, beiningu afbókana, tímatakmark fyrir ræsingu og `TCP_NODELAY` (virkt sjálfgefið); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` samsvara `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT` í sömu röð, en öll eru óvirk sjálfgefið—ef bakendurinn styður ekki valkost er skráð athugasemd í skammtæknilegri skrá án þess að trufla viðtökur; `effective_tls_mode` tilkynnir raunverulega stefnu um framfylgni.
- Lyssendur stilla ekki `SO_RCVBUF`/`SO_SNDBUF`; móttökubufar og sendibufar eru yfirgefnir sjálfvirkri stillingu kjarnans.

### Sessar

- `Conn::read_startup`: Les upphafspakka
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: týpuð ramma-IO.
- `PgStream::buffered_in`: fjöldi beiðnargagnabyrja sem er búffuð en ekki enn notuð.
- `PgStream::pending_out`: fjöldi svargagnabyrja sem bíða eftir flush.
- `Conn::into_idle` / `Conn::from_idle`: turrleggja og endurheimta óvirkar tengingar; `PgStream::into_idle` skilar `Error::IdleWouldBlock` þegar sendi- eða móttökubufur eru enn til staðar.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ólolt, blandað og skyldubundið TLS; `Require` hafir ólola upphaf og samsvarar `28000`.
- `TlsSource::pem` / `der`: upprunavið vottorðs, styður PEM-skrár eða DER sem myndað er við keyrslu.
- `TlsAcceptorSlot::new` / `with_pool`: búa til viðtakara fyrir þennan kjarna, með deildum bufapóli.
- `TlsAcceptorSlot::reload` / `install`: endurhlaða eða skipta út vottorðinu.
- `TlsAcceptorSlot::arm_reload`: sjálfvirk heit-skipti við SIGHUP.

### Afherman og loka

- `CancelReq`: faststærð POD sem ber pid, lyklalengd og 256-byta lykilabufur; `new` staðfestir 4 til 256 byta, `secret_slice` skilar gildum undirflokki.
- `CancelHub::new`: búa til spjaldlausa innkössu fyrir hvern kjarna.
- `CancelHub::pid_for` / `owner_of` / `route`: deila, finna og leiða fullkomið `CancelReq` eftir pid; `route_u32` er samhæft eldri lyklausum köllum.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: skrá gest á þessum kjarna með fastan tíma staðfestingu; færslur geyma aðeins 16-byta MAC; `register_u32` er samhæft eldri köllum.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: leiða af staðlausum `CancelKey` úr `pid`, `conn_epoch` og útgáfu samskipta; óvirkir gestar þurfa ekki að geyma lykla.
- `is_ktls_close_notify`: greina `EIO` á mörkum kTLS-skjala.
- `serve_cancel`: þega afhermanakeiri á kjarnanum þar sem gesturinn er; staðfestingarskekkjur valda ekki `AbortToken`.
- `Shutdown`: klóna sameigðan SIGINT/SIGTERM klofnings og lokaútgöngu; `wait` stöðvar atburðadrifið, `trigger` virkjar ástæðulega.

### Vígill

- `connect_tcp`: Happy Eyeballs v2, leysir hleðslu nafns fyrir tvístakastöðu fyrst, innflýtur síðan tengingar.
- `connect_uds`: tengjast staðbundnum hólki.
- `dial`: kjósa jafnt út frá `Endpoint`.
- `ReplCfg`, `PgReplClient`: byrja á `replication=database`, SCRAM-SHA-256-auðkenningu og valfrjálsu TLS í notendahópi (án lykilútdráttar); `start_replication` sendir `START_REPLICATION` og lesir allt að `CopyBothResponse`, en skiptir síðan á `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` gerir öðrum endurritunarfyrirmælum kleift að endurnýta sömu rammagönguleið.

## Helstu hönnunareiginleikar

Lesaofanir eru leigðar úr `BufPool`: fyrsti blokkinn er fastur á 4 KiB og þegar rammi berst innan eða tveggja lestra er hann lánaður beint án afritunar fyrir hvern ramma. Rammar sem fara yfir 64 KiB-mörk safnsins fara yfir á hlaðbúnaðarofan, þar sem geta tvöfaldast miðað við núverandi stærð og lestur tekur afritunartíma O(n) í meðaltali; eftir fulla notkun eru ofanir stærri en 4 lestrasblokkir leystir. Skrifofanir eru skilaðar um leið og þær eru tæmdar, og óvirkar tengingar halda engum ofanum í notendahópi.

Skrif eru sett í hóp eftir ramma. Þegar hópur fer yfir getu fyrsta kaflans er opnaður annar kafli í stað þess að afrita allan fyrsta kaflann yfir í stærra hölf; tæmingin sendir báða kaflana í einn `writev` með `hio_buf::IoPair`, þannig að píplínusvör yfirleitt leiða til einnar kerfisfyrspurnar.

TLS-stillingar eru haldnar af rustls á bak við `Arc` — eina sameiginlega mörkin í þessum pakka; eftir að tenging hefur verið stofnuð heldur hver kjarni aðeins `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Afboðunarbeiðnir geta borist á hvaða kjarna sem er; `CancelHub` velur móttökuhölf eingöngu eftir pid og innleiðir engar læsingar. Markkjarninn staðfestir 16-bahta MAC eða leiddan lykil með föstum-tíma-samanburði og aðeins eftir staðfestingu tilkennir `AbortSource` kjarnans sessinum.

Beint TLS notar `MSG_PEEK` til að kanna einn bahta án þess að eyða móttökuröðinni; samskipti, auðkenning og endurritunarrammar nota allir sama `PgStream` og kjarnaþjónuðrar ofansafn.

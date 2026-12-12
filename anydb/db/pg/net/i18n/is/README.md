# anydb_pg_net

Netaðgangslagur anydb: Hvert hio-vinnukjarni hlustar sjálfstætt á TCP- og Unix-svæðisnetfætur, lýkur PostgreSQL-ræsnarviðræðum og TLS-uppfærslu og býður endurnýjanlegar rammastreymar, kjarnaskipta afbókunarleiðsögu og faglega lokun.

Einkjarnarekstur byggður á [hio](https://atomgit.com/net3/hio); heita leiðin deilir engu ástandi milli þráða. Lokun er knúin af merkjavöktun og sendiboðun um núllbúferrilslökun, án tímasettrar spjallsýnis.

## Eiginleikar

- Hvert kjarni notar `bind_reused` til að hlusta á sömu TCP-adressu og kjarninn beinir tengingum á röðir hvers kjarna; sama viðmót styður einnig staðbundna netfætur á forminu `/tmp/.s.PGSQL.<port>`.
- Ræsnarpakkinn samþykkir hvaða undirútgáfu sem er af aðalútgáfu 3; undirútgáfur hærri en 3.2 eru sendar til þjónarins til afturhvarfs og `NegotiateProtocolVersion` er sent, en flutningslagið hafnar þeim ekki fyrir fram.
- `SSLRequest` er uppfærð á staðnum í [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) og tengingin deilir búferrilssafni `NetCore::shared_pool()` á kjarnanum.
- Þegar fyrsti bíturinn er `0x16` er meðhöndlað sem bein TLS (`sslnegotiation=direct`): fyrst er gert peek-kall til að kanna, bítarnir verða eftir í móttökuröð kjarnans og TLS-lagið les ClientHello beint án þess að þurfa að sameina forskeyti eða bíða eftir `SSLRequest`.
- Eftir að `tls`-eiginleiki `hio` er virkjaður er kTLS notað: þegar samþykkið er lokið er flutningslykillinn afhentur kjarnanum og TLS-ástand notendahammsins er hreinsað; `-EIO` sem kjarninn tilkynnir við skráarmörk vegna `close_notify` frá mótaðilanum er samræmt sem venjulegt EOF.
- `NetCfg::tls_mode` býður `Disabled`, `Allow` og `Require`: án stilltra vottorða verður `Allow` að `Disabled`, sem gerir kleift að ræsa án vottorða; `Require` skilar SQLSTATE `28000` fyrir ódulkóðuð `StartupMessage`.
- TLS-vottorð eru skipt út á heitu með `TlsAcceptorSlot` á einum kjarna; SIGHUP kallar fram endurlestri skráa en áhaldandi samþykki halda áfram að nota gamla vottorðið.
- `PgStream` leigir aðeins 4 KiB-blokk úr búferrilssafninu við fyrstu lestur og venjulegar rammar eru ekki afritaðar; þegar streymið er í dvöl heldur það hvorki á lestras né skrifbúferrum, dvölbíð nær aðeins yfir `AsyncReadable::readable()` og tímatak felur ekki niður áhaldandi `io.read`.
- Ódulkóðuð tenging og kTLS-tenging má þurrka með `into_idle` yfir í `IdleState` og parka í `hio::idle::IdleTcpSet`; `from_idle` endurtekur eftirfylgjandi lestur og skilar `WouldBlock` ef enn eru til staðar búferrilsbítar. Fyrsti lestur ódulkóðaðrar tengingar notar `recv_managed()`.
- `CancelHub` beinir `CancelReq` að kjarna sem viðmótið tilheyrir með `pid % core_cnt`; `CancelRegistry` geymir aðeins 16 bíta keyed MAC og `derive_cancel_secret` getur leitt af lykli án ástands út frá `pid`, kynslóð tengingar og útgáfu samskiptareglu.
- `Shutdown` er vakt af `watch_shutdown_with` og lokunarsendingu `hio::chan`; `wait()` notar engan spjallsýnistíma.
- Viðskiptavinir nota samræmda `connect_tcp` (Happy Eyeballs v2) og `connect_uds` til að kalla; `PgReplClient` býður útstreymistengingu fyrir rökfræðilega endurritun.

## Notkun

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Endurspeglar hvern samskiptaramma eftir ræsnarpakkanum.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skrifa aftur samstundis ef engin lesturbeiðni er í bið til að forðast seinkað ACK.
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

Í fjölkjarnarekstri er `#[hio::main(core_cnt = 2, mode = "each")]` notað; hvert kjarni getur keyrt sömu bindingarlogíkuna og deilt sömu adressu. Fullkomið dæmi er í `examples/echo.rs`.

## Viðmót

### Hlustun

- `Listener::bind_tcp`: Bindur TCP með `bind_reused`; fleiri kjarnar geta bundið sömu adressu.
- `Listener::bind_uds`: Bindur Unix-svæðisnetfæti; `uds_path(port)` gefur sjálfgefna PostgreSQL-slóðina.
- `Listener::accept`: Tekur við tengingu og lýkur `SSLRequest`/TLS-samþykki að þörfum; skilar `Incoming::Conn` eða `Incoming::Cancel`.
- `Listener::serve`: Meðhöndlar hvert viðmót innbyggt; samþætt viðmót eru öll send til `anydb_net::CoreServer` til skipulagningar.
- `NetCfg`: Stillir rammaraðir, TLS, `TlsMode`, afbókunarleiðsögu, ræsnatímaþröskuld og `TCP_NODELAY` (virkt sjálfgefið); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` samsvara `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT` í sömu röð, eru slökkt sjálfgefið og valkostirnir eru aðeins skráðir í skammtæknilýsingar án þess að stöðva móttökur ef undirstöðukerfið styður þá ekki; `effective_tls_mode` gefur raunverulega stefnu sem framkvæmd er.
- Hlustunin setur hvorki `SO_RCVBUF` né `SO_SNDBUF` heldur lætur kjarnann stilla móttöku- og sendibúferril sjálfkrafa.

### Viðmót

- `Conn::read_startup`: Les ræsnarpakkan.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Tegundarbundin lestur og skrif rammas.
- `PgStream::buffered_in`: Fjöldi baíta í beiðni sem hafa verið búferrilaðar en ekki neytt.
- `PgStream::pending_out`: Fjöldi svarsbaíta sem bíða eftir flush.
- `Conn::into_idle` / `Conn::from_idle`: Þurrkun og endurtekning dvölartenginga; `PgStream::into_idle` skilar `Error::IdleWouldBlock` ef enn eru til staðar sendi- eða móttökubúferrilar.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Ódulkóðað, blandað og nauðsynlegt TLS; `Require` hafnar ódulkóðuðum ræsnunum og samsvarar `28000`.
- `TlsSource::pem` / `der`: Vottorðsupprunur, styður PEM-skjöl eða DER sem búið er til í keyrslu.
- `TlsAcceptorSlot::new` / `with_pool`: Stofnar acceptor fyrir þetta kjarna og deilir buffurhópi.
- `TlsAcceptorSlot::reload` / `install`: Les vottorð aftur eða skiptir því út.
- `TlsAcceptorSlot::arm_reload`: SIGHUP veldur sjálfvirkri heitari skiptingu.

### Afborganir og lokun

- `CancelReq`: POD með fasta stærð, ber með sér pid, lengd lykils og 256 bíta lykilbuffur; `new` sannar að stærðin sé frá 4 til 256 bíta, `secret_slice` tekur gilda forskeytið.
- `CancelHub::new`: Býr til læsilausa innkassa fyrir hvern kjarna.
- `CancelHub::pid_for` / `owner_of` / `route`: Úthlutar, staðsetur og beinir heilli `CancelReq` út frá pid; `route_u32` er samhæft við gamla kallið án lykils.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Skráning sessar á þessum kjarna og fasttíma sannun; færslan geymir aðeins 16 bíta MAC; `register_u32` er samhæft við gamall kalli.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Afleidd `CancelKey` án ástands út frá `pid`, `conn_epoch` og protókölútgáfu; lausar sessar þurfa ekki að geyma lykil.
- `is_ktls_close_notify`: Greinir `EIO` við mörk kTLS-skrár.
- `serve_cancel`: Vinnur afborganir á kjarna þar sem sessin er; misheppnuð sannun veldur ekki `AbortToken`.
- `Shutdown`: Afritar sameiginlegar SIGINT/SIGTERM-lásar og lokunarútsendingar; `wait` bíður atburðadrifið, `trigger` virkjar handvirkt.

### Viðskiptavinur

- `connect_tcp`: Happy Eyeballs v2; nafn er fyrst leyst upp með tveggja stafla DNS og síðan keppt víxlum saman.
- `connect_uds`: Hringir í staðbundinn sokk.
- `dial`: Velur samkvæmt `Endpoint`.
- `ReplCfg`, `PgReplClient`: Ræstur með `replication=database`, staðfestir með SCRAM-SHA-256; valfrjálst TLS í notendaham (án lykilútdrátturs); `start_replication` sendir `START_REPLICATION` og les til `CopyBothResponse`, síðan eru `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate` send og móttekin; `stream_mut` gerir öðrum afritunarfyrirspurnum kleift að endurnýta sömu rammagöngu.

## Helstu hönnunarpunktir

Lestrarbuffur eru leigðar úr `BufPool`: fyrsta blokk er fastur 4 KiB og ef rammi berst á einni eða tveimur lestrum er hann lánaður beint, án eintöku fyrir hvern ramma. Rammar sem fara yfir 64 KiB hámark buffurhópsins fara yfir í bússubuffur; stærðin tvöföldast miðað við núverandi stærð og lesturinn er O(n) að meðaltali. Eftir að buffan hefur verið alveg notuð eru buffur sem innihalda fleiri en 4 lestrarblokkir losaðar; skrifbuffur eru skilaðar aftur strax eftir flush og lausar tengingar taka ekki upp buffur í notendaham.

Skrif eru safnað saman í hópa eftir ramma. Ef hópurinn fer yfir stærð fyrsta kaflans er annar kafli opnaður og fyrsti kaflinn er ekki lengur afritaður í heild yfir í stærri buffu; flush sendir kaflana tvo með `hio_buf::IoPair` í einni `writev`, og streymsvögnun leiðir yfirleitt aðeins til eins kerfiskalls.

TLS-stillingar eru haldnar með `Arc` í rustls, sem er eini sameiginlegi mörkumarkaðurinn í þessum crate; eftir að tengingin hefur verið stofnuð heldur hver kjarni aðeins `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Afborganir geta lent á hvaða kjarna sem er; `CancelHub` velur aðeins innkassa út frá pid og innleiðir engan læs. Markkjarninn sannar 16 bíta MAC eða afleiddan lykil með fasttíma samanburði; aðeins eftir góðkenningu tilkynnir `AbortSource` á þessum kjarna sessinni.

Beint TLS notar `MSG_PEEK` til að kanna aðeins einn bíta án þess að eyða inntökureiðri; samskipti, staðfesting og afritunarrammar nota allir sömu `PgStream` og buffurhópa eftir kjarna.

# anydb_pg_net

anydb se netwerktoegangslaag: elke hio-werkkern luister onafhanklik na TCP- en Unix-domeinsokkels, voltooi die PostgreSQL-opstartsonderhandeling en TLS-opgradering, en bied herbruikbare geframeerde strome, kernoorskrydende kansellasieroetes en 'n behoorlike afsluitingsvermoë.

'n Enkelkern-tydlopende omgewing gebaseer op [hio](https://atomgit.com/net3/hio); die warm pad deel geen toestand tussen draad nie. Afsluiting word aangedryf deur seinmonitering en 'n nulbuffer-uitsending — geen periodieke poling is nodig nie.

## Kenmerke

- Elke kern luister na dieselfde TCP-adres deur `bind_reused` te gebruik; die kern versprei verbindings na elke kern se toue. Dieselfde koppelvlak ondersteun ook plaaslike sokkels in die vorm van `/tmp/.s.PGSQL.<port>`.
- Die opstartpakket aanvaar enige subweergawe van hoofweergawe 3; subweergawes hoër as 3.2 word aan die bediener se terugvalverwerking oorgelaat, wat `NegotiateProtocolVersion` sal stuur. Die oordraglaag weier dit nie vooraf nie.
- `SSLRequest` word ter plekke opgegradeer na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); verbindings deel die `NetCore::shared_pool()`-bufferpoel tussen alle kernes.
- Wanneer die eerste byte `0x16` is, is dit direkte TLS (`sslnegotiation=direct`): 'n voorafkyk (peek) word eers uitgevoer sodat hierdie bytes in die kern se ontvangstou behoue bly; die TLS-laag lees ClientHello direk, sonder om 'n voorvoegsel saam te voeg of op `SSLRequest` te wag.
- Wanneer `hio` se `tls`-kenmerk aangeskakel word, loop die verkeer deur kTLS: sodra die handskaking voltooi is, word die verkeersleutel aan die kern oorgedra en word die gebruikersruimte-TLS-toestand gewis; die `-EIO` wat die kern by rekordgrense (die teenoorgestelde kant se `close_notify`) rapporteer, word genormaliseer na 'n skoon EOF.
- `NetCfg::tls_mode` bied `Disabled`, `Allow` en `Require`: wanneer geen sertifikaat gekonfigureer is nie, word `Allow` afgegradeer na `Disabled` om opstart sonder sertifikaat moontlik te maak; vir 'n onversifreerde `StartupMessage` gee `Require` SQLSTATE `28000` terug.
- TLS-sertifikate word per kern via `TlsAcceptorSlot` warm-vervang; SIGHUP laat die lêer herlees, terwyl handskoe wat in vordering is, die ou sertifikaat bly gebruik.
- `PgStream` leen slegs by die eerste leesaamte 'n 4 KiB-blok van die bufferpoel; gewone raamwerke word nie gekopieer nie. Wanneer onaktief, word geen lees- of skryfbuffers gehou nie; die onaktiewe wag omsluit slegs `AsyncReadable::readable()`, en 'n time-out kanselleer nie 'n aanhoudende `io.read` nie.
- Ongesifreerde en kTLS-verbindings kan beide via `into_idle` na `IdleState` gedreineer word en geparkeer word in `hio::idle::IdleTcpSet`; `from_idle` herstel verdere lees en gee `WouldBlock` terug as daar nog blaaie in die buffer is. Die eerste ongesifreerde leesaamte gaan deur `recv_managed()`.
- `CancelHub` roete `CancelReq` na die sessiekern deur `pid % core_cnt`; `CancelRegistry` stoor slegs 'n 16-bylt sleutel-MAC, terwyl `derive_cancel_secret` 'n sleutel staatloos aflei uit `pid`, verbindingsgenerasie en protokolweergawe.
- `Shutdown` word geweak deur `watch_shutdown_with` en die sluitbreng van `hio::chan`; `wait()` gebruik geen opvrag-intervalle nie.
- Die kliënt verenig die skakellogika van `connect_tcp` (Happy Eyeballs v2) en `connect_uds`; `PgReplClient` verskaf uitgaande logiese-kopiese-verbindings.

## Gebruik

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo elke protokolraam na die opstartpakket.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skryf onmiddellik terug as daar geen wag-leesdata is nie, om vertraagde bevestiging te voorkom.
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

Vir die veelkern-ruimtetyd, gebruik `#[hio::main(core_cnt = 2, mode = "each")]`; elke kern voer dieselfde bindlogika uit om die adres te deel. Volledige voorbeeld: sien `examples/echo.rs`.

## API

### Luister

- `Listener::bind_tcp`: bind TCP via `bind_reused`; verskeie kerne kan dieselfde adres bind.
- `Listener::bind_uds`: bind 'n Unix-domein-sokkies; `uds_path(port)` genereer die PostgreSQL-verstelde pad.
- `Listener::accept`: aanvaar 'n verbinding en voltooi `SSLRequest`/TLS-onderhandeling soos nodig, en gee `Incoming::Conn` of `Incoming::Cancel` terug.
- `Listener::serve`: verwerk sessies in reeks; konkurrerende sessies word uniform aangewys na `anydb_net::CoreServer`.
- `NetCfg`: konfigureer raamkanaal, TLS, `TlsMode`, kanselleringroete, opstart-time-out en `TCP_NODELAY` (standaak geaktiveer); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` stem onderskeidelik ooreen met `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`, almal standaard uitgeskakel — indien die agterstelsel 'n opsie nie ondersteun nie, word slegs 'n onttwerklawe-joernaal ingeteken sonder om die verbindingsaanvaarding te onderbreek; `effective_tls_mode` verslag die werklik effektiewe beleid.
- Die luisteraar stel nie `SO_RCVBUF`/`SO_SNDBUF` in nie; ontvang- en stuurbufers word aan die kern se outomatiese optimalisering oorgelaat.

### Sessies

- `Conn::read_startup`: lees die opstartdata-pakket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: getipeerde-rame I/O.
- `PgStream::buffered_in`: aantal aangevraag blaaie wat gebuffer is maar nog nie verwerk is nie.
- `PgStream::pending_out`: aantal reaksieblaaie wat wag om uitgespoel te word.
- `Conn::into_idle` / `Conn::from_idle`: extraheer en herstel die onaktiewe verbindingsstatus; as die stuur- of ontvangsbuffers nog oorblywende data het, gee `PgStream::into_idle` `Error::IdleWouldBlock` terug.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ongesifreer, gemeng en verpligte TLS; `Require` weier ongesifreerde opstart en word oorgeskakel na `28000`.
- `TlsSource::pem` / `der`: sertifikaatbron, wat PEM-lêers of DER wat tydens uitvoering gegenereer is, ondersteun.
- `TlsAcceptorSlot::new` / `with_pool`: Skep 'n TLS-akseptor vir hierdie kern en deel die buffervoorraad.
- `TlsAcceptorSlot::reload` / `install`: Laai sertifikate herop of vervang hulle.
- `TlsAcceptorSlot::arm_reload`: Vervang outomaties terwyl werkend word wanneer SIGHUP ontvang word.

### Kansellasie en sluiting

- `CancelReq`: 'n POD met vaste grootte wat pid, sleutellengte en 'n 256-byte sleutelbuffer bevat; `new` valideer 4 tot 256 byte, en `secret_slice` gee die geldige voorvoegsel terug.
- `CancelHub::new`: Skep 'n slotvrye inkassie vir elke kern.
- `CancelHub::pid_for` / `owner_of` / `route`: Ken 'n volledige `CancelReq` toe, lokaliseer dit en roeteer dit volgens pid; `route_u32` is versoenbaar met ou nul-sleutel aanroepe.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registreer die sessie op hierdie kern met konstantentydse validasie; inskrywings stoor slegs 'n 16-byte MAC; `register_u32` is versoenbaar met ou aanroepe.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Afgelei 'n `CancelKey` sonder toestand uit `pid`, `conn_epoch` en die protokolweergawe; onaktiewe sessies hoef nie sleutels te stoor nie.
- `is_ktls_close_notify`: Bespeur `EIO` by kTLS-rekordgrense.
- `serve_cancel`: Verwerk kansellasieverzoeken op die kern waarop die sessie huisves; mislukte validasie aktiveer nie `AbortToken` nie.
- `Shutdown`: Kloon die gedeelde SIGINT/SIGTERM-sperre en die sluitingsuitbreiding; `wait` blokkeer gebeurtenisgedrewe, terwyl `trigger` dit handmatig aktiveer.

### Kliënt

- `connect_tcp`: Happy Eyeballs v2: los eers die hostnaam op om dubbelstapel te ondersteun, en stig dan verbindings afwisselend op.
- `connect_uds`: Koppel aan 'n plaaslike sokkel.
- `dial`: Kies eweredig op grond van `Endpoint`.
- `ReplCfg`、`PgReplClient`: Begin met `replication=database` en gebruik SCRAM-SHA-256-outeisering; gebruikersruimte-TLS is opsioneel (sonder sleutelonttrekking); `start_replication` stuur `START_REPLICATION` en verbruik tot `CopyBothResponse`, waarna `XLogData`, `PrimaryKeepalive` en `StandbyStatusUpdate` uitgeruil word; `stream_mut` laat ander replikasie-opdragte dieselfde raamkanaal hergebruik.

## Ontwerphoogtepunte

Leesbuffers word by `BufPool` gehuur: die eerste blok is vas 4 KiB; indien die raam binne een of twee leesaksies aankom, word dit direk geleen sonder om raam vir raam te kopieer. Ramae wat die poel se 64 KiB-limiet oorskry, val terug na staphoeperingsbuffers waarvan die kapasiteit met elke vermeerdering verdubbel; die afgeleide kompleksiteit van lees is O(n). Nadat 'n buffer volledig verbruik is, word dié met meer as vier leesblokke vrygestel. Skryfbuffers word onmiddellik ná verversing teruggegee; onaktiewe verbindings hou geen gebruikersruimtebuffers nie.

Skryfaksies word per raam in groepe verwerk. Wanneer 'n groep die eerste segment se kapasiteit oorskry, word 'n tweede segment geopen eerder as om die hele eerste segment na 'n groter buffer te kopieer. Die verversingsoperasie gee albei segmente saam aan 'n enkele `writev` deur middel van `hio_buf::IoPair`, sodat gepipelde antwoorde gewoonlik net een stelseloproep vereis.

Die TLS-konfigurasie word deur rustls as 'n `Arc` aangehou—dit is die enigste gedeelde grens in hierdie crate; nadat 'n verbinding gevestig is, behou elke kern slegs `Rc<TlsAcceptor>` en `Rc<BufPool>`.

Kansellasieverzoeken kan op enige kern terechtkom; `CancelHub` kies inkassies slegs op grond van pid, sonder enige slotte. Die teikenkern valideer die 16-byte MAC of afgeleide sleutel met konstantetydse vergelyking, en slegs nadat die validasie slaag, laat die kern se `AbortSource` die sessie daarvan weet.

Direkte TLS gebruik `MSG_PEEK` om 'n enkele byte te ondersoek sonder om die ontvangskoele te verbruik; handskakeling, outeisering en replikasierame hergebruik almal dieselfde `PgStream` en die buffervoorraad per kern.

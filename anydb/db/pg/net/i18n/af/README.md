# anydb_pg_net

anydb se netwerktoegangslaag: elke hio-werkkern luister onafhanklik op TCP- en Unix-domeinsokkels, voltooi die PostgreSQL-opstartonderhandeling en TLS-opgradering, en verskaf herbruikbare ingekaderde strome, kernoorheuwende kansellasie-roetes en 'n gladde afsluiting.

'n Enkelkern-tydlopende omgewing gebaseer op [hio](https://atomgit.com/net3/hio); warmpaaie deel geen toestand oor draade nie. Afsluiting word deur seinwaakhouers en 'n nulbuffer-afsluituitsending aangedryf—geen periodieke opsporing nie.

## Kenmerke

- Elke kern luister op dieselfde TCP-adres via `bind_reused`; die kernel verdeel verbindings na kernspesifieke toue. Dieselfde koppelvlak ondersteun ook plaaslike sokkels in die vorm `/tmp/.s.PGSQL.<port>`.
- Die opstartpakket aanvaar enige kleinweergawe van hoofweergawe 3; kleinweergawes bo 3.2 word aan die bediener oorgedra vir terugsakking, wat `NegotiateProtocolVersion` stuur. Die vervoerlaag verwerp nie vroeg nie.
- `SSLRequest` word ter plekke opgegradeer na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); verbindings deel die kernspesifieke `NetCore::shared_pool()`-bufferpoel.
- Wanneer die eerste byte `0x16` is, is direkte TLS (`sslnegotiation=direct`) van krag: kyk eers vooruit sodat die blae in die kernel se ontvangstou bly; die TLS-laas lees ClientHello direk sonder voorvoegselkoppeling of sonder om vir `SSLRequest` te wag.
- Met `hio` se `tls`-kenmerk ingeskakel, vloei verkeer deur kTLS: sodra die handskud voltooi is, word verkeerssleutels aan die kernel oorgedra en word die TLS-toestand in gebruikersruimte op nul gesit; `-EIO` wat deur die kernel by rekordgrense aangemeld word (peers `close_notify`) word genormaliseer na 'n skoon EOF.
- `NetCfg::tls_mode` bied `Disabled`, `Allow` en `Require`: wanneer geen sertifikaat gekonfigureer is nie, val `Allow` terug na `Disabled`, wat opstart sonder sertifikaat moontlik maak; `Require` gee SQLSTATE `28000` terug vir 'n klarteks-`StartupMessage`.
- TLS-sertifikate word kernspesifiek deur `TlsAcceptorSlot` warmgeruil; SIGHUP aktiveer 'n lêerherlees terwyl lopende handskud met die ou sertifikaat voortgaan.
- `PgStream` leen slegs by die eerste lees 'n 4 KiB-blok uit die bufferpoel; normale rame word nie gekopieer nie. Geen lees-/skryfbuffer word in stand-by gehou nie; die stand-by-wag omhul slegs `AsyncReadable::readable()`, en 'n tydperk ontken nie 'n lopende `io.read` nie.
- Sowel klarteks- as kTLS-verbindings kan deur `into_idle` na `IdleState` gedehidreer en in `hio::idle::IdleTcpSet` geparkeer word; `from_idle` hervat daaropvolgende leesaksies en gee `WouldBlock` terug wanneer gebufferde blae oorbly. Die eerste klartekslees gaan deur `recv_managed()`.
- `CancelHub` stuur `CancelReq` na die sessie se kern via `pid % core_cnt`; `CancelRegistry` stoor slegs 'n 16-bait-sleutels-MAC, en `derive_cancel_secret` lei stateless sleutels af uit `pid`, verbindingsgenerasie en protokolweergawe.
- `Shutdown` word gewek deur `watch_shutdown_with` en die `hio::chan`-sluit-uitsending; `wait()` gebruik geen peilingsinterval nie.
- Die klient verenig `connect_tcp` (Happy Eyeballs v2) en `connect_uds`-skakeling; `PgReplClient` verskaf uitgaande logiese replikasieverbindings.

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
    // Skryf dadelik terug wanneer geen leesbewerkinge wag nie, en voorkom vertraagde ACK.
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

Vir multi-kern-tydruimtes, gebruik `#[hio::main(core_cnt = 2, mode = "each")]`; elke kern voer dieselfde bindingslogika uit om die adres te deel. Sien `examples/echo.rs` vir 'n volledige voorbeeld.

## API

### Luister

- `Listener::bind_tcp`: bind TCP via `bind_reused`; verskeie kernes kan dieselfde adres bind.
- `Listener::bind_uds`: bind 'n Unix-domeinsokkel; `uds_path(port)` lewer die PostgreSQL-standaardpad.
- `Listener::accept`: aanvaar 'n verbinding en voltooi `SSLRequest`/TLS-onderhandeling soos nodig, en gee `Incoming::Conn` of `Incoming::Cancel` terug.
- `Listener::serve`: hanteer elke sessie inline; gelyktydige sessies word eenvormig na `anydb_net::CoreServer` gestuur.
- `NetCfg`: konfigureer raamkanaale, TLS, `TlsMode`, kansellasierigting, opstarttydperk en `TCP_NODELAY` (standaard aangeskakel); `tcp_defer_accept`, `keep_alive` en `tcp_user_timeout` stem onderskeidelik ooreen met `TCP_DEFER_ACCEPT`, `TCP_KEEP*` en `TCP_USER_TIMEOUT`, almal standaard af—indien die agterkant 'n opsie nie ondersteun nie, word 'n ontledingslog aangeteken sonder om aanvaarings te onderbreek; `effective_tls_mode` rapporteer die werklike handhawingsbeleid.
- Luisteraars stel nie `SO_RCVBUF`/`SO_SNDBUF` nie; ontvang- en stuurbuffers word aan die kernel se outomatiese afstemming oor.

### Sessies

- `Conn::read_startup`: lees die opstartpakket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: getipeerde raam-I/O.
- `PgStream::buffered_in`: aantal versoekbytes wat gebuffer is maar nog nie verbruik nie.
- `PgStream::pending_out`: aantal responsbytes wat op verversing wag.
- `Conn::into_idle` / `Conn::from_idle`: dehidrateer en herstel inaktiewe verbindings; `PgStream::into_idle` gee `Error::IdleWouldBlock` terug wanneer stuur- of ontvangbuffers steeds teenwoordig is.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klarteks, gemengde en afgedwonge TLS; `Require` verwerp klarteks-opstart en word na `28000` gemapping.
- `TlsSource::pem` / `der`: sertifikaatbron, wat PEM-lêers of DER wat tydens uitvoering gegenereer is, ondersteun.
- `TlsAcceptorSlot::new` / `with_pool`: skep 'n aanvaarder vir hierdie kern en deel 'n bufferpoel.
- `TlsAcceptorSlot::reload` / `install`: laai die sertifikaat herlaai of vervang dit.
- `TlsAcceptorSlot::arm_reload`: outomatiese warmvervanging by SIGHUP.

### Kansellasie en afsluiting

- `CancelReq`: 'n POD met vaste grootte wat 'n pid, sleutellengte en 'n 256-byte-sleutelbuffer dra; `new` valideer 4 tot 256 bytes, en `secret_slice` gee die geldige voorvoegsel terug.
- `CancelHub::new`: skep 'n slotvrye inkassie vir elke kern.
- `CancelHub::pid_for` / `owner_of` / `route`: ken 'n volledige `CancelReq` toe, lokaliseer dit en stuur dit volgens pid; `route_u32` is versoenbaar met ouer nul-sleuteloproepe.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registreer 'n sessie op hierdie kern met konstante-tydvalidasie; inskrywings stoor slegs 'n 16-byte-MAC; `register_u32` is versoenbaar met ouer oproepe.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: lei staatloos 'n `CancelKey` af uit `pid`, `conn_epoch` en protokolweergawe; inaktiewe sessies hoef nie sleutels te stoor nie.
- `is_ktls_close_notify`: bespeur `EIO` by kTLS-rekordgrense.
- `serve_cancel`: verwerk kansellasieverzoeke op die kern waar die sessie tuis is; validasiefoute aktiveer nie `AbortToken` nie.
- `Shutdown`: kloon die gedeelde SIGINT/SIGTERM-klinker en afsluitingsuitsending; `wait` blokkeer gebeurtenisgedrewe, en `trigger` aktiveer dit handmatig.

### Kliënt

- `connect_tcp`: Happy Eyeballs v2, los eers die gasnaam vir dubbelstapel op en wissel dan verbindings af.
- `connect_uds`: maak verbinding met 'n plaaslike sokkel.
- `dial`: kies eenvormig op grond van `Endpoint`.
- `ReplCfg`, `PgReplClient`: begin met `replication=database`, SCRAM-SHA-256-autentifikasie, opsionele TLS in gebruikersruimte (sonder sleutelonttrekking); `start_replication` stuur `START_REPLICATION` en verbruik tot by `CopyBothResponse`, waarna `XLogData`, `PrimaryKeepalive` en `StandbyStatusUpdate` uitgeruil word; `stream_mut` laat toe dat ander replikasie-opdragte dieselfde raamkanaal hergebruik.

## Ontwerphoogtepunte

Leesbuffers word gehuur van `BufPool`: die eerste blok is vas op 4 KiB, en wanneer ’n raam binne een of twee leesbeurte aankom, word dit direk geleen sonder om per raam te kopieer. Ramers wat die 64 KiB-poolgrens oorskry, val terug op ’n heapbuffer, met die kapasiteit wat op grond van die huidige grootte verdubbel en leesbeurte wat geamortiseerde O(n) neem; ná volledige verbruik word buffers wat groter as vier leesblokke is, vrystel. Skryfbuffers word onmiddellik ná verversing teruggegee, en ongeaktiewe verbindings hou geen gebruikersruimtebuffers nie.

Skrywings word per raam gebundel. Wanneer ’n bundel die kapasiteit van die eerste segment oorskry, word ’n tweede segment oopgemaak in plaas daarvan om die hele eerste segment na ’n groter buffer te kopieer; verversing gee albei segmente aan ’n enkele `writev` via `hio_buf::IoPair`, sodat gepipelde antwoorde tipies tot een stelseloproep lei.

TLS-konfigurasies word deur rustls agter ’n `Arc` aangehou—die enigste gedeelde grens in hierdie crate; nadat ’n verbinding tot stand gekom het, behou elke kern slegs `Rc<TlsAcceptor>` en `Rc<BufPool>`.

Kansellasieverzoeke kan op enige kern terechtkom; `CancelHub` kies ’n inkassie slegs op grond van pid, sonder om slotte in te voer. Die teikenkern valideer ’n 16-bait-MAC of afgeleide sleutel deur konstantetydvergeliking, en eers ná validasie stel hierdie kern se `AbortSource` die sessie in kennis.

Regstreekse TLS gebruik `MSG_PEEK` om ’n enkele greep te probeer sonder om die ontvangskoe te verbruik; handskakelings, autentifikasie en replikasieramers hergebruik almal dieselfde `PgStream` en kernspesifieke bufferpool.

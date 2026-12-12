# anydb_pg_net

De netwerktoegangslaag van anydb: elke hio-werkkern luistert onafhankelijk naar TCP- en Unix-domeinsokkels, voltooit de PostgreSQL-opstartonderhandeling en TLS-upgrade en biedt herbruikbare gefragmenteerde stromen, kernoverschrijdende annuleringsroutering en een nette afsluiting.

De single-core-runtime, gebaseerd op [hio](https://atomgit.com/net3/hio), deelt geen status tussen threads in de hot path. De afsluiting wordt aangestuurd door signaal-watches en een broadcast voor het sluiten zonder buffer, zonder periodieke polling.

## Kenmerken

- Elke kern luistert met `bind_reused` naar hetzelfde TCP-adres; de kernel verdeelt de verbindingen over de wachtrijen van de verschillende kernen. Dezelfde interface ondersteunt ook lokale sokkels in de vorm `/tmp/.s.PGSQL.<port>`.
- Het opstartpakket accepteert elke subversie van hoofdversie 3; subversies hoger dan 3.2 worden overgedragen aan de server voor fallback, die `NegotiateProtocolVersion` stuurt. De transportlaag weigert dit niet vooraf.
- `SSLRequest` wordt ter plekke geüpgraded naar [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); de verbinding deelt de bufferpool `NetCore::shared_pool()` van de eigen kern.
- Wanneer het eerste byte `0x16` is, wordt direct TLS (`sslnegotiation=direct`) toegepast: eerst wordt een peek-sondering uitgevoerd, waarna de bytes in de ontvangstwachtrij van de kernel blijven. De TLS-laag leest de ClientHello rechtstreeks, zonder prefix te hoeven samenvoegen of op `SSLRequest` te wachten.
- Na inschakeling van de `tls`-functie van `hio` wordt kTLS gebruikt: na voltooiing van de handshake worden de stroomkeys aan de kernel overgedragen en wordt de TLS-status in user space gereset. De `-EIO` (tegenpartij `close_notify`) die de kernel aan de recordgrens rapporteert, wordt genormaliseerd tot een normale EOF.
- `NetCfg::tls_mode` biedt `Disabled`, `Allow` en `Require`: als er geen certificaat is geconfigureerd, degradeert `Allow` naar `Disabled`, waardoor opstarten zonder certificaat mogelijk is; `Require` retourneert SQLSTATE `28000` voor een onversleutelde `StartupMessage`.
- TLS-certificaten kunnen per kern hot-swappen via `TlsAcceptorSlot`. SIGHUP triggert het opnieuw lezen van de bestanden; lopende handshakes blijven het oude certificaat gebruiken.
- `PgStream` huurt pas bij de eerste lezing een blok van 4 KiB uit de bufferpool; normale frames worden niet gekopieerd. In de inactieve toestand worden geen lees- of schrijfbuffers aangehouden; de inactieve wachtconditie omvat alleen `AsyncReadable::readable()`, en een timeout annuleert geen lopende `io.read`.
- Onversleutelde en kTLS-verbindingen kunnen met `into_idle` worden gedehydrateerd tot `IdleState` en in `hio::idle::IdleTcpSet` worden geparkt. `from_idle` hervat de volgende lezing; als er nog bufferbytes aanwezig zijn, wordt `WouldBlock` geretourneerd. De eerste lezing van een onversleutelde verbinding gebruikt `recv_managed()`.
- `CancelHub` routeert `CancelReq` naar de kern van de sessie op basis van `pid % core_cnt`; `CancelRegistry` bewaart slechts een 16-byte keyed MAC. `derive_cancel_secret` kan stateless een sleutel afleiden op basis van `pid`, de generatie van de verbinding en de protocolversie.
- `Shutdown` wordt geactiveerd door `watch_shutdown_with` en de sluitbroadcast van `hio::chan`; `wait()` gebruikt geen polling-interval.
- Clients gebruiken uniform `connect_tcp` (Happy Eyeballs v2) en `connect_uds` voor het opbellen; `PgReplClient` biedt uitgaande logische replicatieverbindingen.

## Gebruik

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Elk protocolframe na het opstartpakket echoën.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Als er geen leesverzoeken openstaan, wordt direct geschreven om vertraagde ACK's te voorkomen.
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

In een multi-core-runtime wordt `#[hio::main(core_cnt = 2, mode = "each")]` gebruikt; elke kern hoeft alleen dezelfde bindinglogica uit te voeren om het adres te hergebruiken. Een volledig voorbeeld staat in `examples/echo.rs`.

## Interfaces

### Luisteren

- `Listener::bind_tcp`: bindt TCP met `bind_reused`; meerdere kernen kunnen zich aan hetzelfde adres binden.
- `Listener::bind_uds`: bindt een Unix-domeinsokkel; `uds_path(port)` geeft het standaardpad van PostgreSQL.
- `Listener::accept`: accepteert een verbinding en voltooit indien nodig de `SSLRequest`/TLS-onderhandeling; retourneert `Incoming::Conn` of `Incoming::Cancel`.
- `Listener::serve`: verwerkt elke sessie inline; gelijktijdige sessies worden uniform ingepland door `anydb_net::CoreServer`.
- `NetCfg`: configureert de framekanalen, TLS, `TlsMode`, annuleringsroutering, opstarttime-out en `TCP_NODELAY` (standaard ingeschakeld). `tcp_defer_accept`, `keep_alive` en `tcp_user_timeout` corresponderen respectievelijk met `TCP_DEFER_ACCEPT`, `TCP_KEEP*` en `TCP_USER_TIMEOUT`; ze staan standaard uit. Als de backend de opties niet ondersteunt, wordt alleen een debuglogboek ingevoerd zonder de acceptatie te onderbreken. `effective_tls_mode` geeft de daadwerkelijk toegepaste strategie.
- De listener stelt `SO_RCVBUF`/`SO_SNDBUF` niet in; de ontvangst- en verzendbuffers worden overgelaten aan de automatische afstelling van de kernel.

### Sessies

- `Conn::read_startup`: leest het opstartpakket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: getypeerde framelees- en -schrijfoperaties.
- `PgStream::buffered_in`: het aantal gebufferde maar nog niet verwerkte aanvraagbytes.
- `PgStream::pending_out`: het aantal responsbytes dat op flush wacht.
- `Conn::into_idle` / `Conn::from_idle`: dehydratatie en herstel van inactieve verbindingen; `PgStream::into_idle` retourneert `Error::IdleWouldBlock` als er nog verzend- of ontvangstbuffers aanwezig zijn.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: onversleuteld, gemengd en verplicht TLS; `Require` weigert onversleutelde opstarten en mapt dit naar `28000`.
- `TlsSource::pem` / `der`：certificaatbron, ondersteunt PEM-bestanden of op runtime gegenereerde DER.
- `TlsAcceptorSlot::new` / `with_pool`：maakt een acceptor voor deze core aan en deelt een bufferpool.
- `TlsAcceptorSlot::reload` / `install`：leest het certificaat opnieuw in of vervangt het.
- `TlsAcceptorSlot::arm_reload`：automatische hot-swap bij SIGHUP.

### Annuleren en afsluiten

- `CancelReq`：POD met vaste grootte, bevat pid, sleutellengte en een 256-bytes sleutelbuffer; `new` valideert 4 tot 256 bytes, `secret_slice` haalt het geldige voorvoegsel op.
- `CancelHub::new`：maakt voor elke core een lock-free inbox aan.
- `CancelHub::pid_for` / `owner_of` / `route`：kent op basis van pid toe, lokaliseert en routeert een volledige `CancelReq`; `route_u32` is compatibel met de oude aanroepen zonder sleutel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：registreert een sessie op deze core en voert een constant-time validatie uit; de entry bewaart slechts een 16-bytes MAC; `register_u32` is compatibel met de oude aanroep.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：leidt op basis van `pid`, `conn_epoch` en protocolversie stateless een `CancelKey` af; voor inactieve sessies hoeft de sleutel niet opgeslagen te worden.
- `is_ktls_close_notify`：identificeert `EIO` aan de recordgrenzen van kTLS.
- `serve_cancel`：verwerkt annuleringsverzoeken op de core waar de sessie staat; een mislukte validatie activeert geen `AbortToken`.
- `Shutdown`：kloont een gedeelde SIGINT/SIGTERM-latch en een afsluitbroadcast; `wait` wacht eventgedreven, `trigger` activeert handmatig.

### Client

- `connect_tcp`：Happy Eyeballs v2; de naam wordt eerst dubbelstack opgelost, waarna er een interleaved race wordt uitgevoerd.
- `connect_uds`：belt een lokaal Unix-domain socket.
- `dial`：kiest uniform op basis van `Endpoint`.
- `ReplCfg`, `PgReplClient`: start met `replication=database`, authenticatie via SCRAM-SHA-256, optionele user-space TLS (sleutelextractie niet ingeschakeld); `start_replication` zendt `START_REPLICATION` en verwerkt tot `CopyBothResponse`, waarna `XLogData`, `PrimaryKeepalive` en `StandbyStatusUpdate` worden verzonden en ontvangen; `stream_mut` staat andere replicatiecommando's toe hetzelfde framekanaal te hergebruiken.

## Ontwerpaspecten

Leesbuffers worden gehuurd uit `BufPool`: het eerste blok is vast 4 KiB. Als een frame binnen één of twee leesoperaties aankomt, wordt het direct geleend zonder per-frame kopie. Frames die de poollimiet van 64 KiB overschrijden, vallen terug op een heapbuffer; de capaciteit wordt verdubbeld op basis van de huidige grootte, met een geamortiseerde leestijd van O(n). Na volledig verbruik worden buffers groter dan 4 leesblokken vrijgegeven; schrijfbuffers worden direct na flush teruggegeven, inactieve verbindingen gebruiken geen user-space buffers.

De schrijfzijde accumuleert per frame in batches. Als een batch de capaciteit van het eerste segment overschrijdt, wordt een tweede segment geopend in plaats van het eerste segment geheel in een grotere buffer te kopiëren. Flush draagt de twee segmenten via `hio_buf::IoPair` over aan één `writev`; een pipelined response genereert doorgaans slechts één systeemaanroep.

De TLS-configuratie wordt door rustls via `Arc` beheerd; dit is de enige gedeelde grens in deze crate. Na het opzetten van de verbinding behoudt elke core alleen `Rc<TlsAcceptor>` en `Rc<BufPool>`.

Annuleringsverzoeken kunnen op willekeurige cores terechtkomen. `CancelHub` selecteert de inbox enkel op basis van pid, zonder locks te introduceren. De doelcore valideert een 16-bytes MAC of afgeleide sleutel via een constant-time vergelijking; pas na goedkeuring meldt de `AbortSource` van deze core de sessie.

Direct TLS gebruikt `MSG_PEEK` om slechts één byte te peilen zonder de ontvangstwachtrij te consumeren. Handshake, authenticatie en replicatieframes hergebruiken allemaal dezelfde `PgStream` en de per-core bufferpools.

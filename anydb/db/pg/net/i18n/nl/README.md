# anydb_pg_net

De netwerktoegangslaag van anydb: elke hio-werkkern luistert onafhankelijk naar TCP- en Unix-domeinsokkels, voltooit de PostgreSQL-opstartonderhandeling en TLS-upgrade, en biedt herbruikbare geframede stromen, kernoverschrijdende annuleringsrouting en een elegante afsluiting.

Een single-core-runtime gebaseerd op [hio](https://atomgit.com/net3/hio); op het hot path wordt geen enkele status gedeeld tussen threads. Afsluiting wordt aangestuurd door signaalmonitoring en een broadcast van een nulpuffer-afsluiting — periodiek polling is niet nodig.

## Kenmerken

- Elke kern luistert via `bind_reused` naar hetzelfde TCP-adres; de kernel verdeelt verbindingen over de wachtrijen van de verschillende kernen. Dezelfde interface ondersteunt ook lokale sokkels in de vorm van `/tmp/.s.PGSQL.<port>`.
- Het opstartpakket accepteert elke subversie van de hoofdversie 3; subversies hoger dan 3.2 worden door de server afgehandeld via een fallback, waarbij de server `NegotiateProtocolVersion` stuurt. De transportlaag weigert deze niet vooraf.
- `SSLRequest` wordt ter plekke geüpgraded naar [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); de verbinding deelt de bufferpool `NetCore::shared_pool()` van alle kernen.
- Wanneer het eerste byte `0x16` is, is er sprake van directe TLS (`sslnegotiation=direct`): eerst wordt er gepeekt, zodat deze bytes in de ontvangstwachtrij van de kernel blijven staan; de TLS-laag leest ClientHello rechtstreeks, zonder een prefix te hoeven samenvoegen of op `SSLRequest` te wachten.
- Na inschakeling van de `tls`-feature van `hio` wordt het verkeer via kTLS geleid: na voltooiing van de handshake worden de verkeerssleutels aan de kernel overgedragen en wordt de TLS-status in user space gereset; `-EIO` die door de kernel wordt gerapporteerd bij recordgrenzen (de `close_notify` van de tegenpartij) wordt genormaliseerd naar een nette EOF.
- `NetCfg::tls_mode` biedt `Disabled`, `Allow` en `Require`: als er geen certificaat is geconfigureerd, wordt `Allow` gedegradeerd naar `Disabled`, zodat opstarten zonder certificaat mogelijk is; voor onversleutelde `StartupMessage` geeft `Require` SQLSTATE `28000` terug.
- TLS-certificaten kunnen per kern hot-swapen via `TlsAcceptorSlot`; SIGHUP triggert het opnieuw lezen van de bestanden, terwijl lopende handshakes het oude certificaat blijven gebruiken.
- `PgStream` leent bij de eerste lezing slechts één blok van 4 KiB uit de bufferpool; gewone frames worden niet gekopieerd. In rusttoestand worden geen lees- of schrijfbufers aangehouden; wachten op inactiviteit omhult alleen `AsyncReadable::readable()`, en een timeout annuleert geen lopende `io.read`.
- Zowel onversleutelde als kTLS-verbindingen kunnen via `into_idle` worden gedehydrateerd naar `IdleState` en worden geparkeerd in `hio::idle::IdleTcpSet`; `from_idle` hervat de volgende leesoperaties en geeft `WouldBlock` terug als er nog bytes in de buffer staan. De eerste onversleutelde lezing loopt via `recv_managed()`.
- `CancelHub` routeert `CancelReq` naar de sessiekern via `pid % core_cnt`; `CancelRegistry` slaat slechts 16 bytes op met een MAC-sleutel, terwijl `derive_cancel_secret` de sleutel stateless afleidt uit `pid`, de connectiegeneratie en de protocolversie.
- `Shutdown` wordt geactiveerd door `watch_shutdown_with` en een `hio::chan`-afsluitingsbroadcast; `wait()` maakt geen gebruik van een polling-interval.
- De client heeft de bellogica van `connect_tcp` (Happy Eyeballs v2) en `connect_uds` gestandaardiseerd; `PgReplClient` biedt een uitgaande logische replicatieverbinding.

## Gebruik

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echoet elk protocolframe na het opstartpakket.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Schrijf direct terug als er geen te lezen data is, om vertraagde bevestigingen te voorkomen.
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

Gebruik voor een multi-core-runtime `#[hio::main(core_cnt = 2, mode = "each")]`; elke kern voert dezelfde bindlogica uit om het adres te delen. Zie `examples/echo.rs` voor een volledig voorbeeld.

## API

### Luisteren

- `Listener::bind_tcp`: bindt TCP via `bind_reused`; meerdere kernen kunnen zich aan hetzelfde adres binden.
- `Listener::bind_uds`: bindt een Unix-domeinsokkel; `uds_path(port)` genereert het standaardpad van PostgreSQL.
- `Listener::accept`: accepteert een verbinding en voltooit indien nodig de `SSLRequest`-/TLS-onderhandeling, waarna `Incoming::Conn` of `Incoming::Cancel` wordt geretourneerd.
- `Listener::serve`: verwerkt sessies in volgorde; gelijktijdige sessies worden uniform toegewezen aan `anydb_net::CoreServer`.
- `NetCfg`: configureert de frame-kanalen, TLS, `TlsMode`, annuleringsrouting, opstarttimeout en `TCP_NODELAY` (standaard ingeschakeld); `tcp_defer_accept`, `keep_alive` en `tcp_user_timeout` corresponderen respectievelijk met `TCP_DEFER_ACCEPT`, `TCP_KEEP*` en `TCP_USER_TIMEOUT` en staan standaard allemaal uit — als de backend een bepaalde optie niet ondersteunt, wordt er alleen een debuglogboekbericht geschreven zonder de verbindingacceptatie te onderbreken; `effective_tls_mode` rapporteert het daadwerkelijk geldende beleid.
- De listener stelt `SO_RCVBUF`/`SO_SNDBUF` niet in; de ontvangst- en verzendbufers worden automatisch door de kernel getuned.

### Sessies

- `Conn::read_startup`: leest het opstartpakket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O voor frames met een type.
- `PgStream::buffered_in`: het aantal gebufferde maar nog niet verwerkte aanvraagbytes.
- `PgStream::pending_out`: het aantal reactiebytes dat wacht om te worden geflushed.
- `Conn::into_idle` / `Conn::from_idle`: extraheert en herstelt de status van een inactieve verbinding; als er nog resterende data in de verzend- of ontvangstbuffer staat, geeft `PgStream::into_idle` `Error::IdleWouldBlock` terug.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: onversleuteld, gemengd en verplicht TLS; `Require` weigert onversleutelde opstarten en mapt dit naar `28000`.
- `TlsSource::pem` / `der`: certificaatbron, ondersteunt PEM-bestanden of DER die op runtime wordt gegenereerd.
- `TlsAcceptorSlot::new` / `with_pool`: Maakt voor deze core een TLS-accepter aan en deelt de bufferpool.
- `TlsAcceptorSlot::reload` / `install`: Herlaadt of vervangt certificaten.
- `TlsAcceptorSlot::arm_reload`: Vervangt automatisch de certificaten bij ontvangst van SIGHUP.

### Annuleren en sluiten

- `CancelReq`: POD met vaste grootte, bevat pid, sleutellengte en een 256-byte sleutelbuffer; `new` valideert 4 tot 256 bytes, `secret_slice` geeft het geldige voorvoegsel terug.
- `CancelHub::new`: Maakt voor elke core een vergrendelvrije inbox aan.
- `CancelHub::pid_for` / `owner_of` / `route`: Allocateert, lokaliseert en routet volledige `CancelReq`-instanties op basis van pid; `route_u32` ondersteunt oudere nul-sleuteloproepen.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registreert de sessie op deze core met constante-tijdverificatie; items slaan slechts een 16-byte MAC op; `register_u32` ondersteunt oudere oproepen.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Deriveert stelloos een `CancelKey` uit `pid`, `conn_epoch` en het protocolversienummer; inactieve sessies hoeven geen sleutel op te slaan.
- `is_ktls_close_notify`: Detecteert `EIO` op kTLS-recordgrenzen.
- `serve_cancel`: Verwerkt annuleringverzoeken op de core waar de sessie actief is; een mislukte verificatie triggert geen `AbortToken`.
- `Shutdown`: Klont de gedeelde SIGINT/SIGTERM-latch en sluitingsbroadcast; `wait` blokkeert gebeurtenisgestuurd, `trigger` activeert handmatig.

### Client

- `connect_tcp`: Happy Eyeballs v2, lost eerst de hostnaam op voor dual-stackondersteuning, daarna wisselend verbindingen tot stand gebracht.
- `connect_uds`: Verbindt met een lokaal socket.
- `dial`: Selecteert uniform op basis van `Endpoint`.
- `ReplCfg`, `PgReplClient`: Start met `replication=database`, gebruikt SCRAM-SHA-256-authenticatie, optionele user-space TLS (zonder sleuteluitgeleiding); `start_replication` stuurt `START_REPLICATION` en consumeert tot `CopyBothResponse`, wisselt daarna `XLogData`, `PrimaryKeepalive` en `StandbyStatusUpdate`; `stream_mut` stelt andere replicatiecommando's in staat dezelfde framekanaal te hergebruiken.

## Ontwerppunten

Leesbuffers worden uit `BufPool` geleend: het eerste blok is vast 4 KiB; wanneer een frame binnen één of twee leestochten arriveert, wordt hij rechtstreeks geleend zonder per-frame kopiëren. Frames die de 64 KiB poolgrens overschrijden, vallen terug op een heapbuffer waarvan de capaciteit verdubbelt ten opzichte van de huidige grootte; de amortiseerde leescost is O(n). Nadat volledig geconsumeerd is, worden buffers met meer dan 4 leeblokken vrijgegeven. Schrijfbuffers worden direct na flush terugggeven; inactieve verbindingen houden geen user-space buffers.

Schrijven wordt per frame gebundeld. Wanneer een bundel de capaciteit van het eerste segment overschrijdt, wordt een tweede segment geopend in plaats van het eerste segment volledig te kopiëren naar een grotere buffer; de flushoperatie geeft via `hio_buf::IoPair` beide segmenten samen aan één `writev`, zodat gepijplijnde antwoorden doorgaans maar één systeemcall vereisen.

TLS-configuratie wordt door rustls in een `Arc` gehouden — dit is het enige gedeelde grens in deze crate; nadat verbindingen tot stand zijn gekomen, houdt elke core alleen `Rc<TlsAcceptor>` en `Rc<BufPool>` vast.

Annuleringsverzoeken kunnen op willekeurige cores terechtkomen; `CancelHub` kiest de inbox uitsluitend op basis van pid, zonder enige vergrendeling. De doelcore verifieert een 16-byte MAC of afgeleide sleutel via constante-tijdvergelijking; pas nadat de verificatie geslaagd is, meldt de `AbortSource` van die core de sessie.

Directe TLS gebruikt `MSG_PEEK` om één byte te peilen zonder de receive-queue te consumeren; handshake, authenticatie en replicatieframes hergebruiken allemaal dezelfde `PgStream` en de per-core bufferpool.

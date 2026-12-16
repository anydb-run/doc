# anydb_pg_net

De netwerktoegangslaag van anydb: elke hio-workercore luistert onafhankelijk op TCP- en Unix-domeinsockets, voltooit de PostgreSQL-opstartonderhandeling en TLS-upgrade, en levert herbruikbare geframede streams, cross-core-cancel-routing en een soepele afsluiting.

Een single-core-runtime gebaseerd op [hio](https://atomgit.com/net3/hio); hot paths delen geen staat tussen threads. Afsluiting wordt aangestuurd door signaalwatches en een broadcast met nul buffer—geen periodieke polling.

## Kenmerken

- Elke core luistert op hetzelfde TCP-adres via `bind_reused`; de kernel verdeelt verbindingen over per-core-wachtrijen. Dezelfde interface ondersteunt ook lokale sockets in de vorm `/tmp/.s.PGSQL.<port>`.
- Het opstartpakket accepteert elke minor-versie van major-versie 3; minor-versies boven 3.2 worden doorgegeven aan de server voor fallback, die `NegotiateProtocolVersion` stuurt. De transportlaag wijst vroege versies niet af.
- `SSLRequest` wordt ter plekke geüpgraded naar [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); verbindingen delen de per-core `NetCore::shared_pool()`-bufferpool.
- Wanneer het eerste byte `0x16` is, is directe TLS (`sslnegotiation=direct`) van kracht: eerst wordt er gepeekt zodat de bytes in de kernel-ontvangstwachtrij blijven; de TLS-laag leest ClientHello rechtstreeks zonder prefix-stitching of wachten op `SSLRequest`.
- Met de `tls`-feature van `hio` ingeschakeld verloopt het verkeer via kTLS: zodra de handshake is voltooid, worden de verkeer sleutels overgedragen aan de kernel en wordt de TLS-status in user-space op nul gezet; `-EIO` die door de kernel wordt gerapporteerd bij recordgrenzen (peer `close_notify`) wordt genormaliseerd naar een nette EOF.
- `NetCfg::tls_mode` biedt `Disabled`, `Allow` en `Require`: wanneer geen certificaat is geconfigureerd, degradeert `Allow` naar `Disabled`, waardoor opstarten zonder certificaat mogelijk is; `Require` retourneert SQLSTATE `28000` voor een plaintext `StartupMessage`.
- TLS-certificaten worden per-core hot-swapped via `TlsAcceptorSlot`; SIGHUP triggert een opnieuw inlezen van het bestand, terwijl lopende handshakes doorgaan met het oude certificaat.
- `PgStream` leent een blok van 4 KiB uit de bufferpool alleen bij de eerste read; normale frames worden niet gekopieerd. Er worden geen read/write-buffers vastgehouden wanneer inactief; de inactieve wacht omvat alleen `AsyncReadable::readable()`, en een timeout annuleert geen lopende `io.read`.
- Zowel plaintext- als kTLS-verbindingen kunnen via `into_idle` worden gedehydrateerd naar `IdleState` en geparkeerd in `hio::idle::IdleTcpSet`; `from_idle` hervat volgende reads en retourneert `WouldBlock` wanneer er nog gebufferde bytes zijn. De eerste plaintext-read gaat via `recv_managed()`.
- `CancelHub` routeert `CancelReq` naar de kern van de sessie via `pid % core_cnt`; `CancelRegistry` slaat alleen een 16-byte, met een sleutel versleutelde MAC op, en `derive_cancel_secret` leidt sleutels staatloos af uit `pid`, de generatie van de verbinding en de protocolversie.
- `Shutdown` wordt gewekt door `watch_shutdown_with` en de `hio::chan`-close-uitzending; `wait()` maakt geen gebruik van een pollinginterval.
- De client verenigt het opzetten van verbindingen via `connect_tcp` (Happy Eyeballs v2) en `connect_uds`; `PgReplClient` levert uitgaande logische replicatieverbindingen.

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
    // Schrijft direct terug als er geen leesoperaties in afwachting zijn, om vertraagde ACK's te vermijden.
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

Voor multi-core-runtimes gebruik je `#[hio::main(core_cnt = 2, mode = "each")]`; elke core voert dezelfde bind-logica uit om het adres te delen. Zie `examples/echo.rs` voor een volledig voorbeeld.

## API

### Luisteren

- `Listener::bind_tcp`: bindt TCP via `bind_reused`; meerdere cores kunnen hetzelfde adres binden.
- `Listener::bind_uds`: bindt een Unix-domeinsocket; `uds_path(port)` levert het standaardpad van PostgreSQL op.
- `Listener::accept`: accepteert een verbinding en voltooit indien nodig de `SSLRequest`-/TLS-onderhandeling, waarna `Incoming::Conn` of `Incoming::Cancel` wordt geretourneerd.
- `Listener::serve`: behandelt elke sessie inline; gelijktijdige sessies worden uniform doorgestuurd naar `anydb_net::CoreServer`.
- `NetCfg`: configureert framekanalen, TLS, `TlsMode`, cancel-routing, de opstart-time-out en `TCP_NODELAY` (standaard ingeschakeld); `tcp_defer_accept`, `keep_alive` en `tcp_user_timeout` komen respectievelijk overeen met `TCP_DEFER_ACCEPT`, `TCP_KEEP*` en `TCP_USER_TIMEOUT`, en staan standaard allemaal uit—als de backend een optie niet ondersteunt, wordt een debuglogregeling geregistreerd zonder acceptaties te onderbreken; `effective_tls_mode` rapporteert het daadwerkelijk toegepaste beleid.
- Listeners stellen `SO_RCVBUF`/`SO_SNDBUF` niet in; de ontvangst- en verzendbuffers worden overgelaten aan de automatische afstemming van de kernel.

### Sessies

- `Conn::read_startup`: leest het opstartpakket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: getypeerde frame-I/O.
- `PgStream::buffered_in`: aantal aanvraagbytes dat is gebufferd maar nog niet is verwerkt.
- `PgStream::pending_out`: aantal responsbytes dat wacht op flush.
- `Conn::into_idle` / `Conn::from_idle`: dehydrateren en herstellen van inactieve verbindingen; `PgStream::into_idle` geeft `Error::IdleWouldBlock` terug wanneer er nog verzend- of ontvangstbuffers aanwezig zijn.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: onversleuteld, gemengd en afgedwongen TLS; `Require` wijst onversleutelde opstart af en wordt gemapt naar `28000`.
- `TlsSource::pem` / `der`: certificaatbron, ondersteunt PEM-bestanden of DER die op runtime wordt gegenereerd.
- `TlsAcceptorSlot::new` / `with_pool`: maak een acceptor aan voor deze core, met gedeelde bufferpool.
- `TlsAcceptorSlot::reload` / `install`: herlaad of vervang het certificaat.
- `TlsAcceptorSlot::arm_reload`: automatische hot-replacement bij SIGHUP.

### Annulering en afsluiting

- `CancelReq`: een POD met vaste grootte die een pid, sleutellengte en een sleutelbuffer van 256 bytes bevat; `new` valideert 4 tot 256 bytes, `secret_slice` geeft het geldige voorvoegsel terug.
- `CancelHub::new`: maak een lock-free inbox aan voor elke core.
- `CancelHub::pid_for` / `owner_of` / `route`: reserveer, lokaliseer en routeer een volledige `CancelReq` op basis van pid; `route_u32` is compatibel met oudere nul-sleutel-aanroepen.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registreer een sessie op deze core met validatie in constante tijd; vermeldingen slaan alleen een MAC van 16 bytes op; `register_u32` is compatibel met oudere aanroepen.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: leid zonder state een `CancelKey` af uit `pid`, `conn_epoch` en de protocolversie; inactieve sessies hoeven geen sleutels op te slaan.
- `is_ktls_close_notify`: detecteer `EIO` op de grenzen van kTLS-records.
- `serve_cancel`: verwerk annuleringsverzoeken op de core waar de sessie zich bevindt; validatiefouten triggeren geen `AbortToken`.
- `Shutdown`: kloon de gedeelde SIGINT/SIGTERM-latch en de afsluitingsbroadcast; `wait` blokkeert op eventgedreven wijze, `trigger` start handmatig.

### Client

- `connect_tcp`: Happy Eyeballs v2, lost eerst de hostnaam op voor dual-stack en wisselt vervolgens af tussen verbindingen.
- `connect_uds`: maak verbinding met een lokale socket.
- `dial`: selecteer uniform op basis van `Endpoint`.
- `ReplCfg`, `PgReplClient`: begint met `replication=database`, SCRAM-SHA-256-authenticatie, optionele gebruikersruimte-TLS (zonder sleutelextractie); `start_replication` stuurt `START_REPLICATION` en consumeert tot en met `CopyBothResponse`, waarna `XLogData`, `PrimaryKeepalive` en `StandbyStatusUpdate` worden uitgewisseld; `stream_mut` stelt andere replicatiecommando's in staat hetzelfde framekanaal te hergebruiken.

## Ontwerpkenmerken

Leesbuffers worden geleend van `BufPool`: het eerste blok is vast op 4 KiB, en wanneer een frame binnen één of twee leesacties arriveert, wordt het direct geleend zonder kopieeroperaties per frame. Frames die de 64 KiB-poolgrens overschrijden, vallen terug op een heapbuffer, waarbij de capaciteit verdubbelt op basis van de huidige grootte en leesacties een geamortiseerde O(n) kosten; na volledige consumptie worden buffers die groter zijn dan 4 leesblokken vrijgegeven. Schrijfbuffers worden onmiddellijk na het flushen teruggegeven, en inactieve verbindingen houden geen gebruikersruimte-buffers.

Schrijfoperaties worden per frame gebundeld. Wanneer een bundel de capaciteit van het eerste segment overschrijdt, wordt een tweede segment geopend in plaats van het hele eerste segment naar een grotere buffer te kopiëren; `flush` geeft beide segmenten via `hio_buf::IoPair` door aan één enkele `writev`, zodat gepipelined responsen doorgaans resulteren in één systeemoproep.

TLS-configuraties worden door rustls achter een `Arc` bewaard — de enige gedeelde grens in deze crate; nadat een verbinding tot stand is gebracht, behoudt elke core alleen `Rc<TlsAcceptor>` en `Rc<BufPool>`.

Annuleringsverzoeken kunnen op elke core binnenkomen; `CancelHub` selecteert een inbox uitsluitend op basis van de pid, zonder locks in te voeren. De doelcore valideert een 16-byte MAC of afgeleide sleutel via een constante-tijdvergelijking, en pas na validatie meldt de `AbortSource` van deze core de sessie.

Directe TLS gebruikt `MSG_PEEK` om één byte te peilen zonder de ontvangstwachtrij te consumeren; handshakes, authenticatie en replicatieframes hergebruiken allemaal dezelfde `PgStream` en per-core bufferpool.

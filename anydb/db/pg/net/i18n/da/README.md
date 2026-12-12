# anydb_pg_net

anydb's netværksadgangslag: Hver hio-arbejdskerne lytter uafhængigt efter TCP- og Unix-domænesoketter, gennemfører PostgreSQL-startforhandling og TLS-opgradering samt tilbyder genbrugelige rammede strømme, kerneoverskridende annulleringsroutning og kontrolleret nedlukning.

Enkerneret køretid baseret på [hio](https://atomgit.com/net3/hio); den varme vej deler ikke tilstand mellem tråde. Nedlukning drives af signal-overvågning og nulbufferet luk-broadcast; der er ingen tidsbestemt polling.

## Funktioner

- Hver kerne lytter på samme TCP-adresse med `bind_reused`, og kernen fordeler forbindelserne til de enkelte kerne-køer; det samme grænsefladesæt understøtter også lokale soketter i formatet `/tmp/.s.PGSQL.<port>`.
- Startpakken accepterer enhver minorversion af hovedversion 3; minorversioner over 3.2 overlades til serveren, som falder tilbage og sender `NegotiateProtocolVersion`, mens transportlaget ikke afviser på forhånd.
- `SSLRequest` opgraderes in situ til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); forbindelsen deler denne kernes `NetCore::shared_pool()`-bufferpulje.
- Når det første byte er `0x16`, behandles det som direkte TLS (`sslnegotiation=direct`): først foretages en peek-sondering, byterne forbliver i kernes modtagelseskø, og TLS-laget læser ClientHello direkte – uden at skulle sammensætte et præfiks eller vente på `SSLRequest`.
- Når `tls`-funktionen i `hio` aktiveres, anvendes kTLS: når håndtrykket er færdigt, overdrages trafiknøglerne til kernen, og TLS-tilstanden i brugerområdet nulstilles; `-EIO` (modpartens `close_notify`), som kernen rapporterer ved rekordgrænser, normaliseres til et normalt EOF.
- `NetCfg::tls_mode` tilbyder `Disabled`, `Allow` og `Require`: uden konfigureret certifikat nedgraderes `Allow` til `Disabled`, så start uden certifikater er mulig; `Require` returnerer SQLSTATE `28000` for klartekst-`StartupMessage`.
- TLS-certifikater udskiftes varmt pr. kerne via `TlsAcceptorSlot`; SIGHUP udløser genlæsning af filerne, og igangværende håndtryk fortsætter med det gamle certifikat.
- `PgStream` lejer først en blok på 4 KiB fra bufferpuljen ved første læsning; normale rammer kopieres ikke. I inaktiv tilstand holdes der ingen læse- eller skrivebuffer, og den inaktive ventetid omfatter kun `AsyncReadable::readable()` – et timeout annullerer ikke en igangværende `io.read`.
- Klartekst- og kTLS-forbindelser kan dehydreres til `IdleState` via `into_idle` og parkeres i `hio::idle::IdleTcpSet`; `from_idle` genoptager efterfølgende læsninger og returnerer `WouldBlock`, hvis der stadig er buffrede bytes. Den første klartekstlæsning foregår via `recv_managed()`.
- `CancelHub` routerer `CancelReq` til den kerne, hvor sessionen befinder sig, baseret på `pid % core_cnt`; `CancelRegistry` opretholder kun en 16-byte keyed MAC, og `derive_cancel_secret` kan statløst udlede nøgler ud fra `pid`, forbindelsens generation og protokollversion.
- `Shutdown` vågnes af `watch_shutdown_with` og `hio::chan`-luk-broadcast; `wait()` angiver ikke et polling-interval.
- Klienter anvender ensartet `connect_tcp` (Happy Eyeballs v2) og `connect_uds` til opkald; `PgReplClient` tilbyder udgående logiske replikeringsforbindelser.

## Anvendelse

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Genspejl hver protokolramme efter startpakken.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv straks tilbage, hvis der ingen afventende læseforespørgsler er, for at undgå forsinket ACK.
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

Flerkernetilstand anvender `#[hio::main(core_cnt = 2, mode = "each")]`, hvor hver kerne udfører den samme bindingslogik for at genbruge adressen. Se `examples/echo.rs` for et komplet eksempel.

## Grænseflader

### Lytning

- `Listener::bind_tcp`: binder TCP med `bind_reused`; flere kerner kan binde sig til den samme adresse.
- `Listener::bind_uds`: binder en Unix-domænesoket; `uds_path(port)` angiver PostgreSQL-standardstien.
- `Listener::accept`: accepterer forbindelser og gennemfører om nødvendigt `SSLRequest`/TLS-forhandling; returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: behandler hver session inline; samtidige sessioner koordineres centralt af `anydb_net::CoreServer`.
- `NetCfg`: konfigurerer rammekanaler, TLS, `TlsMode`, annulleringsroutning, starttimeout og `TCP_NODELAY` (aktiveret som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` afspejler henholdsvis `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, deaktiveret som standard – hvis backenden ikke understøtter en indstilling, registreres den kun i debugloggen uden at afbryde modtagelsen; `effective_tls_mode` angiver den faktisk anvendte politik.
- Lytteren indstiller ikke `SO_RCVBUF`/`SO_SNDBUF`, men overlader modtagelses- og sendebuffer til kernes automatiske optimering.

### Sessioner

- `Conn::read_startup`: læser startpakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typebaseret rammelæsning og -skrivning.
- `PgStream::buffered_in`: antal buffrede, men endnu ikke forbrugte forespørgselsbytes.
- `PgStream::pending_out`: antal responsbytes, der venter på flush.
- `Conn::into_idle` / `Conn::from_idle`: dehydrering og genopretning af inaktive forbindelser; `PgStream::into_idle` returnerer `Error::IdleWouldBlock`, hvis der stadig er sende- eller modtagebuffer.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klartekst, blanded tilstand og tvungen TLS; `Require` afviser klartekststart og korter til `28000`.
- `TlsSource::pem` / `der`：Certifikatkilde, understøtter PEM-filer eller DER, der genereres ved kørselstid.
- `TlsAcceptorSlot::new` / `with_pool`：Opret en acceptor for denne kerne og del bufferpuljen.
- `TlsAcceptorSlot::reload` / `install`：Genlæs eller udskift certifikatet.
- `TlsAcceptorSlot::arm_reload`：Automatisk hot-swap ved SIGHUP.

### Annullering og nedlukning

- POD med fast størrelse, der indeholder pid, nøglelængde og en nøglebuffer på 256 bytes; `new` validerer 4 til 256 bytes, og `secret_slice` udtrækker den gyldige præfiks.
- `CancelHub::new`：Opret en låsfri indbakke for hver kerne.
- `CancelHub::pid_for` / `owner_of` / `route`：Tildel, lokaliser og rut en komplet `CancelReq` baseret på pid; `route_u32` er kompatibel med ældre kald med nul nøgle.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Registrering af sessioner på denne kerne med konstanttid-validering; poster gemmer kun en MAC på 16 bytes; `register_u32` er kompatibel med ældre kald.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Afléd en `CancelKey` stateless ud fra `pid`, `conn_epoch` og protokolversion; ledige sessioner behøver ikke at gemme nøgler.
- `is_ktls_close_notify`：Identificerer `EIO` ved kTLS-recordgrænser.
- `serve_cancel`：Behandler annulleringsanmodninger på den kerne, hvor sessionen befinder sig; mislykket validering udløser ikke `AbortToken`.
- Kloner en delt SIGINT/SIGTERM-lås og en luknings-broadcast; `wait` venter eventdrevet, mens `trigger` udløses manuelt.

### Klient

- `connect_tcp`：Happy Eyeballs v2; navnet opløses først med begge IP-stacke, hvorefter forbindelserne afprøves vekselvist.
- `connect_uds`：Dial en lokal sokkel.
- Vælg enhedligt ud fra `Endpoint`.
- Start med `replication=database` og autentificer med SCRAM-SHA-256; valgfri TLS i brugerområde (uden nøgleudtrækning). `start_replication` sender `START_REPLICATION` og behandler indtil `CopyBothResponse`, hvorefter `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate` sendes og modtages; `stream_mut` genbruger den samme kanal til andre replikeringskommandoer.

## Designpunkter

Læsebufferen lejes fra `BufPool`: den første blok er fast på 4 KiB; når en ramme ankommer inden for én eller to læsninger, lånes den direkte uden kopiering pr. ramme. Rammer, der overstiger puljegrænsen på 64 KiB, falder tilbage til en heapbuffer med kapacitet, der fordobles ud fra den aktuelle størrelse, og læsningen bliver amortiseret O(n). Når bufferen er fuldt forbrugt, frigives den, hvis den indeholder mere end fire læseblokke; skrivbufferen returneres umiddelbart efter flush, og ledige forbindelser optager ingen buffer i brugerområde.

På skrive siden akkumuleres data batchvist pr. ramme. Når en batch overstiger kapaciteten i det første segment, åbnes et andet segment, og det første segment kopieres ikke længere som helhed til en større buffer. Ved flush overgives de to segmenter som en `hio_buf::IoPair` til én `writev`, så pipeline-responsen typisk kun medfører ét systemkald.

TLS-konfigurationen holdes af rustls i en `Arc`, hvilket er den eneste delte grænse i dette crate; efter forbindelsen er oprettet, gemmer hver kerne kun en `Rc<TlsAcceptor>` og en `Rc<BufPool>`.

Annulleringsanmodninger kan lande på vilkårlige kerner; `CancelHub` vælger blot en indbakke baseret på pid uden at indføre låse. Målkernen validerer en MAC på 16 bytes eller en afledt nøgle med konstanttid-sammenligning; først når valideringen lykkes, meddeler `AbortSource` på denne kerne sessionen.

Direkte TLS bruger `MSG_PEEK` til kun at sondere én byte uden at forbruge modtagekøen. Håndtryk, autentificering og replikeringsrammer genbruger alle den samme `PgStream` og den kernebaserede bufferpulje.

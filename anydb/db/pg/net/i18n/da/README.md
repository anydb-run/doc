# anydb_pg_net

anydb's netværksadgangslag: Hver hio-arbejdskerne lytter uafhængigt efter TCP- og Unix-domænesoketter, gennemfører PostgreSQL-startforhandling og TLS-opgradering samt tilbyder genanvendelige framerede strømme, kerneoverskridende annulleringsrouting og elegant nedlukning.

En kerne-runtime baseret på [hio](https://atomgit.com/net3/hio); den varme sti deler ingen tilstand mellem tråde. Nedlukning styres af signalovervågning og en lukning-broadcast med nul bufrer – ingen periodisk polling nødvendig.

## Funktioner

- Hver kerne lytter efter den samme TCP-adresse via `bind_reused`; kernen fordeler forbindelserne til de enkelte kerners køer. Samme grænseflade understøtter også lokale soketter i formen `/tmp/.s.PGSQL.<port>`.
- Startpakken accepterer enhver minorversion af hovedversion 3; minorversioner over 3.2 overlades til serverens tilbagerulning, som sender `NegotiateProtocolVersion`. Transportlaget afviser ikke på forhånd.
- `SSLRequest` opgraderes in situ til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); forbindelsen deler bufrerpoolen `NetCore::shared_pool()` på tværs af kerner.
- Når det første byte er `0x16`, er der tale om direkte TLS (`sslnegotiation=direct`): Først foretages et peek, så disse bytes forbliver i kernens modtagelseskø; TLS-laget læser ClientHello direkte uden at tilføje et præfiks eller vente på `SSLRequest`.
- Når `hio`-featuret `tls` er aktiveret, køres trafikken gennem kTLS: Når håndtrykket er gennemført, overdrages trafiknøglen til kernen, og user-mode-TLS-tilstanden nulstilles; den `-EIO`, som kernen rapporterer ved rekordgrænser (modpartens `close_notify`), normaliseres til en ren EOF.
- `NetCfg::tls_mode` tilbyder `Disabled`, `Allow` og `Require`: Når der ikke er konfigureret et certifikat, nedgraderes `Allow` til `Disabled`, så certifikatløs start understøttes; for en klartekst-`StartupMessage` returnerer `Require` SQLSTATE `28000`.
- TLS-certifikater udskiftes varmt pr. kerne via `TlsAcceptorSlot`; SIGHUP udløser genindlæsning af filerne, mens igangværende håndtryk fortsætter med det gamle certifikat.
- `PgStream` låner kun en 4 KiB-blok fra bufrerpoolen ved den første læsning; almindelige rammer kopieres ikke. I inaktiv tilstand holdes ingen læse- eller skrivebufrer; inaktiv ventetid omslutter kun `AsyncReadable::readable()`, og timeout annullerer ikke en igangværende `io.read`.
- Både klartekstforbindelser og kTLS-forbindelser kan dehydreres til `IdleState` via `into_idle` og parkeres i `hio::idle::IdleTcpSet`; `from_idle` genoptager efterfølgende læsninger og returnerer `WouldBlock`, hvis der stadig er bytes i bufrerne. Den første klartekstlæsning går gennem `recv_managed()`.
- `CancelHub` routerer `CancelReq` til sessionskernen via `pid % core_cnt`; `CancelRegistry` gemmer kun en 16-byte MAC med nøgle, mens `derive_cancel_secret` statløst udleder nøglen fra `pid`, forbindelsens generation og protokollversion.
- `Shutdown` vækkes af `watch_shutdown_with` samt en lukning-broadcast fra `hio::chan`; `wait()` bruger ingen pollinginterval.
- Klienten har ensartet opkaldslogikken for `connect_tcp` (Happy Eyeballs v2) og `connect_uds`; `PgReplClient` tilbyder en udgående logisk replikationsforbindelse.

## Brug

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Gentager hvert protokollramme efter startpakken.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv straks tilbage, når der ikke er data at læse, for at undgå forsinkede bekræftelser.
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

Til en flerkerne-runtime skal du bruge `#[hio::main(core_cnt = 2, mode = "each")]`; hver kerne udfører den samme bindingslogik for at dele adressen. Se `examples/echo.rs` for et komplet eksempel.

## API

### Lytning

- `Listener::bind_tcp`: Binder TCP via `bind_reused`; flere kerner kan binde den samme adresse.
- `Listener::bind_uds`: Binder en Unix-domænesoket; `uds_path(port)` genererer PostgreSQLs standardsøgesti.
- `Listener::accept`: accepterer en forbindelse og fuldfører `SSLRequest`/TLS-forhandling som nødvendigt, og returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: Behandler sessionerne i rækkefølge; samtidige sessioner fordeles alle til `anydb_net::CoreServer`.
- `NetCfg`: Konfigurerer rammekanaler, TLS, `TlsMode`, annulleringsrouting, starttimeout og `TCP_NODELAY` (aktiveret som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarer henholdsvis til `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT` og er alle deaktiveret som standard – hvis backenden ikke understøtter en bestemt indstilling, registreres der kun en debuglog uden at afbryde modtagelsen af forbindelser; `effective_tls_mode` rapporterer den faktisk gældende politik.
- Listeneren indstiller ikke `SO_RCVBUF`/`SO_SNDBUF`; modtagelses- og sendebufrer overlades til kernens automatiske justering.

### Sessioner

- `Conn::read_startup`: Læser startpakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O for typerede rammer.
- `PgStream::buffered_in`: Antal buffrede, men endnu ikke behandlede forespørgselsbytes.
- `PgStream::pending_out`: Antal svarbytes, der venter på at blive flushet.
- `Conn::into_idle` / `Conn::from_idle`: Ekstraherer og genopretter en inaktiv forbindelses tilstand; hvis der stadig er resterende data i sende- eller modtagebufrerne, returnerer `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartekst, blandet og tvungen TLS; `Require` afviser klartekststart og korter den til `28000`.
- `TlsSource::pem` / `der`: certifikatkilde, der understøtter PEM-filer eller DER genereret under kørsel.
- `TlsAcceptorSlot::new` / `with_pool`: Opretter TLS-acceptor til denne core med delt bufferpool.
- `TlsAcceptorSlot::reload` / `install`: Genindlæser eller udskifter certifikater.
- `TlsAcceptorSlot::arm_reload`: Automatisk hot-swap ved modtagelse af SIGHUP.

### Afbrydelse og lukning

- `CancelReq`: Fast størrelse POD, der indeholder pid, nøglelængde og 256 bytes nøglebuffer; `new` validerer 4 til 256 bytes, og `secret_slice` returnerer den gyldige præfiks.
- `CancelHub::new`: Opretter låsfri indbakke til hver core.
- `CancelHub::pid_for` / `owner_of` / `route`: Tildeler, lokaliserer og dirigerer fulde `CancelReq` efter pid; `route_u32` er kompatibel med ældre nul-nøgleropkald.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrerer session på denne core med konstant tid-verifikation; poster opbevare kun 16 bytes MAC; `register_u32` er kompatibel med ældre opkald.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Afleder `CancelKey` tilstandsfrit fra `pid`, `conn_epoch` og protokolversion; inaktive sessioner kræver ikke opbevaring af nøgle.
- `is_ktls_close_notify`: Detekterer `EIO` ved kTLS-rekordgrænser.
- `serve_cancel`: Behandler afbrydelsesforespørgsler på den core, hvor sessionen befinder sig; valideringsfejl udløser ikke `AbortToken`.
- `Shutdown`: Kloner delte SIGINT/SIGTERM-latches og lukningsbroadcast; `wait` blokerer hændelsesstyret, og `trigger` udløser manuelt.

### Klient

- `connect_tcp`: Happy Eyeballs v2 — opløser først værtnavn for dual-stack-understøttelse, derefter etablerer forbindelser skiftevis.
- `connect_uds`: Forbinder til lokal socket.
- `dial`: Vælger uniformt ud fra `Endpoint`.
- `ReplCfg`, `PgReplClient`: Startes med `replication=database` ved brug af SCRAM-SHA-256-autentificering og valgfri userspace-TLS (uden nøgleekstraktion); `start_replication` sender `START_REPLICATION` og forbruger indtil `CopyBothResponse`, hvorefter der udveksles `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` tillader andre replikationskommandoer at genbruge samme frame-kanal.

## Designhøjdepunkter

Læsebuffere udlejes fra `BufPool`: den første blok er fast på 4 KiB, og hvis en frame ankommer inden for et par læseoperationer, bruges den direkte uden per-frame-kopiering. Frames der overstiger poolens maksimum på 64 KiB falder tilbage til heapbuffere, hvor kapaciteten vokser ved doubling baseret på nuværende størrelse; amortiseret læsekompleksitet er O(n). Når en buffer er fuldstændigt forbrugt, frigives buffer med mere end 4 læseblokke. Skrivbuffere afleveres umiddelbart efter flush, og inaktive forbindelser bevarer ingen userspace-buffere.

Skrivning foregår i frame-partier. Når partiet overstiger det første segments kapacitet, anskaffes et andet segment frem for at kopiere hele det første til en større buffer; flush overleverer begge segmenter til ét enkelt `writev`-kald via `hio_buf::IoPair`, så pipeline-responser typisk kun kræver ét systemkald.

TLS-konfiguration beholdes af rustls via `Arc` — dette er den eneste delte grænse i denne crate; efter etablering af forbindelsen bevarer hver core kun `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Afbrydelsesforespørgsler kan lande på enhver core; `CancelHub` vælger indbakke udelukkende baseret på pid og introducerer ingen låse. Målcoren validerer 16-bytes MAC eller afledt nøgle via konstant tid-jæfning, og notifikation af sessionen via corens `AbortSource` sker først når validering er gennemført.

Direkte TLS bruger `MSG_PEEK` til at probe ét byte uden at forbruge modtagekvøen; håndtryk, autentificering og replikeringsframes genbruger den samme `PgStream` samt bufferpool pr. core.

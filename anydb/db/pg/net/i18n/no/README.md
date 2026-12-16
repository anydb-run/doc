# anydb_pg_net

anydb sitt nettverkstilgangslag: hver hio-arbeidskjerne lytter uavhengig på TCP- og Unix-domene sokkeler, fullfører oppstartsforhandling for PostgreSQL og TLS-oppgradering, og tilbyr gjenbrukbare innrammede strømmer, kjerneoverskridende avbrytingsruting og gradvis nedstenging.

En enkeltkjernetidsløype basert på [hio](https://atomgit.com/net3/hio); de mest brukte kodestiene deler ingen tilstand mellom tråder. Nedstenging styres av signalovervåking og en nullbuffer-bredkast for lukking – ingen periodisk polling.

## Funksjoner

- Hver kjerne lytter på samme TCP-adresse via `bind_reused`; kjernen fordeler tilkoblingene til kjernevisse køer. Samme grensesnitt støtter også lokale sokkeler av typen `/tmp/.s.PGSQL.<port>`.
- Oppstartspakken godtar enhver minorversjon innenfor hovedversjon 3; minorversjoner over 3.2 sendes videre til serveren for fallback, som sender `NegotiateProtocolVersion`. Transportlaget avviser ikke tidlig.
- `SSLRequest` oppgraderes på stedet til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); tilkoblinger deler den kjernevisse bufferpoolen `NetCore::shared_pool()`.
- Når den første byteen er `0x16`, er direkte TLS (`sslnegotiation=direct`) aktivt: først foretas et kikk slik at byteene blir værende i kjernens mottakskø; TLS-laget leser ClientHello direkte uten å lime sammen prefikser eller vente på `SSLRequest`.
- Når `hio`-funksjonen `tls` er aktivert, går trafikken gjennom kTLS: så snart håndtrykket er fullført, overføres trafikknyklene til kjernen og TLS-tilstanden i brukerrommet nullstilles; `-EIO` som kjernen rapporterer ved rekordgrenser (motpartens `close_notify`) normaliseres til en ren EOF.
- `NetCfg::tls_mode` tilbyr `Disabled`, `Allow` og `Require`: når det ikke er konfigurert noe sertifikat, nedgraderes `Allow` til `Disabled`, noe som muliggjør oppstart uten sertifikat; `Require` returnerer SQLSTATE `28000` for en klartekst-`StartupMessage`.
- TLS-sertifikater kan varmeskiftes per kjerne via `TlsAcceptorSlot`; SIGHUP utløser en ny innlesing av filen, mens pågående håndtrykk fortsetter med det gamle sertifikatet.
- `PgStream` låner bare en blokk på 4 KiB fra bufferpoolen ved den første lesingen; normale rammekopieres ikke. Ingen lese- eller skrivebuffre beholdes når strømmen er inaktiv; den inaktive venten omslutter bare `AsyncReadable::readable()`, og en timeout avbryter ikke en pågående `io.read`.
- Både klartekst- og kTLS-tilkoblinger kan dehydreres til `IdleState` via `into_idle` og parkeres i `hio::idle::IdleTcpSet`; `from_idle` gjenopptar senere lesinger og returnerer `WouldBlock` når det fortsatt finnes buffrede byteer. Den første klartekstlesingen går gjennom `recv_managed()`.
- `CancelHub` dirigerer `CancelReq` til økets kjerne via `pid % core_cnt`; `CancelRegistry` lagrer bare en 16 byte-nøkkelbasert MAC, og `derive_cancel_secret` utleder nøkler statløst fra `pid`, tilkoblingsgenerasjon og protokollversjon.
- `Shutdown` vekkes av `watch_shutdown_with` og kringkastingen ved lukking av `hio::chan`; `wait()` bruker ingen pollingsintervall.
- Klienten slår sammen oppringingen med `connect_tcp` (Happy Eyeballs v2) og `connect_uds`; `PgReplClient` tilbyr utgående logiske replikeringstilkoblinger.

## Bruk

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Speiler hver protokollramme etter oppstartspakken.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriver tilbake umiddelbart når ingen lesinger er ventende, og unngår dermed forsinket ACK.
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

For kjøremiljøer med flere kjerner, bruk `#[hio::main(core_cnt = 2, mode = "each")]`; hver kjerne kjører den samme binde-logikken for å dele adressen. Se `examples/echo.rs` for et komplett eksempel.

## API

### Lytting

- `Listener::bind_tcp`: binder TCP via `bind_reused`; flere kjerner kan binde samme adresse.
- `Listener::bind_uds`: binder en Unix-domene sokkel; `uds_path(port)` gir PostgreSQLs standardsti.
- `Listener::accept`: godkjenner en tilkobling og fullfører `SSLRequest`/TLS-forhandling ved behov, og returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: håndterer hver økt direkte; samtidige økter sendes jevnt fordelt til `anydb_net::CoreServer`.
- `NetCfg`: konfigurerer rammekanaler, TLS, `TlsMode`, avbrytingsruting, oppstartstidsavbrudd og `TCP_NODELAY` (aktivert som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarer til henholdsvis `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, og er alle deaktivert som standard – hvis backenden ikke støtter et alternativ, registreres en feilsøkningslogg uten å avbryte godkjenninger; `effective_tls_mode` rapporterer den faktiske håndhevningspolicyen.
- Lytterne setter ikke `SO_RCVBUF`/`SO_SNDBUF`; mottaks- og sendebuffer overlates til kjernens automatiske regulering.

### Sesjoner

- `Conn::read_startup`: leser oppstartspakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typisert ramme-I/O.
- `PgStream::buffered_in`: antall forespørselsbyte som er bufferet men ennå ikke konsumert.
- `PgStream::pending_out`: antall svarbyte som venter på utleding.
- `Conn::into_idle` / `Conn::from_idle`: dehydrerer og gjenoppretter inaktive tilkoblinger; `PgStream::into_idle` returnerer `Error::IdleWouldBlock` når sende- eller mottaksbuffer fortsatt er til stede.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ren tekst, blandet og påkrevd TLS; `Require` nekter ren tekst-oppstart og avbildes til `28000`.
- `TlsSource::pem` / `der`: kilde for sertifisat, støtter PEM-filer eller DER som genereres ved kjøretid.
- `TlsAcceptorSlot::new` / `with_pool`: oppretter en akseptor for denne kjernen, deler en bufferpool.
- `TlsAcceptorSlot::reload` / `install`: laster inn på nytt eller erstatter sertifikatet.
- `TlsAcceptorSlot::arm_reload`: automatisk varm erstatning ved SIGHUP.

### Avbrudd og nedstenging

- `CancelReq`: en faststørrelse POD som bærer en pid, nøkkellengde og en 256-bytters nøkkelbuffer; `new` validerer 4 til 256 byte, `secret_slice` returnerer den gyldige prefixen.
- `CancelHub::new`: oppretter en låsfri innboks for hver kjerne.
- `CancelHub::pid_for` / `owner_of` / `route`: allokerer, lokalisere og ruter en komplett `CancelReq` etter pid; `route_u32` er kompatibel med eldre null-nøkkelkall.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrerer en sesjon på denne kjernen med konstant tidsvalidering; poster lagrer bare en 16-bytters MAC; `register_u32` er kompatibel med eldre kall.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: avleder statløst en `CancelKey` fra `pid`, `conn_epoch` og protokollversjon; inaktive sesjoner trenger ikke å lagre nøkkler.
- `is_ktls_close_notify`: oppdager `EIO` ved kTLS-seksjonsgrenser.
- `serve_cancel`: forbruker avbruddsforespørsler på kjernen der sesjonen befinner seg; valideringsfeil utløser ikke `AbortToken`.
- `Shutdown`: kloner den delte SIGINT/SIGTERM-låsen og nedstengingsutbrudet; `wait` blokkerer hendelsesstyrt, `trigger` initieres manuelt.

### Klient

- `connect_tcp`: Happy Eyeballs v2, løser opp vertsnavnet for dual-stack først, så veksler mellom tilkoblinger.
- `connect_uds`: kobler til et lokalt sokkel.
- `dial`: velger jevnt basert på `Endpoint`.
- `ReplCfg`, `PgReplClient`: starter med `replication=database`, SCRAM-SHA-256-autentisering, valgfritt TLS i brukerområdet (uten uttrekk av nøkler); `start_replication` sender `START_REPLICATION` og forbruker inntil `CopyBothResponse`, deretter utveksles `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` lar andre replikasjonskommandoer gjenbruke samme rammekanal.

## Høydepunkter i designet

Lesebuffere leies fra `BufPool`: den første blokken er fast på 4 KiB, og når en ramme ankommer innen én eller to lesninger, lånes den direkte uten kopiering per ramme. Rammer som overskrider poolens 64 KiB-grensen faller tilbake til en haugbuffer, der kapasiteten dobles basert på gjeldende størrelse og lesninger tar amortisert O(n); etter full forbruk frigis buffere som overskrider 4 lesningsblokker. Skrivbuffere returneres umiddelbart etter utskrivning, og inaktive tilkoblinger holder ingen brukerområde-buffere.

Skrivene samles per ramme. Når en samling overskrider den første segmentets kapasitet, åpnes et andre segment i stedet for å kopiere hele første segment til en større buffer; utskrivning overleverer begge segmentene til en enkelt `writev` via `hio_buf::IoPair`, så pipelinede svar gir typisk ett systemkall.

TLS-konfigurasjoner holdes av rustls bak en `Arc` – den eneste delt grensen i denne crate-en; etter at en tilkobling er etablert, beholder hver kjerne kun `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Avbrytesøknader kan lande på enhver kjerne; `CancelHub` velger en innboks kun basert på pid og introduserer ingen lås. Mål-kjernen validerer en 16-bytters MAC eller avledet nøkkel ved hjelp av konstant tidsammenligning, og først etter validering varsler denne kjernens `AbortSource` sesjonen.

Direkte TLS bruker `MSG_PEEK` for å utforske ett byte uten å forbruke mottaks køen; håndtrykk, autentisering og replikasjonsrammer gjenbruker alle samme `PgStream` og bufferpool per kjerne.

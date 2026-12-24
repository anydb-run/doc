# anydb_pg_net

anydb sitt nettverkstilgangslag: Hver hio-arbeidskjerne lytter uavhengig etter TCP- og Unix-domene-socketer, fullfører PostgreSQL-startforhandling og TLS-oppgradering, og tilbyr gjenbrukbare rammebaserte strømmer, kjerneoverskridende avbrytingsruting samt elegant nedstenging.

En enkeltkjernedriftstid basert på [hio](https://atomgit.com/net3/hio); den varme veien deler ingen tilstand mellom tråder. Nedstenging styres av signallytting og kringkasting av nullbuffer-lukking – uten behov for periodisk polling.

## Funksjoner

- Hver kjerne lytter etter samme TCP-adresse via `bind_reused`; kjernen fordeler tilkoblingene til køene til de enkelte kjernene. Samme grensesnitt støtter også lokale socketer av typen `/tmp/.s.PGSQL.<port>`.
- Startpakken godtar alle minorversjoner av hovedversjon 3; minorversjoner over 3.2 overlates til serveren for tilbakestilling, som sender `NegotiateProtocolVersion`. Transportlaget avslår ikke på forhånd.
- `SSLRequest` oppgraderes på stedet til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); tilkoblingen deler bufferpoolen `NetCore::shared_pool()` mellom kjernene.
- Når første byte er `0x16`, er det direkte TLS (`sslnegotiation=direct`): Først foretas en peek, slik at disse byteene beholdes i kjernens mottakskø; TLS-laget leser ClientHello direkte, uten å måtte sammenføye et prefiks eller vente på `SSLRequest`.
- Når `hio`-funksjonen `tls` aktiveres, går trafikken gjennom kTLS: Etter at håndteringen er fullført, overføres trafikknøkkelen til kjernen, og TLS-tilstanden i brukermodus nullstilles; `-EIO` som kjernen rapporterer ved rekordgrenser (motpartens `close_notify`), normaliseres til en ren EOF.
- `NetCfg::tls_mode` tilbyr `Disabled`, `Allow` og `Require`: Når det ikke er konfigurert noe sertifikat, nedgraderes `Allow` til `Disabled`, slik at oppstart uten sertifikater støttes; for klartekst-`StartupMessage` returnerer `Require` SQLSTATE `28000`.
- TLS-sertifikater kan varmt skiftes ut per kjerne via `TlsAcceptorSlot`; SIGHUP utløser gjenlesing av filene, mens pågående håndteringer fortsetter med det gamle sertifikatet.
- `PgStream` låner bare én 4 KiB-blokk fra bufferpoolen ved første lesing; vanlige rammes kopieres ikke. Når den er inaktiv, inneholder den ingen lese- eller skrivebuffer; inaktiv ventetid omslutter bare `AsyncReadable::readable()`, og timeout avbryter ikke pågående `io.read`.
- Både klartekst- og kTLS-tilkoblinger kan tørkes ut til `IdleState` via `into_idle` og parkeres i `hio::idle::IdleTcpSet`; `from_idle` gjenopptar senere lesing og returnerer `WouldBlock` dersom det fortsatt finnes bytes i bufferen. Første klartekstlesing går gjennom `recv_managed()`.
- `CancelHub` ruter `CancelReq` til øktens kjerne ved hjelp av `pid % core_cnt`; `CancelRegistry` lagrer bare en 16-byte MAC med nøkkel, mens `derive_cancel_secret` derivere nøkkelen statisk fra `pid`, tilkoblingsgenerasjon og protokollversjon.
- `Shutdown` vekkes av `watch_shutdown_with` og kringkastingen fra `hio::chan`; `wait()` bruker ikke noe pollingintervall.
- Klienten har standardisert oppringingslogikken for `connect_tcp` (Happy Eyeballs v2) og `connect_uds`; `PgReplClient` tilbyr en utgående logisk replikeringstilkobling.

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
    // Skriv tilbake umiddelbart når det ikke finnes data å lese, for å unngå forsinkede bekreftelser.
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

For driftstider med flere kjerner, bruk `#[hio::main(core_cnt = 2, mode = "each")]`; hver kjerne utfører samme bindingslogikk for å dele adressen. Se `examples/echo.rs` for et komplett eksempel.

## API

### Lytting

- `Listener::bind_tcp`: Binder TCP via `bind_reused`; flere kjerner kan binde seg til samme adresse.
- `Listener::bind_uds`: Binder en Unix-domene-socket; `uds_path(port)` genererer PostgreSQLs standardsti.
- `Listener::accept`: godkjenner en tilkobling og fullfører `SSLRequest`/TLS-forhandling ved behov, og returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: Behandler øktene i rekkefølge; samtidige økter fordeles samlet til `anydb_net::CoreServer`.
- `NetCfg`: Konfigurerer rammekanaler, TLS, `TlsMode`, avbrytingsruting, start-timeout og `TCP_NODELAY` (aktivert som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarer henholdsvis til `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, og er alle deaktivert som standard – dersom backenden ikke støtter et alternativ, logges det bare en feilsøkningsmelding uten at tilkoblingsmottaket avbrytes; `effective_tls_mode` rapporterer den faktisk gjeldende strategien.
- Lytteren setter ikke `SO_RCVBUF`/`SO_SNDBUF`; mottaks- og sendebuffere overlates til kjernens automatiske justering.

### Sesjoner

- `Conn::read_startup`: Leser startpakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O for rammes med type.
- `PgStream::buffered_in`: Antall innkommende bytes som er buffret, men ennå ikke behandlet.
- `PgStream::pending_out`: Antall svarbytes som venter på å bli skrevet ut.
- `Conn::into_idle` / `Conn::from_idle`: Henter ut og gjenoppretter tilstanden til en inaktiv tilkobling; dersom det fortsatt finnes resterende data i sende- eller mottaksbufferen, returnerer `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartekst, blandet modus og obligatorisk TLS; `Require` avslår klartekstoppstart og mappes til `28000`.
- `TlsSource::pem` / `der`: kilde for sertifisat, støtter PEM-filer eller DER som genereres ved kjøretid.
- `TlsAcceptorSlot::new` / `with_pool`: Oppretter en TLS-akseptor for denne kjernen og deler en bufferpool.
- `TlsAcceptorSlot::reload` / `install`: Laster inn sertifikater på nytt eller erstatter dem.
- `TlsAcceptorSlot::arm_reload`: Automatisk varm utskifting ved mottak av SIGHUP.

### Avbryting og nedstenging

- En POD med fast størrelse som inneholder pid, nøkellengde og en 256-byte nøkkelbuffer; `new` validerer 4–256 byte, og `secret_slice` returnerer det gyldige prefikset.
- `CancelHub::new`: Oppretter en låsfri innboks for hver kjerne.
- `CancelHub::pid_for` / `owner_of` / `route`: Tildeler, lokaliserer og ruter en komplett `CancelReq` basert på pid; `route_u32` er kompatibel med eldre anrop uten nøkkel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrerer en økt på den aktuelle kjernen med validering i konstant tid; postene lagrer bare en 16-byte MAC; `register_u32` er kompatibel med eldre anrop.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Avleder en `CancelKey` tilstandsfritt fra `pid`, `conn_epoch` og protokollversjonen; inaktive økter trenger ikke å lagre nøkler.
- `is_ktls_close_notify`: Oppdager `EIO` ved kTLS-postgrenser.
- `serve_cancel`: Behandler avbrytingsforespørsler på kjernen der økten befinner seg; mislykket validering utløser ikke `AbortToken`.
- Kloner en delt SIGINT/SIGTERM-sperring og en nedstengingsutsendelse; `wait` blokkerer hendelsesdrevet, mens `trigger` utløses manuelt.

### Klient

- `connect_tcp`: Happy Eyeballs v2 – først løses vertsnavnet opp for å støtte begge stakkene, deretter opprettes forbindelsene vekselvis.
- `connect_uds`: Oppretter forbindelse til en lokal sokkel.
- Jevn fordeling basert på `Endpoint`.
- Starter med `replication=database` og bruker SCRAM-SHA-256-autentisering, med valgfri TLS i brukerområde (uten nøkkeluttrekking); `start_replication` sender `START_REPLICATION` og leser inntil `CopyBothResponse`, hvoretter `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate` utveksles; `stream_mut` gjør det mulig for andre replikeringskommandoer å gjenbruke samme rammekanal.

## Hovedtrekk ved utformingen

Lesebuffere leies fra `BufPool`: Den første blokken har en fast størrelse på 4 KiB; dersom rammen kommer innen én eller to lesinger, lånes den direkte uten kopiering per ramme. Rammer som overstiger poolens øvre grense på 64 KiB, går over til en haugbuffer med doblende kapasitet basert på gjeldende størrelse, med en amortisert lesekompleksitet på O(n); når bufferten er fullstendig forbrukt, frigjøtes buffere som overstiger fire leseblokker. Skrivebuffere returneres umiddelbart etter oppdatering, og inaktive forbindelser beholder ingen buffere i brukerområde.

Skriving samles i partier per ramme. Når et parti overstiger kapasiteten til det første segmentet, opprettes et andre segment i stedet for å kopiere hele det første til en større buffer. Ved oppdatering overleveres begge segmentene via `hio_buf::IoPair` til én enkelt `writev`, slik at pipelinede svar vanligvis bare krever ett systemanrop.

TLS-konfigurasjonen holdes av rustls i en `Arc` – dette er den eneste delen som deles på tvers av grenser i denne crate-en. Etter at forbindelsen er opprettet, beholder hver kjerne bare en `Rc<TlsAcceptor>` og en `Rc<BufPool>`.

Avbrytingsforespørsler kan havne på hvilken som helst kjerne. `CancelHub` velger innboksen utelukkende basert på pid, uten å innføre noen lås. Målkjernen validerer den 16-byte MAC-en eller den avledede nøkkelen ved hjelp av en sammenligning i konstant tid, og økten varsles først via `AbortSource` på den kjernen etter at valideringen har lyktes.

Direkte TLS bruker `MSG_PEEK` til å undersøke én enkelt byte uten å forbruke den mottatte køen. Håndtrykk, autentisering og replikeringsrammer gjenbruker alle den samme `PgStream`-en og den samme bufferpoolen per kjerne.

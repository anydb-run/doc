# anydb_pg_net

Nettverkstilgangslaget i anydb: Hver hio-arbeidskjerne lytter uavhengig etter TCP- og Unix-domain-sockets, fullfører PostgreSQL-startforhandling og TLS-oppgradering, og tilbyr gjenbrukbare rammestrømmer, kjerneoverskridende avbrytingsruting og elegant nedstenging.

Enkjernedriften basert på [hio](https://atomgit.com/net3/hio) deler ikke tilstand mellom tråder i varmpathen. Nedstenging styres av signalovervåking og kringkasting av nullbuffer-lukking, uten tidsstyrt polling.

## Funksjoner

- Hver kjerne bruker `bind_reused` til å lytte på samme TCP-adresse, og kjernen fordeler forbindelsene mellom kjernenes køer. Samme grensesnitt støtter også lokale sockets i formatet `/tmp/.s.PGSQL.<port>`.
- Startpakken godtar alle minorversjoner av hovedversjon 3. Minorversjoner høyere enn 3.2 overlates til serveren for nedgradering, som sender `NegotiateProtocolVersion`; transportlaget avslår dem ikke på forhånd.
- `SSLRequest` oppgraderes på stedet til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), og forbindelsen deler buferpoolen `NetCore::shared_pool()` til kjernen.
- Når første byte er `0x16`, behandles forbindelsen som direkte TLS (`sslnegotiation=direct`): Først foretas en peek-undersøkelse, byteene holdes i kjernens mottakskø, og TLS-laget leser ClientHello direkte uten å måtte sette sammen et prefiks eller vente på `SSLRequest`.
- Når `hio`-funksjonen `tls` er aktivert, brukes kTLS: Når håndtrykket er fullført, overleveres trafikknykkelen til kjernen, og TLS-tilstanden i brukermodus nullstilles; `-EIO` (motpartens `close_notify`) som kjernen rapporterer ved rekordgrenser, normaliseres til vanlig EOF.
- `NetCfg::tls_mode` tilbyr `Disabled`, `Allow` og `Require`: Når det ikke er konfigurert noe sertifikat, nedgraderes `Allow` til `Disabled`, slik at oppstart uten sertifikat er mulig; `Require` returnerer SQLSTATE `28000` for klartekst-`StartupMessage`.
- TLS-sertifikater byttes ut varmt på én kjerne via `TlsAcceptorSlot`; SIGHUP utløser gjenlesing av filen, mens pågående håndtrykk fortsetter med det gamle sertifikatet.
- `PgStream` leier bare inn en 4 KiB-blokk fra bufreringspoolen ved første lesing; normale rammer kopieres ikke. Når strømmen er inaktiv, holdes verken inndata- eller utdataminner; inaktivitetsventingen omslutter bare `AsyncReadable::readable()`, og et tidsavbrutt opphever ikke en pågående `io.read`.
- Klartekst- og kTLS-tilkoblinger kan tørkes ut til `IdleState` med `into_idle` og parkeres i `hio::idle::IdleTcpSet`; `from_idle` gjenopptar videre lesing, og dersom det fortsatt finnes bufrerte byteer, returneres `WouldBlock`. Første lesing av klartekst går via `recv_managed()`.
- `CancelHub` dirigerer `CancelReq` til kjernen der økten befinner seg ved hjelp av `pid % core_cnt`; `CancelRegistry` lagrer bare en 16 bytes keyed MAC, og `derive_cancel_secret` kan utlede nøkler statløst basert på `pid`, tilkoblingsgenerasjon og protokollversjon.
- `Shutdown` vekkes av `watch_shutdown_with` og lukkeavkrysningen i `hio::chan`; `wait()` bruker ingen pollingsperiode.
- Klientene bruker enhetlig `connect_tcp` (Happy Eyeballs v2) og `connect_uds` for oppringing; `PgReplClient` tilbyr utgående logiske replikeringstilkoblinger.

## Bruk

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo-respond på hver protokollramme etter startpakken.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv tilbake umiddelbart når det ikke er noen avventende leseforespørsler, for å unngå forsinket ACK.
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

Ved kjøring på flere kjerner brukes `#[hio::main(core_cnt = 2, mode = "each")]`; hver kjerne trenger bare å utføre den samme bindingslogikken for å gjenbruke adressen. Se `examples/echo.rs` for et komplett eksempel.

## Grensesnitt

### Lytting

- `Listener::bind_tcp`: `bind_reused` binder TCP, og flere kjerner kan binde seg til samme adresse.
- `Listener::bind_uds`: Bander et Unix-domene-socket; `uds_path(port)` gir standardstien til PostgreSQL.
- `Listener::accept`: Godtar tilkoblinger og fullfører ved behov `SSLRequest`/TLS-forhandling, returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: Behandler hver økt innebygd; samtidige økter overlates enhetlig til `anydb_net::CoreServer` for planlegging.
- `NetCfg`: Konfigurerer rammekanaler, TLS, `TlsMode`, avbrytingsdirigering, oppstartstidsavbrutt og `TCP_NODELAY` (aktivert som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` avbildes henholdsvis til `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, deaktivert som standard, og dersom backenden ikke støtter alternativene, logges det bare i feilsøkingsloggen uten å avbryte mottak; `effective_tls_mode` angir den faktiske gjennomføringsstrategien.
- Lytteren setter ikke `SO_RCVBUF`/`SO_SNDBUF`, men overlater mottaks- og sendebufringen til kjernens automatiske justering.

### Økter

- `Conn::read_startup`: Lese startpakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Typebestemt rammelesing og -skriving.
- `PgStream::buffered_in`: Antall bufrerte, men ikke forbrukte forespørselsbyte.
- `PgStream::pending_out`: Antall svarsbyte som venter på flush.
- `Conn::into_idle` / `Conn::from_idle`: Tørking ut og gjenoppretting av inaktive tilkoblinger; `PgStream::into_idle` returnerer `Error::IdleWouldBlock` dersom det fortsatt finnes mottaks- eller sendebuffer.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartekst, blandet og tvungen TLS; `Require` avslår klartekstoppstart og avbildes til `28000`.
- `TlsSource::pem` / `der`：Sertifikatkilden, støtter PEM-filer eller DER som genereres under kjøring.
- `TlsAcceptorSlot::new` / `with_pool`：Oppretter en acceptor for denne kjernen og deler bufferpoolen.
- `TlsAcceptorSlot::reload` / `install`：Laster sertifikatene på nytt eller erstatter dem.
- `TlsAcceptorSlot::arm_reload`：Automatisk varmt bytte ved SIGHUP.

### Avbrytelse og nedstenging

- `CancelReq`：POD med fast størrelse, inneholder pid, nøkellengde og en nøkkelbuffer på 256 byte; `new` validerer 4 til 256 byte, `secret_slice` henter det gyldige prefikset.
- `CancelHub::new`：Oppretter en låsfri innboks for hver kjerne.
- `CancelHub::pid_for` / `owner_of` / `route`：Tildeler, lokaliserer og ruter en komplett `CancelReq` basert på pid; `route_u32` er kompatibel med eldre anrop uten nøkkel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Registrerer økter for denne kjernen og utfører konstant tidsvalidering; postene lagrer bare en MAC på 16 byte; `register_u32` er kompatibel med eldre anrop.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Avleder en `CancelKey` uten tilstand ut fra `pid`, `conn_epoch` og protokollversjon; inaktive økter trenger ikke lagre nøkler.
- `is_ktls_close_notify`：Gjenkjenner `EIO` ved kTLS-registegrenser.
- `serve_cancel`：Behandler avbrytelsesforespørsler på kjernen der økten befinner seg; mislykket validering utløser ikke `AbortToken`.
- `Shutdown`：Kloner en delt SIGINT/SIGTERM-sperring og en utslukkingssending; `wait` venter hendelsesdrevet, mens `trigger` utløses manuelt.

### Klient

- `connect_tcp`：Happy Eyeballs v2; navnet løses først i begge stakkene, deretter konkurreres forbindelsene vekselvis.
- `connect_uds`：Oppretter forbindelse til en lokal sokkel.
- `dial`：Velger enhetlig basert på `Endpoint`.
- `ReplCfg`、`PgReplClient`：Startes med `replication=database` og autentiseres med SCRAM-SHA-256; TLS i brukertilstand kan velges, men nøkkeluttrekking aktiveres ikke. `start_replication` sender `START_REPLICATION` og leser inntil `CopyBothResponse`, deretter sendes og mottas `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` gjør at andre replikeringskommandoer kan gjenbruke samme rammekanal.

## Sentrale designpunkter

Lesebuffere leies fra `BufPool`: første blokk er fast på 4 KiB. Når en ramme ankommer innen én eller to lesinger, lånes den direkte uten kopiering per ramme. Rammer som overstiger puljens grense på 64 KiB, går over til en heapbuffer som dobles i kapasitet etter gjeldende størrelse; lesingen er amortisert O(n). Fullstendig konsumerte buffere som overstiger fire leseblokker blir frigjort, skrivebuffere returneres umiddelbart etter flush, og inaktive forbindelser bruker ingen buffere i brukertilstand.

Skrivesiden samler data i partier per ramme. Når et parti overstiger kapasiteten til første segment, åpnes et andre segment, og første segment kopieres ikke lenger i sin helhet til en større buffer. Ved flush overleveres de to segmentene som en `hio_buf::IoPair` til én `writev`, slik at en typisk pipeline-respons bare krever ett systemkall.

TLS-konfigurasjonen holdes av rustls som en `Arc`; dette er den eneste delte grensen i denne crate-en. Etter at forbindelsen er opprettet, beholder hver kjerne bare `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Avbrytelsesforespørsler kan havne på hvilken som helst kjerne. `CancelHub` velger bare innboksen basert på pid, uten å innføre låser. Målkjernen validerer en MAC på 16 byte eller en avledet nøkkel med en konstant tidssammenligning; først etter godkjenning varsles økten av `AbortSource` på den aktuelle kjernen.

Direkte TLS bruker `MSG_PEEK` til å sonde bare én byte uten å forbruke noe i mottakskøen. Håndtrykk, autentisering og replikeringsrammer gjenbruker alle den samme `PgStream`-instansen og den kjernebaserte bufferpuljen.

# anydb_pg_net

Nettverkstilgangslaget i anydb: Kvar hio-arbeidskjerne lyttar uavhengig etter TCP- og Unix-områdesokkatar, fullfører PostgreSQL-startforhandlingar og TLS-oppgradering, og tilbyr gjenbrukbare rammestraumar, kjernoverskridande avbrotstyring og elegant nedstenging.

I den einekjernebaserte køyretida til [hio](https://atomgit.com/net3/hio) deler ikkje den varme stien tilstand mellom trådar. Nedstenginga drivast av signalwatch og ein nullbuffra stengingskringkasting, utan tidsstyrt polling.

## Funksjonar

- Kvar kjerne nyttar `bind_reused` til å lytte på same TCP-adresse, og kjernen fordeler samborda mellom kjarnrekka; same grensesnitt støttar òg lokale sokkatar i forma `/tmp/.s.PGSQL.<port>`.
- Startpakken godtek alle minorversjonar av hovudversjon 3; minorversjonar høgare enn 3.2 blir sendte vidare til tenaren for nedgradering og sending av `NegotiateProtocolVersion`. Transportlaget nektar ikkje sambandet på førehand.
- `SSLRequest` blir oppgradert på staden til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), og sambandet deler bufferbassenget `NetCore::shared_pool()` til denne kjerna.
- Når første byte er `0x16`, blir sambandet handsama som direkte TLS (`sslnegotiation=direct`): Først blir det gjort ein peek-sondering, bytea verdsn i mottakskøen til kjernen, og TLS-laget les ClientHello direkte, utan å måtte setje saman eit prefiks eller vente på `SSLRequest`.
- Når `tls`-funksjonen i `hio` er aktivert, blir kTLS brukt: Etter at handskakinga er fullført, blir trafikknykkelen overlevert til kjernen, og TLS-tilstanden i brukarrommet blir nullstilt. `-EIO` som kjernen melder ved rekordgrenser (motparten sin `close_notify`), blir normalisert til vanleg EOF.
- `NetCfg::tls_mode` tilbyr `Disabled`, `Allow` og `Require`: Når det ikkje er konfigurert noko sertifikat, blir `Allow` nedgradert til `Disabled`, slik at tenaren kan startast utan sertifikat; `Require` svarar med SQLSTATE `28000` på klartekst-`StartupMessage`.
- TLS-sertifikat skiftast ut på varmt hald i éin kjerne via `TlsAcceptorSlot`. SIGHUP utløyser ei ny lesing av filene, medan pågåande handskakingar held fram med det gamle sertifikatet.
- `PgStream` leiger først ein blokk på 4 KiB frå bufferbassenget ved den første lesinga; vanlege ramar blir ikkje kopierte. Når straumen er ledig, held han ikkje på lese- eller skrivebufferar. Ledigventinga omfattar berre `AsyncReadable::readable()`, og timeout avbryt ikkje ein pågåande `io.read`.
- Klartekst- og kTLS-samband kan tørkast ut til `IdleState` med `into_idle` og parkerast i `hio::idle::IdleTcpSet`; `from_idle` tek opp att lesinga, og dersom det framleis finst bufferbyte, blir `WouldBlock` returnert. Den første lesinga av klartekst går via `recv_managed()`.
- `CancelHub` dirigerer `CancelReq` til kjerna der økta ligg, basert på `pid % core_cnt`; `CancelRegistry` lagrar berre ein 16-byte keyed MAC, og `derive_cancel_secret` kan generere nøkkelen tilstandslaust ut frå `pid`, sambandsgenerasjon og protokollversjon.
- `Shutdown` blir vekt av `watch_shutdown_with` og stengingskringkastinga frå `hio::chan`; `wait()` nyttar ikkje noko pollingintervall.
- Klientar nyttar einsarta `connect_tcp` (Happy Eyeballs v2) og `connect_uds` til oppringing; `PgReplClient` tilbyr utgåande samband for logisk replikering.

## Bruk

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo kvar protokollramme etter startpakken.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv tilbake straks det ikkje finst ventande leseforespurnader, for å unngå forseinka ACK.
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

I fleirkjernedrift nyttar ein `#[hio::main(core_cnt = 2, mode = "each")]`; kvar kjerne køyrer den same bindingslogikken og kan då dele same adresse. Sjå `examples/echo.rs` for eit fullstendig døme.

## Grensesnitt

### Lytting

- `Listener::bind_tcp`: Bind TCP med `bind_reused`; fleire kjerner kan binde same adresse.
- `Listener::bind_uds`: Bind ein Unix-områdesokkel; `uds_path(port)` gjev standardstien til PostgreSQL.
- `Listener::accept`: Ta imot samband og fullfør ved behov `SSLRequest`/TLS-forhandlingar; returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: Handsam kvar økt innebygd; samtidige økter blir koordinerte av `anydb_net::CoreServer`.
- `NetCfg`: Konfigurerer rammekanalar, TLS, `TlsMode`, avbrotstyring, start-timeout og `TCP_NODELAY` (aktivert som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarar til høvesvis `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, deaktiverte som standard; dersom backenden ikkje støttar eit alternativ, blir det berre logga for feilsøking utan at mottakinga blir avbroten; `effective_tls_mode` gjev den faktiske strategien som blir brukt.
- Lyttinga set ikkje `SO_RCVBUF`/`SO_SNDBUF`, men overlèt mottaks- og sendebuffrane til automatisk optimalisering av kjernen.

### Økter

- `Conn::read_startup`: Les startpakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Typebasert lesing og skriving av ramar.
- `PgStream::buffered_in`: Talet på buffererte, men ikkje konsumerte byte frå forespurnader.
- `PgStream::pending_out`: Talet på svarbyte som ventar på flush.
- `Conn::into_idle` / `Conn::from_idle`: Tørk ut og gjenopprett ledige samband; `PgStream::into_idle` returnerer `Error::IdleWouldBlock` dersom det framleis finst inngåande eller utgåande bufferar.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartekst, blanda TLS og påkravd TLS; `Require` nektar klartekst-start og svarar med `28000`.
- `TlsSource::pem` / `der`：Sertifikatkjelde som støttar PEM-filer eller DER generert under køyring.
- `TlsAcceptorSlot::new` / `with_pool`：Opprettar ein acceptor for denne kjernen og deler bufferpoolen.
- `TlsAcceptorSlot::reload` / `install`：Leser sertifikata på nytt eller erstattar dei.
- `TlsAcceptorSlot::arm_reload`：Automatisk varmt bytte ved SIGHUP.

### Avbryting og nedstenging

- `CancelReq`：POD med fast storleik som bærer pid, nøkkellengd og ein 256 bytes nøkkelbuffer; `new` validerer 4 til 256 byte, medan `secret_slice` tek det gyldige prefikset.
- `CancelHub::new`：Opprettar ein låsfri innboks for kvar kjerne.
- `CancelHub::pid_for` / `owner_of` / `route`：Tildeler, lokaliserer og ruter ein heil `CancelReq` etter pid; `route_u32` er bakkompatibel med gamle kall utan nøkkel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Registrering og validering med konstant tid for økter på denne kjernen; postane lagrar berre ein 16-byte MAC; `register_u32` er bakkompatibel med gamle kall.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Utan tilstand utleier ein `CancelKey` frå `pid`, `conn_epoch` og protokollversjon; ledige økter treng ikkje lagre nøkkelen.
- `is_ktls_close_notify`：Identifiserer `EIO` som markerer grenser mellom kTLS-postar.
- `serve_cancel`：Behandlar avbrytingsforespurnader på kjernen der økta ligg; valideringsfeil utløyser ikkje `AbortToken`.
- `Shutdown`：Klonar den delte SIGINT/SIGTERM-sperringa og stengingsutsendinga; `wait` ventar hendingstyrt, medan `trigger` utløyser det manuelt.

### Klient

- `connect_tcp`：Happy Eyeballs v2, der namnet først blir oppløyst for begge stakkane og deretter kjempar dei vekslande i kappløp.
- `connect_uds`：Oppkalling til ein lokal sokkel.
- `dial`：Vel einade ut frå `Endpoint`.
- `ReplCfg`, `PgReplClient`: Startar med `replication=database` og SCRAM-SHA-256-autentisering, med valfri TLS i brukarmodus (utan aktivert nøkkelhenting); `start_replication` sender `START_REPLICATION` og les inntil `CopyBothResponse`, og sender og tek deretter imot `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` gjer at andre replikeringskommandoar kan gjenbruke den same rammekanalen.

## Sentrale designval

Lesebuffere blir leigde frå `BufPool`: Det første blokket er fast på 4 KiB, og når ei ramme kjem inn innan éin eller to lesingar, blir han lånt direkte utan kopiering per ramme. Rammer som overstig poolgrensa på 64 KiB, går over til ein heapbuffer som doblar kapasiteten ut frå den noverande storleiken, med amortisert O(n)-lesing. Når bufferar som overstig fire leseblokkar, er heilt brukte opp, blir dei frigjevne; skrivebuffere blir leverte tilbake straks etter flush, og ledige samband tek ikkje opp bufferar i brukarmodus.

Skrivesida samler data i batchar per ramme. Når ein batch overstig kapasiteten til det første segmentet, blir eit andre segment opna, og det første segmentet blir ikkje kopiert som heilskap til ein større buffer. Ved flush overleier `hio_buf::IoPair` dei to segmenta til eitt `writev`-kall, og respons i pipeline fører vanlegvis berre til eitt systemkall.

TLS-konfigurasjonen blir halden av rustls som ein `Arc`, og dette er den einaste delte grensa i denne crate-en; etter at sambandet er oppretta, held kvar kjerne berre på ein `Rc<TlsAcceptor>` og ein `Rc<BufPool>`.

Avbrytingsforespurnader kan hamne på kva som helst kjerne, og `CancelHub` vel berre innboks ut frå pid utan å innføre lås. Målkjernen validerer ein 16-byte MAC eller ein utleidd nøkkel med samanlikning i konstant tid, og først etter godkjenning varslar `AbortSource` på denne kjernen økta.

Direkte TLS brukar `MSG_PEEK` til berre å sonde éin byte utan å tære på mottakskøen; handtrykk, autentisering og replikeringsrammar gjenbrukar alle den same `PgStream`-instansen og den kjernebaserte bufferpoolen.

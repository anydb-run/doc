# anydb_pg_net

Nettilgangslaget til anydb: kvar hio-arbeidskjerne lyttar uavhengig på TCP- og Unix-domeneuttak, fullfører oppstartsforhandlingane for PostgreSQL og TLS-oppgraderinga, og tilbyr gjenbrukbare innramma straumar, kjerneoverskridande avbrotstyring og grasiøs nedstenging.

Eit enklejerne-runtime basert på [hio](https://atomgit.com/net3/hio); dei varme baneane deler ingen tilstand mellom trådar. Nedstenginga blir driven av signalvakter og ei kringkasting av lukking utan bufferar – ingen periodisk polling.

## Funksjonar

- Kvar kjerne lyttar på same TCP-adresse via `bind_reused`; kjernen fordelar sambindingane til kjerneviske køar. Same grensesnitt støttar òg lokale uttak av typen `/tmp/.s.PGSQL.<port>`.
- Oppstartspakken godtek alle mindre versjonar av hovudversjon 3; mindre versjonar over 3.2 blir handsama vidare til tenaren for fallback, som sender `NegotiateProtocolVersion`. Transportlaget avviser ikkje tidleg.
- `SSLRequest` blir oppgradert på staden til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); sambindingane deler den kjerneviske bufferpoolen `NetCore::shared_pool()`.
- Når den første byteen er `0x16`, er direkte TLS (`sslnegotiation=direct`) gjeldande: ein kikkar først, slik at byteane verdar i mottaks køen til kjernen; TLS-laget les ClientHello direkte utan å sy saman prefiks eller vente på `SSLRequest`.
- Når `tls`-funksjonen i `hio` er aktivert, går trafikken gjennom kTLS: når handskakinga er fullfør, blir trafikknyklane handsama vidare til kjernen, og TLS-tilstanden i brukarrommet blir nullstilt; `-EIO` som kjernen rapporterer ved rekordgrenser (peer `close_notify`), blir normalisert til ein rein EOF.
- `NetCfg::tls_mode` tilbyr `Disabled`, `Allow` og `Require`: når det ikkje er konfigurert noko sertifikat, blir `Allow` nedgradert til `Disabled`, noko som gjer mogleg oppstart utan sertifikat; `Require` returnerer SQLSTATE `28000` for ein `StartupMessage` i klartekst.
- TLS-sertifikat blir varmtbytte per kjerne via `TlsAcceptorSlot`; SIGHUP utløyser ei ny lesing av fila, medan pågåande handskakingar held fram med det gamle sertifikatet.
- `PgStream` lånar berre ein 4 KiB-blokk frå bufferpoolen ved den første lesinga; vanlege ramar blir ikkje kopierte. Ingen lese- eller skrivebufferar blir haldne når systemet er inaktivt; den inaktive ventinga omsluttar berre `AsyncReadable::readable()`, og eit tidsavbrot avbryt ikkje ein pågåande `io.read`.
- Både sambindingar i klartekst og kTLS kan dehydrerast til `IdleState` via `into_idle` og parkerast i `hio::idle::IdleTcpSet`; `from_idle` tek opp att seinare lesingar og returnerer `WouldBlock` når det framleis finst bufrerte bytear. Den første lesinga i klartekst går gjennom `recv_managed()`.
- `CancelHub` dirigerer `CancelReq` til kjernen i økta via `pid % core_cnt`; `CancelRegistry` lagrar berre ein 16-byte MAC med nøkkel, og `derive_cancel_secret` utleier nøklar statlaust frå `pid`, tilkoplingsgenerering og protokollversjon.
- `Shutdown` blir vekst av `watch_shutdown_with` og kringkastinga ved lukking av `hio::chan`; `wait()` nyttar ikkje noko pollingsintervall.
- Klienten slår saman oppringing med `connect_tcp` (Happy Eyeballs v2) og `connect_uds`; `PgReplClient` tilbyr utgåande logiske replikeringstilkoplingar.

## Bruk

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Speglar kvar protokollramme etter startpakken.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv tilbake straks ingen lesingar står i kø, og unngår dermed forseinka ACK.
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

For køyretid med fleire kjernar, bruk `#[hio::main(core_cnt = 2, mode = "each")]`; kvar kjerne køyrer den same binde-logikken for å dele adressa. Sjå `examples/echo.rs` for eit fullstendig døme.

## API

### Lytting

- `Listener::bind_tcp`: binder TCP via `bind_reused`; fleire kjernar kan binde den same adressa.
- `Listener::bind_uds`: binder ein Unix-domene sokkel; `uds_path(port)` gir standardstien til PostgreSQL.
- `Listener::accept`: tek imot ei tilkopling og fullfører `SSLRequest`/TLS-forhandlinga ved behov, og returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: handsamar kvar økt direkte; samtidige økter blir jamt fordelte til `anydb_net::CoreServer`.
- `NetCfg`: konfigurerer rammekanalar, TLS, `TlsMode`, dirigering av kanselleringar, tidsavgrensing for oppstart og `TCP_NODELAY` (aktivert som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarar til høvesvis `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, og er alle deaktiverte som standard—dersom backenden ikkje støttar eit alternativ, blir det skrive ein feilsøkjingslogg utan at mottakinga av tilkoplingar blir avbroten; `effective_tls_mode` viser den faktiske handhevingspolicyen.
- Lyttarar set ikkje `SO_RCVBUF`/`SO_SNDBUF`; mottaks- og sendebuffrane overlètast til den automatiske tilpassinga til kjernen.

### Økter

- `Conn::read_startup`: les oppstartspakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typa ramme-I/O.
- `PgStream::buffered_in`: talet på forespurnadsbyte som er bufrerte, men enno ikkje tekne i bruk.
- `PgStream::pending_out`: talet på responsbyte som ventar på flush.
- `Conn::into_idle` / `Conn::from_idle`: dehydrer og gjenopprett inaktive samband; `PgStream::into_idle` returnerer `Error::IdleWouldBlock` når sende- eller mottaksbuffrane framleis inneheld byte.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klartekst, blanda og påkravd TLS; `Require` avviser klartekstart og kartlegg til `28000`.
- `TlsSource::pem` / `der`: sertifikatkjelde som støttar PEM-filer eller DER generert under køyring.
- `TlsAcceptorSlot::new` / `with_pool`: opprett ein akseptor for denne kjernen og del ein bufrabasseng.
- `TlsAcceptorSlot::reload` / `install`: last sertifikatet på nytt eller erstatt det.
- `TlsAcceptorSlot::arm_reload`: automatisk varmtbyte ved SIGHUP.

### Avbrot og nedstenging

- `CancelReq`: ein POD med fast storleik som inneheld ein pid, nøkkellengd og ein nøkkelbufar på 256 byte; `new` validerer 4 til 256 byte, og `secret_slice` returnerer det gyldige prefikset.
- `CancelHub::new`: opprett ein låsfri innboks for kvar kjerne.
- `CancelHub::pid_for` / `owner_of` / `route`: tildel, finn og diriger ein heil `CancelReq` etter pid; `route_u32` er kompatibel med eldre kall utan nøkkel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrer ei økt på denne kjernen med validering i konstant tid; oppføringane lagrar berre ein MAC på 16 byte; `register_u32` er kompatibel med eldre kall.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: utlei statelaust ein `CancelKey` frå `pid`, `conn_epoch` og protokollversjon; inaktive økter treng ikkje lagre nøklar.
- `is_ktls_close_notify`: oppdag `EIO` ved grensene mellom kTLS-postar.
- `serve_cancel`: handsam avbrotførespurnader på kjernen der økta held til; valideringsfeil utløyser ikkje `AbortToken`.
- `Shutdown`: klon den delte SIGINT/SIGTERM-låsen og nedstengingsvarselet; `wait` blokkerer hendingstyrt, medan `trigger` startar prosessen manuelt.

### Klient

- `connect_tcp`: Happy Eyeballs v2, løyser vertsnamnet for dual-stack først og vekslar deretter mellom sambanda.
- `connect_uds`: opprett samband til ein lokal sokkel.
- `dial`: vel jamt basert på `Endpoint`.
- `ReplCfg`, `PgReplClient`: startar med `replication=database`, SCRAM-SHA-256-autentisering og valfri TLS i brukarrømda (utan nøkkeluttrekking); `start_replication` sender `START_REPLICATION` og les inntil `CopyBothResponse`, før den utvekslar `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` gjer at andre replikeringskommandoar kan gjenbruke den same rammekanalen.

## Hovudpunkt i utforminga

Lesebuffere blir leigde frå `BufPool`: den første blokken er fastsett til 4 KiB, og når ei ramme kjem inn innan éin eller to lesingar, blir han lånt direkte utan kopiering per ramme. Rammer som overstig den 64 KiB-puljegrensa fell tilbake til ein heapbuffar, med dobling av kapasitet basert på den noverande storleiken og amortisert O(n)-lesingar; etter fullt forbruk blir buffere som overstig 4 leseblokker frigjevne. Skrivebuffere blir returnerte straks etter flush, og inaktive samband held ingen brukarrømsbuffere.

Skriv blir samla i partar per ramme. Når ei part overstig kapasiteten til det første segmentet, blir eit andre segment opna i staden for å kopiere heile det første segmentet til ein større buffar; flush sender begge segmenta til éin `writev` via `hio_buf::IoPair`, slik at pipelinaresponsar vanlegvis gir eitt systemkall.

TLS-konfigurasjonar blir haldne av rustls bak ein `Arc`—den einaste delte grensa i dette crate-et; etter at eit samband er oppretta, held kvar kjerne berre `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Avbrotingsforespurnader kan kome til kva som helst kjerne; `CancelHub` vel ei innboks berre ut frå pid, utan å innføre låsar. Målkjernen validerer ein 16-byte MAC eller avleidd nøkkel ved konstanttidsjamføring, og først etter validering varslar `AbortSource` på denne kjernen økta.

Direkte TLS bruker `MSG_PEEK` til å sonde éin byte utan å konsumere mottaks køen; handskaker, autentisering og replikeringsrammer gjenbrukar alle den same `PgStream` og den per-kjerne bufferpuljen.

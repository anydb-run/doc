# anydb_pg_net

Nettverksakksesslageret i anydb: Kvar hio-arbeidskjerne lyttar uavhengig etter TCP- og Unix-områdesokkatar, gjennomfører PostgreSQL-startforhandlingar og TLS-oppgradering, og tilbyr gjenbrukbare rammastrøymar, kjernegrensende avbrotstyring og elegant nedstenging.

Ein enkeltkjernedriftstid basert på [hio](https://atomgit.com/net3/hio); den varme ruta deler ingen tilstand mellom trådar. Nedstenginga drivast av signalovervaking og ein bufferfri stengjekringkasting – utan periodisk polling.

## Funksjonar

- Kvar kjerne lyttar etter den same TCP-adressa med `bind_reused`; operativsystemkjernen fordel sambinda i køane til dei ulike kjernene. Same grensesnitt støttar òg lokale sokkatar av typen `/tmp/.s.PGSQL.<port>`.
- Startpakken godtek alle minorversjonar av hovudversjon 3; minorversjonar over 3.2 blir overlate til tenaren sin tilbakeslenging, som sender `NegotiateProtocolVersion`. Transportlaget nektar ikkje sambandet på førehand.
- `SSLRequest` blir oppgradert på staden til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); sambandet deler bufferbassenget `NetCore::shared_pool()` mellom alle kjernene.
- Når det første byteet er `0x16`, er dette direkte TLS (`sslnegotiation=direct`): Først utfører ein ein sniktitt (peek), slik at desse byteane blir verande i mottakskøen til operativsystemkjernen; TLS-laget les ClientHello direkte, utan å setje saman eit prefiks eller vente på `SSLRequest`.
- Når `tls`-funksjonen i `hio` er aktivert, går trafikken gjennom kTLS: Når handskakinga er fullført, blir trafikknykkelen overlevert til operativsystemkjernen og TLS-tilstanden i brukarrommet blir nullstilt; `-EIO` som operativsystemkjernen rapporterer ved rekordgrenser (motparten sin `close_notify`), blir normalisert til ein rein EOF.
- `NetCfg::tls_mode` tilbyr `Disabled`, `Allow` og `Require`: Når det ikkje er konfigurert noko sertifikat, blir `Allow` nedgradert til `Disabled`, noko som støttar oppstart utan sertifikat; for klartekst-`StartupMessage` returnerer `Require` SQLSTATE `28000`.
- TLS-sertifikat kan varsmatt bytast ut per kjerne med `TlsAcceptorSlot`; SIGHUP utløyser ei ny innlesing av filene, medan pågåande handskakingar held fram med det gamle sertifikatet.
- `PgStream` lånar berre ein blokk på 4 KiB frå bufferbassenget ved den første lesinga; vanlege rammar blir ikkje kopierte. I ledig tilstand held han ingen lese- eller skrivebuffertar; ledigventinga omfattar berre `AsyncReadable::readable()`, og timeout avbryt ikkje ein pågåande `io.read`.
- Både klartekst- og kTLS-samband kan tørkast ut til `IdleState` med `into_idle` og parkerast i `hio::idle::IdleTcpSet`; `from_idle` gjenopptar seinare lesingar og returnerer `WouldBlock` dersom det framleis finst byte i bufferten. Den første klartekstlesinga går gjennom `recv_managed()`.
- `CancelHub` dirigerer `CancelReq` til sessjonskjernen via `pid % core_cnt`; `CancelRegistry` lagrar berre ein nøkkelbasert MAC på 16 byte, medan `derive_cancel_secret` tilstandsfridt utleier nøkkelen frå `pid`, sambandsgenerasjon og protokollversjon.
- `Shutdown` blir vekken av `watch_shutdown_with` og stengjekringkastinga frå `hio::chan`; `wait()` nyttar ikkje noko pollingintervall.
- Klienten har standardisert oppringingslogikken for både `connect_tcp` (Happy Eyeballs v2) og `connect_uds`; `PgReplClient` tilbyr eit logisk replikeringssamband for utgåande trafikk.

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
    // Skriv tilbake straks når det ikkje finst ventande data å lese, for å unngå forsinka stadfesting.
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

For ein driftstid med fleire kjerner, bruk `#[hio::main(core_cnt = 2, mode = "each")]`; kvar kjerne utfører den same bindingslogikken for å dele adressa. Sjå `examples/echo.rs` for eit fullstendig døme.

## API

### Lytting

- `Listener::bind_tcp`: Bind TCP med `bind_reused`; fleire kjerner kan binde seg til same adresse.
- `Listener::bind_uds`: Bind ein Unix-områdesokkel; `uds_path(port)` genererer standardstien til PostgreSQL.
- `Listener::accept`: tek imot ei tilkopling og fullfører `SSLRequest`/TLS-forhandlinga ved behov, og returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: Handsam øyeblikka i rekkjefølgje; samtidige øyeblikk blir alle fordelte til `anydb_net::CoreServer`.
- `NetCfg`: Konfigurer rammekanalar, TLS, `TlsMode`, avbrotstyring, start-timeout og `TCP_NODELAY` (aktivert som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarar til høvesvis `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT`, og er alle deaktiverte som standard – dersom backenden ikkje støttar eit val, blir det berre logga på debugnivå utan at mottakinga av samband blir avbroten; `effective_tls_mode` rapporterer den faktisk gjeldande strategien.
- Lytteren set ikkje `SO_RCVBUF`/`SO_SNDBUF`; mottaks- og sendebuffertane blir automatskilte av operativsystemkjernen.

### Økter

- `Conn::read_startup`: Les startpakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O med typemerkade rammar.
- `PgStream::buffered_in`: Talet på innbuffera, men ikkje enno handsama, bytes med førespurnader.
- `PgStream::pending_out`: Talet på bytes med svar som ventar på å bli skrive ut.
- `Conn::into_idle` / `Conn::from_idle`: Hent ut og gjenopprett tilstanden til ein ledig tilkopling; dersom det framleis finst restdata i sende- eller mottaksbufferten, returnerer `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartekst, blanda og pålagd TLS; `Require` nektar klartekstoppstart og kartleggjer det til `28000`.
- `TlsSource::pem` / `der`: sertifikatkjelde som støttar PEM-filer eller DER generert under køyring.
- `TlsAcceptorSlot::new` / `with_pool`: Oppretter ein TLS-akseptor for denne kjernen og deler bufferpoolen.
- `TlsAcceptorSlot::reload` / `install`: Last på nytt eller erstatt sertifikata.
- `TlsAcceptorSlot::arm_reload`: Automatisk varm utskifting når SIGHUP blir mottatt.

### Avbrot og stenging

- POD med fast storleik som inneheld pid, nøkkellengd og ein 256-byte nøkkelbuffer; `new` validerer 4 til 256 byte, `secret_slice` returnerer gjeldande prefiks.
- `CancelHub::new`: Oppretter låsfrie innboksar for kvar kjerne.
- `CancelHub::pid_for` / `owner_of` / `route`: Tilordnar, løyser og ruter heile `CancelReq` etter pid; `route_u32` er kompatibel med eldre nullnøkkelkall.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrerer sesjonen i denne kjernen med konstant tidsvalidering; lagrar berre 16 byte MAC; `register_u32` er kompatibel med eldre kall.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Avleier `CancelKey` utan tilstand frå `pid`, `conn_epoch` og protokollversjon; inaktive sesjonar treng ikkje lagre nøkkelen.
- `is_ktls_close_notify`: Detekterer `EIO` ved kTLS-oppteikningskantar.
- `serve_cancel`: Handterer avbrotsetjinga på kjernen der sesjonen er; valideringsfeil utløyser ikkje `AbortToken`.
- Klonar den delte SIGINT/SIGTERM-latchen og stengingsbreielsen; `wait` blokkerer hendingstyrt, `trigger` utløyser manuelt.

### Klient

- `connect_tcp`: Happy Eyeballs v2: løyser vertsnamnet først for å støtte dobbel stakk, deretter startar tilkoplingane vekslande.
- `connect_uds`: Koplar til lokal sokkel.
- Jerlik utval basert på `Endpoint`.
- Startar med `replication=database`, med SCRAM-SHA-256-autentisering og valfritt brukarrom-TLS (utan nøkkeltrekking); `start_replication` sender `START_REPLICATION` og les heilt til `CopyBothResponse`, deretter utveksling av `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` lets andre replikeringsslovingar gjenbruke same ramme-kanalen.

## Designhøgdepunkt

Lesebufferar leigast frå `BufPool`: den førse blokken er fastsett til 4 KiB; dersom ein ramme kjem innan éin eller to lesingar, vert han lånt direkte utan kopiering ramme for ramme. Rammar som overstig poolgrensa på 64 KiB fell tilbake til haugebufferar; kapasiteten doblar seg basert på gjeldande storleik, med amortisert lesingskompleksitet på O(n). Etter full konsum vert bufferar som overstig 4 leseblosskar friset. Skrivebufferen vert returnert straks etter flush; inaktive tilkoplingar held ingen brukarrom-bufferar.

Skriv handterast i pratar per ramme. Når pratar overstig kapasiteten i førse segmentet, vert eit anna segment oppretta i staden for å kopiere førse heilt over i ein større buffer; flush-operasjonen gjev begge segmenta til éin `writev` via `hio_buf::IoPair`, slik at pipelinaresponsar vanlegvis berre treng éin systemsalling.

TLS-innstillinga vert halden av rustls via `Arc` — dette er den einsamde delte grensa i denne crate-et; etter at tilkoplinga er oppretta, held kvar kjerne berre `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Avbrotsetjingar kan lande på kva som helst kjerne; `CancelHub` vel innboksen ut frå pid aleine, utan å innføre nokon lås. Målkjernen validerer den 16-byte MAC eller den avleidde nøkkelen via konstant tids samanlikning, og berre når valideringa går gjennom, varsler kjernens `AbortSource` sesjonen.

Direkte TLS brukar `MSG_PEEK` for å spele éin byte utan å forbruke mottaksfila; handslag, autentisering og replikeringsslovingar gjenbrukar den same `PgStream` og bufferpoolen per kjerne.

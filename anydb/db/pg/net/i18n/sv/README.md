# anydb_pg_net

anydb:s nätverksåtkomstlager: varje hio-arbetskärna lyssnar oberoende på TCP- och Unix-domänsockets, slutför PostgreSQL-startförhandling och TLS-uppgradering samt tillhandahåller återanvändbara ramströmmar, kärnövergripande avbrottsdirigering och graciös nedstängning.

Enkelkärnig körtid baserad på [hio](https://atomgit.com/net3/hio); den heta vägen delar inget tillstånd mellan trådar. Nedstängning drivs av signalövervakning och en stängningsbroadcast med noll buffertar – ingen periodisk pollning behövs.

## Funktioner

- Varje kärna lyssnar på samma TCP-adress via `bind_reused`; kärnan distribuerar anslutningarna till respektive kärnas köer. Samma gränssnitt stöder även lokala sockets i form av `/tmp/.s.PGSQL.<port>`.
- Startpaketet accepterar alla revideringar av huvudversion 3; revideringar högre än 3.2 överlämnas till servern för fallback-hantering, och servern skickar `NegotiateProtocolVersion`. Transportlagret avvisar inte i förväg.
- `SSLRequest` uppgraderas på plats till [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); anslutningen delar buffertpoolen `NetCore::shared_pool()` för varje kärna.
- När första byten är `0x16` är det direkt TLS (`sslnegotiation=direct`): först görs en peek så att dessa bytes stannar kvar i kärnans mottagningskö; TLS-lagret läser ClientHello direkt utan att behöva sammanfoga prefix eller vänta på `SSLRequest`.
- När `hio`-funktionen `tls` är aktiverad går trafiken via kTLS: så snart handskakningen är klar lämnas trafiknyckeln till kärnan och TLS-tillståndet i användarland rensas; kärnans `-EIO` som rapporteras vid postgränser (motpartens `close_notify`) normaliseras till en ren EOF.
- `NetCfg::tls_mode` erbjuder `Disabled`, `Allow` och `Require`: när inget certifikat är konfigurerat degraderas `Allow` till `Disabled`, vilket möjliggör start utan certifikat; för klartext `StartupMessage` returnerar `Require` SQLSTATE `28000`.
- TLS-certifikat byts ut live per kärna via `TlsAcceptorSlot`; SIGHUP utlöser omläsning av filerna, medan pågående handskakningar fortsätter använda det gamla certifikatet.
- `PgStream` lånar endast en 4 KiB-block från buffertpoolen vid första läsning; vanliga ramar kopieras inte. I viloläge hålls inga läs- eller skrivbuffertar; väntan i viloläge omsluter endast `AsyncReadable::readable()`, och timeout avbryter inte en pågående `io.read`.
- Både klartextanslutningar och kTLS-anslutningar kan via `into_idle` avvattnas till `IdleState` och parkeras i `hio::idle::IdleTcpSet`; `from_idle` återupptar efterföljande läsningar och returnerar `WouldBlock` när bufferten fortfarande har bytes. Första klartextläsningen går via `recv_managed()`.
- `CancelHub` dirigerar `CancelReq` till sessionskärnan via `pid % core_cnt`; `CancelRegistry` lagrar endast en 16-byte MAC med nyckel, och `derive_cancel_secret` härleder nyckeln tillståndslöst från `pid`, anslutningens generation och protokollversionen.
- `Shutdown` väcks av `watch_shutdown_with` och `hio::chan`-stängningsbroadcast; `wait()` använder inget pollningsintervall.
- Klienten enhetliggör uppringningslogiken för `connect_tcp` (Happy Eyeballs v2) och `connect_uds`; `PgReplClient` tillhandahåller utgående logiska replikeringsanslutningar.

## Användning

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Speglar varje protokollram efter startpaketet.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv tillbaka omedelbart när inga data väntar på att läsas, för att undvika fördröjd bekräftelse.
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

För flerkärnig körtid, använd `#[hio::main(core_cnt = 2, mode = "each")]`; varje kärna utför samma bindningslogik för att dela adressen. Se `examples/echo.rs` för ett komplett exempel.

## API

### Lyssnande

- `Listener::bind_tcp`: binder TCP via `bind_reused`; flera kärnor kan binda samma adress.
- `Listener::bind_uds`: binder en Unix-domänsocket; `uds_path(port)` genererar PostgreSQLs standardsökväg.
- `Listener::accept`: accepterar en anslutning och slutför `SSLRequest`/TLS-negoiering efter behov, returnerar `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: hanterar sessioner i ordning; samtidiga sessioner dirigeras enhetligt till `anydb_net::CoreServer`.
- `NetCfg`: konfigurerar ramkanaler, TLS, `TlsMode`, avbrottsdirigering, starttimeout och `TCP_NODELAY` (aktiverat som standard); `tcp_defer_accept`, `keep_alive` och `tcp_user_timeout` motsvarar `TCP_DEFER_ACCEPT`, `TCP_KEEP*` respektive `TCP_USER_TIMEOUT` och är alla inaktiverade som standard – om backend inte stöder ett visst alternativ loggas endast en debug-post utan att anslutningsacceptansen avbryts; `effective_tls_mode` rapporterar den faktiskt gällande policyn.
- Lyssnaren ställer inte in `SO_RCVBUF`/`SO_SNDBUF`; mottagnings- och sändningsbuffertarna överlåts till kärnans automatiska justering.

### Sessioner

- `Conn::read_startup`: läser startpaketet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O för typade ramar.
- `PgStream::buffered_in`: antal buffrade men ännu inte bearbetade förfrågningsbytes.
- `PgStream::pending_out`: antal svarsbytes som väntar på att skrivas ut.
- `Conn::into_idle` / `Conn::from_idle`: extraherar och återställer vilolägestillståndet för anslutningen; när sänd- eller mottagningsbufferten fortfarande har kvarvarande data returnerar `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klartext, blandad och obligatorisk TLS; `Require` avvisar klartextstart och mappas till `28000`.
- `TlsSource::pem` / `der`: certifikatkälla som stöder PEM-filer eller DER genererade vid körning.
- TlsAcceptorSlot::new / `with_pool`: Skapar en TLS-acceptor för denna kärna och delar buffertpoolen.
- TlsAcceptorSlot::reload / `install`: Laddar om eller ersätter certifikat.
- TlsAcceptorSlot::arm_reload: Utför automatisk hetbyte vid mottagande av SIGHUP.

### Avbrott och stängning

- En POD med fast storlek som innehåller pid, nyckellängd och en 256 bytes stor nyckelbuffert; `new` validerar 4 till 256 bytes, och `secret_slice` returnerar det giltiga prefixet.
- CancelHub::new: Skapar en låsfri inkorg för varje kärna.
- CancelHub::pid_for / `owner_of` / `route`: Allokerar, lokalisera och dirigera en komplett `CancelReq` baserat på pid; `route_u32` är kompatibel med äldre anrop utan nyckel.
- CancelRegistry::register(pid, secret) / `cancel(&req)`: Registrerar en session på den lokala kärnan med tidskonstant validering; posten lagrar endast en 16 bytes MAC; `register_u32` är kompatibel med äldre anrop.
- CancelRegistry::register_derived / `derive_cancel_secret`: Härleder en `CancelKey` utan tillstånd från `pid`, `conn_epoch` och protokollversion; inaktiva sessioner behöver inte lagra nycklar.
- is_ktls_close_notify: Detekterar `EIO` vid kTLS-postgränser.
- serve_cancel: Hanterar avbrottsförfrågningar på den kärna där sessionen finns; misslyckad validering utlöser inte `AbortToken`.
- Klonar en delad SIGINT/SIGTERM-latch och en stängningsbroadcast; `wait` blockerar händelsedrivet, medan `trigger` utlöses manuellt.

### Klient

- connect_tcp: Happy Eyeballs v2, löser först värdnamnet för att stödja dubbelstack och etablerar sedan anslutningar omväxlande.
- connect_uds: Ansluter till en lokal socket.
- Väljer enhetligt baserat på `Endpoint`.
- Startar med `replication=database` och använder SCRAM-SHA-256-autentisering, med valfri TLS i användarrymden (utan nyckelutdragning); `start_replication` skickar `START_REPLICATION` och konsumerar fram till `CopyBothResponse`, varefter `XLogData`, `PrimaryKeepalive` och `StandbyStatusUpdate` utbyts; `stream_mut` tillåter andra replikeringskommandon att återanvända samma kanalram.

## Designhöjdpunkter

Läsbufferten hyrs från `BufPool`: det första blocket är fast på 4 KiB, och om ramen anländer inom en eller två läsningar lånas den direkt utan att kopieras ram för ram. Ramar som överskrider poolens gräns på 64 KiB faller tillbaka till en heapbuffert vars kapacitet fördubblas baserat på den aktuella storleken, med en amorterad läskomplexitet på O(n); efter fullständig konsumtion frigörs buffertar som överstiger fyra läsablock. Skrivbufferten returneras omedelbart efter flushning, och inaktiva anslutningar behåller inga buffertar i användarrymden.

Skrivningar batchas per ram. När en batch överskrider kapaciteten i det första segmentet skapas ett andra segment, istället för att hela det första segmentet kopieras till en större buffert. Vid flushning överlämnas båda segmenten tillsammans till en enda `writev` via `hio_buf::IoPair`, vilket innebär att pipelineda svar vanligtvis endast kräver ett enda systemanrop.

TLS-konfigurationen hålls av rustls i en `Arc` – detta är den enda delade gränsen i detta crate; efter att anslutningen etablerats behåller varje kärna enbart en `Rc<TlsAcceptor>` och en `Rc<BufPool>`.

Avbrottsförfrågningar kan hamna på vilken kärna som helst; `CancelHub` väljer en inkorg enbart baserat på pid utan att introducera några lås. Målkärnan validerar en 16 bytes MAC eller en härledd nyckel med tidskonstant jämförelse, och endast efter godkänd validering meddelas sessionen av kärnans `AbortSource`.

Direkt TLS använder `MSG_PEEK` för att sondera en enskild byte utan att konsumera den från mottagningskön; handskakning, autentisering och replikeringsramar återanvänder alla samma `PgStream` samt kärnans buffertpool.

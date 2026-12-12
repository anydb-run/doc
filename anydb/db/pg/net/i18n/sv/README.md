# anydb_pg_net

anydb:s nätverksåtkomstlager: varje hio-arbetskärna lyssnar oberoende på TCP- och Unix-domsoketter, slutför PostgreSQL-startförhandling och TLS-uppgradering samt tillhandahåller återanvändbara ramströmmar, kärnövergripande avbrottsrouting och elegant nedstängning.

Enkelkärnans körtid baserad på [hio](https://atomgit.com/net3/hio); hetvägen delar inte tillstånd mellan trådar. Nedstängning drivs av signalövervakning och en nollbuffrad avstängningsbroadcast, utan tidsstyrd polling.

## Funktioner

- Varje kärna använder `bind_reused` för att lyssna på samma TCP-adress, och kärnan fördelar anslutningarna till respektive kärnköer. Samma gränssnitt stöder även lokala soketter i formatet `/tmp/.s.PGSQL.<port>`.
- Startpaketet accepterar alla revideringar av huvudversion 3. Revideringar högre än 3.2 överlämnas till servern för nedgradering, som sedan skickar `NegotiateProtocolVersion`; transportlagret nekar inte i förväg.
- `SSLRequest` uppgraderas på plats till [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), och anslutningen delar kärnans `NetCore::shared_pool()`-buffertpool.
- När den första byten är `0x16` hanteras det som direkt TLS (`sslnegotiation=direct`): först görs en peek-sondering, byten lämnas kvar i kärnans mottagningskö, och TLS-lagret läser ClientHello direkt utan att behöva sammanfoga ett prefix eller vänta på `SSLRequest`.
- När `hio`-funktionen `tls` aktiveras används kTLS: efter att handskakningen slutförts överförs trafiknycklarna till kärnan och TLS-tillståndet i användarrummet nollställs. Kärnan omvandlar `-EIO` (motpartens `close_notify`) som rapporteras vid postgränser till normal EOF.
- `NetCfg::tls_mode` tillhandahåller `Disabled`, `Allow` och `Require`: när inget certifikat är konfigurerat degraderas `Allow` till `Disabled`, vilket möjliggör start utan certifikat; `Require` returnerar SQLSTATE `28000` för en klartext-`StartupMessage`.
- TLS-certifikat byts ut hett via `TlsAcceptorSlot` på en enskild kärna; SIGHUP utlöser omläsning av filen, och pågående handskakningar fortsätter att använda det gamla certifikatet.
- `PgStream` hyr först en 4 KiB-block från buffertpoolen vid den första läsningen; vanliga ramar kopieras inte. Vid inaktivitet hålls inga läs- eller skrivbuffertar, och inaktivitetsväntan omfattar endast `AsyncReadable::readable()`; en timeout avbryter inte en pågående `io.read`.
- Klartext- och kTLS-anslutningar kan dehydreras till `IdleState` med `into_idle` och parkeras i `hio::idle::IdleTcpSet`; `from_idle` återupptar följande läsningar och returnerar `WouldBlock` om det fortfarande finns buffrade bytes. Första läsningen av en klartextanslutning går via `recv_managed()`.
- `CancelHub` dirigerar `CancelReq` till den kärna där sessionen befinner sig enligt `pid % core_cnt`; `CancelRegistry` behåller endast en 16 bytes keyed MAC, och `derive_cancel_secret` kan härleda nycklar stateless utifrån `pid`, anslutningens generation och protokollversion.
- `Shutdown` vaknas av `watch_shutdown_with` och stängningsbrytningarna i `hio::chan`; `wait()` använder inget pollningsintervall.
- Klienter dialetar enhetligt med `connect_tcp` (Happy Eyeballs v2) och `connect_uds`; `PgReplClient` tillhandahåller utgående logiska replikeringsanslutningar.

## Användning

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echar varje protokollram efter startpaketet.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skriv tillbaka omedelbart om det inte finns väntande läsningar, för att undvika fördröjda ACK.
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

Vid körning med flera kärnor använder man `#[hio::main(core_cnt = 2, mode = "each")]`; varje kärna kör samma bindningslogik för att återanvända adressen. Se `examples/echo.rs` för ett komplett exempel.

## Gränssnitt

### Lyssnare

- `Listener::bind_tcp`: `bind_reused` binder TCP, och flera kärnor kan binda till samma adress.
- `Listener::bind_uds`: binder en Unix-domain-socket; `uds_path(port)` ger PostgreSQL:s sökväg som standard.
- `Listener::accept`: accepterar anslutningar och slutför vid behov `SSLRequest`/TLS-förhandling, och returnerar `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: hanterar varje session inlinje; samtidiga sessioner delegeras enhetligt till `anydb_net::CoreServer` för schemaläggning.
- `NetCfg`: konfigurerar ramkanaler, TLS, `TlsMode`, avbrottsdirigering, start-timeout och `TCP_NODELAY` (aktiverad som standard); `tcp_defer_accept`, `keep_alive` och `tcp_user_timeout` mappas till `TCP_DEFER_ACCEPT`, `TCP_KEEP*` respektive `TCP_USER_TIMEOUT`, inaktiverade som standard. Om backenden inte stöder ett alternativ loggas endast en debug-post utan att avbryta accepteringen; `effective_tls_mode` anger den faktiskt tillämpade policyn.
- Lyssnaren ställer inte in `SO_RCVBUF`/`SO_SNDBUF`, utan överlämnar mottagnings- och sändningsbuffertarna till kärnans automatiska optimering

### Sessioner

- `Conn::read_startup`: Läser startpaketet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Typade ram-läs- och skriftåtgärder.
- `PgStream::buffered_in`: Antal buffrade men ej förbrukade begäransbyte.
- `PgStream::pending_out`: Antal svarbyte som väntar på flush.
- `Conn::into_idle` / `Conn::from_idle`: Dehydrering och återställning av inaktiva anslutningar; `PgStream::into_idle` returnerar `Error::IdleWouldBlock` när det fortfarande finns sänd- och mottagningsbuffertar.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Okrypterad, blandad respektive obligatorisk TLS; `Require` nekar okrypterad start och mappar till `28000`.
- `TlsSource::pem` / `der`: Certifikatkälla, stöder PEM-filer eller DER som genereras vid körningstid.
- `TlsAcceptorSlot::new` / `with_pool`: Skapar en acceptor för denna kärna, delad buffertpool.
- `TlsAcceptorSlot::reload` / `install`: Läser om eller ersätter certifikat.
- `TlsAcceptorSlot::arm_reload`: Automatisk hetbyte vid SIGHUP.

### Avbrott och nedstängning

- `CancelReq`: POD med fast storlek, bär på pid, nyckellängd och en 256 bytes nyckelbuffert; `new` validerar 4 till 256 bytes, `secret_slice` hämtar det giltiga prefixet.
- `CancelHub::new`: Skapar en låsfri inkorg för varje kärna.
- `CancelHub::pid_for` / `owner_of` / `route`: Allokerar, lokaliserar och dirigerar en komplett `CancelReq` baserat på pid; `route_u32` är kompatibel med äldre anrop utan nyckel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrerar sessioner på denna kärna och utför validering med konstant tid; posten lagrar endast en 16 bytes MAC; `register_u32` är kompatibel med äldre anrop.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Härleder en `CancelKey` utan tillstånd baserat på `pid`, `conn_epoch` och protokollversion; lediga sessioner behöver inte spara nycklar.
- `is_ktls_close_notify`: Identifierar `EIO` vid kTLS-postgränser.
- `serve_cancel`: Hanterar avbrottsförfrågningar på den kärna där sessionen finns; en misslyckad validering utlöser inte `AbortToken`.
- `Shutdown`: Klonar en delad SIGINT/SIGTERM-latch och en nedstängningsbroadcast; `wait` väntar händelsedrivet, `trigger` utlöses manuellt.

### Klient

- `connect_tcp`: Happy Eyeballs v2, namnet löses först över båda protokollstackarna och därefter körs de parallellt.
- `connect_uds`: Ansluter till en lokal sokkel.
- `dial`: Väljer enhetligt baserat på `Endpoint`.
- `ReplCfg`, `PgReplClient`: Startar med `replication=database` och SCRAM-SHA-256-autentisering; TLS i användarrummet är valfritt (nyckeluttag aktiveras inte). `start_replication` skickar `START_REPLICATION` och konsumerar fram till `CopyBothResponse`, varefter `XLogData`, `PrimaryKeepalive` och `StandbyStatusUpdate` skickas och tas emot; `stream_mut` låter andra replikeringskommandon återanvända samma ramkanal.

## Designprinciper

Läsbufferten hyrs från `BufPool`: det första blocket är fast på 4 KiB, och en ram som anländer inom en till två läsningar lånas direkt utan kopiering per ram. Ramar som överskrider poolens gräns på 64 KiB faller tillbaka till en heapbuffert vars kapacitet dubblas efter aktuell storlek, med amorterad läskostnad O(n). När en buffert är helt förbrukad frigörs den om den innehåller fler än fyra läsblock. Skrivbufferten returneras omedelbart efter flush, och inaktiva anslutningar upptar inga buffertar i användarrummet.

Skrivsidan samlar data i batcher per ram. När en batch överskrider den första sektionens kapacitet öppnas en andra sektion; den första sektionen kopieras inte längre som helhet till en större buffert. Vid flush överlämnas de två sektionerna till en enda `writev` via `hio_buf::IoPair`, och svar i pipelinen ger normalt bara ett systemanrop.

TLS-konfigurationen hålls av rustls i en `Arc`, vilket är den enda delade gränsen i detta crate. Efter att en anslutning etablerats behåller varje kärna endast en `Rc<TlsAcceptor>` och en `Rc<BufPool>`.

Avbrottsförfrågningar kan hamna på valfri kärna, `CancelHub` väljer bara inkorg baserat på pid utan att introducera lås; målkärnan verifierar en 16-bytes MAC eller härledd nyckel med jämförelse i konstant tid, och först efter godkännande meddelar den sessionen via kärnans egen `AbortSource`.

Direkt TLS använder `MSG_PEEK` för att bara sondera en byte utan att förbruka mottagningskön; handskakning, autentisering och replikeringsramar återanvänder alla samma uppsättning `PgStream` och kärnbaserade buffertpooler.

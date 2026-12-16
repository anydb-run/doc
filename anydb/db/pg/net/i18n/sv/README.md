# anydb_pg_net

anydbs nätverksåtkomstlager: varje hio-arbetskärna lyssnar oberoende på TCP- och Unix-domänsockets, slutför PostgreSQL-startförhandling och TLS-uppgradering samt tillhandahåller återanvändbara inramade strömmar, kärnövergripande avbrottsstyrning och graciös nedstängning.

En enkärnig körtid baserad på [hio](https://atomgit.com/net3/hio); heta vägar delar inget tillstånd mellan trådar. Nedstängning styrs av signalövervakning och en stängningssändning med noll buffert – ingen periodisk pollning.

## Funktioner

- Varje kärna lyssnar på samma TCP-adress via `bind_reused`; kärnan fördelar anslutningar till kärnspecifika köer. Samma gränssnitt stöder även lokala sockets i formatet `/tmp/.s.PGSQL.<port>`.
- Startpaketet accepterar vilken minorversion som helst inom majorversion 3; minorversioner över 3.2 skickas vidare till servern för fallback, som sänder `NegotiateProtocolVersion`. Transportlagret avvisar inte tidigt.
- `SSLRequest` uppgraderas in situ till [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); anslutningar delar den kärnspecifika buffertpoolen `NetCore::shared_pool()`.
- När den första byten är `0x16` gäller direkt TLS (`sslnegotiation=direct`): titta först så att bytena stannar kvar i kärnans mottagningskö; TLS-lagret läser ClientHello direkt utan prefixsammanfogning eller väntan på `SSLRequest`.
- När `hio`s funktion `tls` är aktiverad går trafiken genom kTLS: när handskakningen är klar överförs trafikknycklarna till kärnan och TLS-tillståndet i användarrymden nollställs; `-EIO` som kärnan rapporterar vid postgränser (partnerns `close_notify`) normaliseras till ett rent EOF.
- `NetCfg::tls_mode` erbjuder `Disabled`, `Allow` och `Require`: när inget certifikat är konfigurerat nedgraderas `Allow` till `Disabled`, vilket möjliggör start utan certifikat; `Require` returnerar SQLSTATE `28000` för en okrypterad `StartupMessage`.
- TLS-certifikat byts ut hett per kärna via `TlsAcceptorSlot`; SIGHUP utlöser en omläsning av filen medan pågående handskakningar fortsätter med det gamla certifikatet.
- `PgStream` lånar en 4 KiB-block från buffertpoolen endast vid första läsningen; normala ramar kopieras inte. Inga läs-/skrivbuffertar hålls vid inaktivitet; inaktivitetsväntan omsluter endast `AsyncReadable::readable()`, och en timeout avbryter inte en pågående `io.read`.
- Både okrypterade och kTLS-anslutningar kan dehydreras till `IdleState` via `into_idle` och parkeras i `hio::idle::IdleTcpSet`; `from_idle` återupptar efterföljande läsningar och returnerar `WouldBlock` om buffrade byter återstår. Den första okrypterade läsningen går genom `recv_managed()`.
- `CancelHub` dirigerar `CancelReq` till sessionens kärna via `pid % core_cnt`; `CancelRegistry` lagrar endast en 16-byte nycklad MAC, och `derive_cancel_secret` härleder nycklar tillståndslöst från `pid`, anslutningsgeneration och protokollversion.
- `Shutdown` väcks av `watch_shutdown_with` och `hio::chan`-brosdkastet; `wait()` använder inget pollningsintervall.
- Klienten förenar `connect_tcp` (Happy Eyeballs v2) och `connect_uds`-uppringning; `PgReplClient` tillhandahåller utgående logiska replikationsanslutningar.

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
    // Skriver tillbaka omedelbart när inga läsningar är väntande, vilket undviker fördröjd ACK.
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

För multikärniga runtime miljöer, använd `#[hio::main(core_cnt = 2, mode = "each")]`; varje kärna kör samma bind-logik för att dela adressen. Se `examples/echo.rs` för ett komplett exempel.

## API

### Lyssnande

- `Listener::bind_tcp`: binder TCP via `bind_reused`; flera kärnor kan binda samma adress.
- `Listener::bind_uds`: binder en Unix-domän-socket; `uds_path(port)` returnerar PostgreSQL:s standardsökväg.
- `Listener::accept`: accepterar en anslutning och slutför `SSLRequest`/TLS-negoiering efter behov, returnerar `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: hanterar varje session inlinjerad; samtidiga sessions distribueras enhetligt till `anydb_net::CoreServer`.
- `NetCfg`: konfigurerar ramkanaler, TLS, `TlsMode`, avbrottstyrning, starttimeout och `TCP_NODELAY` (aktiverad som standard); `tcp_defer_accept`, `keep_alive` och `tcp_user_timeout` mappar till `TCP_DEFER_ACCEPT`, `TCP_KEEP*` respektive `TCP_USER_TIMEOUT`, alla inaktiva som standard—om bakänden inte stöder ett alternativ registreras en felsökningslogg utan att avbryta accepteringar; `effective_tls_mode` rapporterar den faktiska tillämpningspolicy.
- Lyssnare sätter inte `SO_RCVBUF`/`SO_SNDBUF`; mottagnings- och sändningsbuffertar lämnas åt kärnans automatiska justering.

### Sessioner

- `Conn::read_startup`: läser startpaketet.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typad ram-I/O.
- `PgStream::buffered_in`: antal begäransbyte som buffrats men ännu inte konsumerats.
- `PgStream::pending_out`: antal svarsbyte som väntar på rensning.
- `Conn::into_idle` / `Conn::from_idle`: dehydrera och återställa inaktiva anslutningar; `PgStream::into_idle` returnerar `Error::IdleWouldBlock` när sändnings- eller mottagningsbuffertar fortfarande är närvarande.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: okrypterad, blandad och tvingad TLS; `Require` avvisar okrypterad start och mappas till `28000`.
- `TlsSource::pem` / `der`: certifikatkälla som stöder PEM-filer eller DER genererade vid körning.
- `TlsAcceptorSlot::new` / `with_pool`: skapa en acceptor för denna kärna, med delad buffertpool.
- `TlsAcceptorSlot::reload` / `install`: ladda om eller ersätt certifikatet.
- `TlsAcceptorSlot::arm_reload`: automatisk hetbyte vid SIGHUP.

### Avbrytning och nedstängning

- `CancelReq`: en POD med fast storlek som bär ett pid, nyckellängd och en 256-byte nyckelbuffert; `new` validerar 4 till 256 byte, `secret_slice` returnerar det giltiga prefixet.
- `CancelHub::new`: skapa en låsfri inkorg för varje kärna.
- `CancelHub::pid_for` / `owner_of` / `route`: allokera, lokalisera och dirigera en komplett `CancelReq` via pid; `route_u32` är kompatibel med äldre anrop med nollnyckel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrera en session på denna kärna med tidskonstant validering; poster lagrar endast en 16-byte MAC; `register_u32` är kompatibel med äldre anrop.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: härled en `CancelKey` från `pid`, `conn_epoch` och protokollversion på ett tillståndsritt sätt; inaktiva sessioner behöver inte lagra nycklar.
- `is_ktls_close_notify`: upptäck `EIO` vid kTLS-postgränser.
- `serve_cancel`: hantera avbrottsanrop på den kärna där sessionen befinner sig; valideringsfel utlöser inte `AbortToken`.
- `Shutdown`: klona den delade SIGINT/SIGTERM-latchen och nedstängningssignalerbjudningen; `wait` blockerar händelsestyrt, `trigger` initierar manuellt.

### Klient

- `connect_tcp`: Happy Eyeballs v2, löser värdnamnet för dual-stack först och växelvisar sedan anslutningarna.
- `connect_uds`: anslut till en lokal socket.
- `dial`: välj enhetligt baserat på `Endpoint`.
- `ReplCfg`, `PgReplClient`: startar med `replication=database`, SCRAM-SHA-256-autentisering, valfri TLS i användarytan (utan nyckelutvinning); `start_replication` skickar `START_REPLICATION` och konsumerar upp till `CopyBothResponse`, utbyter därefter `XLogData`, `PrimaryKeepalive` och `StandbyStatusUpdate`; `stream_mut` gör det möjligt för andra replikeringskommandon att återanvända samma kanalram.

## Designhöjdpunkter

Läsbuffertar hyrs från `BufPool`: det första blocket är fastställt till 4 KiB, och när en ram anländer inom en eller två läsningar lånas den direkt utan kopiering per ram. Ramar som överskrider poolgränsen på 64 KiB faller tillbaka till en heapbuffert, där kapaciteten fördubblas baserat på den nuvarande storleken och läsningarna tar amorterad O(n); efter fullständig konsumtion frigörs buffertar som överstiger 4 läsblock. Skrivbuffertar returneras omedelbart efter flush, och inaktiva anslutningar håller inga buffertar i användarytan.

Skrivningar batchas per ram. När en batch överskrider kapaciteten för det första segmentet öppnas ett andra segment istället för att kopiera hela det första segmentet till en större buffert; flush överlämnar båda segmenten till en enda `writev` via `hio_buf::IoPair`, så pipelineda svar resulterar vanligtvis i ett enda systemanrop.

TLS-konfigurationer hålls av rustls bakom en `Arc` – den enda delade gränsen i detta crate; efter att en anslutning har etablerats behåller varje kärna endast `Rc<TlsAcceptor>` och `Rc<BufPool>`.

Avbrottsförfrågningar kan landa på vilken kärna som helst; `CancelHub` väljer en inkorg enbart baserat på pid, utan att introducera lås. Målkärnan validerar en 16-bytes MAC eller en härledd nyckel med konstanttidsjämförelse, och först efter validering meddelar denna kärnas `AbortSource` sessionen.

Direkt TLS använder `MSG_PEEK` för att sondera en enskild byte utan att konsumera mottagningskön; handskakningar, autentisering och replikeringsramar återanvänder alla samma `PgStream` och buffertpoolen per kärna.

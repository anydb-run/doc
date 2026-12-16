# anydb_pg_net

Netværksadgangslaget i anydb: Hver hio-arbejderkerne lytter uafhængigt på TCP- og Unix-domænesokker, gennemfører PostgreSQL-startforhandling og TLS-opgradering samt leverer genbrugelige indrammede strømme, tværkernestyring af annullering og elegant nedlukning.

En enkeltkernedriftstid baseret på [hio](https://atomgit.com/net3/hio); de mest frekvente stier deler ingen tilstand mellem tråde. Nedlukning styres af signalovervågning og en nulbuffer-lukning-broadcast—ingen periodisk polling.

## Funktioner

- Hver kerne lytter på den samme TCP-adresse via `bind_reused`; kernen fordeler forbindelser til kernspecifikke køer. Samme grænseflade understøtter også lokale sokker i formatet `/tmp/.s.PGSQL.<port>`.
- Startpakken accepterer enhver minorversion af hovedversion 3; minorversioner over 3.2 videresendes til serveren til fallback, som sender `NegotiateProtocolVersion`. Transportlaget afviser ikke tidligt.
- `SSLRequest` opgraderes på stedet til [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); forbindelser deler den kernspecifikke bufferpulje `NetCore::shared_pool()`.
- Når den første byte er `0x16`, er direkte TLS (`sslnegotiation=direct`) aktivt: peek først, så bytes forbliver i kernens modtagelseskø; TLS-laget læser ClientHello direkte uden prefix-sammenføjning eller ventetid på `SSLRequest`.
- Når `hio`'s `tls`-funktion er aktiveret, går trafikken gennem kTLS: Når håndslaget er gennemført, overføres trafiknøglerne til kernen, og TLS-tilstanden i brugerområdet nulstilles; `-EIO`, som kernen rapporterer ved rekordgrænser (peer `close_notify`), normaliseres til en ren EOF.
- `NetCfg::tls_mode` tilbyder `Disabled`, `Allow` og `Require`: Når der ikke er konfigureret noget certifikat, nedgraderes `Allow` til `Disabled`, hvilket muliggør opstart uden certifikat; `Require` returnerer SQLSTATE `28000` for en klartekst-`StartupMessage`.
- TLS-certifikater udskiftes hot-swapped per kerne via `TlsAcceptorSlot`; SIGHUP udløser genindlæsning af filen, mens igangværende håndslag fortsætter med det gamle certifikat.
- `PgStream` låner en blok på 4 KiB fra bufferpuljen kun ved den første læsning; normale rammer kopieres ikke. Der holdes ingen læse-/skrivebuffere, når systemet er inaktivt; inaktivitetsventen omslutter kun `AsyncReadable::readable()`, og et timeout annullerer ikke en igangværende `io.read`.
- Både klartekst- og kTLS-forbindelser kan dehydreres til `IdleState` via `into_idle` og parkeres i `hio::idle::IdleTcpSet`; `from_idle` genoptager efterfølgende læsninger og returnerer `WouldBlock`, når der stadig er buffrede bytes tilbage. Den første klartekstlæsning går gennem `recv_managed()`.
- `CancelHub` sender `CancelReq` til sessionens kerne via `pid % core_cnt`; `CancelRegistry` gemmer kun en 16-byte nøglebaseret MAC, og `derive_cancel_secret` udleder nøgler stateløst fra `pid`, forbindelsesgenerering og protokollversion.
- `Shutdown` vækkes af `watch_shutdown_with` og `hio::chan`-lukningsudsendelsen; `wait()` bruger ikke noget pollingsinterval.
- Klienten forener `connect_tcp` (Happy Eyeballs v2) og `connect_uds`-opkald; `PgReplClient` leverer udgående logiske replikationsforbindelser.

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
    // Skriver tilbage umiddelbart, når der ikke er nogen læsninger i kø, for at undgå forsinket ACK.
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

Til multi-core-kørsel, brug `#[hio::main(core_cnt = 2, mode = "each")]`; hver kerne kører den samme binde-logik for at dele adressen. Se `examples/echo.rs` for et komplet eksempel.

## API

### Lytning

- `Listener::bind_tcp`: binder TCP via `bind_reused`; flere kerner kan binde den samme adresse.
- `Listener::bind_uds`: binder en Unix-domænesokkel; `uds_path(port)` giver PostgreSQL-standardstien.
- `Listener::accept`: accepterer en forbindelse og fuldfører `SSLRequest`/TLS-forhandling som nødvendigt, og returnerer `Incoming::Conn` eller `Incoming::Cancel`.
- `Listener::serve`: håndterer hver session i tråd; samtidige sessioner sendes ensartet til `anydb_net::CoreServer`.
- `NetCfg`: konfigurerer ramme-kanaler, TLS, `TlsMode`, cancel-routing, starttimeout og `TCP_NODELAY` (aktiveret som standard); `tcp_defer_accept`, `keep_alive` og `tcp_user_timeout` svarer til `TCP_DEFER_ACCEPT`, `TCP_KEEP*` og `TCP_USER_TIMEOUT` henholdsvis, alle deaktiveret som standard – hvis backenden ikke understøtter en indstilling, registreres en debug-log uden at afbryde accepter; `effective_tls_mode` rapporterer den faktiske håndhævelsespolitik.
- Lyssnere sætter ikke `SO_RCVBUF`/`SO_SNDBUF`; modtage- og sendebuffere overlades til kernerens automatiske justering.

### Sessioner

- `Conn::read_startup`: læser opstarts-pakken.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typet frame-I/O.
- `PgStream::buffered_in`: antal forespørgselsbytes, der er buffret, men endnu ikke forbrugt.
- `PgStream::pending_out`: antal responsbytes, der venter på at blive flushet.
- `Conn::into_idle` / `Conn::from_idle`: dehydrer og gendan inaktive forbindelser; `PgStream::into_idle` returnerer `Error::IdleWouldBlock`, når der stadig findes sende- eller modtagebuffere.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klartekst, blandet og håndhævet TLS; `Require` afviser klartekst-opstart og kortlægges til `28000`.
- `TlsSource::pem` / `der`: certifikatkilde, der understøtter PEM-filer eller DER genereret under kørsel.
- `TlsAcceptorSlot::new` / `with_pool`: opret en acceptor til denne kerne, som deler en bufferpulje.
- `TlsAcceptorSlot::reload` / `install`: genindlæs eller udskift certifikatet.
- `TlsAcceptorSlot::arm_reload`: automatisk hot-udskiftning ved SIGHUP.

### Annullering og nedlukning

- `CancelReq`: en POD med fast størrelse, der indeholder et pid, en nøglelængde og en 256-byte nøglebuffer; `new` validerer 4 til 256 bytes, `secret_slice` returnerer det gyldige præfiks.
- `CancelHub::new`: opret en låsfri indbakke til hver kerne.
- `CancelHub::pid_for` / `owner_of` / `route`: allokér, lokaliser og rute en komplet `CancelReq` via pid; `route_u32` er kompatibel med ældre kald uden nøgle.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrér en session på denne kerne med tidskonstant validering; poster lagrer kun en 16-byte MAC; `register_u32` er kompatibel med ældre kald.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: afled stateløst en `CancelKey` fra `pid`, `conn_epoch` og protokolversion; inaktive sessioner behøver ikke lagre nøgler.
- `is_ktls_close_notify`: genkend `EIO` ved kTLS-recordgrænser.
- `serve_cancel`: forbrug annulleringsforespørgsler på den kerne, hvor sessionen befinder sig; valideringsfejl udløser ikke `AbortToken`.
- `Shutdown`: klon den delte SIGINT/SIGTERM-latch og nedlukningsbroadcast; `wait` blokerer eventdrevet, `trigger` initierer manuelt.

### Klient

- `connect_tcp`: Happy Eyeballs v2, opløser først værtsnavnet for dual-stack og veksler derefter mellem forbindelser.
- `connect_uds`: opret forbindelse til en lokal socket.
- `dial`: vælg ensartet baseret på `Endpoint`.
- `ReplCfg`, `PgReplClient`: start med `replication=database`, SCRAM-SHA-256-godkendelse, valgfri TLS i brugerområde (uden nøgleudtrækning); `start_replication` sender `START_REPLICATION` og forbruger op til `CopyBothResponse`, hvorefter der udveksles `XLogData`, `PrimaryKeepalive` og `StandbyStatusUpdate`; `stream_mut` muliggør, at andre replikationskommandoer genbruger den samme frame-kanal.

## Designfremhævninger

Læsebuffere lejes fra `BufPool`: den første blok er fastsat til 4 KiB, og når en ramme ankommer inden for én eller to læsninger, lånes den direkte uden kopiering pr. ramme. Rammer, der overstiger puljegrænsen på 64 KiB, falder tilbage til en heap-buffert, hvor kapaciteten fordobles baseret på den aktuelle størrelse, og læsninger tager amortiseret O(n); efter fuldt forbrug frigives buffere, der overstiger 4 læseblokke. Skrivebuffere returneres umiddelbart efter flush, og inaktive forbindelser holder ingen buffere i brugerområde.

Skriver batcher pr. ramme. Når en batch overstiger det første segments kapacitet, åbnes et andet segment i stedet for at kopiere hele det første segment til en større buffert; flush overdrager begge segmenter til et enkelt `writev` via `hio_buf::IoPair`, så pipeline-responser typisk resulterer i ét systemkald.

TLS-konfigurationer holdes af rustls bag en `Arc`—den eneste delte grænse i dette crate; efter at en forbindelse er etableret, bevarer hver kerne kun `Rc<TlsAcceptor>` og `Rc<BufPool>`.

Afbrydelsesforespørgsler kan lande på enhver kerne; `CancelHub` vælger en indbakke alene ud fra pid, uden at introducere nogen låse. Målkernen validerer en 16-byte MAC eller afledt nøgle ved hjælp af konstanttidssammenligning, og først efter validering meddeler denne kernes `AbortSource` sessionen.

Direkte TLS bruger `MSG_PEEK` til at sondre en enkelt byte uden at forbruge modtage-køen; håndtryk, godkendelse og replikationsrammer genbruger alle den samme `PgStream` og den kerne-specifikke bufferpulje.

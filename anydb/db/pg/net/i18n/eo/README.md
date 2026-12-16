# anydb_pg_net

La reta alirtavolo de anydb: ĉiu hio-laborista kerno sendepende aŭskultas per TCP- kaj Uniks-domajnaj soketoj, kompletigas la startan internegocadon de PostgreSQL kaj la TLS-ĝisdatigon, kaj provizas reuzeblajn kadrajn fluojn, transkernan nuligan rutadon kaj glatan malŝalton.

Unukerna funkciumaro bazita sur [hio](https://atomgit.com/net3/hio); la varmaj vojoj ne dividas staton inter fadenaroj. La malŝalto estas treigata per signalobservoj kaj nul-bufra propraĵa elsendo — sen perioda sondado.

## Trajtoj

- Ĉiu kerno aŭskultas sur la sama TCP-adreso per `bind_reused`; la kernaro distribuas konektojn al kernspecifaj atendovicoj. La sama interfaco ankaŭ subtenas lokajn soketojn de la formo `/tmp/.s.PGSQL.<port>`.
- La starta paketo akceptas ĉiun minoran version de la ĉefa versio 3; minoraj versioj super 3.2 estas transdonitaj al la servilo por retroiro, kiu sendas `NegotiateProtocolVersion`. La transporta tavolo ne frue malakceptas.
- `SSLRequest` surloke ĝisdatigiĝas al [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); konektoj dividas la kernspecifan bufraron `NetCore::shared_pool()`.
- Kiam la unua bajto estas `0x16`, rekta TLS (`sslnegotiation=direct`) estas efika: oni unue antaŭrigardas, por ke la bajtoj restu en la kernara ricevovico; la TLS-tavolo rekte legas ClientHello sen antaŭmetaĵa kunkudrado aŭ atendado de `SSLRequest`.
- Kiam la `tls`-trajto de `hio` estas ebligita, la trafiko trapasas kTLS: post kiam la manŝakado finiĝas, la trafikaj ŝlosiloj estas transdonitaj al la kernaro kaj la uzantaspora TLS-stato estas nuligita; `-EIO` raportita de la kernaro ĉe registrojlimoj (la alia parto `close_notify`) estas normaligita al pura EOF.
- `NetCfg::tls_mode` ofertas `Disabled`, `Allow` kaj `Require`: kiam neniu atestilo estas agordita, `Allow` malaltiĝas al `Disabled`, ebligante starton sen atestilo; `Require` redonas SQLSTATE `28000` por klareksa `StartupMessage`.
- TLS-atestiloj estas varmpoŝte interŝanĝataj per kerno per `TlsAcceptorSlot`; SIGHUP treigas relegadon de la dosiero, dum daŭrantaj manŝakadoj plu uzas la malnovan atestilon.
- `PgStream` pruntas 4 KiB-blokon el la bufraro nur dum la unua legado; normalaj kadroj ne estas kopiataj. Kiam senaktiva, legado- aŭ skribobufraroj ne estas tenataj; la senaktiva atendado ĉirkaŭas nur `AsyncReadable::readable()`, kaj tempolimo ne nuligas daŭrantan `io.read`.
- Kaj klarekstaj kaj kTLS-konektoj povas esti senhidrigitaj al `IdleState` per `into_idle` kaj parkigitaj en `hio::idle::IdleTcpSet`; `from_idle` rekomencas sekvajn legadojn kaj redonas `WouldBlock` kiam restas bufrigitaj bajtoj. La unua klareksta legado trapasas `recv_managed()`.
- `CancelHub` routeras `CancelReq` al la kerno de la sesio per `pid % core_cnt`; `CancelRegistry` konservas nur 16-bitan ŝlosilan MAC-on, kaj `derive_cancel_secret` derivias ŝlosilojn senstate de `pid`, konekta generacio, kaj protokola versio.
- `Shutdown` estas vekita per `watch_shutdown_with` kaj la ferma dissendo de `hio::chan`; `wait()` ne uzas poladan intervaalon.
- La kliento unuigas la konektadon de `connect_tcp` (Happy Eyeballs v2) kaj `connect_uds`; `PgReplClient` providas elirenajn logikajn replikajn konektojn.

## Uzo

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ekigas ĉiun protokolan kuadron post la lanĉpaĉeto.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skribas reen tuj kiam nenio atendas legi, evitante malfruan ACK-on.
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
    (Ipv4Addr
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

Por plurkernaj runtime-sistemoj, uzu `#[hio::main(core_cnt = 2, mode = "each")]`; ĉiu kerno rulas la saman liglogikon por komuni la adreson. Vidu `examples/echo.rs` por kompleta ekzemplo.

## API

### Aŭskultado

- `Listener::bind_tcp`: ligas TCP per `bind_reused`; pluraj kernoj povas ligi la saman adreson.
- `Listener::bind_uds`: ligas Uniksa domenan sokelon; `uds_path(port)` donas la defaŭltan vojon de PostgreSQL.
- `Listener::accept`: akceptas konekton kaj kompletigas `SSLRequest`/TLS-negociadon laŭbezone; liveras `Incoming::Conn` aŭ `Incoming::Cancel`.
- `Listener::serve`: traktas ĉiun sesion loke; samtempaj sesioj unue direktatas al `anydb_net::CoreServer`.
- `NetCfg`: agordas kadrajn kanalojn, TLS, `TlsMode`, nuligan rutadon, startan tempolimon kaj `TCP_NODELAY` (aktivigita defaŭlte); `tcp_defer_accept`, `keep_alive` kaj `tcp_user_timeout` respektive korespondas al `TCP_DEFER_ACCEPT`, `TCP_KEEP*` kaj `TCP_USER_TIMEOUT`, ĉiuj malŝaltitaj defaŭlte — se la fona sistemo ne subtenas opcion, notatas debua enskribo sen interrompi akceptojn; `effective_tls_mode` raportas la reale aplikitan politikon.
- Kunludantoj ne agordas `SO_RCVBUF`/`SO_SNDBUF`; ricevaj kaj sendaj buferoj estas lasitaj al la aŭtomata agordo de la kerno.

### Sesioj

- `Conn::read_startup`: legas la startan pakaĵon.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipita eniga-eligiga operado pri kadroj.
- `PgStream::buffered_in`: nombro de petobajtoj buferitaj sed ankoraŭ ne konsumitaj.
- `PgStream::pending_out`: nombro de respondobajtoj atendaj eligon.
- `Conn::into_idle` / `Conn::from_idle`: senhidrati kaj restarigi senaktivajn konektojn; `PgStream::into_idle` redonas `Error::IdleWouldBlock` kiam sendaj aŭ ricevaj buferoj ankoraŭ ekzistas.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klarteksta, miksita kaj deviga TLS; `Require` rifuzas klaran starton kaj mapas al `28000`.
- `TlsSource::pem` / `der`: fonto de atestiloj, subtenante PEM-dosierojn aŭ dumfunkcie generitajn DER-datumojn.
- `TlsAcceptorSlot::new` / `with_pool`: krei akceptilon por ĉi tiu kerno, kun dividata bufera grupo.
- `TlsAcceptorSlot::reload` / `install`: reŝargi aŭ anstataŭigi la atestilon.
- `TlsAcceptorSlot::arm_reload`: aŭtomata varma anstataŭigo je SIGHUP.

### Nuligo kaj malŝalto

- `CancelReq`: fiksgranda POD portanta pid-on, ŝlosilan longon kaj 256-bajtan ŝlosilan buferon; `new` validigas 4 ĝis 256 bajtojn, `secret_slice` redonas la validan antaŭfason.
- `CancelHub::new`: krei senŝlosilan enirejon por ĉiu kerno.
- `CancelHub::pid_for` / `owner_of` / `route`: allokigi, lokalizi kaj direktigi kompletan `CancelReq` laŭ pid; `route_u32` kongruas kun malnovaj nulŝlosilaj vokoj.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registri sesion sur ĉi tiu kerno per konstanta-tempa validigo; eniroj konservas nur 16-bajtan MAC; `register_u32` kongruas kun malnovaj vokoj.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: senstata derivi `CancelKey` el `pid`, `conn_epoch` kaj protokola versio; senaktivaj sesioj ne bezonas konservi ŝlosilojn.
- `is_ktls_close_notify`: detekti `EIO` ĉe la limoj de kTLS-registroj.
- `serve_cancel`: konsumi nuligajn petojn sur la kerno, kie la sesio troviĝas; validigaj malsukcesoj ne ekigas `AbortToken`.
- `Shutdown`: kopii la komunan SIGINT/SIGTERM-lanĉilon kaj la malŝaltan elsendon; `wait` blokas event-orientite, `trigger` iniciatas mane.

### Kliento

- `connect_tcp`: Happy Eyeballs v2, unue solvas la domajnnomon por duobla stako, poste interplektas konektojn.
- `connect_uds`: konekti al loka soketo.
- `dial`: elektadi unuforme laŭ `Endpoint`.
- `ReplCfg`, `PgReplClient`: komencas per `replication=database`, SCRAM-SHA-256-aŭtentikigo, kaj opcia TLS en uzantospaco (sen ŝlosilekstraktado); `start_replication` sendas `START_REPLICATION` kaj konsumas ĝis `CopyBothResponse`, poste interŝanĝas `XLogData`, `PrimaryKeepalive` kaj `StandbyStatusUpdate`; `stream_mut` ebligas al aliaj replicaj komandoj reuzi la saman kadrakanalon.

## Trafoj de la dezajno

Legaj buferoj estas luataj el `BufPool`: la unua bloko estas fiksa je 4 KiB, kaj se kadro alvenas ene de unu aŭ du legoj, ĝi estas pruntata rekte sen kadrojara kopiado. Kadroj superantaj la 64-KiB-an limon de la buferaro revenas al amasigila bufero, kies kapacito duobliĝas laŭ la nuna grandeco, dum legoj postulas amortizitan O(n); post plena konsumado, buferoj superantaj kvar legablokojn estas liberigitaj. Verĉaj buferoj estas tuj redonataj post elverŝo, kaj senaktivaj konektoj tenas neniujn buferojn en uzantospaco.

Verĉoj estas grupigitaj laŭ kadroj. Kiam grupo superas la kapaciton de la unua segmento, dua segmento estas malfermita anstataŭ ol kopii la tutan unuan segmenton en pli grandan buferon; la elverŝo transdonas ambaŭ segmentojn al unuopa `writev` per `hio_buf::IoPair`, do tubaj respondoj kutime rezultas en unu sistema voko.

TLS-agordoj estas tenataj de rustls malantaŭ `Arc` — la sola komuna limo en ĉi tiu kratejo; post kiam konekto estas establita, ĉiu kerno konservas nur `Rc<TlsAcceptor>` kaj `Rc<BufPool>`.

Kancelaj petoj povas atingi ĉiun kernon; `CancelHub` elektas enirejon nur laŭ la pid, ne enkondukante blokojn. La celkerno validigas 16-bajtajn MAC-on aŭ derivitan ŝlosilon per konstanttempa komparo, kaj nur post validigo la `AbortSource` de tiu kerno informas la sesion.

Rekta TLS uzas `MSG_PEEK` por sondi unu bajton sen konsumi la ricevadan vicon; manŝakoj, aŭtentikigo kaj replicaj kadroj ĉiuj reuzas la saman `PgStream` kaj la buferaron de ĉiu kerno.

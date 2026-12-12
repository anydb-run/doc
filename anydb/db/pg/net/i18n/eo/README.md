# anydb_pg_net

Retala tavolo de anydb: ĉiu hio-labora kerno sendepende aŭskultas TCP kaj Unix-domajn soketojn, plenumas la PostgreSQL-startan interkonsenton kaj TLS-ĝisdatigon, kaj provizas reuzeblajn dividitajn flukadronojn, transkernan nuligan rutadon kaj elegantan malŝalton.

La unukerna rultempo bazita sur [hio](https://atomgit.com/net3/hio): la varma vojo ne dividas staton inter fadenaroj. Malŝalto estas pelata de signala watch kaj nulbufera malferma elsendo, sen tempiga sondado.

## Trajtoj

- Ĉiu kerno aŭskultas la saman TCP-adreson per `bind_reused`, kaj la kerno distribuas konektojn inter la kernaj atendovicoj; la sama interfaco ankaŭ subtenas lokajn soketojn en la formo `/tmp/.s.PGSQL.<port>`.
- La starta pakaĵo akceptas ĉiun subversion de la ĉefa versio 3; subversionoj pli altaj ol 3.2 estas transdonitaj al la servilo por retroiro, kiu sendas `NegotiateProtocolVersion`, kaj la transdona tavolo ne rifuzas anticipe.
- `SSLRequest` estas ĝisdatigita surloke al [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); la konekto dividas la buferaron de la kerno per `NetCore::shared_pool()`.
- Kiam la unua byto estas `0x16`, oni traktas ĝin per rekta TLS (`sslnegotiation=direct`): unue oni faras peek por esplori, la bytoj restas en la kerna ricevovico, kaj la TLS-tavolo rekte legas ClientHello, sen kunmeti prefikson aŭ atendi `SSLRequest`.
- Post aktivigo de la `tls`-trajto de `hio`, oni uzas kTLS: tuj post la fino de la manŝakado, la ŝlosiloj de la trafiko estas transdonitaj al la kerno, kaj la TLS-stato en la uzantospaco estas nuligita; `-EIO` raportita de la kerno ĉe registroj (pro `close_notify` de la alia flanko) estas normaligita al normala EOF.
- `NetCfg::tls_mode` provizas `Disabled`, `Allow` kaj `Require`: kiam certifikato ne estas agordita, `Allow` retroiras al `Disabled`, permesante starton sen certifikato; `Require` respondas al klar-teksta `StartupMessage` per SQLSTATE `28000`.
- TLS-certifikatoj estas varme ŝanĝataj unukerne per `TlsAcceptorSlot`; SIGHUP ekigas relegadon de la dosieroj, dum daŭrantaj manŝakadoj plu uzas la malnovan certifikaton.
- `PgStream` pruntediras 4 KiB-blokon el la buferaro nur ĉe la unua legado; normalaj kadroj ne estas kopiataj. Kiam senaktiva, ĝi ne tenas legajn aŭ skribajn buferojn; senaktiva atendado kovras nur `AsyncReadable::readable()`, kaj tempolimo ne nuligas daŭrantan `io.read`.
- Klar-tekstaj kaj kTLS-konektoj povas esti senaktigitaj al `IdleState` per `into_idle` kaj parkitaj en `hio::idle::IdleTcpSet`; `from_idle` restarigas la sekvajn legadojn, kaj se ankoraŭ restas buferitaj bytoj, ĝi returnas `WouldBlock`. La unua legado de klar-teksto uzas `recv_managed()`.
- `CancelHub` rutadas `CancelReq` al la kerno de la sesio laŭ `pid % core_cnt`; `CancelRegistry` konservas nur 16-bitan ŝlositan MAC-on, kaj `derive_cancel_secret` povas senstata derivi ŝlosilojn laŭ `pid`, la generacio de la konekto kaj la protokola versio.
- `Shutdown` estas vekita de `watch_shutdown_with` kaj la malferma elsendo de `hio::chan`; `wait()` ne agordas sondan intervalon.
- Klientoj unuece uzas `connect_tcp` (Happy Eyeballs v2) kaj `connect_uds` por konektiĝi; `PgReplClient` provizas elirajn konektojn por logika reprenado.

## Uzo

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Repetu ĉiun protokolan kadron post la starta pakaĵo.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Se ne estas atendataj legadoj, tuj reskribu por eviti prokrastitan ACK.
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

En plurkerna rultempo, uzu `#[hio::main(core_cnt = 2, mode = "each")]`; ĉiu kerno plenumas la saman ligadan logikon kaj tiel reuzebligas la adreson. Plena ekzemplo troviĝas en `examples/echo.rs`.

## Interfacoj

### Aŭskultado

- `Listener::bind_tcp`: ligas TCP per `bind_reused`; pluraj kernoj povas ligi la saman adreson.
- `Listener::bind_uds`: ligas Unix-domajn soketojn; `uds_path(port)` donas la defaŭltan vojon de PostgreSQL.
- `Listener::accept`: akceptas konektojn kaj, laŭbezone, kompletigas `SSLRequest`/TLS-interkonsenton, returnante `Incoming::Conn` aŭ `Incoming::Cancel`.
- `Listener::serve`: interne traktas ĉiun sesion; samtempaj sesioj estas unuece planataj de `anydb_net::CoreServer`.
- `NetCfg`: agordas kadran kanalon, TLS, `TlsMode`, nuligan rutadon, startan tempolimon kaj `TCP_NODELAY` (ŝaltita defaŭlte); `tcp_defer_accept`, `keep_alive` kaj `tcp_user_timeout` respektive mapas al `TCP_DEFER_ACCEPT`, `TCP_KEEP*` kaj `TCP_USER_TIMEOUT`, kaj estas malŝaltitaj defaŭlte. Se la subaĵo ne subtenas la opciojn, oni nur registras deĉifran logon sen interrompi akceptadon; `effective_tls_mode` donas la efektive plenumatan politikon.
- La aŭskultanto ne agordas `SO_RCVBUF`/`SO_SNDBUF`, sed lasas la ricevajn kaj sendajn buferojn esti aŭtomate optimumigitaj de la kerno.

### Sesioj

- `Conn::read_startup`: legas la startan pakaĵon.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipigitaj operacioj por legado kaj skribo de kadroj.
- `PgStream::buffered_in`: nombro de buferitaj sed ne konsumitaj petaj bytoj.
- `PgStream::pending_out`: nombro de respondaj bytoj atendantaj flush.
- `Conn::into_idle` / `Conn::from_idle`: senaktigo kaj restarigo de senaktiva konekto; `PgStream::into_idle` returnas `Error::IdleWouldBlock` se ankoraŭ restas sendaj aŭ ricevaj buferoj.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: klar-teksto, miksa kaj deviga TLS; `Require` rifuzas klar-tekstan startadon kaj mapas al `28000`.
- `TlsSource::pem` / `der`：Fonto de la atestilo; subtenas PEM-dosierojn aŭ dum funkciado generitajn DER-dosierojn.
- `TlsAcceptorSlot::new` / `with_pool`：Kreas akceptanton por ĉi tiu kerno, kunhavigante la buferan aron.
- `TlsAcceptorSlot::reload` / `install`：Relegas aŭ anstataŭigas la atestilon.
- `TlsAcceptorSlot::arm_reload`：Aŭtomata varma anstataŭigo per SIGHUP.

### Nuligo kaj malŝalto

- `CancelReq`：Fiksa-longa POD, portanta pid-on, la ŝlosilan longon kaj 256-bajtan ŝlosilan buferon; `new` kontrolas 4 ĝis 256 bajtoj, kaj `secret_slice` prenas la validan antaŭfikon.
- `CancelHub::new`：Kreas senŝlosilan ricevkeston por ĉiu kerno.
- `CancelHub::pid_for` / `owner_of` / `route`：Asignas, lokalizas kaj rutigas kompletan `CancelReq` laŭ pid; `route_u32` kongruas kun la malnova nul-ŝlosila voko.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Registras la sesion ĉe ĉi tiu kerno kaj faras konstant-tempan kontrolon; eniroj konservas nur 16-bajtan MAC; `register_u32` kongruas kun la malnovaj voko.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Senstataĵe derivas `CancelKey` laŭ `pid`, `conn_epoch` kaj protokola versio; senaktivaj sesioj ne bezonas konservi ŝlosilojn.
- `is_ktls_close_notify`：Identigas `EIO` ĉe la registrolimoj de kTLS.
- `serve_cancel`：Konsumas nuligajn petojn ĉe la kerno kie la sesio loĝas; fiaskinta kontrolado ne aktivigas `AbortToken`.
- `Shutdown`：Kopias la kunhavigitajn SIGINT/SIGTERM-luktojn kaj la malŝaltan elsendon; `wait` atendas evente, kaj `trigger` aktivigas permane.

### Kliento

- `connect_tcp`：Happy Eyeballs v2; la nomo unue estas duoblastake malsamasigita, poste konkure rapide konektas interŝanĝe.
- `connect_uds`：Konektas al loka soketo.
- `dial`：Elektas unuece laŭ `Endpoint`.
- `ReplCfg`、`PgReplClient`：Lanĉas per `replication=database`, aŭtentikas per SCRAM-SHA-256, povas elekti TLS en uzantospaco (sen aktivigi ŝlosil-elprenon); `start_replication` sendas `START_REPLICATION` kaj konsumas ĝis `CopyBothResponse`, poste sendas kaj ricevas `XLogData`, `PrimaryKeepalive` kaj `StandbyStatusUpdate`; `stream_mut` permesas al aliaj replicaj komandoj reprenuzi la saman kadran kanalon.

## Ĉefaj dezajnaj punktoj

La lega bufero estas pruntata el `BufPool`: la unua bloko havas fiksajn 4 KiB; kiam kadro alvenas post unu aŭ du legoj, ĝi estas rekte pruntata sen kopiado kadron post kadro. Kadroj super la pusa limo de 64 KiB revenas al staka bufero, kies kapacito estas duobligata laŭ la nuna grandeco, kun amortizita lega komplekseco O(n); post plena konsumo, buferoj superantaj 4 legablokojn estas liberigitaj; skribaj buferoj estas tuj redonataj post flush, kaj senaktivaj konektoj ne okupas buferojn en uzantospaco.

La skribflanko amasigas laŭ kadroj. Kiam la amo superas la kapaciton de la unua segmento, malfermas la dua segmento, kaj la unuan segmenton plene ne plu kopiatas en pli grandan buferon; la malflustro transdonas ambaŭ segmentojn al unu `writev` per `hio_buf::IoPair`, kaj la pipelinata respondo kutime kaŭzas nur unu sisteman vokon.

La TLS-agordo estas tenata de rustls per `Arc`, kio estas la sola komuna limo de ĉi tiu crate; post la establo de konekto, ĉiu kerno konservas nur `Rc<TlsAcceptor>` kaj `Rc<BufPool>`.

Kancela peto povas atingi ajnan kernon; `CancelHub` elektas la ricevkeston nur laŭ pid, sen enkonduki blokojn; la celkerno faras konstant-tempan komparon por kontroli 16-bajtan MAC-on aŭ derivitan ŝlosilon, kaj nur post sukceso la `AbortSource` de ĉi tiu kerno informas la sesion.

Rekta TLS uzas `MSG_PEEK` por esplori nur unu baji, ne elĉerpante la ricevadan vicon; manovrado, aŭtentigo kaj replikitaj kadroj ĉiuj reuzas la saman aron de `PgStream` kaj la per-kernan buferpilon.

# anydb_pg_net

La reta aliro-tavolo de anydb: ĉiu labora kerno de hio sendepende aŭskultas TCP kaj Unix-domajn soketojn, kompletigas la startan interkonsenton de PostgreSQL kaj la TLS-ĝisdatigon, kaj provizas reuzeblajn kadrigitajn fluojn, interkernan nuligan rutadon kaj elegantan malŝaltadon.

Unukerna rultempo bazita sur [hio](https://atomgit.com/net3/hio); la varma vojo ne dividas iun staton inter fadenoj. La malŝalto estas pelata de signal-aŭskultado kaj nulkapacita malŝalta elsendo — perioda sondado ne bezonas.

## Trajtoj

- Ĉiu kerno aŭskultas la saman TCP-adreson per `bind_reused`; la kerno distribuas konektojn al la vicoj de la diversaj kernoj. La sama interfaco subtenas ankaŭ lokajn soketojn en la formo `/tmp/.s.PGSQL.<port>`.
- La starta pakaĵo akceptas ĉiun subversion de la ĉefa versio 3; subversionoj pli altaj ol 3.2 estas transdonitaj al la servilo por retroceda traktado, kaj la servilo sendos `NegotiateProtocolVersion`. La transporta tavolo ne rifuzas anticipe.
- `SSLRequest` estas ĝisdatigita surloke al [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); la konektoj dividas la buferaron `NetCore::shared_pool()` de ĉiu kerno.
- Kiam la unua bajto estas `0x16`, temas pri rekta TLS (`sslnegotiation=direct`): oni unue rigardu (peek), tiel ke tiuj bajtoj restu en la kerna ricev-vico; la TLS-tavolo rekte legas ClientHello, sen kunmeti prefikson aŭ atendi `SSLRequest`.
- Post aktivigo de la `tls`-funkcio de `hio`, la trafiko iras tra kTLS: tuj post la fino de la manŝakado, la trafika ŝlosilo estas transdonita al la kerno, kaj la TLS-stato en uzantospaco estas nuligita; la `-EIO`, raportita de la kerno ĉe registrojlimoj (la kontraŭa `close_notify`), estas normaligita al pura EOF.
- `NetCfg::tls_mode` ofertas `Disabled`, `Allow` kaj `Require`: kiam atestilo ne estas agordita, `Allow` retrocedas al `Disabled`, tiel permesante starton sen atestiloj; por neĉifrita `StartupMessage`, `Require` redonas SQLSTATE `28000`.
- La TLS-atestiloj estas varme anstataŭigitaj laŭ kerno per `TlsAcceptorSlot`; SIGHUP instigas relegadon de la dosieroj, dum daŭrantaj manŝakadoj plu uzas la malnovajn atestilojn.
- `PgStream` pruntas unu 4 KiB-blokon el la buferaro nur dum la unua legado; ordinaraj kadroj ne estas kopiataj. En senaktiveco ĝi ne tenas nek legajn nek skribajn buferojn; la senaktiva atendado ĉirkaŭas nur `AsyncReadable::readable()`, kaj la tempolimo ne nuligas daŭrantan `io.read`.
- Kaj neĉifritaj kaj kTLS-konektoj povas esti senaktivigitaj per `into_idle` al `IdleState` kaj metitaj en `hio::idle::IdleTcpSet`; `from_idle` reakiras la sekvajn legadojn kaj, se ankoraŭ restas bajtoj en la bufero, redonas `WouldBlock`. La unua neĉifrita legado trapasas `recv_managed()`.
- `CancelHub` rutigas `CancelReq` al la sesia kerno per `pid % core_cnt`; `CancelRegistry` konservas nur 16-bajan MAC kun ŝlosilo, dum `derive_cancel_secret` senstata derivas la ŝlosilon el `pid`, la konekta ciklo kaj la protokola versio.
- `Shutdown` estas vektita de `watch_shutdown_with` kaj de la malferma elsendo de `hio::chan`; `wait()` ne uzas sondadintervalon.
- La kliento unuigas la kramlan logikon de `connect_tcp` (Happy Eyeballs v2) kaj `connect_uds`; `PgReplClient` provizas eliran logika-kopian konekton.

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
    // Kiam ne restas atendataj legdatumoj, tuj reskribu por eviti prokrastitajn konfirmojn.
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

Por plurkerna rultempo, uzu `#[hio::main(core_cnt = 2, mode = "each")]`; ĉiu kerno plenumas la saman ligadan logikon por dividi la adreson. Por kompleta ekzemplo, vidu `examples/echo.rs`.

## API

### Aŭskultado

- `Listener::bind_tcp`: ligas TCP per `bind_reused`; pluraj kernoj povas ligi la saman adreson.
- `Listener::bind_uds`: ligas Unix-domajn soketojn; `uds_path(port)` generas la defaŭltan pation de PostgreSQL.
- `Listener::accept`: akceptas konekton kaj kompletigas `SSLRequest`/TLS-negociadon laŭbezone; liveras `Incoming::Conn` aŭ `Incoming::Cancel`.
- `Listener::serve`: traktas sesiojn sinsekve; konkurencaj sesioj estas unuece asignitaj al `anydb_net::CoreServer`.
- `NetCfg`: agordas kadrajn kanalojn, TLS, `TlsMode`, nuligan rutadon, startajn tempolimojn kaj `TCP_NODELAY` (aktivigita defaŭlte); `tcp_defer_accept`, `keep_alive` kaj `tcp_user_timeout` respektive respondas al `TCP_DEFER_ACCEPT`, `TCP_KEEP*` kaj `TCP_USER_TIMEOUT`, kaj ĉiuj estas malaktivigitaj defaŭlte — se la malantaŭa sistemo ne subtenas iun opcion, oni nur registras deĉifran logon sen interrompi la akceptadon de konektoj; `effective_tls_mode` raportas la efektive validan politikon.
- La aŭskultilo ne agordas `SO_RCVBUF`/`SO_SNDBUF`; la ricev- kaj sendbuferoj estas lasitaj al aŭtomata agordo fare de la kerno.

### Sesioj

- `Conn::read_startup`: legas la startan pakaĵon.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: en- kaj eligo de kadroj kun tipo.
- `PgStream::buffered_in`: la nombro de buferitaj sed ankoraŭ netraktitaj petaj bajtoj.
- `PgStream::pending_out`: la nombro de respondaj bajtoj atendantaj esti elverŝitaj.
- `Conn::into_idle` / `Conn::from_idle`: eltiras kaj reakiras la staton de senaktiva konekto; se ankoraŭ restas restantaj datumoj en la send- aŭ ricevbufero, `PgStream::into_idle` redonas `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: neĉifrita, miksita kaj deviga TLS; `Require` rifuzas neĉifritan starton kaj mapas ĝin al `28000`.
- `TlsSource::pem` / `der`: fonto de atestiloj, subtenante PEM-dosierojn aŭ dumfunkcie generitajn DER-datumojn.
- `TlsAcceptorSlot::new` / `with_pool`: krei TLS-akceptilon por ĉi tiu kerno, kun komuna bufraro.
- `TlsAcceptorSlot::reload` / `install`: rekomisi aŭ anstataŭigi atestilojn.
- `TlsAcceptorSlot::arm_reload`: aŭtomata varma anstataŭigo je SIGHUP-ricevo.

### Forigo kaj Fermo

- `CancelReq`: fiksgranda POD enhavanta pid, ŝlosillongon kaj 256-bajtajn ŝlosilbuferon; `new` validas 4 ĝis 256 bajtoj, `secret_slice` revenas validan antaŭparton.
- `CancelHub::new`: krei senŝlosilan enirkeston por ĉiu kerno.
- `CancelHub::pid_for` / `owner_of` / `route`: per pid distribui, lokaligi kaj ruli plenan `CancelReq`; `route_u32` kongrua kun malnova nul-ŝlosila voko.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registri sesion en ĉi tiu kerno per konstanta-tempa kontrolo; eniro ne enhavas ol 16-bajtajn MAC; `register_u32` kongrua kun malnova voko.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: senstata derivi `CancelKey` el `pid`, `conn_epoch` kaj protokoloversio; senaktivaj sesioj ne postulas ŝlosilan stokadon.
- `is_ktls_close_notify`: detekti `EIO` ĉe kTLS-registrlimo.
- `serve_cancel`: trakti foran peton en la kerno kie la sesio loĝas; malsukcesa validado ne ekscias `AbortToken`.
- `Shutdown`: kopii komunan SIGINT/SIGTERM-lanĉilon kaj fermradion; `wait` blokas per eventa movo, `trigger` mane ekscias.

### Kliento

- `connect_tcp`: Happy Eyeballs v2, unue solvi gastinon por duŝtaka subteno, poste intermete krei konektojn.
- `connect_uds`: krei konekton al loka soketo.
- `dial`: egale elekti laŭ `Endpoint`.
- `ReplCfg`, `PgReplClient`: komenci per `replication=database`, kun SCRAM-SHA-256 atestado kaj elektaba uzospaca TLS (sen ŝlosila extra); `start_replication` sendas `START_REPLICATION` kaj konsumas ĝis `CopyBothResponse`, poste interŝanĝas `XLogData`, `PrimaryKeepalive` kaj `StandbyStatusUpdate`; `stream_mut` permesas aliajn replikaĵajn ordenojn reuzi saman framon.

## Dezajnoglitaĵoj

Legobuferoj estas prenataj el `BufPool`: la unua bloko estas fikse 4 KiB; se framo alvenas en unu aŭ du legoj, ĝi estas reuzebla sen framo-kaŝado. Framoj super la 64 KiB limo de la pool falas al heap-buferejo, kapaciĝante duoble laŭ nuna grandeco; la amortizita malkomplekseco de legado estas O(n); post plena konsumo, buferoj super kvar legoblokoj estas liberigitaj. Skribobuferoj estas rehavaj post refreŝigo; liberaj konektoj ne konservas uzospacajn buferojn.

Skribo estas traktata laŭ framo-lotigo. Kiam la loto superas la unuan segmenton, malfermas la duan anstataŭ ol kopii la unuan tute al pli granda bufero; la refreŝigoperado trans `hio_buf::IoPair` donas ambaŭ segmentojn al unusola `writev`, do tublinia respondo kutime bezas nur unu sisteman vokon.

La TLS-aranĝo estas tenata de rustls per `Arc` — tio estas la nura komuna limo en ĉi tiu crate; post konekta establo, ĉiu kerno ne tenas ol `Rc<TlsAcceptor>` kaj `Rc<BufPool>`.

Foraj petoj povas falen al iu ajn kerno; `CancelHub` elektas enirkeston nur per pid, enportante neniun ŝlosilon. La celo-kerno validas 16-bajtajn MAC aŭ derivitan ŝlosilon per konstanta-tempa komparo, kaj nur post sukcesa validado la `AbortSource` de tiu kerno scivigas la sesion.

Rekta TLS uzas `MSG_PEEK` por sondi unu bajton sen konsumo de la ricevotavolo; manokupo, atestado kaj relikaj framoj reuzas saman `PgStream` kaj per-kernan bufraron.

# anydb_pg_net

Katêya erişîna tora anydb: her hêla xebata hio bi awayekî serbixwe li ser soketa TCP û soketa derya Unix diguhêze, guftûgûya destpêkirina PostgreSQL û nûjenkirina TLS temam dike, û pelên çerxî yên dubare bikaranîn, rêveberiya betalkirina di navbera hêlan de, û girtina nerm peyda dike.

Rûnkera hêla yekane ya li ser bingeha [hio](https://atomgit.com/net3/hio); rêyên germ tu rewşê di navbera hêlan de parve nakin. Girtina programê bi çavdêriya sinyal û belavbûna girtinê ya buffer-a sifir tê meşandin—tu pirsînayina perîyodîk tune.

## Taybetmendî

- Her hêl li ser heman nexşeya TCP bi rêya `bind_reused` diguhêze; kernel girêdanan ber rêza per-hêl dabeş dike. Heman rûxer jî soketa herêmî bi şiklê `/tmp/.s.PGSQL.<port>` piştgirî dike.
- Peyamka destpêkirinê her qeleya biçûk a qeleya mezin a 3 qebûl dike; qeleên biçûk ên li jor 3.2 ber servera ji bo vegerê tên danîn, ku `NegotiateProtocolVersion` dişîne. Katêya veguhastinê zû na-redê dike.
- `SSLRequest` li cihê xwe ber [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) nûjen dike; girêdanan buffer pool-a `NetCore::shared_pool()` ya per-hêl parve dikin.
- Dema pîla yekem `0x16` be, TLS-a raster (`sslnegotiation=direct`) çalak e: pêşî binihêre da ku pîl di rêza wergirîna kernel de bimînin; katêya TLS raster ClientHello dixwîne bêyî veqetandina pêşxanî an jî çavkirina `SSLRequest`.
- Dema taybetmendiya `tls` a `hio` hatiye çalakkirin, mebesta torê bi kTLS derbas dibe: dema destdanişta temam bibe, kûlên mebestê ber kernel tên danîn û rewşa TLS a herêma bikarhêner sifir dibe; `-EIO` ya ku kernel di sînorên tomaran de (`close_notify` ya hemberî) tên ragihandin, ber EOF-a paqij tê normalîzekirin.
- `NetCfg::tls_mode` `Disabled`, `Allow`, û `Require` pêşkêş dike: dema tu sertîfîka neyabe danîna, `Allow` ber `Disabled` dakevine, destpêkirina bi sertîfîka-sifir mumkun dibe; `Require` ji bo `StartupMessage` ya rastîn SQLSTATE `28000` vedigere.
- Sertîfîkayên TLS per-hêl bi rêya `TlsAcceptorSlot` bi awayekî germ tên guheztin; SIGHUP bixwîna nû ya navçeyê dest pê dike, dema ku destdanîşta di navbera de bi sertîfîkaya kevn berdewam dikin.
- `PgStream` blok-a 4 KiB tenê di xwînana yekem de ji buffer pool digire; çerxên asayî nayên kopîkirin. Dema bêkar, tu buffer a xwîn/dinê nayê hilanîn; lêçûna bêkar tenê `AsyncReadable::readable()` dorpêçe, û derbasbûna demê `io.read` a di navbera de na-betal dike.
- Hem girêdanên rastîn (plaintext) û hem jî kTLS dikarin bi rêya `into_idle` ber `IdleState` werin torekirin û di `hio::idle::IdleTcpSet` de werin parêzkirin; `from_idle` xwînên paşîn didomîne û dema pîlên buffer hene `WouldBlock` vedigere. Xwîna rastîn a yekem bi rêya `recv_managed()` derbas dibe.
- `CancelHub` `CancelReq` bi rêya `pid % core_cnt` ber bi navenda sesyonê ve radişîne; `CancelRegistry` tenê MAC-ek bi kilîdê 16-byteî diparêze, û `derive_cancel_secret` bêdewletî ji `pid`, hilberandina girêdanê û guhertoya protokolan kilîdan derdixe.
- `Shutdown` bi `watch_shutdown_with` û daxuyaniya girtina `hio::chan` tê xewandin; `wait()` tu navbera pollkirinê bi kar nayîne.
- Kliyan `connect_tcp` (Happy Eyeballs v2) û dialinga `connect_uds` yek dike; `PgReplClient` girêdanên replikasyona lojîkî derve peyda dike.

## Bikaranîn

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Piştî pakêta destpêkirinê, her çarçoveya protokolê dengvedin dike.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Dema xwendinên mayî nebin, yekser dinivîse, ji ACK-ê dereng pêşî dike.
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

Ji bo runtimeên pir-navendî, `#[hio::main(core_cnt = 2, mode = "each")]` bi kar bînin; her navend heman lojîka girêdanê dixebitîne da ku navnîşanê parve bike. Ji bo mînakeke temam, `examples/echo.rs` bibînin.

## API

### Guhdarîkirin

- `Listener::bind_tcp`: bi rêya `bind_reused` TCP girêdide; çend navend dikarin heman navnîşanê girêdin.
- `Listener::bind_uds`: soketa domaina Unixê girêdide; `uds_path(port)` rêya standard a PostgreSQLê dide.
- `Listener::accept`: girêdanekê qebûl dike û li gorî pêdiviyê `SSLRequest`/gotinûgotina TLSê temam dike, `Incoming::Conn` an `Incoming::Cancel` vedigere.
- `Listener::serve`: her sesyonê bi awayê rasterast diparêze; sesyonên hevdem bi awayekî yekreş ber bi `anydb_net::CoreServer` ve tên şandin.
- `NetCfg`: kanala çarçoveyan, TLS, `TlsMode`, rêberiya betalkirinê, dema derengiya destpêkirinê û `TCP_NODELAY` (bi standardî çalak) saz dike; `tcp_defer_accept`, `keep_alive` û `tcp_user_timeout` bi rêzê bi `TCP_DEFER_ACCEPT`, `TCP_KEEP*` û `TCP_USER_TIMEOUT` ve têkildar in, hemû bi standardî neçalak in—eger backend vebijarkekê piştgirî neke, loga şîroveyek bêyî astengkirina qebûlkerdanê tê tomarkirin; `effective_tls_mode` polîtîkaya rastîn a pêkanînê rapore dike.
- Guhêrker `SO_RCVBUF`/`SO_SNDBUF` nayên danîn; bafirên wergirtin û şandinê tên hiştin ku bi awayê xweber ji aliyê kernelê ve bên ayarkirin.

### Rûniştin

- `Conn::read_startup`: pakêta destpêkê dixwîne.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O-ya çarçoveyên bi cureyî.
- `PgStream::buffered_in`: hejmara baytên daxwazê yên hatine bafirkirin lê hîn nehatine xwarin.
- `PgStream::pending_out`: hejmara baytên bersivê yên li benda şemitandinê.
- `Conn::into_idle` / `Conn::from_idle`: têkçêkirin û vegerandina girêdanên bêkar; `PgStream::into_idle` dema ku hîn bafirên şandin an wergirtinê hebin, `Error::IdleWouldBlock` vedigere.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nivîsa sade, tevlihev û TLS-ya mecbûrî; `Require` destpêka bi nivîsa sade red dike û bi `28000` tê nexşandin.
- `TlsSource::pem` / `der`: çavkaniya sertîfîkayê, ku pelên PEM an DER-ê yên di dema xebatê de hatine çêkirin piştgirî dike.
- `TlsAcceptorSlot::new` / `with_pool`: ji bo vê navokê qebûlkerek çêbike, komeke bafiran parve dike.
- `TlsAcceptorSlot::reload` / `install`: sertîfîkayê ji nû ve bar bike an biguhezîne.
- `TlsAcceptorSlot::arm_reload`: guherandina germ a xweber li ser SIGHUP.

### Betalkirin û girtin

- `CancelReq`: POD-yeke bi mezinahiya sabît ku pid, dirêjahiya mifteyê û bafireke mifteyê ya 256 baytî dihewîne; `new` 4 heta 256 baytî piştrast dike, `secret_slice` pêşgira derbasdar vedigere.
- `CancelHub::new`: ji bo her navokê qutiyeke têketinê ya bêqefl çêbike.
- `CancelHub::pid_for` / `owner_of` / `route`: li gorî pidê `CancelReq`-eke temam veqetîne, bibîne û rê bike; `route_u32` bi bangên kevn ên bê mifteyê re lihevhatî ye.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: rûniştinekê bi piştrastkirina bi dema sabît li ser vê navokê tomar bike; ketin tenê MAC-yeke 16 baytî depokî ne; `register_u32` bi bangên kevn re lihevhatî ye.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bêyî rewşê `CancelKey`-ek ji `pid`, `conn_epoch` û guhertoya protokolê derxîne; rûniştinên bêkar ne hewce ne ku mifteyan depokî ne.
- `is_ktls_close_notify`: li ser sînorên tomarên kTLS-ê `EIO` tespît bike.
- `serve_cancel`: daxwazên betalkirinê li ser navoka ku rûniştin lê ye bixwe; kêmasiyên piştrastkirinê `AbortToken` çalak nakin.
- `Shutdown`: kilîta parvekirî ya SIGINT/SIGTERM û ragihandina girtinê kopî bike; `wait` bi awayê bûyer-sûrêdengî asteng dike, `trigger` bi destan dest pê dike.

### Xerîdar

- `connect_tcp`: Happy Eyeballs v2, navê hostê ji bo stacka du-qatî pêşî çareser dike, paşê girêdan bi awayê navberî pêk tîne.
- `connect_uds`: bi soketeke herêmî re girêdanê pêk bîne.
- `dial`: li gorî `Endpoint` bi awayekî yekreng hilbijêre.
- `ReplCfg`, `PgReplClient`: bi `replication=database`, rastnivîsandina SCRAM-SHA-256, û TLS-ya opsional a qada bikarhêner (bê derxistina mifteyan) dest pê dikin; `start_replication` peyama `START_REPLICATION` dişîne û heta `CopyBothResponse` dixwe, paşê `XLogData`, `PrimaryKeepalive` û `StandbyStatusUpdate` bi hev re diguherîne; `stream_mut` dihêle ku fermanên din ên replîkasyonê heman kanala çarçoveyê ji nû ve bi kar bînin.

## Xalên sereke yên sêwiranê

Bufêrên xwendinê ji `BufPool` tên kirêkirin: bloka yekem bi awayekî sabît 4 KiB e, û dema ku çarçoveyek di nav yek an du xwendinan de tê gihandin, ew rasterast bêyî kopîkirina her çarçoveyê tê deynkirin. Çarçoveyên ku ji sînorê 64 KiB ê poolê derbas dibin, vedigerin bufêreke heapê; kapasîteya wê li gorî mezinahiya heyî du qat dibe û xwendin bi awayekî amortîzekirî O(n) ne. Piştî ku hemû naverok tê bikaranîn, bufêrên ku ji 4 blokeyên xwendinê mezintir in tên berdan. Bufêrên nivîsandinê piştî flushê yekser tên vegerandin, û girêdanên bêkar tu bufêrên qada bikarhêner nahewînin.

Nivîsandin li gorî her çarçoveyê di koman de tên kirin. Dema ku komek ji kapasîteya segmenta yekem derbas dibe, segmenteke duyem tê vekirin, li şûna ku segmenta yekem bi tevahî bê kopîkirin û di bufêreke mezintir de bê danîn; flush her du segmentan bi rêya `hio_buf::IoPair` dişîne yek `writev`, ji ber vê yekê bersivên pipelined bi gelemperî tenê yek calla pergalê çêdikin.

Konfîgurasyonên TLS ji aliyê rustls ve li pişt `Arc`-ekê tên parastin—ev tenê sînorê hevpar di vê crate-ê de ye; piştî ku girêdan tê damezrandin, her core tenê `Rc<TlsAcceptor>` û `Rc<BufPool>` diparêze.

Daxwazên betalkirinê dikarin bigihîjin her core-ekê; `CancelHub` tenê bi pidê inboxek hilbijêre, bêyî ku tu lockan bikeve navberê. Core-ya hedefê bi berawirdkirina dema sabît, MAC-ya 16-byte an mifteya derketî piştrast dike, û tenê piştî vê piştrastkirinê `AbortSource` ya vê core-ê sessionê agahdar dike.

TLS-ya rasterast `MSG_PEEK` bi kar tîne da ku byteyekê bêyî xerckirina queuea wergirtinê biceribîne; handshake, rastnivîsandin û çarçoveyên replîkasyonê hemû heman `PgStream` û poola bufêrên her core-ê ji nû ve bi kar tînin.

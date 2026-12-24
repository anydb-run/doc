# anydb_pg_net

Qata dîtina torê ya anydb: her hêza kar a hio bi serbestî li ser TCP û socketên domênê Unix guhdarî dike, guhêgiyana destpêka PostgreSQL û bilindkirina TLS pêk tîne, û herikên çerxî ve-bikaranînî, rêgirtina bêrîbera di navbera hêzan de, û karîgeriya rawestandina nerm peyda dike.

Runtime ya hêzekî serbixwe li ser [hio](https://atomgit.com/net3/hio); rêça germ di navbera hêlan de rewşa wateyî parve nake. Rawestandin bi guhdarîya sînyala û belavkirina girtina buffer-sifir tê ajotin—peyvoya periyodîk ne hewceyî ye.

## Taybetmendî

- Her hêz bi `bind_reused` li ser heman agahîya TCP guhdarî dike; kernel girêdanan qeylî qonaxa her hêzê dibe. Heman rûber jî socketên cihê wekî `/tmp/.s.PGSQL.<port>` piştgirî dike.
- Pakêta destpêkê sub-versionê her awayî ya versîyona sereke 3 qebûl dike; sub-versionên ji 3.2 bilindtir li serverê werin vegerandin, server dê `NegotiateProtocolVersion` bide. Qatîbêra veguhertinê berî wê qêzî nake.
- `SSLRequest` bi cih [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ve diguhere; girêdan bi qonaxa bufferên `NetCore::shared_pool()` ya her hêzê re parve dike.
- Dema pîrkî yekem `0x16` be, ev TLS-yê rasterast e (`sslnegotiation=direct`): pêşî peek-ê bikin da ku van pîrkan di qonaxa qebûnkirinê ya kernelê de bihêlishin; qatîbêra TLS rasterast ClientHello-ê dixwîne, bêyî girêdana pêşgira an çewtekirina `SSLRequest`.
- Dema taybetmendiya `tls` a `hio` veqetandî be, qonax li kTLS-ê derbas dibe: piştî destpêkê, kalîteya qonaxê li kernelê tê dayîn û rewşa TLS-yê ya user-space tê sifirkirin; `-EIO` li sînorên qonaxê (bi `close_notify` ya aliyê din) hate anonskirin, tê wekî EOF-ê paqij normalîzekirin.
- `NetCfg::tls_mode` `Disabled`, `Allow` û `Require` peyda dike: dema sîfîr ne hatine diyarkirin, `Allow` bêtir dibe `Disabled`, bi vî awayî destpêkê bê sîfîr piştgirî dike; ji bo `StartupMessage` ya şeffaf, `Require` SQLSTATE `28000` vedigere.
- Sîfîrên TLS bi `TlsAcceptorSlot` li ser hêzan bi wêjî têne guherandin; SIGHUP xwendina nû ya dosyan çêdike, lê destpêkên di navbera de sîfîrên kevn bi kar tîne.
- `PgStream` tenê dema xwendina yekem e ji qonaxa bufferan beşeke 4 KiB-î dike; qonaxên normal nayên dînkirin. Dema bêkar e tu qonaxeke xwendin/vekirinê nagirt; çewtekirina bêkar tenê `AsyncReadable::readable()` tê dorpêçkirin, demkurtkirin xwendina `io.read` ya di navbera de naqêzîne.
- Girêdanên şeffaf û kTLS her du jî bi `into_idle` wekî `IdleState` qonaxa xwe diqêşînin û li `hio::idle::IdleTcpSet` têne danîn; `from_idle` xwendinên dûr vegerîne, û dema di qonaxê de hîn pîrk hene, `WouldBlock` vedigere. Xwendina yekem a şeffaf bi `recv_managed()` re derbas dibe.
- `CancelHub` bi `pid % core_cnt` `CancelReq`-ê qeylî hêza girêdanê dibe; `CancelRegistry` tenê MAC-ê 16-pîrkî bi kalîteyê hilgirtin dike, û `derive_cancel_secret` ji `pid`, nifşa girêdanê û versîyona protokola bê rewşî kalîteyê çêdike.
- `Shutdown` bi `watch_shutdown_with` û belavkirina girtina `hio::chan` tê bêtekirin; `wait()` bi intervalên peyvoyê karanîn nake.
- Klien li `connect_tcp` (Happy Eyeballs v2) û `connect_uds` ya diyalkirinê yekgirtî dike; `PgReplClient` girêdana replîkasyona derve peyda dike.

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
    // Dema daneyên xwendinê nebin, bi awayekî rasterast vegerê; destpêka qebûnkirinê qonaxê ne.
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

Ji bo runtime ya pir-hêz, `#[hio::main(core_cnt = 2, mode = "each")]` bikar bîne; her hêz heman lojîka girêdanê dexe komiyê da ku agahî parve bike. Ji bo mînakên tevahî li `examples/echo.rs` binêre.

## API

### Guhdarîkirin

- `Listener::bind_tcp`: bi `bind_reused` li TCP-ê girêdide; hêzên pir heman agahî girêdin.
- `Listener::bind_uds`: li socketên domênê Unix-ê girêdide; `uds_path(port)` rêya default a PostgreSQL-ê çêdike.
- `Listener::accept`: girêdanekê qebûl dike û li gorî pêdiviyê `SSLRequest`/gotinûgotina TLSê temam dike, `Incoming::Conn` an `Incoming::Cancel` vedigere.
- `Listener::serve`: cihên karibîna li rêzê derbar dike; cihên paralel li `anydb_net::CoreServer` têne qeyl kirin.
- `NetCfg`: qonaxên çerxê, TLS, `TlsMode`, rêgirtina bêrîber, demkurtkirina destpêkê û `TCP_NODELAY` (bi destpêkê veqetandî) diyar dike; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` bi rêz ve wekî `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` ne, bi destpêkê vala ne—eger piştî ne piştgirî bike vebijarka, tenê loga ceribandinê tê tomar kirin û qebûnkirina girêdanê nayê qonaxkirin; `effective_tls_mode` polîseya di rastî de bi kar tê anons dike.
- Guhdarî `SO_RCVBUF`/`SO_SNDBUF` nayê diyarkirin; qonaxên qebûnkirin û şandin bi awayekî xweber bi aliyê kernelê tên rastkirin.

### Rûniştin

- `Conn::read_startup`: pakêta daneyên destpêkê dixwîne.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ya qonaxên bi cure.
- `PgStream::buffered_in`: hejmara pîrkan ên xwestavî ku qonax bûye lê hîn nehatine derbas kirin.
- `PgStream::pending_out`: hejmara pîrkan ên bersivê ku li ber xweşbûnê manî.
- `Conn::into_idle` / `Conn::from_idle`: rewşa girêdana bêkar derdihêle û vedigerîne; dema qonaxeke şandin an qebûnkirinê hîn daneyên mayî bin, `PgStream::into_idle` `Error::IdleWouldBlock` vedigere.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: şeffaf, tevahî û mecbûrî TLS; `Require` destpêkê şeffaf qêzîne û wekî `28000` tê wekhevîkirin.
- `TlsSource::pem` / `der`: çavkaniya sertîfîkayê, ku pelên PEM an DER-ê yên di dema xebatê de hatine çêkirin piştgirî dike.
- `TlsAcceptorSlot::new` / `with_pool`：Ji bo vê navokê qebûlkera TLS ava bike û komeke tamponan parve bike.
- `TlsAcceptorSlot::reload` / `install`：Sertîfîkayê ji nû ve bar bike an biguhezîne.
- `TlsAcceptorSlot::arm_reload`：Dema SIGHUP were girtin, bi awayekî xweber guhertina germ pêk bîne.

### Betalkirin û girtin

- `CancelReq`：POD-ek bi mezinahiya sabît e ku pid, dirêjahiya mührê û tampona mührê ya 256 baytan dihewîne; `new` piştrast dike ku mezinahî di navbera 4 û 256 baytan de ye, `secret_slice` jî pêşengiya derbasdar vedigere.
- `CancelHub::new`：Ji bo her navokê qutiyeke wergirtinê ya bêqefl ava bike.
- `CancelHub::pid_for` / `owner_of` / `route`：Li gorî pid, `CancelReq`-a temam veqetîne, bibîne û rêber bike; `route_u32` bi bangkirinên kevn ên bê mührê re lihevhatî ye.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Li ser vê navokê rûniştinê bi kontrola dema sabît tomar bike; ketin tenê MAC-ekî 16 baytî diparêze; `register_u32` bi bangkirinên kevn re lihevhatî ye.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Bê rewş, ji `pid`, `conn_epoch` û guhertoya protokolê `CancelKey` derxîne; ji bo rûniştinên vala ne hewce ye ku mühr were hilanîn.
- `is_ktls_close_notify`：Li ser sînorên tomarên kTLS, `EIO` tespît bike.
- `serve_cancel`：Li ser navoka ku rûniştin lê ye daxwaza betalkirinê pêk bîne; kontrola têkçûyî `AbortToken` çalak nake.
- `Shutdown`：Qefla SIGINT/SIGTERM û belavkirina girtinê ya parvekirî klone bike; `wait` bi awayekî bûyer-sûr tê rawestandin, `trigger` jî bi destan tê çalak kirin.

### Xerîdar

- `connect_tcp`：Happy Eyeballs v2; pêşî navê hostê analîz bike da ku her du stak bihêle, paşê girêdanan bi awayekî alternatîf ava bike.
- `connect_uds`：Bi soketa herêmî re girêdanê ava bike.
- `dial`：Li ser bingeha `Endpoint` bi awayekî hevseng hilbijêre.
- `ReplCfg`、`PgReplClient`：Bi `replication=database` dest pê bike, bi SCRAM-SHA-256 piştrast bike û TLS-ya aliyê bikarhêner bi awayê bijarte bi kar bîne (bê derxistina mühran); `start_replication` peyama `START_REPLICATION` dişîne û heta `CopyBothResponse` wê dixwîne, paşê `XLogData`, `PrimaryKeepalive` û `StandbyStatusUpdate` tên danûstandin; `stream_mut` dihêle ku fermanên din ên replîkasyonê heman kanala çarçoveyan ji nû ve bi kar bînin.

## Taybetmendiyên sereke yên sêwiranê

Tamponên xwendinê ji `BufPool` tên kirêkirin: parçeya yekem bi sabît 4 KiB e; heke çarçove di yek an du xwendinan de bigihîje, rasterast tê deynkirin û ne hewce ye ku her çarçove bi taybetî were kopîkirin. Çarçoveyên ku ji sînorê 64 KiB ê komê derbas dibin, vedigerin tamponên heapê; kapasîte bi duqatkirina mezinahiya heyî zêde dibe û aloziya amortîzekirî ya xwendinê O(n) e. Piştî ku tampon bi tevahî were xwarin, tamponên ku ji 4 blokkên xwendinê zêdetir in tên berdan. Tamponên nivîsandinê piştî nûvekirinê yekser tên vegerandin; ji bo girêdanên vala tu tamponên aliyê bikarhêner nayên parastin.

Nivîsandin li gorî çarçoveyan bi komî tê kirin. Dema ku kom ji kapasîteya parçeya yekem derbas dibe, parçeya duyem tê vekirin, ne ku tevahiya parçeya yekem were kopîkirin bo tamponeke mezintir; operasyona nûvekirinê bi `hio_buf::IoPair` her du parçeyan bi hev re dide `writev`-eke yekane, ji ber vê yekê bersivên pipeline-î bi gelemperî tenê hewceyê yek bangkirina pergalê ne.

Konfîgurasyona TLS ji aliyê rustls ve bi `Arc` tê hilanîn—ev tenê sînorê parvekirî yê vê crate-ê ye; piştî ku girêdan were avakirin, her navok tenê `Rc<TlsAcceptor>` û `Rc<BufPool>` diparêze.

Daxwazên betalkirinê dikarin bigihîjin her navokê; `CancelHub` tenê bi pid qutiya wergirtinê hilbijêre û tu qeflê nakeve. Navoka hedef bi berawirdkirina dema sabît MAC-ê 16 baytî an mührê derxistî piştrast dike û tenê piştî serkeftina kontrolê, `AbortSource`-a wê navokê rûniştinê agahdar dike.

TLS-ya rasterast bi `MSG_PEEK` byteke yekane vedikole bêyî ku rêza wergirtinê kêm bike; destpêkirina destan, piştrastkirin û çarçoveyên replîkasyonê hemû heman `PgStream` û koma tamponan a her navokê ji nû ve bi kar tînin.

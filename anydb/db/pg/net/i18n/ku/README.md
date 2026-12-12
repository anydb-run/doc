# anydb_pg_net

Qataya têkiliya torê ya anydb: her navikê karê hio bi serbixwe TCP û soketên domaina Unix dinivîse, danûstandina destpêkirina PostgreSQL û bilindkirina TLS temam dike, herwiha herikîna çarçoveyî ya ji nû ve bikaranîn, rêberiya betalkirinê ya di navbera navikan de û rawestandina nazik peyda dike.

Di dema xebitandina yek-navikî ya li ser [hio](https://atomgit.com/net3/hio) de, rêya germ rewşa di navbera têlan de parve nake. Rawestandin bi watch-a sînyalan û belavkirina girtina bê-buffert tê ajotin; tu polling-a demkî tune ye.

## Taybetmendî

- Her navik bi `bind_reused` heman navnîşana TCP dinivîse, û kernelê girêdanan dabeşî rêzên navikan dike; heman navgîn soketên herêmî yên bi şêwaza `/tmp/.s.PGSQL.<port>` jî piştgirî dike.
- Pakêta destpêkirinê her guhertoya jêrîn a guhertoya sereke 3 qebûl dike; guhertoyên jêrîn ên ji 3.2 bilindtir tên şandin xizmetkarê da ku paşve bikeve û `NegotiateProtocolVersion` bişîne, qata veguhastinê jî pêşî wan red nake.
- `SSLRequest` li cihê xwe dibe [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), û girêdanê bi koma buffera `NetCore::shared_pool()` a heman navikê parve dike.
- Dema byte-a yekem `0x16` be, wek TLS-a rasterast (`sslnegotiation=direct`) tê rêvebirin: pêşî peek tê kirin, byte di rêza wergirtinê ya kernelê de dimîne, qata TLS rasterast ClientHello dixwîne; ne hewce ye pêşgir were pêk anîn an jî `SSLRequest` bê bend.
- Piştî çalak kirina taybetmendiya `tls` ya `hio`, kTLS tê bikaranîn: piştî qedandina destpêkê, mifteya herikînê tê dayîn kernelê û rewşa TLS-a di asta bikarhêner de dibe sifir; `-EIO` (ango `close_notify` ya aliyê din) ku kernel li ser sînorên recordan ragihîne, wek EOF-a asayî tê yekkirin.
- `NetCfg::tls_mode` vebijarkên `Disabled`, `Allow` û `Require` peyda dike: dema sertîfîka nehatibe saz kirin, `Allow` dibe `Disabled` û destpêkirina bê sertîfîka mimkun e; `Require` ji bo `StartupMessage`-a plain-text SQLSTATE `28000` vedigere.
- Sertîfîkayên TLS bi `TlsAcceptorSlot` di navikê de bi germî tên guhertin; SIGHUP xwendina nû ya pelan dest pê dike, lê destpêkên di navberê de hîn jî sertîfîkaya kevn bi kar tînin.
- `PgStream` tenê di xwendina yekem de blokeke 4 KiB ji koma buffertan distîne; di çarçoveyên asayî de tiştek nayê kopîkirin. Dema vala ye, bufferta xwendin û nivîsandinê nagire; bendeya vala tenê `AsyncReadable::readable()` digire, û derengmayîn `io.read`-a di navberê de nayê betalkirin.
- Girêdanên plain-text û kTLS bi `into_idle` dikarin bibin `IdleState` û di `hio::idle::IdleTcpSet` de bên parkirin; `from_idle` xwendinên paşîn vedigere, û heke hîn byteên buffertê hebin, `WouldBlock` vedigere. Xwendina yekem a plain-text `recv_managed()` bi kar tîne.
- `CancelHub` li gorî `pid % core_cnt` `CancelReq`-an dişîne navika ku session lê ye; `CancelRegistry` tenê MAC-a bi mifteyê ya 16 bytean diparêze, û `derive_cancel_secret` dikare li gorî `pid`, nifşa girêdanê û guhertoya protokolê mifteyê bêrewş derxe.
- `Shutdown` bi `watch_shutdown_with` û belavkirina girtinê ya `hio::chan` tê hişyarkirin; `wait()` tu navbera pollingê nasekine.
- Client bi awayekî yekgirtî `connect_tcp` (Happy Eyeballs v2) û `connect_uds` bi kar tînin ji bo girêdanê; `PgReplClient` girêdanên replîkasyona derve peyda dike.

## Bikaranîn

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Her çarçoveya protokolê piştî pakêta destpêkirinê vedigere.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Dema daxwazên xwendinê tune bin, rasterast vedivîne da ku ACK-a dereng neyê çêkirin.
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

Di dema xebitandina pir-navikî de `#[hio::main(core_cnt = 2, mode = "each")]` bi kar bînin; her navik dikare heman koda girêdanê bixebitîne û navnîşanê ji nû ve bi kar bîne. Nimûneya temam di `examples/echo.rs` de ye.

## Navgîn

### Guhdarî

- `Listener::bind_tcp`: bi `bind_reused` TCP dide girêdan; gelek navik dikarin heman navnîşanê girê bidin.
- `Listener::bind_uds`: soketa domaina Unix dide girêdan; `uds_path(port)` rêya standard a PostgreSQL dide.
- `Listener::accept`: girêdanê qebûl dike û li gorî pêdiviyê danûstandina `SSLRequest`/TLS temam dike; `Incoming::Conn` an `Incoming::Cancel` vedigere.
- `Listener::serve`: her sessionê di cih de diparêze; sessionên hevdem hemû bi `anydb_net::CoreServer` tên rêxistinkirin.
- `NetCfg`: kanalên çarçoveyê, TLS, `TlsMode`, rêberiya betalkirinê, dema bendeya destpêkirinê û `TCP_NODELAY` (bi default çalak) saz dike; `tcp_defer_accept`, `keep_alive` û `tcp_user_timeout` bi rêzê bi `TCP_DEFER_ACCEPT`, `TCP_KEEP*` û `TCP_USER_TIMEOUT` re têkildar in. Bi default vemirandî ne; heke backend vebijarkan piştgirî neke, tenê loga debug tê nivîsandin û qebûlkirin nayê astengkirin; `effective_tls_mode` stratejiya rastîn a pêkanînê nîşan dide.
- Guhdar `SO_RCVBUF`/`SO_SNDBUF` nasekine û bufferta wergirtin û şandinê dihêle ku kernel bi xwe rêkûpêk bike.

### Session

- `Conn::read_startup`: pakêta destpêkirinê dixwîne.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: xwendin û nivîsandina çarçoveyên bi cureyê diyarkirî.
- `PgStream::buffered_in`: hejmara byteên daxwazê yên di buffertê de ne lê hîn nehatine xwarin.
- `PgStream::pending_out`: hejmara byteên bersivê yên li bendê ne ku bên flush kirin.
- `Conn::into_idle` / `Conn::from_idle`: ji bo girêdanên vala ji valahiyê derdikevin û vedigerin; `PgStream::into_idle` dema hîn bufferta wergirtin an şandinê hebe, `Error::IdleWouldBlock` vedigere.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plain-text, tevlihev û TLS-a mecbûrî; `Require` destpêkirina plain-text red dike û `28000` vedigere.
- `TlsSource::pem` / `der`: çavkaniya sertîfîkayê; piştgirîya pelên PEM an DER-a ku di dema xebitandinê de tê çêkirin.
- `TlsAcceptorSlot::new` / `with_pool`: akseptora vê navokê ava dike, koma tamponan parve dike.
- `TlsAcceptorSlot::reload` / `install`: sertîfîkayê ji nû ve dixwîne an diguherîne.
- `TlsAcceptorSlot::arm_reload`: bi SIGHUP-ê otomatîk guherandina germ pêk tîne.

### Betalkirin û rawestandin

- `CancelReq`: POD-yeke bi dirêjahiya sabît e; pid, dirêjahiya mührê û tampona mührê ya 256 baytan dihewîne; `new` 4 heta 256 baytan kontrol dike, `secret_slice` pêşgirê derbasdar distîne.
- `CancelHub::new`: ji bo her navokê qutiyeke wergirtinê ya bêqefl ava dike.
- `CancelHub::pid_for` / `owner_of` / `route`: li gorî pid `CancelReq`-a temam veqetîne, cihê wê diyar dike û rêberiyê dike; `route_u32` bi bangkirinên kevn ên bê mühr re lihevhatî ye.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: qeydkirina civînên vê navokê û kontrola dem-sabît; ketan tenê MAC-yeke 16 baytî diparêze; `register_u32` bi bangkirinên kevn re lihevhatî ye.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: li gorî `pid`, `conn_epoch` û
- `is_ktls_close_notify`：`EIO` li sînorên tomarkirina kTLS nas dike.
- `serve_cancel`：Li ser navikê ku seans lê ye daxwaza betalkirinê dixwe; heke piştrastkirin têk biçe, `AbortToken` nayê çalak kirin.
- `Shutdown`：Qeflên SIGINT/SIGTERM ên parvekirî û weşana girtinê klon dike; `wait` bi bûyeran li bendê dimîne, `trigger` bi destan tê çalak kirin.

### Xerîdar

- `connect_tcp`：Happy Eyeballs v2; nav pêşî bi du qat protokolan tê çareserkirin, paşê bi awayê navberî pêşbazî tê kirin.
- `connect_uds`：Girêdana soketa herêmî.
- `dial`：Li gorî `Endpoint` hilbijartina yekser dike.
- `ReplCfg`、`PgReplClient`：Bi `replication=database` tê destpêkirin, piştrastkirina SCRAM-SHA-256, TLS-ya di asta bikarhêner de vebijarkî ye (derxistina mifteyan nayê çalak kirin); `start_replication` peyama `START_REPLICATION` dişîne û heta `CopyBothResponse` dixwe, piştre `XLogData`、`PrimaryKeepalive` û `StandbyStatusUpdate` tên şandin û wergirtin; `stream_mut` dihêle fermanên replîkasyona din heman kanala çarçoveyan ji nû ve bi kar bînin.

## Xalên sereke yên sêwiranê

Bufêra xwendinê ji `BufPool` tê kirêkirin: bloka yekem sabît 4 KiB e; heke çarçoveyek di yek an du xwendinan de bigihîje, rasterast tê bikaranîn û kopîkirina çarçove bi çarçove çênabe. Çarçoveyên ku ji sînorê 64 KiB ê pûlê derdikevin vedigerin bufêra heapê; kapasîte li gorî mezinahiya niha du qat dibe, xwendin bi O(n)-ya amortîzekirî pêk tê; piştî xwarina tevahî bufereyên ku ji 4 blokkên xwendinê zêdetir in tên berdan, bufêra nivîsandinê piştî flushê yekser tê vegerandin, girêdanên vala di asta bikarhêner de bufêran nagirin.

Li aliyê nivîsandinê çarçove bi kom têne komkirin. Heke kom ji kapasîteya beşa yekem derbas bibe, beşa duyemîn tê vekirin û beşa yekem êdî bi tevahî bo bufêreke mezintir nayê kopîkirin; flush bi `hio_buf::IoPair` her du beşan dide yek `writev`, bersiva pipelineyê bi gelemperî tenê yek bangkirina pergalê çêdike.

Konfîgurasyona TLS ji aliyê rustls ve bi `Arc` tê ragirtin; ev tenê sînorê parvekirina vê crate ye; piştî avakirina girêdanê her navik tenê `Rc<TlsAcceptor>` û `Rc<BufPool>` diparêze.

Daxwaza betalkirinê dikare bigihîje her navikê; `CancelHub` tenê li gorî pid qutiya wergirtinê hilbijêre û qefl nakeve navberê; navika hedefê bi berawirdkirineke dema sabît 16 byte MAC an mifteya ji wê derketî piştrast dike; tenê piştî serkeftinê `AbortSource` ya navika xwe seansê agahdar dike.

TLS-ya rasterast bi `MSG_PEEK` tenê byteyek vedikole û rêza wergirtinê xerç nake; destpêkirina destan, piştrastkirin û çarçoveyên replîkasyonê hemû heman `PgStream` û pûlên bufêrê yên li gorî navikan ji nû ve bi kar tînin.

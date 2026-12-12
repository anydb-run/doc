# anydb_pg_net

Haen mynediad rhwydwaith anydb: mae pob craidd gweithio hio yn gwrando'n annibynnol ar socedau TCP a chysylltiadau tirfloc Unix, yn cwblhau ymgynghoriad dechrau PostgreSQL ac uwchraddio TLS, ac yn darparu llifiau fframiau ail-ddefnyddiol, llwybr canslo rhwng creiddiau a chau meddal.

Ar sail rhedegfa un craidd [hio](https://atomgit.com/net3/hio), nid yw'r llwybr poeth yn rhannu cyflwr rhwng traciau. Mae cau meddal yn cael ei yrru gan wyliad signalau a darllediad cau heb fuffer, heb gylchdroi amserol.

## Nodweddion

- Mae pob craidd yn defnyddio `bind_reused` i wrando ar yr un cyfeiriad TCP, ac mae'r system weithredol yn dosbarthu cysylltiadau i gilfachau pob craidd; mae'r un set rhyngwynebau hefyd yn cefnogi cysylltiadau lleol yn y fformat `/tmp/.s.PGSQL.<port>`.
- Mae'r pecyn dechrau'n derbyn unrhyw fersiwn is o brif fersiwn 3; mae fersiynau is uwch na 3.2 yn cael eu hachosod i'r gwasanaeth i ddisgyn yn ôl ac anfon `NegotiateProtocolVersion`, heb i'r haen drosglwyddo wrthod ymlaen llaw.
- Mae `SSLRequest` yn cael ei uwchraddio ar y safle i [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), ac mae'r cysylltiad yn rhannu pwll bufferau `NetCore::shared_pool()` y craidd hwnnw.
- Pan fo'r bytedd cyntaf yn `0x16`, caiff eu trin fel TLS uniongyrchol (`sslnegotiation=direct`): canfod trwy `peek` yn gyntaf, â'r bytedd yn aros yn nghilfach derbyn y system weithredol, ac mae'r haen TLS yn darllen `ClientHello` yn uniongyrchol heb orfod ychwanegu rhagflaenydd na disgwyl am `SSLRequest`.
- Pan fo nodwedd `tls` o `hio` wedi'i gychwyn, defnyddir kTLS: wrth gwblhau'r cyd-ddealliant, caiff allweddion y traffig eu trosglwyddo i'r system weithredol, ac mae cyflwr TLS y modd defnyddiwr yn sero; mae `-EIO` (o `close_notify` yr ochr arall) a adroddir gan y system weithredol ar ymylon cofnod yn cael ei unffurfio i EOF arferol.
- Mae `NetCfg::tls_mode` yn cynnig `Disabled`, `Allow` a `Require`: pan nad oes tystysgrif wedi'i chyflwyno, mae `Allow` yn disgyn i `Disabled`, gan alluogi dechrau heb dystysgrif; mae `Require` yn dychwelyd SQLSTATE `28000` ar gyfer `StartupMessage` testun clir.
- Gellid newid tystysgrifau TLS ar un craidd drwy `TlsAcceptorSlot`; mae SIGHUP yn sbarduno ailddarllen y ffeiliau, tra bod cyd-ddealliant sydd ar y gweill yn parhau i ddefnyddio'r hen dystysgrif.
- Dim ond ar y darllen cyntaf y mae `PgStream` yn bonti bloc 4 KiB o'r pwll bufferau, ac nid yw fframiau arferol yn cael eu copïo; pan fo'n wag, nid yw'n dal bufferau darllen na sgrifennu, ac mae aros wag yn amgáu dim ond `AsyncReadable::readable()`, ni fydd melltith yn canslo `io.read` sydd ar y gweill.
- Gellir sychu cysylltiadau testun clir a kTLS i `IdleState` drwy `into_idle`, a'u parcio yn `hio::idle::IdleTcpSet`; mae `from_idle` yn adfer darllen dilynol, ac os oes bytedd wedi'u bufferu yn dal i fodoli, mae'n dychwelyd `WouldBlock`. Mae'r darllen cyntaf ar gyfer testun clir yn defnyddio `recv_managed()`.
- Mae `CancelHub` yn llwybrannu `CancelReq` i'r craidd lle mae'r sesiwn yn gorffwys yn ôl `pid % core_cnt`; dim ond MAC allweddol 16 bytedd y mae `CancelRegistry` yn ei gadw, a gall `derive_cancel_secret` ddeillio allwedd heb ddeunydd cyflwr yn seiliedig ar `pid`, cenedlaeth y cysylltiad a fersiwn y protocol.
- Mae `Shutdown` yn cael ei wthio gan `watch_shutdown_with` a darllediad cau `hio::chan`, ac nid yw `wait()` yn gosod cyfnod cylchdroi.
- Mae cleientiaid yn defnyddio `connect_tcp` (Happy Eyeballs v2) a `connect_uds` yn unffurf i gysylltu; mae `PgReplClient` yn darparu cysylltiad copïo allgyrchol.

## Defnydd

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ymateb i bob ffram protocol ar ôl y pecyn dechrau.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Os nad oes cais i'w ddarllen, ysgrifennwch yn ôl ar unwaith i osgoi oedi ACK.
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

Wrth redeg ar aml-graidd, defnyddiwch `#[hio::main(core_cnt = 2, mode = "each")]`; gall pob craidd weithredu'r un rhwymeg i ail-ddefnyddio'r cyfeiriad. Gweler `examples/echo.rs` am enghraifft lawn.

## Rhyngwynebau

### Gwrando

- `Listener::bind_tcp`: mae `bind_reused` yn rhwymo TCP, a gall sawl craidd rwymo'r un cyfeiriad.
- `Listener::bind_uds`: mae'n rhwymo cysylltiad tirfloc Unix; mae `uds_path(port)` yn rhoi'r llwybr osodiad PostgreSQL.
- `Listener::accept`: mae'n derbyn cysylltiadau ac yn cwblhau ymgynghoriad `SSLRequest`/TLS os oes angen, gan ddychwelyd `Incoming::Conn` neu `Incoming::Cancel`.
- `Listener::serve`: mae'n trin pob sesiwn yn fewnol; caiff sesiynau cyfochrog eu hachosod i `anydb_net::CoreServer` i'w threfnu.
- `NetCfg`: cyfluniad sianel fframiau, TLS, `TlsMode`, llwybr canslo, melltith dechrau a `TCP_NODELAY` (a ymlaen yn ddiofyn); mae `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` yn mapio i `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT` yn y drefn honno, ac maent wedi'u diffodd yn ddiofyn; os nad yw'r cefndir yn cefnogi'r opsiynau, dim ond cofnodion darganfod y caiff eu hysgrifennu heb atal derbyn; mae `effective_tls_mode` yn dangos y strategaeth a weithredir mewn gwirionedd.
- Nid yw'r gwrando yn gosod `SO_RCVBUF`/`SO_SNDBUF`, gan adael i'r system weithredol reoleiddio bufferau derbyn a anfon yn awtomatig.

### Sesiynau

- `Conn::read_startup`: darllen y pecyn dechrau.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: darllen a sgrifennu fframiau â mathau penodol.
- `PgStream::buffered_in`: nifer y bytedd cais sydd wedi'u bufferu ond heb eu defnyddio.
- `PgStream::pending_out`: nifer y bytedd ymateb sy'n aros am flush.
- `Conn::into_idle` / `Conn::from_idle`: sychu ac adfer cysylltiadau gwag; mae `PgStream::into_idle` yn dychwelyd `Error::IdleWouldBlock` os oes bufferau derbyn neu anfon yn dal i fodoli.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: testun clir, cymysgedd a TLS gorfodol; mae `Require` yn gwrthod dechrau testun clir ac yn mapio i `28000`.
- `TlsSource::pem` / `der`: Ffynhonnell y tystysgrif; yn cefnogi ffeiliau PEM neu DER a gynhyrchir ar adeg rhedeg.
- `TlsAcceptorSlot::new` / `with_pool`: Sefydlu derbynnydd ar y craidd hwn, gan rannu pwll byffer.
- `TlsAcceptorSlot::reload` / `install`: Ailddarllen neu ddisodli'r tystysgrif.
- `TlsAcceptorSlot::arm_reload`: Newid poeth awtomatig ar SIGHUP.

### Canslo a chloi

- POD hyd cyson, yn cario pid, hyd y cyfrinair a byffer cyfrinair 256 bait; mae `new` yn gwirio 4 i 256 bait, mae `secret_slice` yn cymryd y rhagflaen dilys.
- `CancelHub::new`: Sefydlu blwch derbyn heb glo ar gyfer pob craidd.
- `CancelHub::pid_for` / `owner_of` / `route`: Dosbarthu, lleoli a chyfeirio `CancelReq` cyflawn yn ôl pid; mae `route_u32` yn gydnaws â galwadau hen dim-cyfrinair.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Cofrestru sesiynau'r craidd hwn a gwirio amser cyson; dim ond MAC 16 bait sy'n cael ei storio yn y manylion; mae `register_u32` yn gydnaws â galwadau hen.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Deillio `CancelKey` heb ddedwyddwch yn ôl `pid`, `conn_epoch` a fersiwn y protocol; nid oes angen storio cyfrinair ar gyfer sesiynau diweithred.
- `is_ktls_close_notify`: Adnabod `EIO` ar ffiniau cofnodion kTLS.
- `serve_cancel`: Defnyddio gofynion canslo ar y craidd lle mae'r sesiwn; os methu'r gwiriad, ni chaiff `AbortToken` ei ysgogi.
- Cloni'r clo SIGINT/SIGTERM a'r darllediad cau a rannir; mae `wait` yn aros yn hyrwyddedig gan ddigwyddiadau, mae `trigger` yn ysgogi â llaw.

### Cefnwr

- `connect_tcp`: Happy Eyeballs v2; gan ddehongli enwau ar draws dau sêt yn gyntaf ac yna rhedeg cystadleuaeth gyfnewidiol.
- `connect_uds`: Galluogi soced leol.
- Dewis yn unol ag `Endpoint`.
- Dechrau gyda `replication=database`, dilysu drwy SCRAM-SHA-256, gyda TLS modd defnyddiwr yn ddewisol (heb alluogo tynnu cyfrinair); mae `start_replication` yn anfon `START_REPLICATION` ac yn defnyddio hyd at `CopyBothResponse`, yna'n anfon a derbyn `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; mae `stream_mut` yn caniatáu i orchmynion ailgopi eraill aildefnyddio'r un sianel ffram.

## Pwyntiau dyluniad

Mae byffer darllen yn cael eu rhentio o `BufPool`: mae'r bloc cyntaf wedi'i sefydlu ar 4 KiB; os cyrraedd ffram mewn un neu ddau ddarllen, caiff ei benthycio'n uniongyrchol heb gopïo ffram ar ôl ffram. Fframiau sy'n fwy na thâl uchaf y pwll o 64 KiB yn dychwelyd i byffer y pile, gan ddyblu allu yn ôl y maint presennol, gyda darllen O(n) ar gyfartaledd; ar ôl defnyddio'n llawn, rhyddheir byfferi sy'n fwy na 4 bloc darllen, ac mae byfferi ysgrifennu'n cael eu dychwelyd ar unwaith ar ôl flush; nid yw cysylltiadau diweithred yn meddiannu byfferi modd defnyddiwr.

Mae'r ochr ysgrifennu yn cronni'n swmpol yn ôl ffram. Pan fydd swmp yn fwy na allu'r segment cyntaf, agorir ail segment, heb gopïo'r segment cyntaf yn gyfan gwbl i byffer mwy; mae flush yn defnyddio `hio_buf::IoPair` i gyflwyno'r ddau segment i un `writev`, ac fel arfer mae ymateb y peiriant llinell gynhyrchu'n cynhyrchu un galwad system yn unig.

Mae cyfluniad TLS yn cael ei dal gan rustls fel `Arc`, sef yr unig ffin rhannu yn y crate hwn; ar ôl i gysylltiad gael ei sefydlu, dim ond `Rc<TlsAcceptor>` a `Rc<BufPool>` sy'n cael eu cadw ar bob craidd.

Gall gofynion canslo dod i unrhyw graidd; dim ond yn ôl pid y mae `CancelHub` yn dewis y blwch derbyn, heb gyflwyno clo; mae'r craidd targed yn gwirio'r MAC 16 bait neu'r cyfrinair deilliedig drwy gymhariaeth amser cyson, ac ar ôl llwyddo mae `AbortSource` y craidd hwn yn hysbysu'r sesiwn.

Mae TLS uniongyrchol yn defnyddio `MSG_PEEK` i ganfod un bait yn unig heb fwrw'r ciw derbyn; mae'r llawshaking, y dilysiad a fframiau ailgopi i gyd yn aildefnyddio'r un `PgStream` a phwll byfferi pob craidd.

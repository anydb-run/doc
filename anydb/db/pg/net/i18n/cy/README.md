# anydb_pg_net

Haen mynediad rhwydwaith anydb: mae pob craidd gweithio hio yn gwrando'n annibynnol ar socedau TCP a pharth Unix, yn cwblhau trafod cychwyn PostgreSQL ac uwchraddio TLS, ac yn darparu llifiau fframio ail-ddefnyddiol, lwytrau canslo rhwng cregyn a chymeradwyo cau glân.

Amgylchedd gweithredu un craidd ar sail [hio](https://atomgit.com/net3/hio); nid yw'r llwybr poeth yn rhannu unrhyw gyflwr rhwng gwythiennau. Mae cau yn cael ei yrru gan wrando signalau a darllediad cau yn ystod sero — heb angen ymholi cyfnodol.

## Nodweddion

- Mae pob craidd yn gwrando ar yr un cyfeiriad TCP drwy `bind_reused`; mae'r cnewyllyn yn dosbarthu cysylltiadau i gelwau pob craidd. Mae'r un rhyngwyneb hefyd yn cefnogi socedau lleol o'r ffurf `/tmp/.s.PGSQL.<port>`.
- Mae'r pecyn cychwyn yn derbyn unrhyw fersiwn is o fersiwn brif 3; caiff fersiynau is uwch na 3.2 eu hanfon at y gweinydd i'w drin drwy ymadael yn ôl, a bydd y gweinydd yn anfon `NegotiateProtocolVersion`. Nid yw'r haen drosglwyddo yn gwrthod ymlaen llaw.
- Mae `SSLRequest` yn cael ei uwchraddio ar y lle i [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); mae cysylltiadau yn rhannu ystod ymylon `NetCore::shared_pool()` pob craidd.
- Pan fydd y bytedd cyntaf yn `0x16`, mae hynny'n TLS uniongyrchol (`sslnegotiation=direct`): gwnaethir `peek` yn gyntaf, fel y caiff y byteddau hyn eu cadw yn nghynhulliad derbyn y cnewyllyn; darllenir `ClientHello` yn uniongyrchol gan yr haen TLS, heb angen ychwanegu rhagflaenydd na disgwyl am `SSLRequest`.
- Pan fydd nodwedd `tls` o `hio` wedi'i chychwynnau, mae'r traffig yn mynd trwy kTLS: ar ôl i'r cydymffurfiant gael ei gwblhau, caiff allweddion y traffig eu trosglwyddo i'r cnewyllyn, a chael cyflwr TLS y modd defnyddiwr ei wanhau i sero; caiff y `-EIO` a adroddir gan y cnewyllyn ar ymylon cofnodion (`close_notify` y pen gwrthwyneb) ei unffurfio'n EOF glân.
- Mae `NetCfg::tls_mode` yn cynnig `Disabled`, `Allow` a `Require`: pan nad oes tystysgrif wedi'i osod, mae `Allow` yn gostwng i `Disabled`, gan gefnogi cychwyn heb dystysgrif; ar gyfer `StartupMessage` testun clir, mae `Require` yn dychwelyd SQLSTATE `28000`.
- Disodlir tystysgrifiau TLS yn boeth fesul craidd drwy `TlsAcceptorSlot`; mae SIGHUP yn sbarduno ail-ddarllen y ffeiliau, tra bod cydymffurfiadau sy'n parhau yn dal i ddefnyddio'r hen dystysgrif.
- Dim ond wrth darllen am y tro cyntaf y mae `PgStream` yn benthygu bloc 4 KiB o'r ystod ymylon; ni chaiff fframiau arferol eu copïo. Pan fydd yn wag, nid yw'n dal unrhyw ymylon darllen na sgrifennu; dim ond `AsyncReadable::readable()` y mae aros wag yn ei amgylchynu, ac ni fydd amser allan yn canslo `io.read` sy'n parhau.
- Gellir sychu cysylltiadau testun clir a chysylltiadau kTLS i `IdleState` drwy `into_idle`, a'u carhau yn `hio::idle::IdleTcpSet`; mae `from_idle` yn adfer darlleniant dilynol, ac os oes byteddau'n dal yn yr ymylon, mae'n dychwelyd `WouldBlock`. Mae'r darlleniad testun clir cyntaf yn mynd trwy `recv_managed()`.
- Mae `CancelHub` yn lwytho `CancelReq` at y craidd sesiwn drwy `pid % core_cnt`; dim ond MAC 16 bytedd ag allwedd y mae `CancelRegistry` yn ei storio, tra bod `derive_cancel_secret` yn deillio allwedd yn ddi-stad o `pid`, rhif genhedlaeth y cysylltiad a fersiwn y protocol.
- Caiff `Shutdown` ei wthio gan `watch_shutdown_with` a darllediad cau `hio::chan`; nid yw `wait()` yn defnyddio cyfnod ymholi.
- Mae'r clijen wedi uno logic galw `connect_tcp` (Happy Eyeballs v2) a `connect_uds`; mae `PgReplClient` yn darparu cysylltiad copïo allforol.

## Defnydd

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Mae'n adlewyrchu pob ffram y protocol ar ôl paciad dechrau.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Pan nad oes data i'w darllen, ysgrifennwch yn ôl ar unwaith i osgoi oedi cadarnhau.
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

Ar gyfer amgylchedd gweithredu aml-graidd, defnyddiwch `#[hio::main(core_cnt = 2, mode = "each")]`; mae pob craidd yn gweithredu'r un logic rhwymo i rannu'r cyfeiriad. Gweler `examples/echo.rs` am enghraifft gyflawn.

## API

### Gwrando

- `Listener::bind_tcp`: rhwymo TCP drwy `bind_reused`; gall sawl craidd rwymo ar yr un cyfeiriad.
- `Listener::bind_uds`: rhwymo soced parth Unix; mae `uds_path(port)` yn cynhyrchu'r llwybr rhagosodedig PostgreSQL.
- `Listener::accept`: yn derbyn cysylltiad ac yn gwblhau negodynnu `SSLRequest`/TLS pan fydd angen, gan dychwelyd `Incoming::Conn` neu `Incoming::Cancel`.
- `Listener::serve`: yn prosesu sesiynau'n dilynol; rhannir sesiynau cyfochrog i gyd i `anydb_net::CoreServer`.
- `NetCfg`: yn gosod sianel fframio, TLS, `TlsMode`, lwytho canslo, amseroedd terfyn cychwyn a `TCP_NODELAY` (yn cael ei actifadu'n ddiofyn); mae `tcp_defer_accept`, `keep_alive` a `tcp_user_timeout` yn cyfateb i `TCP_DEFER_ACCEPT`, `TCP_KEEP*` a `TCP_USER_TIMEOUT` yn y drefn honno, a maent i gyd wedi'u diffodd yn ddiofyn — os nad yw'r cefndir yn cefnogi dewis penodol, dim ond cofnod dadansoddi yn cael ei wneud heb atal derbyn cysylltiadau; mae `effective_tls_mode` yn adrodd y polisi sydd ar waith.
- Nid yw'r gwrando yn gosod `SO_RCVBUF`/`SO_SNDBUF`; gadael i'r cnewyllyn wneud ymgymalu awtomatig ar ymylon derbyn a sgrifennu.

### Sesiynau

- `Conn::read_startup`: yn darllen y pecyn data cychwyn.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O fframiau â math.
- `PgStream::buffered_in`: nifer y byteddau gofyniad wedi'u buffero ond heb eu prosesu eto.
- `PgStream::pending_out`: nifer y byteddau ymateb sy'n aros i'w gwrthdroi.
- `Conn::into_idle` / `Conn::from_idle`: tynnu ac adfer cyflwr cysylltiad wag; pan fydd data gwenynig yn yr ymylon sgrifennu neu derbyn, mae `PgStream::into_idle` yn dychwelyd `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: testun clir, cymysg a TLS gorfodol; mae `Require` yn gwrthod cychwyn testun clir ac yn ei fapio i `28000`.
- `TlsSource::pem` / `der`: ffynhonnell tystysgrif, sy'n cefnogi ffeiliau PEM neu DER a gynhyrchir ar adeg rhedeg.
- `TlsAcceptorSlot::new` / `with_pool`: Crëir derbynydd TLS ar gyfer y craidd hwn, gan rannu pwl bfferau.
- `TlsAcceptorSlot::reload` / `install`: Ail-lwytho neu amnewid dystysgrifau.
- `TlsAcceptorSlot::arm_reload`: Amdannewid poeth yn awtomatig wrth dderbyn SIGHUP.

### Canslo a chau

- POD o faint sefydlog, gan gynnwys pid, hyd allwedd a bffer allwedd 256 beit; mae `new` yn dilysu 4 i 256 beit, a `secret_slice` yn dychwelyd yr rhagosod dilys.
- `CancelHub::new`: Crëir mewnblwyf heb gloi ar gyfer pob craidd.
- `CancelHub::pid_for` / `owner_of` / `route`: Ysoddir, lleolir ac llwythir `CancelReq` cyflawn yn ôl pid; mae `route_u32` yn cydnabod galwadau sero-allwedd hynafol.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Cliffir sesiwn ar y craidd hwn gan ddefnyddio dilysu amser cyson; nid yw eitemiau'n storio ond MAC 16 beit; mae `register_u32` yn cydnabod galwadau hynafol.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Deillir `CancelKey` heb gyflwr o `pid`, `conn_epoch` a chynllun protocol; nid oes angen storio allwedd ar sesiynau llygredig.
- `is_ktls_close_notify`: Archwiro `EIO` ar ffiniau cofnod kTLS.
- `serve_cancel`: Gweithredir cae canslo ar y craidd lle mae'r sesiwn; nid yw methu dilysu'n achosi `AbortToken`.
- Clonir lêsiau cyffredin SIGINT/SIGTERM a gyrch cau; mae `wait` yn blocio ar sail digwyddiad, mae `trigger` yn deffro'n ddefnyddiol.

### Cleient

- `connect_tcp`: Happy Eyeballs v2: datrysir yr enw gwesteiwr yn gyntaf i gefnogi dwy-rhwydwaith, yna cyffwrdd crëu cysylltiadau.
- `connect_uds`: Cysylltu â sòciad lleol.
- Dewis cyson seiliedig ar `Endpoint`.
- Dechrau â `replication=database`, gan ddefnyddio dilysu SCRAM-SHA-256, TLS gofod defnyddiwr dewisol (heb dynnu allwedd); mae `start_replication` yn anfon `START_REPLICATION` ac yn bryfuan hyd at `CopyBothResponse`, yna yn newid `XLogData`, `PrimaryKeepalive` a `StandbyStatusUpdate`; mae `stream_mut` yn caniatáu i archmynion adloni eraill ailddefnyddio'r un llwybr ffram.

## Nodweddion dyluniadol

Elir bfferau darllen o `BufPool`: y floc cyntaf yn sefydlog ar 4 KiB; os cyrraedd ffram mewn un neu ddau darlleniad, caiff ei elunio'n uniongyrchol heb gopiadu fesul ffram. Mae fframiau sy'n eithaf terfyn pwl 64 KiB yn disgyn i fferau llwybr, gyda allu'n dyblu o'r maint presennol, cymhlethdod amortised O(n) ar ddarlleniadau; ar ôl defnydd llawn, caiff bfferau sy'n eithaf 4 bloc darlleniad eu rhyddhau. Caiff bfferau ysgrifennu eu dychwelyd ar unwaith ar ôl gollwng; nid yw cysylltiadau llygredig yn cadw unrhyw bfferau gofod defnyddiwr.

Trin ysgrifennu mewn batchiau fesul ffram. Pan fydd bach yn eithaf gallu'r segment cyntaf, agorir segment ail, yn hytrach na chopïo'r segment cyntaf yn llawn i bffer fwy; mae gweithred gollwng yn rhoi'r ddau segment i un `writev` trwy `hio_buf::IoPair`, felly mae atebion pibell fel arfer yn unig angen un galwad system.

Dalir gosodiad TLS gan rustls mewn `Arc`—dyma'r unig ffin gyffredin yn y crate hon; ar ôl ffurfio cysylltiad, nid yw pob craidd ond yn cadw `Rc<TlsAcceptor>` a `Rc<BufPool>`.

Gall cais canslo lwyndo ar unrhyw gerrid; mae `CancelHub` yn dewis mewnblwyf yn unig yn ôl pid, heb roi unrhyw loeddiad. Mae'r craidd targed yn dilysu MAC 16 beit neu allwedd deilliadol drwy gymhariaeth amser cyson, ac yn unig ar ôl i ddilysu llwyddo y mae `AbortSource` y craidd hwnnw'n hysbyseu'r sesiwn.

Mae TLS uniongyrchol yn defnyddio `MSG_PEEK` i archwilio un beit heb wacáu'r ciwl derbyn; mae cydnabod llaw, dilysu a fframiau adloni pob un yn ailddefnyddio'r un `PgStream` a phwl bfferau craidd-unig.

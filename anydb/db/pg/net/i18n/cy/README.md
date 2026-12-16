# anydb_pg_net

Haen mynediad rhwydwaith anydb: mae pob craidd gweithiwr hio yn gwrando'n annibynnol ar socedau TCP a socedau parth Unix, yn cwblhau negodiadau cychwyn PostgreSQL ac uwchraddio TLS, ac yn darparu ffrydiau fframio ail-ddefnyddiol, cyfeirio canslo rhwng cregyn, a chau hyblyg.

Amgylchedd rhedeg un craidd sy'n seiliedig ar [hio](https://atomgit.com/net3/hio); nid yw llwybrau poeth yn rhannu cyflwr rhwng gwéithlennyddion. Caiff cau ei yrru gan wyliadau signal a darllediad cau heb fwffer—dim polio ar gyfnodau rheolaidd.

## Nodweddion

- Mae pob craidd yn gwrando ar yr un cyfeiriad TCP drwy `bind_reused`; mae'r cnewyllyn yn dosbarthu cysylltiadau i gwisgion pob craidd. Mae'r un rhyngwyneb hefyd yn cefnogi socedau lleol o'r ffurf `/tmp/.s.PGSQL.<port>`.
- Mae'r pecyn cychwyn yn derbyn unrhyw fersiwn fach o fersiwn fawr 3; caiff fersiynau bach uwch na 3.2 eu trosglwyddo i'r gweinydd ar gyfer cefnfeyr, sy'n anfon `NegotiateProtocolVersion`. Nid yw'r haen cludo yn gwrthod yn gynnar.
- Mae `SSLRequest` yn uwchraddio ar y safle i [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); mae cysylltiadau yn rhannu pool bwffer `NetCore::shared_pool()` pob craidd.
- Pan fydd y byte cyntaf yn `0x16`, mae TLS uniongyrchol (`sslnegotiation=direct`) yn weithredol: edrychuwch yn gyntaf er mwyn i'r
- Gyda nodwedd `tls` `hio` wedi'i gweithgalluogi, mae traffis yn mynd trwy kTLS: unwaith y cwblheir y llawes, mae allweddau traffis yn cael eu trosglwyddo i'r craidd ac mae cyflwr TLS y gofod defnyddiwr yn cael ei wthruio; mae `-EIO` a adroddir gan y craidd ar ffiniau cofnodion (cigyn `close_notify`) yn cael ei normaleiddio i EOF glân.
- Mae `NetCfg::tls_mode` yn cynnig `Disabled`, `Allow`, a `Require`: pan nad oes tystysgrif wedi'i gosod, mae `Allow` yn dirywio i `Disabled`, gan alluogi cychwyn heb dystysgrif; mae `Require` yn dychwelyd SQLSTATE `28000` ar gyfer `StartupMessage` testun plaen.
- Mae tystysgrifau TLS yn cael eu newid yn boeth fesul craidd drwy `TlsAcceptorSlot`; mae SIGHUP yn sbarduno ail-ddarllen ffeil tra bod llawesau sydd ar y gweithrediad yn parhau gyda'r hen dystysgrif.
- Mae `PgStream` yn eitem 4 KiB o'r pwll byffer dim ond ar y darllen cyntaf; nid yw fframiau arferol yn cael eu copïo. Nid oes byfferi darllen/ysgrifennu yn cael eu cadw pan fo'r cysylltiad yn ddi-actif; mae'r aros di-actif yn cwmpasu dim ond `AsyncReadable::readable()`, ac nid yw amser allan yn canslo `io.read` sydd ar y gweithrediad.
- Gellir sychu cysylltiadau testun plaen a kTLS i `IdleState` drwy `into_idle` a'u parcio yn `hio::idle::IdleTcpSet`; mae `from_idle` yn adfer darllenion dilynol ac yn dychwelyd `WouldBlock` pan fydd bythodau wedi'u byfferu yn dal yn bresennol. Mae'r darllen testun plaen cyntaf yn mynd trwy `recv_managed()`.
- Mae `CancelHub` yn llwytho `CancelReq` at core y sesiwn trwy `pid % core_cnt`; mae `CancelRegistry` yn cadw MAC allweddol 16 beitl yn unig, ac mae `derive_cancel_secret` yn deillio allweddau heb gyflwr o `pid`, genera'r cysylltiad, a fersiwn y protocol.
- Mae `Shutdown` yn cael ei wyo gan `watch_shutdown_with` a darllediad cau `hio::chan`; nid yw `wait()` yn defnyddio cyfnod olchi.
- Mae'r clymwr yn uno dialio `connect_tcp` (Happy Eyeballs v2) a `connect_uds`; mae `PgReplClient` yn darparu cysylltiadau atgopio logegol allanol.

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
    // Mae'n ysgrifennu'n ôl ar unwaith pan nad oes darlleniadau yn aros, gan osgoi oedi ACK.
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

Ar gyfer rhedwyr llawer o gorynnau, defnyddiwch `#[hio::main(core_cnt = 2, mode = "each")]`; mae pob core yn rhedeg yr un rhesymeg cysylltu i rannu'r cyfeiriad. Gweld `examples/echo.rs` ar gyfer enghraifft lawn.

## API

### Gwrando

- `Listener::bind_tcp`: yn cysylltu TCP drwy `bind_reused`; gall nifer o gorynnau gysylltu'r un cyfeiriad.
- `Listener::bind_uds`: yn cysylltu socet maes Unix; mae `uds_path(port)` yn cynhyrchu'r llwybr rhagosodol PostgreSQL.
- `Listener::accept`: yn derbyn cysylltiad ac yn gwblhau negodynnu `SSLRequest`/TLS pan fydd angen, gan dychwelyd `Incoming::Conn` neu `Incoming::Cancel`.
- `Listener::serve`: yn trin pob sesiwn yn uniongyrchol; mae sesiynau cydamserol yn cael eu rhwytho'n gyson at `anydb_net::CoreServer`.
- `NetCfg`: yn gosod sianeli fframau, TLS, `TlsMode`, rhwydoleiddio canslo, amser terfyn dechrau, a `TCP_NODELAY` (galluogedig yn rhagosodol); mae `tcp_defer_accept`, `keep_alive`, a `tcp_user_timeout` yn cyfateb i `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, a `TCP_USER_TIMEOUT` yn eu tro, pob un wedi'i ddiffoddol yn rhagosodol—os nad yw'r cefndir yn cynhalogi opsiwn, caiff cofnod gwybodaeth ei gofnodi heb dorri derbyniadau; mae `effective_tls_mode` yn adrodd y polisi gweithredu go iawn.
- Does dim gwrandoes gosod `SO_RCVBUF`/`SO_SNDBUF`; gadaelir y byfferau derbyn a anfon i ddi-duneddu awtomatig y crwn.

### Sesiynau

- `Conn::read_startup`: yn darllen y pecyn cychwyn.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O fframiau teipiedig.
- `PgStream::buffered_in`: nifer y bytiau gofyniad a fydd wedi'u byfferio ond heb eu defnyddio eto.
- `PgStream::pending_out`: nifer y bytiau ymateb sy'n aros am fflwshio.
- `Conn::into_idle` / `Conn::from_idle`: dad-hydradu ac adfer cysylltiadau aros; mae `PgStream::into_idle` yn dychwelyd `Error::IdleWouldBlock` pan fydd byfferau anfon neu dderbyn yn dal i fodoli.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: testun plaen, cymysg, a TLS gorfodol; mae `Require` yn gwrthod cychwyn testun plaen ac yn mapio i `28000`.
- `TlsSource::pem` / `der`: ffynhonnell tystysgrif, sy'n cefnogi ffeiliau PEM neu DER a gynhyrchir ar adeg rhedeg.
- `TlsAcceptorSlot::new` / `with_pool`: creu derbynydd ar gyfer y craidd hwn, gan rannu pwll byffer.
- `TlsAcceptorSlot::reload` / `install`: ail-lwytho neu ddisodli'r tystysgrif.
- `TlsAcceptorSlot::arm_reload`: disodliad poeth awtomatig ar SIGHUP.

### Canslo a chau

- `CancelReq`: POD maint sefydlog sy'n cario pid, hyd allwedd, a byffer allwedd 256 byt; mae `new` yn dilysu 4 i 256 byt, ac mae `secret_slice` yn dychwelyd y rhagflas dilys.
- `CancelHub::new`: creu blwch post heb glo ar gyfer pob craidd.
- `CancelHub::pid_for` / `owner_of` / `route`: neilltuo, lleoli, a chyfeirio `CancelReq` cyflawn yn ôl pid; mae `route_u32` yn gydnaws â galwadau allwedd-sero hynaf.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: cofrestru sesiwn ar y craidd hwn gyda dilysiad amser cyson; dim ond MAC 16 byt y mae'r cofnodion yn eu storio; mae `register_u32` yn gydnaws â galwadau hynaf.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deillio `CancelKey` heb ddefnyddio cyflwr o `pid`, `conn_epoch`, a fersiwn y protocol; nid oes angen i sesiynau aros storio allweddau.
- `is_ktls_close_notify`: canfod `EIO` ar ffiniau cofnodion kTLS.
- `serve_cancel`: defnyddio gofynion canslo ar y craidd lle mae'r sesiwn yn preswylio; nid yw methiannau dilysiad yn sbarduno `AbortToken`.
- `Shutdown`: clonio'r llychfan SIGINT/SIGTERM a'r darllediad cau; mae `wait` yn rhwystro ar sail digwyddiadau, ac mae `trigger` yn gychwyn â llaw.

### Cleient

- `connect_tcp`: Happy Eyeballs v2, sy'n datrys yr enw host ar gyfer dwbl-stac yn gyntaf, ac yna'n amgen cysylltiadau.
- `connect_uds`: cysylltu â socket leol.
- `dial`: dewis yn unffurf yn seiliedig ar `Endpoint`.
- `ReplCfg`, `PgReplClient`: dechreuwch gyda `replication=database`, dilysiad SCRAM-SHA-256, TLS gofod defnyddiwr ddewisol (heb dynnu allwedd); mae `start_replication` yn anfon `START_REPLICATION` ac yn defnyddio hyd at `CopyBothResponse`, yna yn cyfnewid `XLogData`, `PrimaryKeepalive`, a `StandbyStatusUpdate`; mae `stream_mut` yn caniatáu i orchmynion atgynhyrchu eraill aildefnyddio'r un sianel fframiau.

## Prif nodweddion y dyluniad

Mae byfferi darllen yn cael eu rentu o `BufPool`: mae'r bloc cyntaf yn sefydlog ar 4 KiB, ac pan ddaw ffram o fewn un neu ddau ddarllen, fe'i benthygir yn uniongyrchol heb gopiadu fesul ffram. Mae fframiau sy'n fwy na therfyniad y pool o 64 KiB yn dychwelyd i byffer heap, gyda'r capasiti'n dyblu yn seiliedig ar y maint presennol a darlleniadau'n cymryd O(n) wedi amgodio; ar ôl eu defnyddio'n llawn, rhyddheir byfferi sy'n fwy na 4 bloc darllen. Mae byfferi ysgrifennu'n cael eu dychwelyd ar unwaith ar ôl fflwshio, ac nid yw cysylltiadau anweithredol yn dal unrhyw byfferi gofod defnyddiwr.

Mae ysgrifennu'n cael ei grwpio fesul ffram. Pan fydd grŵp yn fwy na chapasiti'r segment cyntaf, agorir ail segment yn hytrach na chopïo'r segment cyntaf yn gyfan i byffer mwy; mae fflwshio'n rhoi'r ddau segment i un `writev` trwy `hio_buf::IoPair`, felly fel arfer mae ymatebion piblinio'n arwain at un galwad system.

Cadwraethir cyfluniadau TLS gan rustls y tu ôl i `Arc`—yr unig ffin rhannu yn y crate hwn; ar ôl i gysylltiad gael ei sefydlu, dim ond `Rc<TlsAcceptor>` a `Rc<BufPool>` sy'n cael eu cadw gan bob craidd.

Gall gofynion canslo lanu ar unrhyw gronfa; mae `CancelHub` yn dewis blwch derbyn yn unig yn ôl pid, heb gyflwyno cloiadau. Mae'r craidd targed yn dilysu MAC 16 bait neu allwedd ddeilliadol trwy gymhariaeth amser cyson, ac dim ond ar ôl y dilysiad hwnnw y mae `AbortSource` y craidd hwn yn hysbysu'r sesiwn.

Mae TLS uniongyrchol yn defnyddio `MSG_PEEK` i brofi un bait heb fwyta'r ciw derbyn; mae llawesgodiadau, dilysiadau, a fframiau atgynhyrchu i gyd yn aildefnyddio'r un `PgStream` a'r pool byffer fesul craidd.

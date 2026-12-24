# anydb_pg_net

Sraith rochtain líonra anydb: éistíonn gach croí oibre hio go ceann ar ghualairíní TCP agus Unix-dhomhain ar leith, déanann sé comhaontú tosaigh PostgreSQL agus foscruithe TLS, agus cuireann sé sreabhadh cnámhtha in-atúsáil, bealaíocht cealaithe idir na airí, agus cumas dúnáin mhíolmhara ar fáil.

Rúntáim aon-chroí bunaithe ar [hio](https://atomgit.com/net3/hio); ní chomhroinntear stádas ar bith ar na bealaíonna tite idir na snáithíní. Dírítear an dúnmhíolú ar éisteacht chomharthaí agus ar fhoireann dúnta neamh-thaisce — níl gá le pollaíocht pheríodach.

## Gnéithe

- Éisteann gach croí ar an seoladh TCP céanna trí `bind_reused`; cuimsíonn an chruach na ceangail chuig cúilíní gach croí. Tacaíonn an chéanna eangach le gualairíní áitiúla den chum `/tmp/.s.PGSQL.<port>`.
- Glacann an paca tosaigh aon fhiseán den phríomh-lasca 3; cuirtear ficheán os cionn 3.2 chun cúltabhairt ar an bhfreastalaí, a churfaidh `NegotiateProtocolVersion`. Ní chuirfeadh an sraith iompair dhiúltaithe roimh thosca.
- Ardófar `SSLRequest` in áit féin go [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); comhroinneann na ceangail an taisc-poola `NetCore::shared_pool()` ar gach croí.
- Nuair a bhíonn an t-achtar ceannaithe `0x16`, is TLS díreach atá i gceist (`sslnegotiation=direct`): déanann sé amharc (peek) ar dtús, a choinnighidh na hachtraí sin sa chúilinc glacaidh na cruiche; léann an sraith TLS `ClientHello` go díreach, gan réamhtháirge a chomhcheangal nó fanacht ar `SSLRequest`.
- Nuair atá an ghné `tls` de `hio` ar oscailt, téann an sreabhadh tríd an kTLS: nuair a dhéantar an lámhdhréim, sárraítear eochracha an tsreabhaigh chuig an cruach agus nialaítear stádas TLS an úsáideora; cuirtear `-EIO` a thugann an cruach ag teorainn ábhair (an `close_notify` ón gcomhpháirtí) ar fhoirm ghlan EOF.
- Soláthraíonn `NetCfg::tls_mode` `Disabled`, `Allow` agus `Require`: nuair nach bhfuil teastas socraithe, síneann `Allow` go `Disabled`, rud a thacaíonn le tosú gan theastas; do `StartupMessage` in ionannas, díríonn `Require` SQLSTATE `28000`.
- Malartaítear teastais TLS go teos de réir chroí trí `TlsAcceptorSlot`; cuireann SIGHUP ath-léamh comhaid i bhfeidhm, ach leanann lámhdhréim atá i gcrích ar an sean-teastas.
- Iompraíonn `PgStream` bloic 4 KiB ón mbpoola taisce ar an gcéad léamh amháin; ní dhúblóitear cnámh coitianta. Nuair atá sé in aghaidh, ní bhíonn aon bhuiséad léite/naiscthe air. Ní tharraisíonn fanacht in aghaidh ach `AsyncReadable::readable()`, agus ní cealaíonn am-dulú `io.read` atá i gcrích.
- Is féidir ceangail ionannais agus ceangail kTLS a dhéighrádú go `IdleState` trí `into_idle` agus iad a stopadh in `hio::idle::IdleTcpSet`; aisghabhfaidh `from_idle` léamh ina dhiaidh sin agus dírfeidh `WouldBlock` nuair nach bhfuil achtraí fágtha sa thuisce. Téann an chéad léamh ionannais trí `recv_managed()`.
- Bealaíonn `CancelHub` `CancelReq` chuig croí an seisiúin trí `pid % core_cnt`; stóráilíonn `CancelRegistry` MAC eochraithe 16-achtar amháin, agus faigheann `derive_cancel_secret` eochra gan stáit ó `pid`, glúin an cheangail agus leagan an tsluair.
- Dheiseálfar `Shutdown` trí `watch_shutdown_with` agus foireann dúnta `hio::chan`; ní úsáideann `wait()` eamhlacht pollaíochta.
- Cumasaíonn an cleachtóir dialóg amlaithe do `connect_tcp` (Happy Eyeballs v2) agus `connect_uds`; soláthraíonn `PgReplClient` ceangail cóipeála loighiciúla amach.

## Úsáid

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Fréagraíonn sé gach fráma protocola tar éis an phacaíosa tosaigh.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Scríobh ar ais láithreach nuair nach bhfuil achtraí le léamh, chun deimhniú móráilte a sheachaint.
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

Do rúntáim ilchroí, úsáid `#[hio::main(core_cnt = 2, mode = "each")]`; ríomhfaidh gach croí an chumarsa amlaithe chun seoladh a roinnt. Faigh sampla iomlán ag `examples/echo.rs`.

## API

### Éisteacht

- `Listener::bind_tcp`: ceangal TCP trí `bind_reused`; is féidir le gach croí an seoladh céanna a cheangal.
- `Listener::bind_uds`: ceangal gualairín Unix-dhomhain; déanann `uds_path(port)` an réamhshlabhraidh PostgreSQL a thimriú.
- `Listener::accept`: glacann nasc agus críochnaíonn comhaontú `SSLRequest`/TLS de réir mar is gá, ag filleadh `Incoming::Conn` nó `Incoming::Cancel`.
- `Listener::serve`: próiseáil gach seisiún in oiriúint; cuirtear seisiúin choibhéiseacha ar aon air `anydb_net::CoreServer`.
- `NetCfg`: socraíonn sé cnámhcanáil, TLS, `TlsMode`, bealaíocht cealaithe, am-dulú tosaigh agus `TCP_NODELAY` (ar chosaint ar bhun); freagraíonn `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` do `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` faoi seach, uile ar dhúnú ar bhun — má dhíolfaidh an t-earróg níos lú rogha, ná chomh ghaofa í ar logáil díchomhachtaithe gan glacadh ceangal a bhriseadh; sláineann `effective_tls_mode` an poibléacht atá i ngníomh go bhfeidhmíonn.
- Ní chuirtear `SO_RCVBUF`/`SO_SNDBUF` ag an gcuilincí; tabhartaítear buiséid glacaidh agus seolta do thuaslaghú uathoibríoch na cruiche.

### Seisiúin

- `Conn::read_startup`: léann an paca tosaigh.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O le cnámh cáilithe.
- `PgStream::buffered_in`: líon na n-achtar íllte a bhfuil acu ceachtar ach nach bhfuil próiseáil déanta orthu fós.
- `PgStream::pending_out`: líon na n-achtar freagra atá i gceann cealaithe.
- `Conn::into_idle` / `Conn::from_idle`: tarraingt agus athghábháil stádais ceangla in aghaidh; nuair a bhíonn achtraí fágtha sa bhuiscéad seolta nó glacaidh, díríonn `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: ionannas, measc agus TLS déanamh; díríonn `Require` tosca ionannais agus mapáiltear go `28000`.
- `TlsSource::pem` / `der`: foinse cháirte, ag tacú le comhaid PEM nó DER a ghintear le linn rith.
- `TlsAcceptorSlot::new` / `with_pool`：Cruthaigh glacadóir TLS don chroí seo, le tsraith bhufair roinnte.
- `TlsAcceptorSlot::reload` / `install`：Lódáil an teastas arís nó cuir in ionad.
- `TlsAcceptorSlot::arm_reload`：Athsholáthar te uathoibríoch nuair a fhaightear SIGHUP.

### Cealú agus dúnta

- `CancelReq`：POD de mhéid sheasta a áiríonn pid, faid an tsaochair agus buafair 256 bhait den tsaochar; fíoróidh `new` idir 4 agus 256 bhait, agus tabharfaidh `secret_slice` an réamhábhar bailí.
- `CancelHub::new`：Cruthaíonn sé bosca isteach gan ghlas do gach croí.
- `CancelHub::pid_for` / `owner_of` / `route`：Sainigh, aimsigh agus bealaigh `CancelReq` iomlán de réir pid; tá `route_u32` comhoiriúnach le glaoiteoireacht sheanbhunaithe gan tsaochar.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Cláraigh seisiún ar an gcroí seo, le fíorú in am tairiseach; ní stóráiltear ach MAC 16 bhait i ngach iontráil; tá `register_u32` comhoiriúnach le glaoiteoireacht sheanbhunaithe.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Aspéicigh `CancelKey` go staideach ó `pid`, `conn_epoch` agus leagan an phrotacail; ní gá eochracha a stóráil do sheisiúin neamhghníomhacha.
- `is_ktls_close_notify`：Braitheann `EIO` ag teorainn taifeadtaí kTLS.
- `serve_cancel`：Déileáil le hiarratais chealaithe ar an gcroí ar a bhfuil an seisiún; mura n-éiríonn leis an bhfíorú, ní spreagtar `AbortToken`.
- `Shutdown`：Clónaigh an ghrua comhroinnte SIGINT/SIGTERM agus an craoladh dúnta; cuireann `wait` bac ar bhealach imeachtaíbhunaithe, agus spreagann `trigger` é go láimh.

### Cliant

- `connect_tcp`：Happy Eyeballs v2: réiteach an t-ainm óstáin ar dtús chun tacú le stac dhúbailte, agus ansin na naisc a bhunú go trasnánach.
- `connect_uds`：Naisc le sócaid áitiúil.
- `dial`：Roghnaigh go cothrom bunaithe ar `Endpoint`.
- `ReplCfg`, `PgReplClient`：Tosaigh le `replication=database`, le fíorú SCRAM-SHA-256, agus TLS roghnach sa spás úsáideora (gan eochracha a tharraingt); seolann `start_replication` `START_REPLICATION` agus ídíonn sé go dtí `CopyBothResponse`, agus ansin malartaítear `XLogData`, `PrimaryKeepalive` agus `StandbyStatusUpdate`; ligeann `stream_mut` do chomhmandanna cóipeála eile an bealach fráma céanna a athúsáid.

## Príomhghnéithe dearaidh

Leasaítear buafair léitheoireachta ó `BufPool`: is 4 KiB an chéad bhloc seasta; má thagann an fráma isteach laistigh de léamh nó dhó, leasaítear é go díreach gan cóipeáil fráma ar fhráma. Má sháraíonn fráma uasteorainn an tsraithe 64 KiB, filítear ar bhuafair an stórála; méadaítear an toilleadh faoi dhó de réir an mhéid reatha, agus is O(n) an castacht athchaitheamh don léamh; tar éis iomlánaíocht iomlán, scaoiltear buafair a bhfuil níos mó ná 4 bhloc léitheoireachta iontu. Filleann buafair scríbhneoireachta láithreach tar éis an nuashonraithe, agus ní choinníonn naisc neamhghníomhacha aon bhuafair sa spás úsáideora.

Déantar scríbhneoireacht a bhailiú i mbaitscanna de réir fráma. Nuair a sháraíonn an baitscán toilleadh an chéad phíosa, cruthaítear an dara píosa seachas an chéad píosa a chóipeáil ar fad go buafair níos mó; trí `hio_buf::IoPair`, cuireann an nuashonrú an dá píosa ar fad faoi bhráid `writev` amháin, agus dá bhrí sin is gnách nach n-éilíonn freagairtí sreabhaithe ach glao córais amháin.

Coinníonn rustls cumraíocht TLS mar `Arc` — is é seo an t-aon teorainn chomhroinnte sa crate seo; tar éis an nasc a bhunú, ní choinníonn gach croí ach `Rc<TlsAcceptor>` agus `Rc<BufPool>`.

Féadfaidh iarratais chealaithe teacht ar aon chroí; roghnaíonn `CancelHub` an bosca isteach bunaithe ar an pid amháin, gan aon ghlas a chur isteach. Déanann an croí sprioc MAC 16 bhait nó an eochair aspéiteach a fhíorú trí chomparáid in am tairiseach, agus ní chuireann `AbortSource` an chroí sin an seisiún ar an eolas ach tar éis don fhíorú éirí.

Úsáideann TLS go díreach `MSG_PEEK` chun bait amháin a bhrath gan an scuaine glactha a ídí; athúsáidtear an `PgStream` céanna agus an tsraith bhufair gach croí do lámhach, fíorú agus frámaí cóipeála.

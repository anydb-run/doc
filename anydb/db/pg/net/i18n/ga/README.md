# anydb_pg_net

Sraith rochtana líonra anydb: éisteacht gach croí oibreoir hio go neamhspleách ar shocáid TCP agus ar shocáid réimsí Unix, comhlíonadh comhaontaithe tosaithe PostgreSQL agus uasghrádú TLS, agus sruthanna frámaí in-athúsáidte, rúitéar cealaigh idir chroíthe, agus múchadh grástach a chur ar fáil.

Rithghníomhaí aon-chroí bunaithe ar [hio](https://atomgit.com/net3/hio); ní roinneann na bealaí teasa aon staid thar snáithíní. Treoraítear an múchadh ag breathnóirí comharthaí agus ag craoladh dúnaidh gan bhufair—gan polladh tréimhsiúil.

## Gnéithe

- Éisteacht gach croí ar an seoladh TCP céanna trí `bind_reused`; dáileann an croí na ceanglaí ar chogaí gach croí. Tacaíonn an comhéadan céanna le socáid áitiúla den fhoirm `/tmp/.s.PGSQL.<port>` freisin.
- Glacann an pacáiste tosaithe le haon leagan mion de phríomhleagan 3; seoltar leaganacha mion os cionn 3.2 chuig an bhfreastalaí le haghaidh cúlbhailiúcháin, a sheolann `NegotiateProtocolVersion`. Ní dhiúltaíonn an tsraith iompair go luath.
- Uasghrádaítear `SSLRequest` in áit féin go [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); roinneann na ceanglaí an sraith bhufair `NetCore::shared_pool()` a bhaineann le gach croí.
- Nuair is é `0x16` an chéad bhait, tá TLS díreach (`sslnegotiation=direct`) i bhfeidhm: déantar breathnú ar dtús ionas go bhfanfaidh na bait ar an scuaine fála an chroí; léann an tsraith TLS ClientHello go díreach gan sticéadú roimhré ná gan fanacht le `SSLRequest`.
- Le gné `tls` `hio` cumtha, téann an trárafás trí kTLS: a luaithe a chríochnaíonn an lámhach, aistrítear eochracha an tráiféis chuig an croí agus níolann staid TLS an spáis úsáideora; normalaítear `-EIO` a thuairiscíonn an croí ag teorainneacha taifead (`close_notify` ón bpáirtí eile) ina EOF glan.
- Tugann `NetCfg::tls_mode` na roghanna `Disabled`, `Allow`, agus `Require`: nuair nach bhfuil aon teastas cumtha, íslíonn `Allow` go `Disabled`, ag cumasc tosú gan teastas; aistríonn `Require` an SQLSTATE `28000` le haghaidh `StartupMessage` téacsghlan.
- Malartaítear teastais TLS go beo ar bhonn gach croí trí `TlsAcceptorSlot`; spreagann SIGHUP athléamh an chomhaid, agus leanann lámhacháin atá ar siúl ar aghaidh leis an seanteastas.
- Iarrann `PgStream` bloc 4 KiB ón bhfuair amháin ar an gcéad léamh; ní chóipeáiltear frámaí gnátha. Ní choinnítear bufair léamha/naisc nuair atá sé fánach; ní chuimsíonn an fanacht fánach ach `AsyncReadable::readable()`, agus ní chuireann imear ama ar deireadh le `io.read` atá ar siúl.
- Is féidir le ceanglaí téacsghlan agus kTLS araon a bheith déhiodráitithe go `IdleState` trí `into_idle` agus iad a pháirceáil in `hio::idle::IdleTcpSet`; athosaíonn `from_idle` léamhanna ina dhiaidh sin agus faigheann sé `WouldBlock` nuair a bhíonn bait iadanta fágtha ann. Téann an chéad léamh téacsghlan trí `recv_managed()`.
- Rótálann `CancelHub` `CancelReq` chuig croí seisiúin trí `pid % core_cnt`; ní choinníonn `CancelRegistry` ach MAC eochraithe 16-bheite, agus díorthaíonn `derive_cancel_secret` eochracha gan stáit ó `pid`, glúin nasc, agus leagan protocola.
- Cinnítear `Shutdown` le `watch_shutdown_with` agus le brúchta dúnadh `hio::chan`; ní úsáideann `wait()` tréimhse poilinge.
- Aonann an clíont `connect_tcp` (Happy Eyeballs v2) agus nascadh `connect_uds`; soláthraíonn `PgReplClient` nascanna réamhscíre lógacha amach.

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
    // Scríobhann sé ar ais láithreach nuair nach bhfuil aon léamh i ndáil, ag seachaint ACK moillthe.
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

I riththeacha ilchró, úsáid `#[hio::main(core_cnt = 2, mode = "each")]`; rith gach croí an lóg ceangail chéanna chun an seoladh a roinnt. Féach ar `examples/echo.rs` le haghaidh sampla iomlán.

## API

### Éisteacht

- `Listener::bind_tcp`: nascann TCP trí `bind_reused`; is féidir le croithí iolra an seoladh céanna a nascadh.
- `Listener::bind_uds`: nascann soicéad réigiúin Unix; gineann `uds_path(port)` an chosán réamhshocraithe PostgreSQL.
- `Listener::accept`: glacann nasc agus críochnaíonn comhaontú `SSLRequest`/TLS de réir mar is gá, ag filleadh `Incoming::Conn` nó `Incoming::Cancel`.
- `Listener::serve`: láimhsiú gach seisiúin go díreach; cuirtear seisiúin chomhthréimheacha go comhsheasmhach chuig `anydb_net::CoreServer`.
- `NetCfg`: socríonn canálacha fráma, TLS, `TlsMode`, rútaíocht chealú, amhagán tosaithe, agus `TCP_NODELAY` (cumasaithe go réamhshocraithe); mapálann `tcp_defer_accept`, `keep_alive`, agus `tcp_user_timeout` go `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, agus `TCP_USER_TIMEOUT` de réir sin, gach ceann astaithe go réamhshocraithe—mura tacaíonn an t-eagartha leis an rogha, taifeadtar loga debug gan an glacadh a bhriseadh; tugann `effective_tls_mode` an t-polasaí cur i bhfeidhm fíor.
- Ní shocraíonn na hairíolaithe `SO_RCVBUF`/`SO_SNDBUF`; fágtar buiféir glactha agus seolta le tionscnamh uathoibríoch an chroíleagain.

### Seisiúin

- `Conn::read_startup`: léann an pacaí tosaithe.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O frámaí taitneamhach.
- `PgStream::buffered_in`: líon na mbeart iarratais atá sa bhuféar ach nach n-úsáideadh fós.
- `PgStream::pending_out`: líon na mbeart freagartha atá ag fanacht ar shreabhadh.
- `Conn::into_idle` / `Conn::from_idle`: díhiodráitíonn agus athchóraíonn nascanna suaimhnithe; nuair a bhíonn buiféir seolta nó glactha fós i láthair, thugann `PgStream::into_idle` `Error::IdleWouldBlock` ar ais.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: téacs gan chrioptú, measctha, agus TLS forchurtha; diúltaíonn `Require` do thosú téacs gan chrioptú agus mapálann sé go `28000`.
- `TlsSource::pem` / `der`: foinse cháirte, ag tacú le comhaid PEM nó DER a ghintear le linn rith.
- `TlsAcceptorSlot::new` / `with_pool`: cruthaíonn glacadóir don chroí seo, ag roinnt iompair bhuféar.
- `TlsAcceptorSlot::reload` / `install`: lódáil arís nó cuir an cháirt in ionad.
- `TlsAcceptorSlot::arm_reload`: athsholáthar te uathoibríoch ar SIGHUP.

### Cealú agus múchadh

- `CancelReq`: POD de mhéid seasta a iompraíonn pid, fad an eochair, agus buiféar eochair 256 bhéite; déanann `new` bailíochtú ar 4 go 256 bhéite, agus thugann `secret_slice` an chuid bhailí ar ais.
- `CancelHub::new`: cruthaíonn inbhosca gan ghlas do gach croí.
- `CancelHub::pid_for` / `owner_of` / `route`: alócaíonn, aimsíonn, agus bealaíonn `CancelReq` iomlán de réir pid; tá `route_u32` comhoiriúnach le glaoacha níos sine le heochair nialas.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: cláraíonn seisiún ar an gcroí seo le bailíochtú ama tairiseach; ní stóráiltear ach MAC 16 bhéite sna hiontrálacha; tá `register_u32` comhoiriúnach le glaoacha níos sine.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: díorthaíonn `CancelKey` gan staid ó `pid`, `conn_epoch`, agus leagan an phrotacail; ní gá do sheisiúin shuaimhnithe eochracha a stóráil.
- `is_ktls_close_notify`: braith `EIO` ag teorainneacha taifid kTLS.
- `serve_cancel`: ídíonn iarratais chealaithe ar an gcroí ina bhfuil an seisiún suite; ní spreagann teipí bailíochta `AbortToken`.
- `Shutdown`: déanann cóip den lúibín comhroinnte SIGINT/SIGTERM agus den chraoladh múchta; cuireann `wait` bac de réir imeachtaí, agus tosaíonn `trigger` go láimhe.

### Cliant

- `connect_tcp`: Happy Eyeballs v2, réitíonn an t-ainmhost do chiseal dhúbailte ar dtús, ansin idirleathann sé naisc.
- `connect_uds`: nasc le siosca áitiúil.
- `dial`: roghnaíonn go cothrom bunaithe ar `Endpoint`.
- `ReplCfg`, `PgReplClient`: tosca le `replication=database`, fíorú SCRAM-SHA-256, TLS roghnach i spás an úsáideora (gan eisiúint eochrach); seolann `start_replication` `START_REPLICATION` agus ídíonn sé suas le `CopyBothResponse`, ansin malartaíonn sé `XLogData`, `PrimaryKeepalive`, agus `StandbyStatusUpdate`; ligeann `stream_mut` do chomhandaí cóipeála eile an t-úrghníomhaire fráma céanna a athúsáid.

## Príomhghnéithe dearaidh

Leasaítear buiféir léitheoireachta ó `BufPool`: tá an chéad bhloc socraithe ag 4 KiB, agus nuair a thagann fráma isteach laistigh de léamh amháin nó dhá léamh, iarrtar go díreach é gan cóipeáil in aghaidh an fhráma. Má sháraíonn fráma teorainn 64 KiB an phoill, téitear ar ais go buiféar heap, agus dhá uair a mhéadaítear an toilleadh bunaithe ar an méid reatha agus bíonn O(n) amaitéartha ag léamh; tar éis iomlán-ídithe, scaoiltear buiféir a sháraíonn 4 bhloc léitheoireachta. Filleann buiféir scríbhneoireachta láithreach tar éh sraonta, agus ní choinníonn naisc shuaimhnithe aon bhuféir i spás an úsáideora.

Déantar scríbhneoireachtaí a bhaisciú in aghaidh an fhráma. Nuair a sháraíonn baisc toilleadh an chéad chuid, osclaítear dara cuid in ionad an chéad chuid ar fad a chóipeáil isteach i mbuiféar níos mó; sheolann sraonadh an dá chuid chuig `writev` amháin trí `hio_buf::IoPair`, mar sin is gnách go n-éilíonn freagraí píblíne glao córais amháin.

Coinnítear socrúcháin TLS ag rustls taobh thiar de `Arc`—an t-aon teorainn roinnte sa chrios seo; tar éis nasc a bhunú, ní choinníonn gach croí ach `Rc<TlsAcceptor>` agus `Rc<BufPool>`.

Is féidir iarratais chur isteach teacht ar aon chroí; roghnaíonn `CancelHub` inbosca bunaithe ar pid amháin, gan aon ghlas a chur isteach. Déanann an croí spriocdhírithe MAC 16-bheart nó eochair dhíorthaithe a fhíorú trí chomparáid tairise-am, agus ní fhreagrann `AbortSource` an chroí seo don seisiún ach tar éis an fhíoraithe.

Baineann TLS díreach úsáid as `MSG_PEEK` chun bait amháin a fhiosrú gan an scuab fála a ídiú; athúsáideann lámhacháin, fíorú, agus frámaí cóipeála an `PgStream` céanna agus an poll buiféir in aghaidh an chroí.

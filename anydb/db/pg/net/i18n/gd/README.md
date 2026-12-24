# anydb_pg_net

Sreath ruigsinneachd lìonra anydb: bidh gach prìomh chridhe obrachaidh hio a’ cluinntinn gu neo-eisimeileach air socaidhean TCP agus raon Unix, a’ crìochnachadh co-chomhairleachadh tòiseachaidh PostgreSQL agus ùrachadh TLS, agus a’ solarachadh sruthan frèamachaidh ath-chleachdte, ruathar sguabadh thar chridheachan, agus comas dùnaidh ghrinn.

Rùn-làimhseachair aon-chridhe stèidhichte air [hio](https://atomgit.com/net3/hio); chan eil an t-slighe theth a’ roinneadh staid sam bith eadar snàithleanan. Tha an dùnadh air a stiùireadh le èisteachd comharran agus craoladh dùnaidh le buferan neoni — gun fheum air polladh cunbhalach.

## Feartan

- Bidh gach cridhe a’ cluinntinn air an aon chomharradh TCP tro `bind_reused`; bidh an t-einnsean a’ sgaoileadh ceanglaichean gu sreathan gach cridhe. Tha an aon eadar-aghaidh cuideachd a’ toirt taic do shocaidhean ionadail le coltas `/tmp/.s.PGSQL.<port>`.
- Ghabhaidh am pasgan tòiseachaidh ri seòrsa fo-sgrios sam bith airson prìomh sheòrsa 3; thèid fo-sgriosan nas àirde na 3.2 a chur air ais don fhrithealaiche, a chraobhaidh `NegotiateProtocolVersion`. Cha dèan an sreath-tionnail an ceangal a dhiùltadh ro làimh.
- Thèid `SSLRequest` a mhathachadh in-situ gu [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); bidh a’ cheangal a’ roinneadh `NetCore::shared_pool()`, am pàirc-bhufaran aig gach cridhe.
- Nuair a tha a’ chiad bhaidse `0x16`, ’s e TLS dìreach a th’ ann (`sslnegotiation=direct`): thèid sùil a thoirt air an toiseach (peek), gus am fuirich na baidsean sin ann an sreath ghabhail an einnsein; leughaidh an t-sreath TLS an ClientHello gu dìreach, gun phrìomh-bhaidh a chur ri chèile no feitheamh ri `SSLRequest`.
- Nuair a chuirear feart `tls` de `hio` air, thèid an trafaig tro kTLS: às dèidh don làmh-shàbhailteachd crìochnachadh, thèid iuchair an trafaig a thoirt don einnsean agus staid TLS an ìre-cleachdaiche a ghlanadh; thèid `-EIO` aithris aig crìochan clàran (le `close_notify` an taobh eile) aon-ghnèitheachadh gu EOF glan.
- Tha `NetCfg::tls_mode` a’ tabhann `Disabled`, `Allow` agus `Require`: mura h-eil teisteanas air a chur air dòigh, thèid `Allow` a lùghdachadh gu `Disabled`, a’ toirt taic do thùsachadh gun teisteanasan; airson `StartupMessage` teacsa-shoilleir, thèid SQLSTATE `28000` a thilleadh le `Require`.
- Thèid teisteanasan TLS atharrachadh rè an rùn tro `TlsAcceptorSlot` airson gach cridhe; brosnachaidh SIGHUP ath-leughadh nam faidhleach, ach cumaidh làmh-shàbhailteachdan a tha an sàs orra a’ cleachdadh an t-seann teisteanais.
- Chan eil `PgStream` a’ iasad bloighe 4 KiB à am pàirc-bhufaran ach aig a’ chiad leughadh; cha tèid frèamaichean àbhaisteach a chopaigeadh. Nuair a tha e falamh, cha chum e buferan leughaidh no sgrìobhaidh sam bith; chan eil an t-àm-fuirich falamh ach timcheall air `AsyncReadable::readable()`, agus cha chuir an t-àm-sgaoilte crìoch air `io.read` a tha an-dràsta ag obair.
- Faodar ceanglaichean teacsa-shoilleir agus kTLS le chèile a thionndadh gu `IdleState` tro `into_idle` agus an cur an sàs ann an `hio::idle::IdleTcpSet`; thèid leughadh a leanas ath-thòiseachadh le `from_idle`, agus ma tha baidsean fhathast sa bhufar, thèid `WouldBlock` a thilleadh. Thèid a’ chiad leughadh teacsa-shoilleir tro `recv_managed()`.
- Bidh `CancelHub` a’ ruatharachadh `CancelReq` gu cridhe a’ choinneimh tro `pid % core_cnt`; chan eil `CancelRegistry` a’ stòradh ach MAC 16-bhaidse le iuchair, agus tha `derive_cancel_secret` a’ dèanamh an iuchair gu neo-staid bho `pid`, àireamh-ghineadh a’ cheangail agus seòrsa a’ phròtacail.
- Thèid `Shutdown` a dhùnadh le `watch_shutdown_with` agus craoladh dùnaidh `hio::chan`; chan eil `wait()` a’ cleachdadh eadar-amannan pollaidh.
- Tha an cliant air aon-ghnèitheachadh a’ chùis-còmhnaidh airson `connect_tcp` (Happy Eyeballs v2) agus `connect_uds`; tha `PgReplClient` a’ solarachadh ceangal lethbhreacachaidh a-mach.

## Cleachdadh

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// A’ ath-aithris gach frèam pròtacail às dèidh pacaid tòiseachaidh.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Nuair nach eil dàta ri leughadh, sgrìobh air ais sa bhad gus dearbhadh le dàil a sheachnadh.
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

Airson rùn-làimhseachair ioma-chridheach, cleachd `#[hio::main(core_cnt = 2, mode = "each")]`; nì gach cridhe an aon chùis-cheangail gus an dearbh chomharradh a cho-roinn. Faic `examples/echo.rs` airson eisimpleir iomlan.

## API

### Èisteachd

- `Listener::bind_tcp`: ceangail TCP tro `bind_reused`; faodaidh grunn chridheachan an aon chomharradh a cheangal.
- `Listener::bind_uds`: ceangail socaid raon Unix; gineadh `uds_path(port)` an t-slighe àbhaisteach PostgreSQL.
- `Listener::accept`: a’ gabhail ri ceangal agus a’ crìochnachadh co-chomhairleachadh `SSLRequest`/TLS mar a dh’fheumar, a’ tilleadh `Incoming::Conn` no `Incoming::Cancel`.
- `Listener::serve`: làimhsich gach coinneamh ann an òrdugh; thèid coinneamhan co-shìnte uile a chur gu `anydb_net::CoreServer`.
- `NetCfg`: rèitich an t-sreath frèamachaidh, TLS, `TlsMode`, ruathar sguabadh, ùine-fhrithealaidh tòiseachaidh agus `TCP_NODELAY` (air a chur air mar àbhaist); freagras `tcp_defer_accept`, `keep_alive` agus `tcp_user_timeout` air `TCP_DEFER_ACCEPT`, `TCP_KEEP*` agus `TCP_USER_TIMEOUT` fa leth, agus tha iad uile air an cur dheth mar àbhaist — mura toir an t-einnsean cùil taic do roghainn, cha tèid ach loga deuchainneach a sgrìobhadh gun ghabhail ceanglaichean a dhiùltadh; innisidh `effective_tls_mode` am poileasaidh a tha dha-rìribh an sàs.
- Cha chuir an cluinntear `SO_RCVBUF`/`SO_SNDBUF` air; thèid na buferan gabhail agus cur aig an einnsean a ghleusadh gu fèin-obrachail.

### Seiseanan

- `Conn::read_startup`: leugh am pasgan tòiseachaidh.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O airson frèamaichean le seòrsa.
- `PgStream::buffered_in`: an àireamh de bhaidsean iarrtais a chaidh a bhufarachadh ach nach deach an làimhseachadh fhathast.
- `PgStream::pending_out`: an àireamh de bhaidsean freagairt a tha an dùil air an sguabadh a-mach.
- `Conn::into_idle` / `Conn::from_idle`: thoir a-mach agus ath-thòisich staid ceangail fhalamh; ma tha dàta air fhàgail ann am buferan cur no gabhail, thèid `Error::IdleWouldBlock` a thilleadh le `PgStream::into_idle`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teacsa-shoilleir, measgaichte agus TLS iarrta; dhiùltas `Require` tòiseachadh teacsa-shoilleir agus thèid a mhapadh gu `28000`.
- `TlsSource::pem` / `der`: tùs teisteanais, a' toirt taic do fhaidhlichean PEM no DER a thèid a chruthachadh aig àm ruith.
- `TlsAcceptorSlot::new` / `with_pool`: TLS-ìghdeasair a chruthachadh airson a' chridhe seo, le pòla bhùfaran co-roinnte.
- `TlsAcceptorSlot::reload` / `install`: Teisteanas ath-luchdadh no atharrachadh.
- `TlsAcceptorSlot::arm_reload`: Atharrachadh teth fèin-obrachail nuair a gheibhear SIGHUP.

### Cuir às agus dùnadh

- `CancelReq`: POD de dh'fhaid shuidhichte, a' gabhail a-steach pid, fad an iuchair agus bùfar iuchair 256 bhait; nì `new` dearbhadh eadar 4 agus 256 bhait, agus thilleas `secret_slice` am prìomh-earrann dligheach.
- `CancelHub::new`: Post-bhòcaid gun ghlas a chruthachadh airson gach cridhe.
- `CancelHub::pid_for` / `owner_of` / `route`: `CancelReq` iomlan a shònrachadh, a lorg agus a stiùireadh a rèir pid; tha `route_u32` co-chòrdail ris an t-seann ghairm gun iuchair.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Seisean a chlàradh air a' chridhe seo le dearbhadh ùine-chunbhalach; chan eil an earrann ach 16 bhait de MAC; tha `register_u32` co-chòrdail ris an t-seann ghairm.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `CancelKey` a dhìoradh bho `pid`, `conn_epoch` agus dreach a' phròtacail gun staid; chan fheum seiseanan fuasgailte iuchair a chumail.
- `is_ktls_close_notify`: `EIO` a lorg aig crìochan clàran kTLS.
- `serve_cancel`: Iarrtas cuir às a làimhseachadh air a' chridhe far a bheil an seisean; cha bhrosnaich teagamh dearbhaidh `AbortToken`.
- `Shutdown`: Clonadh an t-sreang-sgriune SIGINT/SIGTERM agus craoladh dùnaidh co-roinnte; bidh `wait` a' cur bacadh ann an dòigh thionndaidh-tachartais, agus bidh `trigger` ga bhrosnachadh le làimh.

### Ceannaiche

- `connect_tcp`: Happy Eyeballs v2: an toiseach ainm-àrd-ùrlair a rèiteachadh gus taic a thoirt do dhà stac, agus an uair sin ceanglaichean a thogail gu co-shìnte.
- `connect_uds`: Ceangal ri sòcaid ionadail.
- `dial`: Taghadh gu cothromach stèidhichte air `Endpoint`.
- `ReplCfg`, `PgReplClient`: Tòiseachadh le `replication=database`, le dearbhadh SCRAM-SHA-256 agus TLS ann an raon an neach-cleachdaidh mar roghainn (gun tharraing iuchair); cuiridh `start_replication` `START_REPLICATION` agus caitheamh gus `CopyBothResponse`, agus an uair sin iomlaid `XLogData`, `PrimaryKeepalive` agus `StandbyStatusUpdate`; leigidh `stream_mut` le òrdughan ath-chriathrachaidh eile an aon t-sianal fhrèam a ath-chleachdadh.

## Prìomh phuingean dealbhaidh

Buferan leughaidh air an màl bho `BufPool`: tha a' chiad bhloca stèidhichte aig 4 KiB; ma ruigeas am frèam taobh a-staigh aon no dà leughadh, thèid a mhalairt gu dìreach gun leth-bheireach gach frèam. Airson frèaman a thèid seachad air uachdar 64 KiB a' phòla, thèid tilleadh gu bùfar heap a chuirear suas le dùbladh a rèir an fhaid làithrich, agus tha iom-fhillteachd airgid nan leughaidhean O(n); às dèidh an frèam a chaitheamh gu tur, thèid bùfaran a bharrachd air 4 bhloca-leughaidh a leigeil ma sgaoil. Thèid bùfaran sgrìobhaidh a thilleadh sa bhad às dèidh an ùrachadh, agus cha chum ceanglaichean fuasgailte bùfar sam bith ann an raon an neach-cleachdaidh.

Sgrìobhadh ann am buidhnean a rèir frèam. Nuair a bhios am buidheann nas motha na comas a' chiad earrann, thèid an dàrna earrann a chur ris seach an ciad earrann gu lèir a leth-bhreac gu bùfar nas motha; le `hio_buf::IoPair`, thèid an dà earrann a thoirt do aon `writev` aig àm ùrachaidh, agus mar sin cha bhi feum air ach aon ghairm shiostaim mar as trice airson freagairt phipelaichte.

Tha suidheachadh TLS air a chumail le rustls le `Arc` — 's e seo an aon chrìoch cho-roinnte sa chrate; às dèidh ceangal a thogail, chan eil gach cridhe a' cumail ach `Rc<TlsAcceptor>` agus `Rc<BufPool>`.

Faodaidh iarrtas cuir às tuiteam air cridhe sam bith; chan eil `CancelHub` ach a' taghadh post-bhòcaid stèidhichte air pid, gun ghlas sam bith a thoirt a-steach. Nì an cridhe targaid dearbhadh 16 bhait de MAC no iuchair dhìorthaichte le coimeas ùine-chunbhalach, agus cha chuireadh `AbortSource` a' chridhe sin fios don t-seisean ach ma thèid an dearbhadh seachad.

Bidh TLS dìreach a' cleachdadh `MSG_PEEK` gus aon bhait a sgrùdadh gun an sreath ghlacadh a chaitheamh; bidh làmh-shàibhreachadh, dearbhadh agus frèaman ath-chriathrachaidh uile a' co-roinn an aon `PgStream` agus pòla bhùfaran gach cridhe.

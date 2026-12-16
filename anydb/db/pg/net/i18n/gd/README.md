# anydb_pg_net

Còmhragh ruigsinneachd lìonra anydb: bidh gach cridhe-obrach hio ag èisteachd gu neo-eisimeileach air sòcaidhean TCP agus sòcaidhean raoin Unix, a' crìochnachadh rèiteachadh tòiseachaidh PostgreSQL agus ùrachadh TLS, agus a' tabhann sruthan le frèam a ghabhas ath-chleachdadh, ruitheadh cùrsa cancellation eadar-chridheach, agus dùnadh grinn.

Àrainneachd-ruith aon-chridheach stèidhichte air [hio](https://atomgit.com/net3/hio); chan eil na slighean teth a' roinn staid sam bith eadar snàithleanan. Tha an dùnadh air a stiùireadh le sùil air comharran agus le craoladh dùnaidh le bufer neoni—gun pholladh cunbhalach.

## Feartan

- Bidh gach cridhe ag èisteachd air an aon sheòladh TCP tro `bind_reused`; bidh an kernel a' sgaoileadh ceanglaichean gu còmhlanachan gach cridhe. Tha an aon eadar-aghaidh a' gabhail ris sòcaidhean ionadail den t-seòrsa `/tmp/.s.PGSQL.<port>` cuideachd.
- Gabhaidh pasgan tòiseachaidh seòrsa beag sam bith de phrìomh sheòrsa 3; thèid seòrsaichean beaga os cionn 3.2 a ghairmeachadh chun fhrithealaiche airson tilleadh air ais, agus cuiridh e `NegotiateProtocolVersion`. Cha dhiùlt an t-sreath-ghluasaid iad ro-èisteach.
- Thèid `SSLRequest` a mhèadaicheadh air a' phlaisir gu [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); bidh ceanglaichean a' roinn an t-suidheachadh-bhufair `NetCore::shared_pool()` gach cridhe.
- Nuair a tha a' chiad bhaidse `0x16`, tha TLS dìreach (`sslnegotiation=direct`) an sàs: thoir sùil an toiseach gus am fuirich na baidsean ann an còmhlan-fhaighinn an kernel; leughaidh an t-sreath TLS ClientHello gu dìreach gun aonachadh ro-eileamaidean no feitheamh ri `SSLRequest`.
- Leis an fheart `tls` aig `hio` air a chur an gnìomh, thèid trafaig tro kTLS: aon uair 's gu bheil an làmh-lìonaidh deiseil, thèid iuchraichean trafaig a dh'iomradh don kernel agus thèid staid TLS an fhearainn-luchd-cleachdaidh a neoniachadh; thèid `-EIO` aithris leis an kernel aig crìochan clàran (peer `close_notify`) a normalachadh gu EOF glan.
- Tha `NetCfg::tls_mode` a' tabhann `Disabled`, `Allow`, agus `Require`: nuair nach eil teisteanas air a chur air dòigh, thèid `Allow` a lùghdachadh gu `Disabled`, a' leigeil le tòiseachadh gun teisteanas; thèid `28000` SQLSTATE a thilleadh le `Require` airson `StartupMessage` teacsa-shoilleir.
- Thèid teisteanasan TLS atharrachadh gu teothach aig gach cridhe tro `TlsAcceptorSlot`; bidh SIGHUP a' brosnachadh ath-leughadh an fhaidhle, agus cumaidh làmh-lìonaidhean a tha a' dol leis an t-seann teisteanas.
- Bidh `PgStream` a' fàgail bloca 4 KiB bhon t-suidheachadh-bhufair a-mhàin air a' chiad leughadh; chan eil frèamaichean àbhaisteach air an gluasad. Chan eil buferan leughaidh/sgrìobhaidh air an cumail nuair nach eil e an sàs; tha an fhaiting neo-ghnìomhach a' cuairteachadh dìreach `AsyncReadable::readable()`, agus cha chuireas teirm-tìm às ri `io.read` a tha a' dol.
- Faodar ceanglaichean teacsa-shoilleir agus kTLS le chèile a dhèanamh neo-ghnìomhach gu `IdleState` tro `into_idle` agus an cur an sàs ann an `hio::idle::IdleTcpSet`; bidh `from_idle` a' leantainn air adhart le leughaidhean às dèidh sin agus a' tilleadh `WouldBlock` nuair a tha baidsean buferichte fhathast ann. Thèid a' chiad leughadh teacsa-shoilleir tro `recv_managed()`.
- `CancelHub` a’ stiùireadh `CancelReq` gu prìomh-chridhe an t-seisein tro `pid % core_cnt`; chan eil `CancelRegistry` a’ stòradh ach MAC 16-bhìteach le iuchair, agus tha `derive_cancel_secret` a’ dèanamh iuchraichean gun staid bho `pid`, gineadh a’ cheangail, agus dreach a’ phròtacail.
- `Shutdown` a’ dùsgadh le `watch_shutdown_with` agus craoladh dùnaidh `hio::chan`; chan eil `wait()` a’ cleachdadh ùine-sgrùdaidh sam bith.
- Tha an neach-dèiligidh a’ co-aonadh `connect_tcp` (Happy Eyeballs v2) agus `connect_uds` airson dìaladh; tha `PgReplClient` a’ solarachadh ceanglaichean ath-riochdachaidh loidsigeach a-mach.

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
    // A’ sgrìobhadh air ais sa bhad nuair nach eil leughaidhean fosgailte, a’ seachnadh ACK le dàil.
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

Airson runtimes ioma-chridheach, cleachd `#[hio::main(core_cnt = 2, mode = "each")]`; ruithidh gach cridhe an aon loidsheachd ceangail gus an seòladh a cho-roinn. Faic `examples/echo.rs` airson eisimpleir iomlan.

## API

### Èisteachd

- `Listener::bind_tcp`: a’ ceangal TCP tro `bind_reused`; faodaidh grunn chridheach an aon seòladh a cheangal.
- `Listener::bind_uds`: a’ ceangal sòcaidh raoin Unix; bheir `uds_path(port)` seachad an t-slighe àbhaisteach PostgreSQL.
- `Listener::accept`: a’ gabhail ri ceangal agus a’ crìochnachadh co-chomhairleachadh `SSLRequest`/TLS mar a dh’fheumar, a’ tilleadh `Incoming::Conn` no `Incoming::Cancel`.
- `Listener::serve`: a’ làimhseachadh gach seisein ann an sreath; thèid seiseanan co-shìnte a chur gu `anydb_net::CoreServer` ann an dòigh cho-ionann.
- `NetCfg`: a’ rèiteachadh sianalan frèama, TLS, `TlsMode`, stiùireadh cancel, dàil-tòiseachaidh, agus `TCP_NODELAY` (air a chur air gu h-àbhaisteach); tha `tcp_defer_accept`, `keep_alive`, agus `tcp_user_timeout` a’ freagairt ri `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, agus `TCP_USER_TIMEOUT` fa leth, uile àsachadh gu h-àbhaisteach—mura toir an t-eadar-aghaidh taic do roghainn, chlàrar log deuchainn gun ghabhaltas a chur bacadh air gabhailtean; tha `effective_tls_mode` a’ sealltainn phoileasaidh a chuirear an gnìomh dha-rìribh.
- Chan eil luchd-èisteachd a' socrachadh `SO_RCVBUF`/`SO_SNDBUF`; fàgtar na buifearan ghabhail agus cur gu rèiteachadh fèin-obrachail a' chriùin.

### Seiseanan

- `Conn::read_startup`: leughaidh e am pasgan tòiseachaidh.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O fhrèam le seòrsa.
- `PgStream::buffered_in`: àireamh de bhaithean iarrtais a chaidh a chumail ann am buifear ach nach deach an caitheamh fhathast.
- `PgStream::pending_out`: àireamh de bhaithean freagairt a tha a' feitheamh ri flush.
- `Conn::into_idle` / `Conn::from_idle`: dì-hidrigh agus ath-thòisich ceanglaichean fuar; nuair a tha buifearan cur no gabhail fhathast ann, thilleas `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teacsa lom, measgaichte, agus TLS air a bharrachadh; cuiridh `Require` às do thòiseachadh le teacsa lom agus mapaidh e gu `28000`.
- `TlsSource::pem` / `der`: tùs teisteanais, a' toirt taic do fhaidhlichean PEM no DER a thèid a chruthachadh aig àm ruith.
- `TlsAcceptorSlot::new` / `with_pool`: cruthaich gabhadair airson a' chrois seo, a' roinn pùll-buifear.
- `TlsAcceptorSlot::reload` / `install`: ath-luchdaich no cuir an teisteanas na àite.
- `TlsAcceptorSlot::arm_reload`: atharrachadh teth fèin-obrachail air SIGHUP.

### Sguabadh às agus dùnadh

- `CancelReq`: POD de mheud shuidhichte a ghluaiseas pid, fad an iuchair, agus buifear iuchair 256-bhait; dearbhaichidh `new` 4 gu 256 bhait, agus thilleas `secret_slice` am prìomh-fhacal dligheach.
- `CancelHub::new`: cruthaich bogsa-tuba gun ghlas airson gach crois.
- `CancelHub::pid_for` / `owner_of` / `route`: comharrach, lorg, agus stiùir `CancelReq` iomlan a rèir pid; tha `route_u32` co-chòrdail ri gairmean nas sine gun iuchair.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: clàraich seisean air a' chrois seo le dearbhadh ùine-chunbhalach; chan ann ach MAC 16-bhait a stòraicheas e; tha `register_u32` co-chòrdail ri gairmean nas sine.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: dèan `CancelKey` às aonais staid bho `pid`, `conn_epoch`, agus dreach a' phròtacail; chan fheum seiseanan fuar iuchraichean a stòradh.
- `is_ktls_close_notify`: lorg `EIO` aig crìochan clàraich kTLS.
- `serve_cancel`: gabh iarrtasan sguabadh às air a' chrois far a bheil an seisean; chan eil fàilligeadhean dearbhaidh a' brosnachadh `AbortToken`.
- `Shutdown`: clon an lagsa co-roinnte SIGINT/SIGTERM agus an craoladh dùnaidh; bacadh `wait` stèidhichte air thoraidhean, `trigger` a' tòiseachadh gu làimhe.

### Ceannaiche

- `connect_tcp`: Happy Eyeballs v2, fuasglaidh e an t-ainm-seirbheis airson dà-sreath an toiseach, an uair sin eadar-shneachdaichidh e ceanglaichean.
- `connect_uds`: ceangail ri sòcaid ionadail.
- `dial`: tagh gu cothromach stèidhichte air `Endpoint`.
- `ReplCfg`, `PgReplClient`: tòisich le `replication=database`, dearbhadh SCRAM-SHA-256, TLS roghainneach san àite-cleachdaidh (gun toirt a-mach euslaintean); cuiridh `start_replication` `START_REPLICATION` agus òlaidh e suas gu `CopyBothResponse`, an uair sin eadar-mhalaidh `XLogData`, `PrimaryKeepalive`, agus `StandbyStatusUpdate`; leigheas `stream_mut` do cheàrr àithnean ath-chòra an aon t-seannalan frèam a chleachdadh a-rìs.

## Prìomh fheartan dealbhaidh

Tha buafraichean leughaidh air an cur air fàile bho `BufPool`: tha a' chiad bhloc seasmhach aig 4 KiB, agus nuair a thig frèam a-steach taobh a-staigh aon no dhà leughaidh, gheibhear a-mach e gu dìreach gun lethbhreacadh gach frèim. Tha frèaman a bhriseas thairis air crìoch 64 KiB a' tilleadh gu buafair sgith, le caitheamh a' dùbailteadh stèidhichte air an t-sàsasan làithigh agus leughaidhean a' toirt O(n) cunbhalach; às deidh caitheamh slàn, tha buafraichean a tha nas motha na 4 blocaichean leughaidh air an sgaoileadh. Tha buafraichean sgrìobhaidh air an tilleadh sa bhad às deidh sgiobadh, agus chan eil ceanglaichean falamh a' cumail buafraichean san àite-cleachdaidh.

Tha sgrìobhaidhean air an baidseachadh gach frèim. Nuair a bha baidse nas motha na comas a' chiad earrain, fosgailtear dàrna earran an àite a' chiad earran gu lèir a chur air lethbhreac do bhuafair nas motha; ghabhaidh sgiobadh an dà earran a-steach do aon `writev` tro `hio_buf::IoPair`, mar sin mar as trice bheir freagairtean piob-laiden aon ghairm siostaim.

Tha sònrachaidhean TLS air an cumail le rustls air cùl `Arc`—an t-àirde choimhearsnach a-mhàin sa chreat a' seo; às deidh ceangal a bhith air a stèidheachadh, chan eil gach cridhe a' cumail ach `Rc<TlsAcceptor>` agus `Rc<BufPool>`.

Faodaidh iarrtasan sgathaidh laigh air duine sam bith cridhe; taghaidh `CancelHub` bucadh le pid a-mhàin, gun lochan a chur an cèill. Dearbhaicheas an cridhe targaid MAC 16-thhite no euslaint leasachaidh tro choimeas tìme stèidhichte, agus chan ann ach às deidh dearbhadh a nì `AbortSource` an cridhe seo brath air a' seisean.

Bidh TLS dìreach a' cleachdadh `MSG_PEEK` gus aon thhith a sgrùdadh gun a' chùis fhaighinn a ghabhail; bidh camhail, dearbhadh, agus frèaman ath-chòra uile a' cleachdadh an aon `PgStream` agus pool buafra gach cridhe a-rìs.

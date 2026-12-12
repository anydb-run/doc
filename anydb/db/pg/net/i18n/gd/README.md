# anydb_pg_net

Sreath ruigsinneachd lìonraidh anydb: bidh gach cridhe obrachaidh hio a’ èisteachd gu neo-eisimeileach ri socaidhean TCP agus raoin Unix, a’ crìochnachadh co-chomhairleachadh tòiseachaidh PostgreSQL agus ùrachadh TLS, agus a’ toirt seachad sreathan frèamachaidh ath-chleachdte, ruathar cur-dheth eadar-chridheach agus stad grinn.

Àm-rithist aon-chridhe stèidhichte air [hio](https://atomgit.com/net3/hio), chan eil slighean theata a’ roinn staid thar snàithleanan. Tha an stad air a stiùireadh le sùil air comharran agus craoladh dùnaidh gun bhùfar, gun pholladh ùineil.

## Feartan

- Bidh gach cridhe a’ cleachdadh `bind_reused` gus èisteachd ris an aon àiteachd TCP; bidh an t-siostam-failichte a’ sgaoileadh cheanglaichean gu sreathan nan cridhe; tha an aon sheata eadar-aghaidhean a’ toirt taic cuideachd do shocaidhean ionadail ann an cruth `/tmp/.s.PGSQL.<port>`.
- Gabhaidh am pasgan tòiseachaidh ri seòrsa fo-sgrios sam bith den phrìomh sgrios 3; thèid fo-sgriosan nas àirde na 3.2 a chur air adhart don t-seirbheis airson laigse, agus cuiridh e `NegotiateProtocolVersion`; cha dhiùlt an t-sreath-tar-chuir ro-làimh.
- Thèid `SSLRequest` a ùrachadh in-situ gu [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); roinnidh a’ cheangal bùfar-puila `NetCore::shared_pool()` a’ chridhe seo.
- Nuair a bhios a’ chiad bhait `0x16`, thèid a làimhseachadh mar TLS dìreach (`sslnegotiation=direct`): thèid peek a dhèanamh an toiseach airson sgrùdadh, le na baitan fhathast ann an sreath gabhail an t-siostaim-fhailichte; leughaidh an t-sreath TLS an ClientHello gu dìreach, gun urrainn ri phrìomh-shreath a chur ri chèile no feitheamh ri `SSLRequest`.
- Nuair a chuirear feart `tls` de `hio` an gnìomh, thèid kTLS a chleachdadh: nuair a bhios an làmh-shàbhailteachd deiseil, thèid iuchraichean an t-srutha a thoirt don t-siostam-failichte, agus thèid staid TLS an ìre-chleachdaiche a nullachadh; thèid `-EIO` a tha an siostam-failichte a’ deàrrsadh aig crìochan clàran (bho `close_notify` an taobh eile) a aon-ghnèitheachadh mar EOF àbhaisteach.
- Tha `NetCfg::tls_mode` a’ toirt seachad `Disabled`, `Allow`, agus `Require`: nuair nach eil teisteanas air a chur air dòigh, thèid `Allow` a lùghdachadh gu `Disabled`, faodar tòiseachadh gun teisteanas; thèid SQLSTATE `28000` a thilleadh airson `StartupMessage` teacsa-shoilleir le `Require`.
- Thèid teisteanasan TLS a atharrachadh rè ruith air aon chridhe tro `TlsAcceptorSlot`; brosnachaidh SIGHUP ath-leughadh nam faidhlichean, agus cumaidh làmh-shàbhailteachdan a tha an sàs a’ cleachdadh an t-seann teisteanais.
- Cha bhi `PgStream` a’ màl bhloighean 4 KiB bhon bhùfar-puila ach aig a’ chiad leughadh; cha tèid frèamaichean àbhaisteach a chopaigeadh; nuair a tha e falamh, cha chum e bùfairan leughaidh no sgrìobhaidh, agus cha bhi an fheitheamh fhalamh ach timcheall air `AsyncReadable::readable()`; cha bhris dàil-ùine air `io.read` a tha an sàs.
- Faodar ceanglaichean teacsa-shoilleir agus kTLS a thionndadh gu `IdleState` le `into_idle`, agus an cur a-steach do `hio::idle::IdleTcpSet`; thèid leughadh às dèidh sin ath-thòiseachadh le `from_idle`, agus ma tha baiten fhathast sa bhùfar, thèid `WouldBlock` a thilleadh. Airson a’ chiad leughadh teacsa-shoilleir, thèid `recv_managed()` a chleachdadh.
- Bidh `CancelHub` a’ ruatharachadh `CancelReq` chun a’ chridhe far a bheil an seisean a rèir `pid % core_cnt`; cha chum `CancelRegistry` ach MAC le iuchair 16 bhait, agus faodaidh `derive_cancel_secret` iuchair a chruthachadh gun staid a rèir `pid`, ginealach a’ cheangail agus sgrios a’ phròtacail.
- Thèid `Shutdown` a dhùsgadh le `watch_shutdown_with` agus craoladh dùnaidh `hio::chan`; chan eil eadar-ama pollaidh aig `wait()`.
- Bidh an neach-cleachdaidh a’ cleachdadh `connect_tcp` (Happy Eyeballs v2) agus `connect_uds` gu coitcheann airson ceangal; tha `PgReplClient` a’ toirt seachad ceanglaichean lethbhreacaidh loidsgeach a-mach.

## Cleachdadh

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ath-aithris gach frèam phròtacail às deidh a’ phasgan tòiseachaidh.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ma chan eil iarrtas leughaidh ann, sgrìobh air ais sa bhad gus dàil ACK a sheachnadh.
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

Ann an àm-rithist ioma-chridheach, cleachd `#[hio::main(core_cnt = 2, mode = "each")]`; bidh gach cridhe a’ cur an aon loidsig cheangail an gnìomh gus àiteachdan ath-chleachdadh. Faic `examples/echo.rs` airson eisimpleir iomlan.

## Eadar-aghaidhean

### Èisteachd

- `Listener::bind_tcp`: ceangail TCP le `bind_reused`; faodaidh ioma chridhe an aon àiteachd a cheangal.
- `Listener::bind_uds`: ceangail socaidh raoin Unix; bheir `uds_path(port)` seachad an t-slighe àbhaisteach PostgreSQL.
- `Listener::accept`: gabh ri ceangal agus, nuair a dh’fheumar, crìochnaich co-chomhairleachadh `SSLRequest`/TLS; tilleadh `Incoming::Conn` no `Incoming::Cancel`.
- `Listener::serve`: làimhsich gach seisean gu dìreach; thèid seiseanan co-shìnte uile a chur gu `anydb_net::CoreServer` airson stiùireadh.
- `NetCfg`: rèitich sianal frèamach, TLS, `TlsMode`, ruathar cur-dheth, dàil-ùine tòiseachaidh agus `TCP_NODELAY` (fosgailte mar àbhaist); tha `tcp_defer_accept`, `keep_alive` agus `tcp_user_timeout` a’ co-fhreagairt ri `TCP_DEFER_ACCEPT`, `TCP_KEEP*` agus `TCP_USER_TIMEOUT` fa leth, agus tha iad dùinte mar àbhaist; nuair nach toir an t-siostam-taice taic don roghainn, cha sgrìobhar ach logaichean mion-sgrùdaidh gun a’ gabhal ri ceanglaichean a chur dheth; bheir `effective_tls_mode` seachad am poileasaidh a thèid a chur an gnìomh.
- Cha chuirear `SO_RCVBUF`/`SO_SNDBUF` air an eadar-aghaidh èisteachd; thèid bùfairan gabhail is cur seachad fhàgail don t-siostam-failichte airson an rèiteachadh gu fèin-obrachail.

### Seiseanan

- `Conn::read_startup`: leugh am pasgan tòiseachaidh.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: leughadh is sgrìobhadh frèamach seòrsichte.
- `PgStream::buffered_in`: an àireamh de bhaiten iarrtais a tha air an stòradh ach nach deach a chleachdadh.
- `PgStream::pending_out`: an àireamh de bhaiten freagairt a tha a’ feitheamh ri flush.
- `Conn::into_idle` / `Conn::from_idle`: tionndadh ceangal fhalamh agus ath-thòiseachadh; ma tha bùfairan leughaidh no sgrìobhaidh fhathast ann, tilleadh `Error::IdleWouldBlock` bho `PgStream::into_idle`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: teacsa-shoilleir, measgaichte agus TLS àbhaisteach; thèid `Require` a dhiùltadh airson tòiseachadh teacsa-shoilleir agus thèid `28000` a mhapadh.
- `TlsSource::pem` / `der`：tùs nan teisteanasan; a' gabhail faidhlichean PEM no DER a chriathrachadh aig ùine ruith.
- `TlsAcceptorSlot::new` / `with_pool`：a chruthachadh acceptor don niùclas seo, a' roinn puil bhuffair.
- `TlsAcceptorSlot::reload` / `install`：a leughadh a-rithist no a chur an àite nan teisteanasan.
- `TlsAcceptorSlot::arm_reload`：atharrachadh teth fèin-ghluaiseachd le SIGHUP.

### Cur às is stad

- `CancelReq`：POD fad-seasmhach, a' toirt pid, fad an fhùth is buffair fùth 256 byte; `new` a' dearbhadh 4 gu 256 byte, `secret_slice` a' ghabhail an t-siostam dligheach.
- `CancelHub::new`：a chruthachadh bogsa a-steach gun eagra airson gach niùclas.
- `CancelHub::pid_for` / `owner_of` / `route`：a sònrachadh, a lorg is a stiùradh `CancelReq` slàn a rèir pid; `route_u32` cothromach ri gairmean seann-làimh gun fhùth.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：clàraidh seisean air an niùclas seo is dearbhadh àm-seasmhach, chan eil ach 16 byte MAC anns an earrainn; `register_u32` cothromach ri gairmean a bha roimhe.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：a chruthachadh `CancelKey` gun staid a rèir `pid`, `conn_epoch` is brìgh an t-àithris; chan eil fùth ri shàbhaladh airson seiseanan fosgaidh.
- `is_ktls_close_notify`：a' aithneachadh `EIO` air crìoch recòrd kTLS.
- `serve_cancel`：a' gabhail iarrtas cur às air an niùclas far a bheil an t-seisean; chan eil `AbortToken` air a bhrùthadh nuair a dh'fhailligheas an dearbhadh.
- `Shutdown`：a dhèanamh sgrìobhadh de lathaig SIGINT/SIGTERM is gairm dùnaidh roinneil; `wait` a' feitheamh stèidhichte air eachdraidh, `trigger` a' brùthadh gu làimhe.

### Eileanta

- `connect_tcp`：Happy Eyeballs v2, ainm air a mheasgachadh stacan-dubailte an toiseach, an uair sin crith eileanta.
- `connect_uds`：dialadh bogsa-ionadaich.
- `dial`：taghadh aon-ghnàth a rèir `Endpoint`.
- `ReplCfg`, `PgReplClient`：a' tòiseachadh le `replication=database`, dearbhadh SCRAM-SHA-256, TLS staid-ùidh roghnach (gun chur fùth a-mach); `start_replication` a' cur `START_REPLICATION` agus a' gabhail gu `CopyBothResponse`, an uair sin a' cur is a' gabhail `XLogData`, `PrimaryKeepalive` is `StandbyStatusUpdate`; `stream_mut` airson gairmean dà-phrìomhaireachd eile a chleachdadh a' chanàil-fhrèam aon.

## Piongan dealbhaidh

Buffair leughaidh air a dhìolbh bho `BufPool`: a' chiad bhloc seasmhach 4 KiB; nuair a ruigeas frèam aon gu dà leughadh, thathar a' gabhail gu dìreach gun chòrr frèam-fhrèam. Frèam thar 64 KiB a' tarrnaich gu cumas a' phuil, a' tighinn air ais ri buffair stiallain, cumas air a dhùblachadh a rèir an t-meadhain, leughadh O(n) meadhanach; buffair thar 4 bloca leughaidh air a leigeil ma sgìoith nuair a tha i air a chleachdadh gu tur, buffair sgrìobhadh air a lughdachadh sa bhad às dèidh flush, chan eil ceangal fosgaidh a' gabhail buffair staid-ùidh.

Air an taobh sgrìobhaidh, thathar a' cruinneachadh frèam gu bhith nan grùpa. Nuair a tha an grùpa thar cumas a' chiad earrainn, thathar a' fosgladh earrainn eile, gun a bhith a' còdadh a' chiad earrainn slàn a-steach do bhuffair nas motha; flush a' toirt dha `hio_buf::IoPair` an dà earrainn gu aon `writev`, freagairt-pìoba air a mhòr-chuid a' gineadh aon ghearran siostam a-mhàin.

Cumadh TLS air a chumail le rustls le `Arc`, 's e a seo an crìoch roinneil aon sa chrate seo; às dèidh ceangal a stèidheachadh, chan eil ach `Rc<TlsAcceptor>` is `Rc<BufPool>` aig gach niùclas.

'S urrainn do iarrtas cur às tuiteam air niùclas sam bith; `CancelHub` a' taghadh bogsa a-steach a rèir pid a-mhàin, gun eagra a sionnachadh; air an niùclas targaid, thathar a' dearbhadh 16 byte MAC no fùth-riochdachadh le coimeas àm-seasmhach, chan eil an t-seisean air a nòtaigheadh a-rèir `AbortSource` an niùclais fhèin ach nuair a bheir e thairg.

Tha TLS dìreach a' cleachdadh `MSG_PEEK` gus aon byte a sgrùdadh a-mhàin, gun a bhith a' caitheamh còig fhaighinn; tha làimh-ghrèim, dearbhadh is frèam dà-phrìomhaireachd uile a' cleachdadh aon `PgStream` is puil bhuffair airson gach niùclas.

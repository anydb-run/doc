# anydb_pg_net

Sraith rochtana líonra anydb: déanann gach croí oibre hio éist

Rúnaimh aon-chroí atá bunaithe ar [hio](https://atomgit.com/net3/hio); ní roinnear staid sna cosáin the thar shnaithíní. Treoraítear an múchadh ag faire comharthaí agus ag craoladh múchta gan bhufar; níl polladh tráthúil ann.

## Gnéithe

- Úsáideann gach croí `bind_reused` chun éisteacht leis an seoladh TCP céanna; roinneann an chroíchlár naisc chuig scuaine gach croí; tacaíonn an t-aidhmh chéanna le socáidí áitiúla ar an bhfoirm `/tmp/.s.PGSQL.<port>` freisin.
- Glacann an pacéad tosaithe aon fho-iomráid de phríomhleagan 3; cuirtear fo-iomráidí níos airde ná 3.2 faoi choinne an fhreastalaí chun luí a dhéanamh agus seoltar `NegotiateProtocolVersion`; ní dhéanann an tsraith iompair diúltú roimh ré.
- Uasghraideann `SSLRequest` in-áit fhéin go [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); roinneann an nasc stóca bhufair `NetCore::shared_pool()` an chroí áitiúil.
- Nuair is é `0x16` an chéad bhait, déiltear leis mar TLS díreach (`sslnegotiation=direct`): déantar cúiteach ar dtús, fanann na bait sa scuaine glactha an chroíchláir, léann an tsraith TLS an ClientHello go díreach, gan gá le réamhrogh a chomhcheangal ná fanacht le `SSLRequest`.
- Nuair a chuirtear an gné `tls` de `hio` i bhfeidhm, úsáidtear kTLS: a luaithe a chríochnaítear an lámhchuing, aistrítear eochracha an trácht chuig an gcroíchlár agus niallaítear staid TLS an tíre-úsáideora; déantar `-EIO` (a thugann an taobh eile `close_notify`) a aithighíonn an croíchlár ag teorainneacha taifead a aonfhoirmiú mar EOF ghinéil.
- Tugann `NetCfg::tls_mode` `Disabled`, `Allow` agus `Require`: nuair nach bhfuil teastas cumraithe, ísleoidh `Allow` go `Disabled` agus is féidir tosú gan aon theastas; má chuirtear `Require` i bhfeidhm ar `StartupMessage` gan chriptiú, seolfar SQLSTATE `28000`.
- Malartaítear teastais TLS go teann ar aon chroí amháin trí `TlsAcceptorSlot`; spreagann SIGHUP athléamh an chomhaid, agus leanann lámhchuing atá ar siúl ag baint úsáide as an seanteastas.
- Ní aschuirtear bloc 4 KiB ón stóca bhufair le `PgStream` ach ag an gcéad léamh; ní dhéantar cóip ar fhreamhacha ghinearálta; nuair atá sé neamhghníomhach, ní choinnítear buafair glactha ná seolta; níl fanacht neamhghníomhaí ag cuimsiú `AsyncReadable::readable()` ach amháin, agus ní chuireann sáirmheán deiridh `io.read` atá ar siúl ar deireadh.
- Is féidir naisc ghlan agus naisc kTLS a thriomú go `IdleState` trí `into_idle` agus iad a pháirceáil in `hio::idle::IdleTcpSet`; athchloiseann `from_idle` léamh ina dhiaidh sin agus seolann sé `WouldBlock` nuair atá bait fós sa bhufar. Téann an chéad léamh gan chriptiú trí `recv_managed()`.
- Rialaíonn `CancelHub` `CancelReq` chuig an gcroí ina bhfuil an seisiún de réir `pid % core_cnt`; ní choinníonn `CancelRegistry` ach MAC eochrach 16 bhait, agus is féidir le `derive_cancel_secret` eochair a dhíorthú gan staid ó `pid`, glúin an naisc agus leagan an phrotacail.
- Cuirtear `Shutdown` ar an bhfeadhma ag `watch_shutdown_with` agus craoladh múchta `hio::chan`; ní shocraíonn `wait()` aon eatramh pollta.
- Nascann cliant `connect_tcp` (Happy Eyeballs v2) agus `connect_uds` go comhionann; tugann `PgReplClient` nasc aschuir do chóipeáil lógach.

## Úsáid

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Seaíonn gach frámh phrótacail tar éis an phacéid tosaithe.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Scríobh ar ais láithreach nuair nach bhfuil aon iarratas le léamh ann, chun ACK moillte a sheachaint.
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

Le haghaidh rúnaimh ilchroí, úsáid `#[hio::main(core_cnt = 2, mode = "each")]`; ní gá don gach croí ach an lógic nascachta chéanna a rith chun an seoladh a athúsáid. Féach ar `examples/echo.rs` le haghaidh sampla iomláin.

## Eangacht

### Éisteacht

- `Listener::bind_tcp`: nascann `bind_reused` le TCP; is féidir le croíonna il an seoladh céanna a nascadh.
- `Listener::bind_uds`: nascann le socáid réimse Unix; tugann `uds_path(port)` an t-úsáidebealach réamhshocraithe PostgreSQL.
- `Listener::accept`: glacann sé nasc agus críochnaíonn sé comhaontú `SSLRequest`/TLS de réir mar a bhíonn gá; seolann sé `Incoming::Conn` nó `Incoming::Cancel`.
- `Listener::serve`: déiltear le gach seisiún go hinlíne; cuirtear seisiúin chomh-threomhaireacha faoi scéidealú `anydb_net::CoreServer` go leanúnach.
- `NetCfg`: cumraíonn sé cainéil frámhe, TLS, `TlsMode`, rialtacht cealaithe, sáirmheán tosaithe agus `TCP_NODELAY` (ceadtaithe go réamhshocraithe); mapálann `tcp_defer_accept`, `keep_alive` agus `tcp_user_timeout` go `TCP_DEFER_ACCEPT`, `TCP_KEEP*` agus `TCP_USER_TIMEOUT` faoi seach, múchta go réamhshocraithe; nuair nach dtacaíonn an taobh thiar leis an rogha, déantar logáil mheasmharcach ach amháin gan an glacadh a thréigean; tugann `effective_tls_mode` an bheartas riaracháin i ndáiríre.
- Ní shocraíonn an t-éisteacht `SO_RCVBUF`/`SO_SNDBUF`; fágtar buafair glactha agus seolta faoi uathchoigeartú an chroíchláir.

### Seisiúin

- `Conn::read_startup`: léann sé an pacéad tosaithe.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: léamh agus scríobh frámhe arbh eangacht iad.
- `PgStream::buffered_in`: líon na mbait iarratais atá stóráilte sa bhufar ach nach bhfuil íoctha fós.
- `PgStream::pending_out`: líon na mbait freagartha atá ag fanacht le flush.
- `Conn::into_idle` / `Conn::from_idle`: triomú agus athbhuanú nasc neamhghníomhaí; seolann `PgStream::into_idle` `Error::IdleWouldBlock` nuair atá buafair glactha nó seolta fós ann.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: gan chriptiú, measctha agus TLS éigeantach; diúltaíonn `Require` do thosú gan chriptiú agus mapálann sé go `28000`.
- `TlsSource::pem` / `der`: foinse an teastas, ag tacar le comhad PEM nó DER a ghintear le linn feidhmithe.
- `TlsAcceptorSlot::new` / `with_pool`: glacadóir don chroí seo a bhunú, carnadh comhroinnte a úsáid.
- `TlsAcceptorSlot::reload` / `install`: an teastas a athléamh nó a chur in ionad.
- `TlsAcceptorSlot::arm_reload`: athrú te teirmeach uathoibríoch le SIGHUP.

### Cealú agus Múchadh

- POD de fhad seasta, lena mbaineann pid, fad an eochair agus carnadh eochair 256 bhait; déanann `new` fíorú ar 4 go 256 bhait, agus tógann `secret_slice` an réamhréiteach bailí.
- `CancelHub::new`: inbhosca gan ghlas a bhunú do gach croí.
- `CancelHub::pid_for` / `owner_of` / `route`: `CancelReq` iomlán a shannadh, a shuíomh agus a rútaíocht de réir pid; tá `route_u32` comhoiriúnach leis na glaoiteoireachtaí seanbhunaithe gan eochair.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: clárú seisiúin don chroí seo agus fíorú fadtéarmach; ní choinnítear ach MAC 16 bhait in ionad; tá `register_u32` comhoiriúnach leis na glaoiteoireachtaí seanbhunaithe.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: `CancelKey` a dhíorthú gan staid de réir `pid`, `conn_epoch` agus leagan an phrotacail; ní gá eochair a shábháil do sheisiúin neamhghníomhacha.
- `is_ktls_close_notify`: `EIO` ag teorainn taifead kTLS a aithint.
- `serve_cancel`: iarratais chealaithe a phróiseáil ar an gcroí ina bhfuil an seisean; ní spreagtar `AbortToken` i gcás theip ar fhíorú.
- Gléasáin chomhroinnte SIGINT/SIGTERM agus craoladh múchaidh a dhúblú; fanann `wait` go heachtraíoch, agus spreagtar `trigger` go láimh.

### Cliant

- `connect_tcp`: Happy Eyeballs v2; déantar ainm a réiteach ar dtús le dáileog dhúbailte agus ansin iad a rású go malartach.
- `connect_uds`: glaochán socráite áitiúil.
- Rogha aonfhoirmeach de réir `Endpoint`.
- Tosaítear le `replication=database` agus fíorú SCRAM-SHA-256; is féidir TLS ar leibhéal an úsáideora a roghnú (gan baint eochair a chur i bhfeidhm); seolann `start_replication` `START_REPLICATION` agus ídíonn sé go `CopyBothResponse`, agus ansin seolann agus ídíonn sé `XLogData`, `PrimaryKeepalive` agus `StandbyStatusUpdate`; úsáideann `stream_mut` an fhráma céanna do chomhmandanna cóipeála eile.

## Príomhphointí Dearaidh

Fhástar carnadh léitheoireachta ó `BufPool`: is 4 KiB an chéad bhloc seasta; má thagann fráma isteach i gceann nó dhá léamh, fástar é go díreach gan chóipeáil fráma ar phíosa. Má sháraíonn fráma uasteorainn 64 KiB an charnaigh, filítear ar charnadh an staca; déantar an toilleadh a dhúbailt de réir an mhéid reatha, agus bíonn an léamh O(n) le haghaidh caiteachais; tar éis carnadh a ídíodh go hiomlán, scaoiltear carnadh a bhfuil níos mó ná 4 bhloc léitheoireachta ann; aisíoctar carnadh scríbhneoireachta láithreach tar éis flush, agus ní ghlacann naisc neamhghníomhacha carnadh ar leibhéal an úsáideora.

Comhthiomsaítear scríbhneoireacht i mbaisc de réir fráma. Má sháraíonn an bhaisc toilleadh an chéad phíosa, osclaítear píosa dara; ní chóipeáiltear an chéad píosa ar fad isteach i gcarnadh níos mó a thuilleadh; le flush, tugann `hio_buf::IoPair` an dá phíosa do `writev` amháin, agus de ghnáth ní chruthaíonn freagairt phíblíne ach glao córais amháin.

Koinníonn rustls socrú TLS mar `Arc`; seo an t-aon teorainn chomhroinnte sa chrate seo; tar éis an nasc a bhunú, ní choinníonn gach croí ach `Rc<TlsAcceptor>` agus `Rc<BufPool>`.

Féadfaidh iarratais chealaithe teacht ar aon chroí; roghnaíonn `CancelHub` an t-inbhosca de réir pid amháin, gan glas a thabhairt isteach; déanann an croí spriocdhírithe MAC 16 bhait nó eochair dhíorthaithe a fhíorú le comparáid fadtéarmach, agus ní chuireann `AbortSource` an chroí féin an seisean ar an eolas ach tar éis dóibh an fíorú a dhéanamh.

Úsáideann TLS díreach `MSG_PEEK` chun bait amháin a fhiosrú gan eagrán fála a ídí; roinntear an lámhach, an fíorú agus frámaí cóipeála ar fad an `PgStream` céanna agus an carnadh de réir chroí.

# anydb_pg_net

Safu ya ufikiaji wa mtandao ya anydb: kila kiini cha kazi cha hio hutazama kiotomatiki soketi za TCP na za kikoa cha Unix, kikamilisha mazungumzo ya kuanzisha PostgreSQL na kuendeleza TLS, na kutoa mtiririko wa fremu unaoweza kutumiwa tena, urekebishaji wa kufuta maombi kati ya viini, pamoja na uwezo wa kuzima kwa utulivu.

Mfumo wa uendeshaji wa kiini kimoja unaotegemea [hio](https://atomgit.com/net3/hio); njia za mchakato hazigawani hali yoyote kati ya nyenzo. Kuzimwa hunusurwa na kutazama ishara pamoja na tangazo la kufungwa kwa kumbukumbu tupu—hakuna uchunguzi wa mara kwa mara unahitajika.

## Sifa

- Kila kiini hutazama anwani ileile ya TCP kwa kutumia `bind_reused`; mfumo wa ndani hugawanya muunganisho kwenye folio za kila kiini. Kiolesura kilekile pia hiiunga soketi za ndani kama `/tmp/.s.PGSQL.<port>`.
- Pakiti ya kuanzisha hukubali toleo lolote la chini la toleo kuu la 3; toleo la chini linalozidi 3.2 hupitishwa kwa seva kushughulikia kurudi nyuma, ambapo seva itatumia `NegotiateProtocolVersion`. Safu ya usafirishaji haikata kabisa mapema.
- `SSLRequest` huendelezwa mahali pake kuwa [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); muunganisho hugawiana hifadhi ya kumbukumbu ya `NetCore::shared_pool()` ya kila kiini.
- Ikiwa baiti ya kwanza ni `0x16`, basi ni TLS ya moja kwa moja (`sslnegotiation=direct`): kwanza hupiga kisha (peek), hivyo baiti hizo hubaki kwenye folio ya upokeaji ya mfumo wa ndani; safu ya TLS husoma ClientHello moja kwa moja bila kuunganisha kiambishi wala kusubiri `SSLRequest`.
- Baada ya kufungua kipengele cha `tls` cha `hio`, mtiririko hutumia kTLS: baada ya mkutano kukamilika, ufunguo wa mtiririko hupewa mfumo wa ndani na hali ya TLS ya hali ya mtumiaji hufutwa; `-EIO` inayoripotiwa na mfumo wa ndani kwenye mipaka ya rekodi (`close_notify` ya upande wa pili) huwekwa katika kiwango kimoja kuwa EOF safi.
- `NetCfg::tls_mode` hutoa `Disabled`, `Allow` na `Require`: ikiwa cheti hakiko, `Allow` hushuka kuwa `Disabled`, hivyo kuiwezesha kuanzisha bila cheti; kwa `StartupMessage` ya maandishi ya kawaida, `Require` hurejesha SQLSTATE `28000`.
- Hati za TLS hubadilishwa moja kwa moja kulingana na kiini kupitia `TlsAcceptorSlot`; SIGHUP haisukuma kusoma faili upya, huku mikutano inayoendelea ikibadhi kuendelea kutumia hati za zamani.
- `PgStream` hokopa sehemu ya 4 KiB kutoka kwenye hifadhi ya kumbukumbu wakati wa usomaji wa kwanza tu; fremu za kawaida hazikopiwi. Wakati wa utulivu, haishikii kumbukumbu yoyote ya kusoma au kuandika; kusubiri kwa utulivu kunazunguka tu `AsyncReadable::readable()`, na muda wa kusubiri haukata `io.read` inayoendelea.
- Muunganisho wa maandishi ya kawaida na wa kTLS wote wanaweza kuhamishwa kuwa `IdleState` kwa `into_idle` na kuelekezwa kwenye `hio::idle::IdleTcpSet`; `from_idle` hurejesha usomaji unaofuata na kurudisha `WouldBlock` ikiwa bado kuna baiti kwenye kumbukumbu. Usomaji wa kwanza wa maandishi ya kawaida hupitia `recv_managed()`.
- `CancelHub` hupeleka `CancelReq` kwenye kiini cha kikao kwa kutumia `pid % core_cnt`; `CancelRegistry` huhifadhi tu MAC ya baiti 16 yenye ufunguo, huku `derive_cancel_secret` ikitengeneza ufunguo bila kuhifadhi hali kutoka `pid`, idadi ya mara ya muunganisho na toleo la itifaki.
- `Shutdown` huanzishwa na `watch_shutdown_with` pamoja na tangazo la kufungua la `hio::chan`; `wait()` haatumii vipindi vya uchunguzi.
- Kwa wateja, mantiki ya kuunganisha ya `connect_tcp` (Happy Eyeballs v2) na `connect_uds` imeunganishwa; `PgReplClient` hutoa muunganisho wa nakala ya kutoka.

## Matumizi

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Inarudia fremu kila ya itifaki baada ya pakiti ya kuanzisha.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ikiwa hakuna data ya kusomwa, rejesha mara moja ili kuepuka uthibitishaji uliochelewa.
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

Kwa mfumo wa uendeshaji wenye viini vingi, tumia `#[hio::main(core_cnt = 2, mode = "each")]`; kila kiini hutekeleza mantiki ileile ya kuunganisha ili kushiriki anwani. Kwa mfano kamili, tazama `examples/echo.rs`.

## API

### Kusikiliza

- `Listener::bind_tcp`: huunganisha TCP kwa kutumia `bind_reused`; viini vingi vinaweza kuunganishwa kwenye anwani ileile.
- `Listener::bind_uds`: huunganisha soketi ya kikoa cha Unix; `uds_path(port)` huzalisha njia ya kawaida ya PostgreSQL.
- `Listener::accept`: hukubali muunganisho na kukamilisha mazungumzo ya `SSLRequest`/TLS kama inavyohitajika, kisha hurudisha `Incoming::Conn` au `Incoming::Cancel`.
- `Listener::serve`: hushughulikia vikao kando ya mpangilio; vikao vinavyoendelea kwa pamoja hughairiwa kwenye `anydb_net::CoreServer`.
- `NetCfg`: huweka mipangilio ya njia ya fremu, TLS, `TlsMode`, urekebishaji wa kufuta maombi, muda wa kusubiri kuanzisha na `TCP_NODELAY` (imefunguliwa kiotomatiki); `tcp_defer_accept`, `keep_alive` na `tcp_user_timeout` zinalingana na `TCP_DEFER_ACCEPT`, `TCP_KEEP*` na `TCP_USER_TIMEOUT`, na zote zimezimwa kiotomatiki—ikiwa mfumo wa nyuma haungiwezi chaguo fulani, ni kumbukumbu ya uchunguzi tu huandikwa bila kukata ukaribuji wa muunganisho; `effective_tls_mode` hurejesha sera inayotumika kwa hakika.
- Kiolesura hakiiweki `SO_RCVBUF`/`SO_SNDBUF`; kumbukumbu za kupokea na kutuma huziwekwa kiotomatiki na mfumo wa ndani.

### Mikutano

- `Conn::read_startup`: husoma pakiti ya kuanzisha.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ya fremu zenye aina.
- `PgStream::buffered_in`: idadi ya baiti za maombi zilizohifadhiwa lakini bado hazijashughulikiwa.
- `PgStream::pending_out`: idadi ya baiti za majibu zinazosubiri kutolewa.
- `Conn::into_idle` / `Conn::from_idle`: huchota na kurejesha hali ya muunganisho uliofutwa; ikiwa bado kuna data iliyobaki kwenye kumbukumbu za kutuma au kupokea, `PgStream::into_idle` hurejesha `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: maandishi ya kawaida, mseto na TLS iliyolazimishwa; `Require` hukataa kuanzisha kwa maandishi ya kawaida na huyafafanua kuwa `28000`.
- `TlsSource::pem` / `der`: chanzo cha cheti, kikiunga na faili za PEM au DER zilizotengenezwa wakati wa utelezi.
- `TlsAcceptorSlot::new` / `with_pool`：Kuanzisha mpokeaji wa TLS kwa kiini hiki, kikiwa na hifadhi ya vibao ya pamoja.
- `TlsAcceptorSlot::reload` / `install`：Kupakia upya au kubadilisha cheti.
- `TlsAcceptorSlot::arm_reload`：Kubadilisha cheti moja kwa moja wakati SIGHUP inapopokelewa.

### Kughairi na kufunga

- `CancelReq`：POD yenye ukubwa thabiti, ikiwa na pid, urefu wa ufichu na hifadhi ya ufichu ya baiti 256；`new` inathibitisha baiti 4 hadi 256, na `secret_slice` inarudisha kiitikio halali.
- `CancelHub::new`：Kuanzisha sanduku la kupokea bila kufulu kwa kila kiini.
- `CancelHub::pid_for` / `owner_of` / `route`：Kugawanya, kutambua na kuelekeza `CancelReq` kamili kwa mujibu wa pid；`route_u32` inawiana na miito ya zamani isiyo na ufichu.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Kusajili mkao kwenye kiini hiki kwa kutumia ukaguzi wa muda thabiti；kila kilele huhifadhi MAC ya baiti 16 pekee；`register_u32` inawiana na miito ya zamani.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Kutengeneza `CancelKey` bila hali kutoka `pid`, `conn_epoch` na toleo la itifaki；mikao isiyo na shughuli haihitaji kuhifadhi ufichu.
- `is_ktls_close_notify`：Kutambua `EIO` kwenye mipaka ya rekodi za kTLS.
- `serve_cancel`：Kushughulikia ombi la kughairi kwenye kiini ambako mkao uko；ukaguzi usiofanikiwa haizindui `AbortToken`.
- `Shutdown`：Kunakili kiwambo cha pamoja cha SIGINT/SIGTERM na utoaji wa taarifa za kufunga；`wait` huzuia kwa njia inayoendeshwa na matukio, huku `trigger` ikizindua kwa mkono.

### Mteja

- `connect_tcp`：Happy Eyeballs v2, huanza kwa kutatua jina la host ili kuunga mkono mifumo miwili ya anwani, kisha huweka miunganisho kwa mpangilio wa kubadilishana.
- `connect_uds`：Kuunganisha soketi ya ndani.
- `dial`：Kuchagua kwa usawa kulingana na `Endpoint`.
- `ReplCfg`、`PgReplClient`：Kuanza kwa `replication=database`, kutumia uthibitishaji wa SCRAM-SHA-256, na TLS ya nafasi ya mtumiaji iwapo itachaguliwa (bila uchimbaji wa ufichu)；`start_replication` hutuma `START_REPLICATION` na kuitumia hadi `CopyBothResponse`, kisha hubadilishana `XLogData`, `PrimaryKeepalive` na `StandbyStatusUpdate`；`stream_mut` huruhusu amri nyingine za uakifu kutumia tena njia hiyo hiyo ya fremu.

## Ubunifu bora

Vibao vya kusoma vinanukiwa kutoka `BufPool`：kifundo cha kwanza huwa na ukubwa thabiti wa 4 KiB；ikiwa fremu inafika ndani ya usomaji mmoja au mawili, hupewa moja kwa moja bila kunakiliwa fremu kwa fremu. Fremu zinazozidi kikomo cha hifadhi ya 64 KiB hutumia hifadhi ya heap, ambayo huongezeka kwa mara mbili kulingana na ukubwa wa sasa；gharama ya wastani wa usomaji ni O(n)；baada ya kutumiwa kikamilifu, vibao vinavyozidi vipande vinne vya usomaji huvunjwa. Vibao vya kuandika hurudishwa mara tu baada ya kusasishwa, na miunganisho isiyo na shughuli haidumishi vibao vyovyote vya nafasi ya mtumiaji.

Uandikaji hufanywa kwa vikundi kwa kila fremu. Kikundi kinapozidi uwezo wa sehemu ya kwanza, sehemu ya pili hufunguliwa badala ya kunakili sehemu yote ya kwanza kwenye hifadhi kubwa zaidi；`hio_buf::IoPair` hupeleka sehemu zote mbili kwa `writev` moja wakati wa kusasisha, hivyo majibu yaliyopangwa kwa mfululizo kwa kawaida huhitaji miamala moja tu ya mfumo.

Mpangilio wa TLS huhifadhiwa na rustls kwa kutumia `Arc`—hii ndiyo mpaka pekee wa kushiriki katika crate hii；baada ya muunganisho kuundwa, kila kiini huhifadhi tu `Rc<TlsAcceptor>` na `Rc<BufPool>`.

Maombi ya kughairi yanaweza kufika kwenye kiini chochote；`CancelHub` huchagua sanduku la kupokea kwa kutumia pid pekee bila kuanzisha kufulu yoyote. Kiini lengwa huthibitisha MAC ya baiti 16 au ufichu uliotengenezwa kwa ulinganishaji wa muda thabiti, na hutumia `AbortSource` ya kiini hicho kumjulisha mkao tu baada ya uthibitishaji kufanikiwa.

TLS ya moja kwa moja hutumia `MSG_PEEK` kuchungulia baiti moja bila kutumia safu ya kupokea；mikutano, uthibitishaji na fremu za uakifu zote hutumia tena `PgStream` hiyo hiyo pamoja na hifadhi ya vibao ya kila kiini.

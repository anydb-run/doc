# anydb_pg_net

Safu ya ufikiaji wa mtandao wa anydb: kila kiini cha kazi cha hio hakisikiliza kwenye TCP na soketi za kikoa cha Unix kwa kujitegemea, hufuata mazungumzo ya uzinduzi wa PostgreSQL na upandishaji wa TLS, na huwasafishia mtiririko wa vipande unaoweza kutumika tena, uwekezaji wa kufuta maombi kati ya viini na kuzimwa kwa utulivu.

Chuo cha kiini kimoja kilichotegemea [hio](https://atomgit.com/net3/hio), njia za kasi hazigawani hali kati ya nyuzi. Kuzimwa huendeshwa na usikilizaji wa ishara pamoja na matangazo ya kufunga bila kodi ya kati, bila kupiga mara kwa mara kwa muda uliopangwa.

## Sifa

- Kila kiini hutumia `bind_reused` kuisikiliza anwani ileile ya TCP, na kerneli hugawanya muunganisho kwenye folio za kila kiini; kiolesura hicho hicho pia hiiunga soketi za ndani za umbo la `/tmp/.s.PGSQL.<port>`.
- Pakiti ya uzinduzi hukubali toleo lolote la chini la toleo kuu la 3; toleo la chini zaidi ya 3.2 huachwa kwa seva kurejesha na kutuma `NegotiateProtocolVersion`, huku safu ya usafirishaji isikata mapema.
- `SSLRequest` huboreshwa mahali pake kuwa [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), na muunganisho hugawana hifadhi ya kodi ya `NetCore::shared_pool()` ya kiini hicho.
- Ikiwa baiti ya kwanza ni `0x16`, hushughulikiwa kama TLS ya moja kwa moja (`sslnegotiation=direct`): kwanza hupeekiwa, baiti zikibaki kwenye folio ya kupokea ya kerneli, kisha tabaka la TLS haisoma moja kwa moja ClientHello bila kuunganisha kiambishi wala kusubiri `SSLRequest`.
- Baada ya kuwezesha kipengele cha `tls` cha `hio`, hufuata kTLS: mara tu mkataba unapokamilika, ufunguo wa mkondo huhamishiwa kwenye kerneli na hali ya TLS ya hali ya mtumiaji hufutwa; `-EIO` inayoripotiwa na kerneli kwenye mipaka ya rekodi (`close_notify` ya upande wa pili) huwekwa sawa na EOF ya kawaida.
- `NetCfg::tls_mode` hutoa `Disabled`, `Allow` na `Require`: ikiwa cheti haziko, `Allow` hurejea kuwa `Disabled` na inaweza kuanzishwa bila cheti; `Require` hurejesha SQLSTATE `28000` kwa `StartupMessage` ya maandishi ya kawaida.
- Cheti cha TLS hubadilishwa kwa joto kwenye kiini kimoja kupitia `TlsAcceptorSlot`; SIGHUP huzindua kusoma upya faili, huku mkataba unaofanyika akikuuza cheti ya zamani.
- `PgStream` hukodisha bloku ya 4 KiB kutoka kwenye hifadhi ya kodi mara tu inaposoma kwa mara ya kwanza; vipande vya kawaida havikopi. Wakati wa utulivu, haidhinishi kodi za kusoma au kuandika, na usubirishaji wa utulivu huhusisha tu `AsyncReadable::readable()`; muda unapopita, haifuti `io.read` inayoendelea.
- Muunganisho wa maandishi ya kawaida na kTLS unaweza kuondolewa majimaji kuwa `IdleState` kwa `into_idle`, kisha kupakiwa kwenye `hio::idle::IdleTcpSet`; `from_idle` hurejesha usomaji unaofuata, na ikiwa bado kuna baiti kwenye kodi, hurejesha `WouldBlock`. Usomaji wa kwanza wa maandishi ya kawaida hutumia `recv_managed()`.
- `CancelHub` huainisha `CancelReq` kwenye kiini ambako mkao uko kwa kutumia `pid % core_cnt`; `CancelRegistry` huhifadhi tu MAC yenye ufunguo ya baiti 16, na `derive_cancel_secret` inaweza kutoa ufunguo bila hali kwa kutumia `pid`, kizazi cha muunganisho na toleo la protokoli.
- `Shutdown` huzinduliwa na `watch_shutdown_with` pamoja na matangazo ya kufunga ya `hio::chan`; `wait()` haina muda wa kupiga mara kwa mara.
- Wateja hutumia kwa pamoja `connect_tcp` (Happy Eyeballs v2) na `connect_uds` kufungua muunganisho; `PgReplClient` hutoa muunganisho wa nakala ya manufaa wa kutoka.

## Matumizi

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Kurejesha kila fremu ya protokoli baada ya pakiti ya uzinduzi.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ikiwa hakuna ombi la kusoma, jibu mara moja ili kuepuka kuchelewesha ACK.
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

Katika utendaji wa viini vingi, tumia `#[hio::main(core_cnt = 2, mode = "each")]`; kila kiini kinaweza kutekeleza sehemu ileile ya mantiki ya uunganishaji na kugawia anwani. Kwa mfano kamili, tazama `examples/echo.rs`.

## Kiolesura

### Kusikiliza

- `Listener::bind_tcp`: huunganisha TCP kwa `bind_reused`, na viini vingi vinaweza kuunganisha anwani ileile.
- `Listener::bind_uds`: huunganisha soketi ya kikoa cha Unix; `uds_path(port)` hutoa njia ya kawaida ya PostgreSQL.
- `Listener::accept`: hukubali muunganisho na kukamilisha mazungumzo ya `SSLRequest`/TLS kadiri inavyohitajika, kisha hurejesha `Incoming::Conn` au `Incoming::Cancel`.
- `Listener::serve`: hushughulikia kila mkao moja kwa moja; mikao inayoendelea hupewa kwa pamoja kwa `anydb_net::CoreServer` kuipanga.
- `NetCfg`: hupanga njia za fremu, TLS, `TlsMode`, uwekezaji wa kufuta maombi, muda wa subira wa uzinduzi na `TCP_NODELAY` (imeandaliwa kwa chaguo-msingi); `tcp_defer_accept`, `keep_alive` na `tcp_user_timeout` huendeshana na `TCP_DEFER_ACCEPT`, `TCP_KEEP*` na `TCP_USER_TIMEOUT` mtawalia, zikiwa zimezimwa kwa chaguo-msingi; ikiwa upande wa nyuma haungiwezi chaguo hilo, huandikwa tu taarifa ya uchunguzi bila kukata upokeaji; `effective_tls_mode` hutoa sera inayotekelezwa kwa kweli.
- Kusikiliza hakuweki `SO_RCVBUF`/`SO_SNDBUF`, bali huiacha kodi za kupokea na kutuma ziendeshwe na urekebishaji wa kiotomatiki wa kerneli.

### Mikao

- `Conn::read_startup`: husoma pakiti ya uzinduzi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: husoma na kuandika vipande vyenye aina maalumu.
- `PgStream::buffered_in`: idadi ya baiti za maombi zilizohifadhiwa lakini bado hazijatumiwa.
- `PgStream::pending_out`: idadi ya baiti za majibu zinazosubiri kuflush.
- `Conn::into_idle` / `Conn::from_idle`: kuondolea muunganisho uliotulia majimaji na kuurejesha; `PgStream::into_idle` hurejesha `Error::IdleWouldBlock` ikiwa bado kuna kodi za kupokea au kutuma.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: maandishi ya kawaida, mseto na TLS iliyolazimishwa; `Require` hukata uzinduzi wa maandishi ya kawaida na huingiza `28000`.
- `TlsSource::pem` / `der`：Chanzo cha cheti, kinachoendelea faili za PEM au DER zinazozalishwa wakati wa uendeshaji.
- `TlsAcceptorSlot::new` / `with_pool`：Kuanzisha akseptari ya kiini hiki, huku ikishiriki hifadhi ya pamoja.
- `TlsAcceptorSlot::reload` / `install`：Kusoma upya au kubadilisha cheti.
- `TlsAcceptorSlot::arm_reload`：Kubadilisha cheti kiotomatiki kwa SIGHUP.

### Kughairi na kuzima

- `CancelReq`：POD yenye urefu thabiti, inayobeba pid, urefu wa ufichu na hifadhi ya ufichu ya baiti 256; `new` inathibitisha urefu kati ya baiti 4 na 256, huku `secret_slice` ikichukua kiitikio halali.
- `CancelHub::new`：Kuanzisha sanduku la ujumbe lisilo na kufulu kwa kila kiini.
- `CancelHub::pid_for` / `owner_of` / `route`：Kugawanya, kutambua na kueneza `CancelReq` kamili kwa mujibu wa pid; `route_u32` inawiana na miito ya zamani isiyo na ufichu.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Kusajili mkao wa kiini hiki na kuthibitisha kwa muda thabiti; kila kilele huhifadhi tu MAC ya baiti 16; `register_u32` inawiana na miito ya zamani.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Kutengeneza `CancelKey` isiyo na hali kwa kutumia `pid`, `conn_epoch` na toleo la itifaki; mikao isiyo na shughuli haihitaji kuhifadhi ufichu.
- `is_ktls_close_notify`：Kutambua `EIO` inayowakilisha mpaka wa rekodi ya kTLS.
- `serve_cancel`：Kuchakata maombi ya kughairi kwenye kiini ambako mkao uko; kushindwa kwa uthibitisho hakutasababisha `AbortToken`.
- `Shutdown`：Kukariri kiwambo cha pamoja cha SIGINT/SIGTERM na matangazo ya kufunga; `wait` inasubiri kwa mfumo unaosukumiwa na matukio, huku `trigger` ikivikamilisha kwa mkono.

### Wateja

- `connect_tcp`：Happy Eyeballs v2, ambapo majina huchanganuliwa kwanza kwa itifaki zote mbili kisha mashindano yanafanywa kwa mbadala.
- `connect_uds`：Kufungua soketi ya ndani.
- `dial`：Kuchagua kwa njia ya pamoja kwa mujibu wa `Endpoint`.
- `ReplCfg`、`PgReplClient`：Kuanzisha kwa `replication=database` na kuthibitisha kwa SCRAM-SHA-256; TLS ya hali ya mtumiaji inayoweza kuchaguliwa (bila kuwezesha ukusanyaji wa ufichu). `start_replication` hutuma `START_REPLICATION` na kufyonza hadi `CopyBothResponse`, kisha kutuma na kupokea `XLogData`, `PrimaryKeepalive` na `StandbyStatusUpdate`; `stream_mut` huiruhusu amri nyingine za uakifu kushiriki njia hiyo hiyo ya fremu.

## Mambo makuu ya usanifu

Hifadhi ya kusoma inakodiwa kutoka `BufPool`: sehemu ya kwanza ni 4 KiB thabiti; ikiwa fremu inafika ndani ya usomaji mmoja au mawili, inakodiwa moja kwa moja bila kunakili fremu moja baada ya nyingine. Fremu zinazozidi kikomo cha hifadhi cha 64 KiB hutarudishwa kwenye hifadhi ya heap, ambako uwezo hupanuliwa mara mbili kulingana na ukubwa wa sasa, na usomaji hupata O(n) iliyogawanywa; baada ya hifadhi kutumiwa kikamilifu, zile zilizozidi vibao viwili vya usomaji hurejeshwa, huku hifadhi ya kuandika ikirudishwa mara moja baada ya flush; mikao isiyo na shughuli haichukui hifadhi ya hali ya mtumiaji.

Upande wa kuandika unakusanya data kwa makundi kulingana na fremu. Ikiwa kundi linazidi uwezo wa sehemu ya kwanza, sehemu ya pili huanzishwa bila kunakili sehemu yote ya kwanza ndani ya hifadhi kubwa zaidi; flush hutumia `hio_buf::IoPair` kupeleka sehemu hizo mbili kwa `writev` moja, na kwa kawaida majibu ya pipeline huzalisha wito mmoja tu wa mfumo.

Mipangilio ya TLS huhifadhiwa na rustls kwa kutumia `Arc`, ambao ndio mpaka pekee wa kushiriki katika crate hii; baada ya muunganisho kuanzishwa, kila kiini huhifadhi tu `Rc<TlsAcceptor>` na `Rc<BufPool>`.

Maombi ya kughairi yanaweza kufika kwenye kiini chochote; `CancelHub` huchagua sanduku la ujumbe kwa pid pekee bila kuanzisha kufulu; kiini lengwa huthibitisha kwa kulinganisha kwa muda thabiti MAC ya baiti 16 au ufichu uliotengenezwa, na baada ya kupita tu ndipo `AbortSource` ya kiini hicho hujulisha mkao.

TLS ya moja kwa moja hutumia `MSG_PEEK` kuchunguza baiti moja pekee bila kutumia safu ya upokeaji; mikutano, uthibitishaji na fremu za uakifu zote hutumia `PgStream` hiyo hiyo pamoja na hifadhi za kila kiini.

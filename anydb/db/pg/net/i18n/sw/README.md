# anydb_pg_net

Tabaka ya ufikiaji wa mtandao wa anydb: kila kiini cha mfanyakazi wa hio hakisikiliza kwenye soketi za TCP na za kikoa cha Unix kwa kujitegemea, hukamilisha mazungumzo ya kuanzisha PostgreSQL na uboreshaji wa TLS, na hutoa mitiririko yenye fremu inayoweza kutumiwa tena, urejeshaji wa kufuta maombi kati ya viini, na kuzimwa kwa utulivu.

Mfumo wa uendeshaji wa kiini kimoja unaotegemea [hio](https://atomgit.com/net3/hio); njia za mchakato mwingi hazigawiani hali kati ya nyuzi. Kuzimwa kunasukumwa na ufuatiliaji wa ishara na utoaji wa taarifa ya kufunga bila kiolezo—hakuna upimaji wa mara kwa mara.

## Sifa

- Kila kiini hakisikiliza kwenye anwani ileile ya TCP kupitia `bind_reused`; kerneli hugawanya muunganisho kwenye orodha za kila kiini. Kiolesura hicho pia hiiunga mkono soketi za ndani za aina ya `/tmp/.s.PGSQL.<port>`.
- Utumishi wa kuanzisha hukubali toleo lolote la kidogo la toleo kuu la 3; matoleo madogo zaidi ya 3.2 huhamishwa kwa seva ili ifanye kurejea nyuma, ambayo hutuma `NegotiateProtocolVersion`. Tabaka la usafirishaji halikataa mapema.
- `SSLRequest` huboreshwa mahali pake hadi [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); muunganisho hugawana hazina ya kiolezo ya `NetCore::shared_pool()` ya kila kiini.
- Bayti ya kwanza ikiwa `0x16`, TLS ya moja kwa moja (`sslnegotiation=direct`) huwa ikiendeshwa: tumia kupanga kwanza ili bayti zibaki kwenye orodha ya upokeaji ya kerneli; tabaka la TLS husoma ClientHello moja kwa moja bila kuunganisha viambishi wala kusubiri `SSLRequest`.
- Ukipakia kipengele cha `tls` cha `hio`, mawasiliano hupitia kTLS: mkono ukikamilika, ufunguo wa mawasiliano huhamishwa kwa kerneli na hali ya TLS ya upande wa mtumiaji hufutwa; `-EIO` inayoripotiwa na kerneli kwenye mipaka ya rekodi (mkama `close_notify`) huwekwa katika hali ya kawaida ya EOF.
- `NetCfg::tls_mode` hutoa `Disabled`, `Allow`, na `Require`: pale hakuna cheti kilichopangwa, `Allow` hushuka hadi `Disabled`, hivyo kuruhusu kuanzisha bila cheti; `Require` hurudisha SQLSTATE `28000` kwa `StartupMessage` ya maandishi ya kawaida.
- Cheti za TLS hubadilishwa haraka kwa kila kiini kupitia `TlsAcceptorSlot`; SIGHUP haisukuma kusoma upya faili huku mikono inayoendelea ikidaiendelea kutumia cheti cha zamani.
- `PgStream` hokopa bloku ya 4 KiB kutoka kwenye hazina ya kiolezo tu wakati wa usomaji wa kwanza; fremu za kawaida hazinakopishwi. Hakuna kiolezo cha kusoma au kuandika kinachohifadhiwa wakati wa utulivu; kusubiri kwa utulivu hukuzunguka tu `AsyncReadable::readable()`, na muda wa kusubiri haufuti `io.read` inayoendelea.
- Muunganisho wa maandishi ya kawaida na kTLS wote wanaweza kuondolewa hadi `IdleState` kupitia `into_idle` na kuhifadhiwa katika `hio::idle::IdleTcpSet`; `from_idle` huanzisha upya usomaji unaofuata na kurudisha `WouldBlock` pale bayti zilizohifadhiwa bado zipo. Usomaji wa kwanza wa maandishi ya kawaida hupitia `recv_managed()`.
- `CancelHub` inaelekeza `CancelReq` kwenye kiini cha kikao kupitia `pid % core_cnt`; `CancelRegistry` huhifadhi tu MAC yenye ufunguo ya baiti 16, na `derive_cancel_secret` hutengeneza ufunguo bila kuhifadhi hali kutoka `pid`, uzalishaji wa muunganisho, na toleo la itifaki.
- `Shutdown` inazinduliwa na `watch_shutdown_with` pamoja na matangazo ya kufungwa ya `hio::chan`; `wait()` hautumii kipindi chochote cha kupima.
- Mteja huunganisha uwekaji wa `connect_tcp` (Happy Eyeballs v2) na `connect_uds`; `PgReplClient` hutoa miunganisho ya uendeshaji wa kimantiki ya kutoka.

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
    // Huandika mara moja wakati hakuna usomaji unaosubiri, hivyo kuepuka ACK iliyookolewa.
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

Kwa mazingira ya utekelezaji yenye viini vingi, tumia `#[hio::main(core_cnt = 2, mode = "each")]`; kila kiini hutekeleza mantiki ileile ya kuunganisha ili kushiriki anwani hiyo. Angalia `examples/echo.rs` kwa mfano kamili.

## API

### Kusikiliza

- `Listener::bind_tcp`: huunganisha TCP kupitia `bind_reused`; viini vingi vinaweza kuunganisha anwani ileile.
- `Listener::bind_uds`: huunganisha soketi ya kikoa cha Unix; `uds_path(port)` hutoa njia ya kawaida ya PostgreSQL.
- `Listener::accept`: hukubali muunganisho na kukamilisha mazungumzo ya `SSLRequest`/TLS kama inavyohitajika, kisha hurudisha `Incoming::Conn` au `Incoming::Cancel`.
- `Listener::serve`: hutunza kila kikao moja kwa moja; vikao vinavyotokea kwa wakati mmoja hutumwa kwa usawa kwa `anydb_net::CoreServer`.
- `NetCfg`: huweka mipangilio ya njia za fremu, TLS, `TlsMode`, uelekezaji wa kughairi, muda wa subira wa kuanzisha, na `TCP_NODELAY` (huwekwa chaguo-msingi); `tcp_defer_accept`, `keep_alive`, na `tcp_user_timeout` zinalingana na `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, na `TCP_USER_TIMEOUT` mtawalia, zote zimezimwa chaguo-msingi—ikiwa upande wa nyuma hauungi mkono chaguo fulani, ujumbe wa kufichua hutolewa bila kukwaza kukubali miunganisho; `effective_tls_mode` hurejesha sera halisi inayotekelezwa.
- Wasisikilizaji hawauki `SO_RCVBUF`/`SO_SNDBUF`; vidakuzi vya kupokea na kutuma vimeachwa kwa usawazishaji wa kiota wa kiini.

### Mikutano

- `Conn::read_startup`: inayosoma pakiti ya kuanza.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O ya fremu yenye aina.
- `PgStream::buffered_in`: idadi ya baiti za ombi zilizohifadhiwa kwenye bufa zikiangalia kutumwa.
- `PgStream::pending_out`: idadi ya baiti za majibu zikisubiri kufutwa.
- `Conn::into_idle` / `Conn::from_idle`: kushusha na kurudisha viunganishi vilivyojiingiza; `PgStream::into_idle` inarudi `Error::IdleWouldBlock` wakati vidakuzi vya kutuma au kupokea bado vipo.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: maandishi ya kawaida, changanyiko, na TLS inayojatikwa; `Require` inarukiza kuanzisho la maandishi ya kawaida na inahusishwa na `28000`.
- `TlsSource::pem` / `der`: chanzo cha cheti, kikiunga na faili za PEM au DER zilizotengenezwa wakati wa utelezi.
- `TlsAcceptorSlot::new` / `with_pool`: kutengeneza mwasilishi kwa kiini hiki, kikigawana na tanki la vidakuzi.
- `TlsAcceptorSlot::reload` / `install`: kuchaji upya au kubadilisha cheti.
- `TlsAcceptorSlot::arm_reload`: ubadilishaji wa haraka wa kiotomatiki wa SIGHUP.

### Ukwata na Kufungwa

- `CancelReq`: POD ya ukubwa thabiti inayobeba pid, urefu wa ufunguo, na bufa ya ufunguo wa byeti 256; `new` inakaghubiria byeti 4 hadi 256, `secret_slice` inarudisha awali sahihi.
- `CancelHub::new`: kuunda sanduku la kuripoti bila kufuliwa kwa kila kiini.
- `CancelHub::pid_for` / `owner_of` / `route`: kusambaa, kutafuta, na kutuma `CancelReq` kamili kwa pid; `route_u32` inalingana na wito wa zamani wa ufunguo sifuri.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: kubukiza kipindi kwenye kiini hiki kwa uhakiki wa muda thabiti; kiasi hushika MAC ya byeti 16 tu; `register_u32` inalingana na wito wa zamani.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: kutengenea `CancelKey` bila hali kutoka `pid`, `conn_epoch`, na toleo la protokoli; vipindi vya kutulia havihitaji kuhifadhi ifunguo.
- `is_ktls_close_notify`: kutambua `EIO` kwenye mipaka ya rekodi za kTLS.
- `serve_cancel`: kukiri vichombe vya ukwata kwenye kiini ambapo kipindi kipo; shindikizo za uhakiki hazitoki `AbortToken`.
- `Shutdown`: kuchora lock ya SIGINT/SIGTERM ya pamoja na elezi ya kufungwa; `wait` inakumbana kwa kutegemea matukio, `trigger` inaanza kwa mkono.

### Mteja

- `connect_tcp`: Happy Eyeballs v2, inakutambua jina la host kwa dual-stack kwanza, kisha inachanganya viunganisho.
- `connect_uds`: kuunganisha na soketi ya ndani.
- `dial`: kuchagua kwa usawa kwa kulingana na `Endpoint`.
- `ReplCfg`, `PgReplClient`: anza na `replication=database`, uthibitisho wa SCRAM-SHA-256, TLS ya nafasi ya mtumiaji ya chaguo (bila kuchota fichri); `start_replication` inatuma `START_REPLICATION` na kupokea hadi `CopyBothResponse`, kisha inawasilishana `XLogData`, `PrimaryKeepalive`, na `StandbyStatusUpdate`; `stream_mut` inaruhusu amri nyingine za replication kutumia upya chaneli ileile ya frame.

## Vipengele vya muundo

Vifufe vya kusoma vinaanikwa kutoka `BufPool`: gombo la kwanza limewekwa kuwa 4 KiB, na mtiririko wa frame unapofika ndani ya kuzisoma mara moja au mbili, huainikwa moja kwa moja bila kugandisha kwa kila frame. Frame zinazozika kikomo cha 64 KiB cha kikoo hutumia kifufe cha heap badala, uwezo unakiukauza kulingana na ukubwa wa sasa na kusoma kuita wastani O(n); baada ya kutumiwa kikamilifu, vifufe vinazozidi vigombo vya kusoma 4 vinaachiliwa. Vifufe vya kuandika vinarudishwa mara moja baada ya kutumwa, naunganisho zisizo na shughuli hazifumbi vifufe vya nafasi ya mtumiaji.

Kuandika hujumuishwa kwa kila frame. Jumuisho inapozika uwezo wa sehemu ya kwanza, sehemu ya pili inafunguliwa badala ya kugandisha sehemu yote ya kwanza kwenye kifufe kikubwa zaidi; flush inatoa sehemu zote mbili kwa `writev` moja kupitia `hio_buf::IoPair`, hivyo majibu ya pipelined kwa kawaida hufuata awamu moja ya mfumo.

Mipangilio ya TLS inahifadhiwa na rustls nyuma ya `Arc`—mpaka pekee wa pamoja katika crate hii; baada yaunganisho kubuniwa, kila kiini kinabaki na `Rc<TlsAcceptor>` na `Rc<BufPool>` tu.

Ombi za ukatili huweza kufika kwenye kiini chochote; `CancelHub` inachagua sanduku la kumbukumbu kwa `pid` pekee, bila kuingiza vidakuzi. Kiini lenye lengo linathibitisha MAC ya baiti 16 au fichri iliyotokana kwa kulinganisha kwa muda wa mara kwa mara, na baada ya uthibitisho tu `AbortSource` ya kiini hiki inaeleza session.

TLS ya moja kwa moja hutumia `MSG_PEEK` kuchunguza baiti moja bila kukandamiza mstari wa kupokea; handshakes, uthibitisho, na frame za replication zote zinarudisha kutumia `PgStream` ileile na kikoo cha vifufe cha kila kiini.

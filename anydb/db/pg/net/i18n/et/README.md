# anydb_pg_net

anydb võrgupääsukiht: iga hio töötuum iseseisvalt kuulab TCP- ja Unixi domeenisoketel, toob lõpule PostgreSQLi käivituse läbirääkimised ja TLS-i uuendamise ning pakub taaskasutatavaid raamitud voogude, tuumadevahelist tühistamissuunamist ja õrna väljalülitamist.

Ühetuumaline ajatöötaja, mis baseerub [hio](https://atomgit.com/net3/hio)-l; kuumad teed ei jaga olekut lõimede vahel. Väljalülitamist juhitakse signaalivabastajate ja nullpusari suletusteada läbilülituse kaudu — perioodilist poleerimist ei toimu.

## Funktsioonid

- Iga tuum kuulab sama TCP-aadressi kaudu `bind_reused`i; tuum jaotab ühendused tuumadele kuuluvatesse veergudesse. Sama liides toetab ka kohalike soketite, mille vorm on `/tmp/.s.PGSQL.<port>`.
- Käivituspakett aktsepteerib suurusversiooni 3 suvalist väikeversiooni; väikeversioonid, mis on suuremad kui 3.2, edastatakse serverile tagasilanguseks, mis saadab `NegotiateProtocolVersion`i. Transpordikiht ei lükka esialgu tagasi.
- `SSLRequest` uuendatakse kohapeal [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)-iks; ühendused jagavad tuumadele kuuluvat `NetCore::shared_pool()` mälupulka.
- Kui esimene bit on `0x16`, on jõulus otsene TLS (`sslnegotiation=direct`): vaata esmalt, et bitid jääksid tuumalõimede vastuvõtveergu; TLS-kiht loeb ClientHello otse ilma eesliide ühendamata ja ilma `SSLRequest`i ootamata.
- Kui `hio` funktsioon `tls` on sisse lülitatud, läbib liiklus kTLS-i: kui käepaistmine on lõpetatud, edastatakse liiklusavaimed tuumale ja kasutajaruumi TLS olek nullitakse; tuumalõime poolt registrikehade piiridel (partner `close_notify`) teatatud `-EIO` normaliseeritakse puhtaks EOF-iks.
- `NetCfg::tls_mode` pakub `Disabled`, `Allow` ja `Require`: kui sertifikaati pole konfigureeritud, `Allow` väheneb `Disabled`iks, lubades nullsertifikaadi käivituse; `Require` tagastab tasaka tekstilise `StartupMessage` kohta SQLSTATE `28000`.
- TLS sertifikaadid asendatakse kuumalt tuumade kaupa `TlsAcceptorSlot`i kaudu; SIGHUP käivitab faili uuesti lugemise, samal ajal jätkavad käimasolevad käepaistmised vana sertifikaadiga.
- `PgStream` laenab mälupulgalt 4 KiB ploki ainult esimesel lugemisel; tavalisi raame ei kopeerita. Hübelolekus ei hoita lugemis- ega kirjutuspulke; hübeloleku ootus ümbritseb ainult `AsyncReadable::readable()`-i ja tundmääramus ei tühista käimasolevat `io.read`i.
- Nii tasaka teksti kui ka kTLS ühendused saab kuivendada `IdleState`iks `into_idle`i kaudu ja seota `hio::idle::IdleTcpSet`i; `from_idle` jätkab järgnevaid lugemisi ja tagastab `WouldBlock`i, kui puhastatud bittide jäägid on alles. Esimene tasaka teksti lugemine toimub `recv_managed()`i kaudu.
- `CancelHub` suunab `CancelReq`-i seansi tuumale `pid % core_cnt` kaudu; `CancelRegistry` salvestab ainult 16-baidise võtmega MAC-i ning `derive_cancel_secret` tuletada võtmed staatusest sõltumatult `pid`-ist, ühenduse põlvkonnast ja protokolli versioonist.
- `Shutdown` ärkab `watch_shutdown_with` ja `hio::chan` sulgemise levituse käivitusel; `wait()` ei kasuta küsitlusintervalli.
- Klient ühendab `connect_tcp` (Happy Eyeballs v2) ja `connect_uds` ühendamise; `PgReplClient` pakub väljaminevaid loogilisi replikatsiooniühendusi.

## Kasutamine

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Kajastab iga protokolli raami pärast käivitamispaketti.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kirjutab kohe tagasi, kui lugemisi pole ootel, vältides viivitatud ACK-i.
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

Mitme tuuma ajamitel kasutage `#[hio::main(core_cnt = 2, mode = "each")]`; iga tuum käivitab sama sidumisloogika, et jagada aadressi. Täieliku näite leiate failist `examples/echo.rs`.

## API

### Kuulamine

- `Listener::bind_tcp`: sidub TCP `bind_reused` kaudu; mitu tuuma võivad siduda sama aadressi.
- `Listener::bind_uds`: sidub Unixi domeeni pistiku; `uds_path(port)` annab PostgreSQLi vaikimisi asukoha.
- `Listener::accept`: aktsepteerib ühenduse ja viib lõpule `SSLRequest`/TLS läbirääkimised vajadusel, tagastades `Incoming::Conn` või `Incoming::Cancel`.
- `Listener::serve`: käsitleb iga seanssi sisenemiselt; üheaegsed seansid suunatakse ühtlaselt `anydb_net::CoreServer`-ile.
- `NetCfg`: konfigureerib raamikanalid, TLS, `TlsMode`, tühistamise suunamise, käivitusaega ja `TCP_NODELAY` (lubatud vaikimisi); `tcp_defer_accept`, `keep_alive` ja `tcp_user_timeout` vastavad vastavalt `TCP_DEFER_ACCEPT`-ile, `TCP_KEEP*`-ile ja `TCP_USER_TIMEOUT`-ile, kõik väljalülitatud vaikimisi — kui tagapõhi ei toeta valikut, salvestatakse veaotsingu logi, ilma et see takistaks ühenduste aktsepteerimist; `effective_tls_mode` teatab tegelikust rakendamise poliitikast.
- Kuulajad ei määra `SO_RCVBUF`/`SO_SNDBUF`-i; vastuvõtu- ja saatmispufferid jäetakse tuuma automaatsele häälestusele.

### Seansid

- `Conn::read_startup`: loeb käivitamispaketi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tüüpitud raami sisse- ja väljund.
- `PgStream::buffered_in`: mällu salvestatud, kuid veel töötlemata päringubaitide arv.
- `PgStream::pending_out`: väljundit ootavate vastusebaitide arv.
- `Conn::into_idle` / `Conn::from_idle`: passiivsete ühenduste dehydrateerimine ja taastamine; `PgStream::into_idle` tagastab `Error::IdleWouldBlock`, kui saatmis- või vastuvõtipufferites on veel andmeid.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tava-, sega- ja kohustuslik TLS; `Require` lükkab tavaalgsed ühendused tagasi ja vastab veakoodile `28000`.
- `TlsSource::pem` / `der`: sertifikaadi allikas, mis toetab PEM-faile või käivituse ajal genereeritud DER-faile.
- `TlsAcceptorSlot::new` / `with_pool`: loob sellele tuumale vastuvõtja, jagades mälupuhvrit.
- `TlsAcceptorSlot::reload` / `install`: laadib sertifikaadi uuesti või asendab selle.
- `TlsAcceptorSlot::arm_reload`: automaatne kuumasendus SIGHUP-i korral.

### Tühistamine ja lõpetamine

- `CancelReq`: fikseeritud suurusega POD, mis kannab protsessi id-d, võtmepikkust ja 256-baidist võtmepuhvrit; `new` kehtib 4–256 baadi vahemikus, `secret_slice` tagastab kehtiva eesliidu.
- `CancelHub::new`: loob iga tuuma jaoks lukuvaba sissekanne.
- `CancelHub::pid_for` / `owner_of` / `route`: eraldab, lokaliseerib ja suunab täieliku `CancelReq` protsessi id järgi; `route_u32` on ühilduv vanemate nullvõtmeliste kõnedega.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registreerib seansi sellel tuumas konstantse ajaga kehtivuskontrolliga; kirjed salvestavad ainult 16-baidist MAC-i; `register_u32` on ühilduv vanemate kõnedega.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: tuletab olekuta `CancelKey`-i `pid`-i, `conn_epoch`-i ja protokolli versiooni põhjal; passiivsetele seansidele ei ole võtmete salvestamine vajalik.
- `is_ktls_close_notify`: tuvastab `EIO`-l kTLS-i rekordite piiridel.
- `serve_cancel`: töötleb tühistamispäringuid tuumas, kus seans asub; kehtivusvead ei käivita `AbortToken`-it.
- `Shutdown`: kloonib jagatud SIGINT/SIGTERM-luku ja lõpetamislahingu; `wait` blokeerib sündmuspõhiselt, `trigger` algatab käsitsi.

### Klient

- `connect_tcp`: Happy Eyeballs v2, lahendab esmalt hostinime dual-stacki jaoks ja seejärel vaheldub ühenduste loomisega.
- `connect_uds`: ühendub kohaliku sokliga.
- `dial`: valib ühtlaselt `Endpoint`-i põhjal.
- `ReplCfg`, `PgReplClient`: alustavad parameetriga `replication=database`, SCRAM-SHA-256 autentimisega ja valikulise kasutajaruumi TLS-i (võtmeeemalduseta); `start_replication` saadab `START_REPLICATION` käsu ja tarbib kuni `CopyBothResponse` vastuseni, seejärel vahetab andmeid `XLogData`, `PrimaryKeepalive` ja `StandbyStatusUpdate` vormis; `stream_mut` võimaldab teistel replikatsioonikäskudel taaskasutada sama raamikanalit.

## Disaini põhipunktid

Lugemisbufereid renditakse `BufPool`-ist: esimene plokk on fikseeritud 4 KiB suurusega ning kui raam saabub ühe või kahe lugemise jooksul, laenatakse see otse ilma raamipõhise kopeerimiseta. Raamid, mis ületavad 64 KiB mahuga puhvripaagi piiri, kasutavad varundusmälu puhvrit, mille maht kahekordistatakse praeguse suuruse põhjal ja lugemised kulutavad amortiseeritult O(n); pärast täielikku tarbimist vabastatakse puhverid, mis ületavad 4 lugemisplokki. Kirjutamisbufereid tagastatakse kohe pärast tühjendamist ning passiivsed ühendused ei hoia kasutajaruumi puhvreid.

Kirjutised pakitakse raami kaupa. Kui pakk ületab esimese segmendi mahtu, avatakse teine segment selle asemel, et kopeerida kogu esimene segment suuremasse puhvrisse; tühjendamine edastab mõlemad segmendid ühe `writev`-süsteemikõne kaudu läbi `hio_buf::IoPair`-i, mistõttu torustikuvastused põhjustavad tavaliselt vaid ühe süsteemikõne.

TLS-i konfiguratsioone hoiab rustls `Arc`-i taga — see on ainsaks jagatud piiriks selles kapis; pärast ühenduse loomist säilitab iga tuum ainult `Rc<TlsAcceptor>` ja `Rc<BufPool>`.

Tühistuspalved võivad jõuda mis tahes tuuma; `CancelHub` valib postkasti üksnes pid-i põhjal, kasutamata lukke. Siht-tuum kontrollib 16-baidist MAC-i või tuletatud võtit konstantse aja võrdluse abil ning alles pärast edukat kontrolli teavitab selle tuuma `AbortSource` seanssi.

Otsene TLS kasutab `MSG_PEEK`-i, et uurida üht baidi tarbimata vastuvõtujärjekorda; käivitused, autentimine ja replikatsiooniraamid kasutavad kõiki sama `PgStream`-i ning tuumapõhist puhvripaaki.

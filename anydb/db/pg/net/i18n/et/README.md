# anydb_pg_net

anydb võrguühenduskiht: iga hio töötuuma jälgib iseseisvalt TCP- ja Unixi domeeni sokette, viib lõpule PostgreSQL käivitamise läbirääkimised ja TLS uuendamise ning pakub taaskasutatavat raamistatud voogu, tuumadevahelist tühistamise marsruutimist ja sujuvat väljalülitamist.

[hio](https://atomgit.com/net3/hio) põhinev ühetuumaline käitumiskaas ei jaga kuumal teel olekuid lõtkade vahel. Väljalülitamist juhivad signaalide watch ja nullpuhvrisulgemise teade, ilma ajastatud küsitlemiseta.

## Omadused

- Iga tuum kasutab `bind_reused` sama TCP-aadressi jälgimiseks; tuum jaotab ühendused tuumade järjekordadesse. Sama liides toetab ka kohalikke sokette vormis `/tmp/.s.PGSQL.<port>`.
- Käivituspakett aktsepteerib mis tahes alaversiooni põhiversioonist 3; alaversioonid üle 3.2 edastatakse serverile tagasivõtmiseks, mis saadab `NegotiateProtocolVersion`i; transpordikiht ei tagasta neid ennetavalt.
- `SSLRequest` uuendatakse kohapealselt [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)-iks; ühendus jagab selle tuuma `NetCore::shared_pool()` puhverpalli.
- Kui esimene bait on `0x16`, töödeldakse seda otse TLS-ina (`sslnegotiation=direct`): esmalt tehakse peek-avastus, bait jääb tuuma vastuvõtujärjekorda ja TLS-kiht loeb ClientHello otse, ilma eesliite lisamata või `SSLRequest`i ootamata.
- Kui `hio` `tls`-omadus on lubatud, kasutatakse kTLS-i: pärast käepigistuse lõpetamist antakse voogude võti tuumale ning kasutajarežiimi TLS-olek nullitakse; tuuma teatatud `-EIO` (vastaskülje `close_notify`) salvestuspiiril normaliseeritakse tavaliseks EOF-iks.
- `NetCfg::tls_mode` pakub režiime `Disabled`, `Allow` ja `Require`: sertifikaadi puudumisel langeb `Allow` režiim tasemele `Disabled`, võimaldades käivitada ilma sertifikaadita; `Require` tagastab teksti `StartupMessage` korral SQLSTATE `28000`.
- TLS-sertifikaate vahetatakse `TlsAcceptorSlot` kaudu ühetuumaliselt soojana; SIGHUP käivitab failide uuesti lugemise ning käimasolevad käepigistused jätkavad vanade sertifikaatide kasutamist.
- `PgStream` laenab puhverpallist 4 KiB ploki alles esimesel lugemisel; tavaraamid ei kopeerita. Tühikäigul ei hoita lugemis- ega kirjutamispuhvrit ning tühikäigu ootus hõlmab ainult `AsyncReadable::readable()`-i; aegumise korral ei tühistata käimasolevat `io.read`-i.
- Tekst- ja kTLS-ühendusi saab `into_idle` abil kuivendada olekusse `IdleState` ning parkida `hio::idle::IdleTcpSet`-i; `from_idle` jätkab järgnevat lugemist ning kui puhvris on endiselt baite, tagastatakse `WouldBlock`. Teksti esimesel lugemisel kasutatakse `recv_managed()`-i.
- `CancelHub` marsruutib `CancelReq`-i seansi tuuma järgi valemiga `pid % core_cnt`; `CancelRegistry` säilitab ainult 16-baidise võtmega MAC-i ning `derive_cancel_secret` suudab `pid`i, ühenduse põlvkonna ja protokolli versiooni põhjal olekuta võtit tuletada.
- `Shutdown` aktiveeritakse `watch_shutdown_with`i ja `hio::chan` sulgemisteatega; `wait()` ei määra küsitlemissagedust.
- Kliendid kasutavad ühtse ühenduse loomiseks `connect_tcp`-i (Happy Eyeballs v2) ja `connect_uds`-i; `PgReplClient` pakub väljuvat loogilise kopeerimise ühendust.

## Kasutamine

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Kõigi protokkoraamide tagasisaatmine pärast käivituspaketti.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kui lugemisootusi pole, kirjutatakse vastus kohe, et vältida viivitusega ACK-i.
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

Mitmetuumalises käitumiskaasas kasutatakse `#[hio::main(core_cnt = 2, mode = "each")]`; iga tuum täitab sama sidumisloogikat, et aadressi saaks taaskasutada. Täielik näide on failis `examples/echo.rs`.

## Liidesed

### Jälgimine

- `Listener::bind_tcp`: sidub TCP `bind_reused`i abil; mitu tuuma võivad siduda sama aadressi.
- `Listener::bind_uds`: sidub Unixi domeeni soketi; `uds_path(port)` annab PostgreSQLi vaikimisi tee.
- `Listener::accept`: võtab ühenduse vastu ja viib vajadusel lõpule `SSLRequest`/TLS läbirääkimised, tagastades `Incoming::Conn`i või `Incoming::Cancel`i.
- `Listener::serve`: töötleb iga seanssi sisemiselt; paralleelsed seansid antakse ühtselt `anydb_net::CoreServer`i planeerimisele.
- `NetCfg`: konfigureerib raamikanali, TLS-i, `TlsMode`-i, tühistamise marsruutimist, käivitamise ajapiirangut ja `TCP_NODELAY`-i (vaikimisi lubatud); `tcp_defer_accept`, `keep_alive` ja `tcp_user_timeout` vastavad vastavalt `TCP_DEFER_ACCEPT`-ile, `TCP_KEEP*`-ile ja `TCP_USER_TIMEOUT`-ile ning on vaikimisi keelatud – kui alusarendus valikut ei toeta, kirjutatakse ainult debugimislogi ilma vastuvõttu katkestamata; `effective_tls_mode` näitab tegelikult rakendatavat strateegiat.
- Jälgimine ei määra `SO_RCVBUF`/`SO_SNDBUF`-i, vaid jätab vastuvõtu- ja saatmispuhvrid tuuma automaatsele optimeerimisele.

### Seansid

- `Conn::read_startup`: loeb käivituspaketi.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tüüpitud raamide lugemine ja kirjutamine.
- `PgStream::buffered_in`: juba puhverdatud, kuid tarbimata päringubaitide arv.
- `PgStream::pending_out`: flushimist ootavate vastusebaitide arv.
- `Conn::into_idle` / `Conn::from_idle`: tühikäigul ühenduse kuivendamine ja taastamine; `PgStream::into_idle` tagastab lugemis- või saatmispuhvrite olemasolul `Error::IdleWouldBlock`i.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tekst, segarežiim ja kohustuslik TLS; `Require` keeldub teksti käivitamisest ja kaardistab sellele koodi `28000`.
- `TlsSource::pem` / `der`: tõendiallika vorming, toetab PEM-faile või käivituse ajal genereeritud DER-i.
- `TlsAcceptorSlot::new` / `with_pool`: loob selle tuuma akseptori ja jagab puhverpalli.
- `TlsAcceptorSlot::reload` / `install`: loeb tõendiallika uuesti või asendab selle.
- `TlsAcceptorSlot::arm_reload`: SIGHUP käivitab automaatse kuumaasenduse.

### Tühistamine ja väljalülitamine

- Fikseeritud pikkusega POD, mis kannab pid-i, võtmepikkust ja 256-baidist võtmepuhvrit; `new` kontrollib pikkust vahemikus 4–256 baiti, `secret_slice` võtab kehtiva eesliidu.
- `CancelHub::new`: loob iga tuuma jaoks lukuvaba sissetulevate sõnumite postkasti.
- `CancelHub::pid_for` / `owner_of` / `route`: määrab pid-i järgi, lokaliseerib ja marsruutib täieliku `CancelReq`-i; `route_u32` on ühilduv vanade nullvõtmeliste kõnedega.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registreerib selle tuuma seansi ja teostab konstantse aja kontrolli; kirje säilitab ainult 16-baidist MAC-i; `register_u32` on ühilduv vanade kõnedega.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: tuletab `pid`-i, `conn_epoch`-i ja protokolli versiooni põhjal olekuta `CancelKey`-d; seisvate seansside puhul pole võtit vaja salvestada.
- `is_ktls_close_notify`: tundistab kTLS-i kirje piiri tähistava `EIO`-d.
- `serve_cancel`: töötleb tühistuspäringuid seansi asukoha tuumas; kontrolli ebaõnnestumine ei käivita `AbortToken`-it.
- Kloneerib jagatud SIGINT/SIGTERM-lülid ja väljalülitamise teadaande; `wait` ootab sündmuspõhiselt, `trigger` käivitab selle käsitsi.

### Klient

- `connect_tcp`: Happy Eyeballs v2, mis lahendab nime esmalt mõlema IP-protokolli abil ja võistleb seejärel vaheldumisi.
- `connect_uds`: ühendab kohaliku pistikupesa kaudu.
- Valib ühtse liidese abil vastavalt `Endpoint`-ile.
- Käivitab seansi `replication=database` režiimis ja autentib SCRAM-SHA-256-ga; kasutada saab valikulist kasutajarežiimi TLS-i (võtmeekstraktsioon puudub). `start_replication` saadab `START_REPLICATION` ja tarbib sisendi kuni `CopyBothResponse`-ini, seejärel vahetab `XLogData`, `PrimaryKeepalive` ja `StandbyStatusUpdate` sõnumeid; `stream_mut` võimaldab teistel replikatsioonikäskudel sama raamikanalit taaskasutada.

## Disaini põhipunktid

Lugemispuhver laenatakse `BufPool`-ist: esimene 4 KiB suurune plokk on fikseeritud ning kui üks raam jõuab ühe või kahe lugemiskäiguga, laenatakse see otse ilma raami kaupa kopeerimata. Üle 64 KiB puhverpalli piiri ulatuvad raamid lülituvad hunnikupuhvrile, mille suurus kahekordistatakse praeguse suuruse võrra ning mille lugemiskulu on amortiseeritult O(n); pärast täielikku tarbimist vabastatakse üle nelja lugemisplokki sisaldavad puhvrud. Kirjutamispuhver tagastatakse kohe pärast flush'imist ning seisvad ühendused ei hõivata kasutajarežiimi puhvrit.

Kirjutamispool kogub andmed raamipõhiselt partiidena. Kui partii ületab esimese sektsiooni mahutavuse, avatakse teine sektsioon, ilma et esimene sektsioon tervikuna suuremasse puhvrisse kopeeritaks. Flush toimub `hio_buf::IoPair` abil, mis annab mõlemad sektsioonid ühele `writev`-le; liinitöötlusega vastuse korral tekib tavaliselt ainult üks süsteemikõne.

TLS-i konfiguratsiooni hoiab rustls `Arc`-ina, mis on selle kasti ainus jagatud piir; pärast ühenduse loomist säilitab iga tuum ainult `Rc<TlsAcceptor>` ja `Rc<BufPool>`.

Tühistuspäringud võivad jõuda mis tahes tuumani. `CancelHub` valib postkasti ainult pid-i järgi ega kasuta lukke. Sihttuum kontrollib 16-baidist MAC-i või tuletatud võtit konstantse aja võrdlusega ning alles pärast edukat kontrolli teatab selle tuuma `AbortSource` seansile.

Otsene TLS kasutab `MSG_PEEK`-i ainult ühe baidi eelvaatamiseks, ilma vastuvõtujärjekorda tarbimata. Käivitamine, autentimine ja replikatsiooniraamid kasutavad kõiki `PgStream`-i ning tuumapõhiseid puhverpalle.

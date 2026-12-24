# anydb_pg_net

anydb võrgu juurdepääsukiht: iga hio töötuum kuuleb sõltumatult TCP ja Unixi domeeni soketel, viib läbi PostgreSQL käivitamisläbirääkimise ja TLS uuendamise ning pakub taaskasutatavaid raamistatud vooge, tuumadevahelist tühistamiste suunamist ja sujuvat suletamist.

[hio](https://atomgit.com/net3/hio) põhinev ühetuumaline runtime; kuumad teed ei jaga lünkade vahel ühtegi olukorda. Suletamist juhivad signaalide kuulajad ja nullpuhvri suletuse laialdane esitus — perioodilist pollimist pole vaja.

## Funktsioonid

- Iga tuum kuuleb `bind_reused` abil sama TCP aadressi; tuum suunab ühendused iga tuuma järkudele. Sama liides toetab ka kohalikke soketeid kujul `/tmp/.s.PGSQL.<port>`.
- Käivitamispakett aktsepteerib suurusjärgu 3 suvalist alamversiooni; alamversioonid üle 3.2 suunatakse serveri taandamiseks, server saadab `NegotiateProtocolVersion`. Ülekandekiht ei lüka ette tagasi.
- `SSLRequest` uuendab paigal [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)iks; ühendused jagavad iga tuuma `NetCore::shared_pool()` puhvripakke.
- Kui esimene baid on `0x16`, on tegu otse TLS-i (`sslnegotiation=direct`)ga: esmalt uuritakse (peek), et need baidid jääksid tuumade vastuuvõtujärku; TLS-kiht loeb ClientHello otse, ilma eelmärgi lisamiseta ega `SSLRequest` ootamata.
- Kui `hio` `tls` omadus on sisse lülitatud, läheb liiklus kTLS-i kaudu: käepigistuse lõpetamisel antakse liikluse võtmed tuumale ja kasutajataseme TLS olek nullitakse; tuumade poolt registri piiril (vastase poole `close_notify`) raportitud `-EIO` ühtlustatakse puhtaks EOF-iks.
- `NetCfg::tls_mode` pakub `Disabled`, `Allow` ja `Require`: kui sertifikaati pole määratud, `Allow` taandub `Disabled`iks, võimaldades sertifikaatideta käivitamist; avaliku `StartupMessage` puhul tagastab `Require` SQLSTATE `28000`.
- TLS sertifikaadid vahetatakse tuuma kaupa `TlsAcceptorSlot` kaudu kuuma asendusena; SIGHUP käivitab failide uue lugemise, käimasolev käepigistus kasutab endiselt vanu sertifikaate.
- `PgStream` laenab puhvripakist esimesel lugemisel ühe 4 KiB ploki; tavapärased raamid ei kopeerita. Hübnal ei hoida ühtegi lugemis- ega kirjutuspulbri; hübnal ootamine ümbritseb ainult `AsyncReadable::readable()`, aegumine ei tühistu käimasolevat `io.read`.
- Avalikud ja kTLS ühendused saavad mõlemad `into_idle` kaudu kuivendada `IdleState`iks ja parkida `hio::idle::IdleTcpSet`is; `from_idle` taastab järgnevad lugemised ning tagastab `WouldBlock`-i, kui pulbris on veel baidseid. Esimene avalik lugemine läbib `recv_managed()`.
- `CancelHub` suunab `CancelReq`-i sessiooni tuumale `pid % core_cnt` kaudu; `CancelRegistry` hoiab ainult 16-baidist võtmega MAC-i, samal ajal kui `derive_cancel_secret` tuletab võtme olukorrata `pid`st, ühenduse põlvkonnast ja protokoli versioonist.
- `Shutdown` ärkab `watch_shutdown_with` ja `hio::chan` suletuse laialdase esituse kaudu; `wait()` ei kasuta pollimise intervalli.
- Klient ühtlustab `connect_tcp` (Happy Eyeballs v2) ja `connect_uds` kutselogoogikat; `PgReplClient` pakub väljuvat loogilise replikatsiooni ühendust.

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
    // Kui lugemiseks ootavat andmeid pole, kirjuta kohe tagasi, et vältida hilinenud kinnitust.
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

Mitme tuuma runtime puhul kasuta `#[hio::main(core_cnt = 2, mode = "each")]`; iga tuum teostab sama sidumisloogikat aadressi jagamiseks. Täielik näide leiate `examples/echo.rs`st.

## API

### Kuulamine

- `Listener::bind_tcp`: TCP sidumine `bind_reused` kaudu; mitu tuuma võib sama aadressi siduda.
- `Listener::bind_uds`: Unixi domeeni soketi sidumine; `uds_path(port)` genereerib PostgreSQLi vaikimisi tee.
- `Listener::accept`: aktsepteerib ühenduse ja viib lõpule `SSLRequest`/TLS läbirääkimised vajadusel, tagastades `Incoming::Conn` või `Incoming::Cancel`.
- `Listener::serve`: sessioonide töötlemine järjestuses; paralleelsed sessioonid suunatakse ühtselt `anydb_net::CoreServer`ile.
- `NetCfg`: raamikanali, TLS-i, `TlsMode`-i, tühistamiste suunamise, käivitamise aja lõpu ja `TCP_NODELAY` (vaikimisi lubatud) seadistamine; `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` vastavad vastavalt `TCP_DEFER_ACCEPT`ile, `TCP_KEEP*`ile ja `TCP_USER_TIMEOUT`ile, vaikimisi kõik keelatud — kui alustase ei toeta teatud valikut, kirjeldatakse ainult debug-logi, ilma ühenduste vastuvõtmist katkematud; `effective_tls_mode` raporteerib tegelikult kehtivat poliitikat.
- Kuulaja ei seada `SO_RCVBUF`/`SO_SNDBUF`; vastuvõtu ja saatmise puhvreid optimeerib tuum automaatselt.

### Seansid

- `Conn::read_startup`: käivitamispaketi lugemine.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tüübistatud raamide I/O.
- `PgStream::buffered_in`: puhvrisse kogunenud, kuid veel töötlemata taotlusbaidseid arv.
- `PgStream::pending_out`: väljundiks ootavad vastusbaidseid arv.
- `Conn::into_idle` / `Conn::from_idle`: hübna ühenduse oleku väljavõtmine ja taastamine; kui saatmise või vastuvõtu pulbris on veel jäänud andmeid, tagastab `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: avalik, segatud ja sunnitus TLS; `Require` lükkab tagasi avaliku käivitamise ja kaardistab selle `28000`-iks.
- `TlsSource::pem` / `der`: sertifikaadi allikas, mis toetab PEM-faile või käivituse ajal genereeritud DER-faile.
- `TlsAcceptorSlot::new` / `with_pool`: loob selle tuuma jaoks TLS-akseptori, kasutades jagatud puhverpulki.
- `TlsAcceptorSlot::reload` / `install`: laadib sertifikaadid uuesti või asendab need.
- `TlsAcceptorSlot::arm_reload`: käivitab SIGHUP-i saamisel automaatse sooja vahetuse.

### Tühistamine ja sulgemine

- `CancelReq`: fikseeritud suurusega POD, sisaldab pid-i, võtmepikkust ja 256-baidist võtmepuhvrit; `new` valideerib 4–256 baiti, `secret_slice` tagastab kehtiva eesliite.
- `CancelHub::new`: loob igale tuumale lukustamata sissetulevate sõnumite järjekorda.
- `CancelHub::pid_for` / `owner_of` / `route`: määrab pid-i järgi, lokaliseerib ja suunab täieliku `CancelReq`; `route_u32` on ühilduv vanema nullvõtmelise kõllega.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registreerib seansi sellel tuumal, kasutades konstantse ajaga kontrolli; kirje salvestab ainult 16-baidise MAC-i; `register_u32` on ühilduv vanema kõllega.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: tuletab olekuta `CancelKey` väärtustest `pid`, `conn_epoch` ja protokolli versioon; seisvate seansside puhul pole võtit vaja salvestada.
- `is_ktls_close_notify`: tuvastab kTLS-i kirje piiril `EIO`.
- `serve_cancel`: töötleb tühistuspäringu seansi asukohatoomas; kontrolli ebaõnnestumine ei käivita `AbortToken`-it.
- `Shutdown`: kloonib jagatud SIGINT/SIGTERM-i südalukud ja sulgemislaialduse; `wait` blokeerib sündmuspõhiselt, `trigger` käivitab signaali käsitsi.

### Klient

- `connect_tcp`: Happy Eyeballs v2, lahendab esmalt hostinime, et toetada dual-stack-i, ning loob seejärel ühendusi vaheldumisi.
- `connect_uds`: loob ühenduse kohaliku sokliga.
- `dial`: valib ühtlaselt `Endpoint`-i põhjal.
- `ReplCfg`, `PgReplClient`: käivitatakse parameetriga `replication=database`, kasutab SCRAM-SHA-256-autentimist ja valikulist kasutajaruumi TLS-i (võtmepäästmata); `start_replication` saadab `START_REPLICATION` ning tarbib kuni `CopyBothResponse`-ini, mille järel vahetatakse `XLogData`, `PrimaryKeepalive` ja `StandbyStatusUpdate`; `stream_mut` võimaldab teistel replikatsioonikäskudel sama raamikanalit taaskasutada.

## Disaini esiletõstetud aspektid

Lugemispuhverid laenatakse `BufPool`-ist: esimene blokk on fikseeritud suurusega 4 KiB; kui raam jõuab ühe või kahe lugemiskäiguga, laenatakse see otse, ilma raami kaupa kopeerimata. Üle 64 KiB puhverpordi piiri ulatuvad raamid kantakse heap-puhvrile, mille suurus kahekordistatakse praeguse suuruse põhjal; lugemise amortiseeritud keerukus on O(n). Pärast täielikku tarbimist vabastatakse puhver, mis sisaldab üle nelja lugemisblokki. Kirjutamispuhver tagastatakse kohe pärast tühjendamist ning seisuühendus ei säilita kasutajaruumis ühtegi puhvrit.

Kirjutamised töödeldakse raamide kaupa partides. Kui partii ületab esimese sektsiooni mahutavuse, luuakse teine sektsioon, mitte kopeeritakse esimene sektsioon tervelt suuremasse puhvrisse; tühjendamisel annab `hio_buf::IoPair` mõlemad sektsioonid üle ühele `writev`-ile, mistõttu torustikustatud vastused vajavad tavaliselt ainult üht süsteemikõnet.

TLS-i konfiguratsiooni hoiab rustls `Arc`-ina — see on ainsaks jagatud piiriks selles crate-is; pärast ühenduse loomist säilitab iga tuum ainult `Rc<TlsAcceptor>`-i ja `Rc<BufPool>`-i.

Tühistuspäringud võivad jõuda mis tahes tuumani; `CancelHub` valib sissetulevate sõnumite järjekorra üksnes pid-i põhjal, kasutamata ühtegi lukku. Siht-tuum kontrollib 16-baidist MAC-i või tuletatud võtit konstantse ajaga võrdlusega ning teatab seansile ainult kontrolli läbimisel oma `AbortSource` kaudu.

Otse TLS kasutab `MSG_PEEK`-i, et uurida üht baidi, tarbimata vastuvõtujärjekorda; handshake, autentimine ja replikatsiooniraamid taaskasutavad sama `PgStream`-i ning iga tuuma puhverpulki.

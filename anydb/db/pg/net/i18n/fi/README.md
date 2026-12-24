# anydb_pg_net

anydb:n verkkotulkintakerros: jokainen hio-työydin kuuntelee itsenäisesti TCP- ja Unix-domain-socketeja, suorittaa PostgreSQLin käynnistysneuvottelun ja TLS-päivityksen sekä tarjoaa kierrättettävät kehystetyt virtaukset, ydinten välisen peruutusrreitityksen ja siistin sammutuskyvyn.

Yhdyn ytimen suoritusajo [hio](https://atomgit.com/net3/hio) -kirjaston pohjalta; kuumat polut eivät jaa tilaa säikeiden välillä. Sammutusta ohjaavat signaalikuuntelu ja nollapuskurinen sammutuslähetykset – säännöllistä kyselyä ei tarvita.

## Ominaisuudet

- Jokainen ydin kuuntelee samaa TCP-osoitetta `bind_reused`-toiminnolla; ydin jakaa yhteydet eri ytimien jonoille. Sama rajapinta tukee myös paikallisia soketteja muodossa `/tmp/.s.PGSQL.<port>`.
- Käynnistyspaketti hyväksyy minkä tahansa aliversion pääversiolle 3; aliversiot, jotka ylittävät 3.2, ohjataan palvelimen takaisinkäyntiin, jolloin palvelin lähettää `NegotiateProtocolVersion`-viestin. Siirto-kerros ei hylkää niitä etukäteen.
- `SSLRequest` päivitetään paikan päällä [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) -versioon; yhteydet jakavat kaikkien ytimien `NetCore::shared_pool()`-puskuripoolin.
- Kun ensimmäinen tavu on `0x16`, kyseessä on suora TLS (`sslnegotiation=direct`): ensin tehdään silmäys (peek), jolloin nämä tavut jäävät ytimen vastaanottojonoon; TLS-kerros lukee ClientHello:n suoraan ilman etuliitteen yhdistelyä tai `SSLRequest`-viestin odottamista.
- Kun `hio`:n `tls`-ominaisuus on otettu käyttöön, liikenne kulkee kTLS:n kautta: käsittelyn päättyessä liikenteen avain luovutetaan ytimelle ja käyttäjätilan TLS-tila nollataan; ytimen merkintöjen rajalla (vastaosan `close_notify`) ilmoittama `-EIO` normalisoidaan puhtaaksi EOF:ksi.
- `NetCfg::tls_mode` tarjoaa tilat `Disabled`, `Allow` ja `Require`: jos varmenteita ei ole määritetty, `Allow` alennetaan tilaan `Disabled`, mikä tukee nollavarmenteista käynnistystä; selkokieliselle `StartupMessage`-viestille `Require` palauttaa SQLSTATE-koodin `28000`.
- TLS-varmenteet voidaan vaihtaa kuumana ydinkohtaisesti `TlsAcceptorSlot`-toiminnolla; SIGHUP käynnistää tiedostojen uudelleenluku, mutta kesken olevat käsittelyt jatkavat vanhoilla varmenteilla.
- `PgStream` lainaa puskuripoolista 4 KiB:n lohkon vasta ensimmäisen lukukerran yhteydessä; tavallisia kehyksiä ei kopioida. Tyhjätilassa se ei pidä hallussaan lukua- tai kirjoituspuskureita; tyhjätilan odotus kietouttaa vain `AsyncReadable::readable()`-toimintoa, eikä aikakatkaisu peruuta kesken olevaa `io.read`-operaatiota.
- Sekä selkokieliset että kTLS-yhteydet voidaan kuivata `into_idle`-toiminnolla tilaan `IdleState` ja sijoittaa `hio::idle::IdleTcpSet`-joukkoon; `from_idle` palauttaa seuraavat lukutapahtumat ja palauttaa `WouldBlock`-virheen, jos puskurissa on vielä tavuja. Ensimmäinen selkokielinen luku kulkee `recv_managed()`-toiminnon kautta.
- `CancelHub` reitittää `CancelReq`-viestit istunnon ytimeen kaavalla `pid % core_cnt`; `CancelRegistry` tallentaa vain 16 tavun avain-MAC:n, kun taas `derive_cancel_secret` tuottaa avaimen tilattomasti `pid`:stä, yhteyden sukupolvesta ja protokollaversiosta.
- `Shutdown`-tila aktivoituu `watch_shutdown_with`-toiminnon ja `hio::chan`-sammutuslähetyksen kautta; `wait()` ei käytä kyselyjaksoja.
- Asiakaspuolen soittologit on yhdenmukaistettu `connect_tcp`:n (Happy Eyeballs v2) ja `connect_uds`:n välillä; `PgReplClient` tarjoaa lähtevän logiikan replikointiyhteyksille.

## Käyttö

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Heijastaa jokaisen protokollakehyksen käynnistysviestin jälkeen.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kirjoita välittömästi takaisin, kun luettavia tietoja ei ole, jotta vahvistukset eivät viivästy.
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

Moniydinsuoritusajossa käytä `#[hio::main(core_cnt = 2, mode = "each")]`-ompelea; jokainen ydin suorittaa saman sitomislogiikan osoitteen jakamiseksi. Katso täydellinen esimerkki tiedostosta `examples/echo.rs`.

## API

### Kuuntelu

- `Listener::bind_tcp`: sitoo TCP:n `bind_reused`-toiminnolla; useat ytimet voivat sitoa samaa osoitetta.
- `Listener::bind_uds`: sitoo Unix-domain-socketin; `uds_path(port)` tuottaa PostgreSQLin oletuspolun.
- `Listener::accept`: hyväksyy yhteyden ja suorittaa tarvittaessa `SSLRequest`/TLS-neuvottelut, palauttaen joko `Incoming::Conn`- tai `Incoming::Cancel`-arvon.
- `Listener::serve`: käsittelee istunnot järjestyksessä; samanaikaiset istunnot ohjataan yhtenäisesti `anydb_net::CoreServer`-palvelimelle.
- `NetCfg`: määrittää kehyskanavat, TLS:n, `TlsMode`-tilan, peruutusrreitityksen, käynnistysaikakatkaisun sekä `TCP_NODELAY`-asetuksen (oletusarvoisesti käytössä); `tcp_defer_accept`, `keep_alive` ja `tcp_user_timeout` vastaavat vastaavasti `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ja `TCP_USER_TIMEOUT`-asetuksia, ja ne ovat oletusarvoisesti kaikki poissa käytöstä – jos taustajärjestelmä ei tue jotakin asetusta, siitä kirjataan vain vianmääritystietoa ilman yhteydenottamisen keskeyttämistä; `effective_tls_mode` ilmoittaa todellisesti voimassa olevan toimintatavan.
- Kuuntelija ei aseta `SO_RCVBUF`/`SO_SNDBUF`-asetuksia; vastaanotto- ja lähetyspuskurit jätetään ytimen automaattiseen optimointiin.

### Istunnot

- `Conn::read_startup`: lukee käynnistyspaketin.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tyyppimerkityt kehysten I/O-toiminnot.
- `PgStream::buffered_in`: puskuroitujen mutta vielä käsittelemättömien pyyntötavujen määrä.
- `PgStream::pending_out`: tyhjennystä odottavien vastaustavujen määrä.
- `Conn::into_idle` / `Conn::from_idle`: poimii ja palauttaa tyhjennetyn yhteyden tilan; jos lähetys- tai vastaanottopuskurissa on vielä jäljellä dataa, `PgStream::into_idle` palauttaa `Error::IdleWouldBlock`-virheen.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: selkokielinen, sekamoodi ja pakollinen TLS; `Require` hylkää selkokielisen käynnistyksen ja kääntää sen SQLSTATE-koodiksi `28000`.
- `TlsSource::pem` / `der`: varmenteen lähde, joka tukee PEM-tiedostoja tai ajoaikana luotuja DER-muotoisia varmenteita.
- `TlsAcceptorSlot::new` / `with_pool`: Luo tälle ydinkerrokselle TLS-vastaanottajan; puskupudotin on jaettu.
- `TlsAcceptorSlot::reload` / `install`: Uudelleenlataa tai vaihda varmenteet.
- `TlsAcceptorSlot::arm_reload`: Kun SIGHUP-signal vastaanotetaan, varmennukset korvataan automaattisesti lämpimänä.

### Peruutus ja sammutus

- `CancelReq`: Kiertoisen koon POD, joka sisältää pidin, salasan pituuden ja 256 tavun salasanpuskuri; `new` validoi 4–256 tavua, `secret_slice` palauttaa voimassa olevan etuosan.
- `CancelHub::new`: Luo lukovapaan saapuvapostilaatikon jokaiselle ydinkerrokselle.
- `CancelHub::pid_for` / `owner_of` / `route`: Jaa, paikanna ja reititä koko `CancelReq`-viesti pidin mukaan; `route_u32` yhteensopiva vanhempien nollasalasan kutsujen kanssa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Rekisteröi istunto tälle ydinkerrokselle; validointi suoritetaan vakioajassa; merkinnässä säilytetään vain 16 tavun MAC; `register_u32` yhteensopiva vanhempien kutsujen kanssa.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Statusvapaana johda `CancelKey` `pid`-, `conn_epoch`- ja protokollaversion perusteella; varattomissa istunnoissa ei tarvitse säilyttää salasanaa.
- `is_ktls_close_notify`: Tunnista `EIO` kTLS-tallenteen rajalla.
- `serve_cancel`: Käsittele peruutuspyyntö istunnon ydinkerroksella; validointivirhe ei aiheuta `AbortToken`ia.
- `Shutdown`: Kloonaa jaettu SIGINT/SIGTERM-lukitus ja sammutuslajitus; `wait` estyy tapahtumajohtoisesti, `trigger` käynnistää manuaalisesti.

### Asiakas

- `connect_tcp`: Happy Eyeballs v2; ratkaise ensin isännänimi dual-stack-tuen vuoksi, sitten vuorota yhteydet.
- `connect_uds`: Yhdistä paikallinen pistorasi.
- `dial`: Valitse tasaisesti `Endpoint`in perusteella.
- `ReplCfg`, `PgReplClient`: Käynnistetään `replication=database`-tilalla, SCRAM-SHA-256-todennustaan; valinnainen käyttäjätilan TLS (ilman avaimenpoimintaa); `start_replication` lähettää `START_REPLICATION`in ja kuluttaa `CopyBothResponse`in saakka, jonka jälkeen vaihdetaan `XLogData`-, `PrimaryKeepalive`- ja `StandbyStatusUpdate`-viestejä; `stream_mut` mahdollistaa muiden replikointikomentojen käyttää samaa kehyskanavaa.

## Suunnittelun huiput

Lukupuskurit vuokrataan `BufPool`ista: ensimmäinen lohko on kiinteästi 4 KiB; jos kehys saapuu yhden tai kahden lukemisen aikana, se lainataan suoraan ilman kehyksikohtaista kopiointia. Puskupudotimon 64 KiB rajan ylittävät kehykset palautetaan kasan muistialueelle, jonka kapasiteetti kaksinkertaistuu nykyisen koon mukaan; lukujen tasapainotettu monimorfismi on O(n); täydellisen kulutuksen jälkeen 4 lukulohkoa ylittävät puskurit vapautetaan. Kirjoituspuskurit palautetaan heti purkamisen jälkeen; varattomilla yhteyksillä ei säily käyttäjätilan puskureita.

Kirjoitukset käsitellään kehyksittäin. Kun erä ylittää ensimmäisen segmentin kapasiteetin, avataan toinen segmentti sen sijaan, että ensimmäinen segmentti kopioidaan suurempaan puskuriin; purkutoimenpide siirtää molemmat segmentit yhden `writev`-kutsun läpi `hio_buf::IoPair`-rakenteen kautta, joten putkitetut vastaavat tarvitsevat tyypillisesti vain yhden järjestelmäohjauksen.

TLS-asetukset pidetään rustluksissa `Arc`-rakenteella — tämä on tämän cratein ainoa jaettu raja; yhteyden luomisesta alkaen jokainen ydin säilyttää vain `Rc<TlsAcceptor>`in ja `Rc<BufPool>`in.

Peruutuspyynnöt voivat osua mihin tahansa ydin; `CancelHub` valitsee saapuvapostilaatikon pelkästään pidin perusteella, ilman lukitusten käyttöönottoa. Kohdeydin validoi 16 tavun MAC:n tai johdetun avaimen vakioaikavertailulla ja ilmoittaa istunnolle vasta, kun validointi on onnistunut, kyseisen ydin `AbortSource`-istuttimen kautta.

Suora TLS tutkii yhden tavun `MSG_PEEK`-lippua käyttäen ilman vastaanotopuskuriin koskemista; kättely-, todennustus- ja replikointikehykset kaikki hyödyntävät samaa `PgStream`ia ja ydinkohtaista puskupudotinta.

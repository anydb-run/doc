# anydb_pg_net

anydb:n verkkopääsykerros: jokainen hio-työydin kuuntelee itsenäisesti TCP- ja Unix-domain-socketeja, suorittaa PostgreSQL-käynnistyksen neuvottelun ja TLS-päivityksen sekä tarjoaa uudelleenkäytettäviä kehystettyjä virtauksia, ydinten välisen peruutusten reitityksen ja sulavan sammutuksen.

Yhden ytimen aikakäyttöympäristö, joka perustuu [hio](https://atomgit.com/net3/hio) -kirjastoon; kuumat tietopolut eivät jaa tilaa säikeiden välillä. Sammutus käynnistyy signaaliseurannoilla ja nollapuskurilla toteutetulla sulkemisilmoituksella – säännöllistä kyselyä ei käytetä.

## Ominaisuudet

- Jokainen ydin kuuntelee samaa TCP-osoitetta `bind_reused`-toiminnolla; ydin jakaa yhteydet ydinkohtaisille jonoille. Sama käyttöliittymä tukee myös paikallisia soketteja muodossa `/tmp/.s.PGSQL.<port>`.
- Käynnistyspaketti hyväksyy minkä tahansa aliversion pääversiosta 3; aliveriot 3.2:n yläpuolella välitetään palvelimelle varahallintaa varten, jolloin palvelin lähettää `NegotiateProtocolVersion`. Siirtokerros ei hylkää yhteyttä etuajassa.
- `SSLRequest` päivittyy paikan päällä [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) -kirjastoon; yhteydet käyttävät samaa ydinkohtaista `NetCore::shared_pool()`-puskuripoolia.
- Kun ensimmäinen tavu on `0x16`, käytössä on suora TLS (`sslnegotiation=direct`): ensin tehdään esikatselu, jotta tavut pysyvät ytimen vastaanottojonossa; TLS-kerros lukee ClientHello:n suoraan ilman etuliitteen yhdistelyä tai `SSLRequest`-viestin odotusta.
- Kun `hio`-kirjaston `tls`-ominaisuus on käytössä, liikenne kulkee kTLS:n kautta: kun käsittely on valmis, liikenneavaimet luovutetaan ytimelle ja käyttäjätilan TLS-tila nollataan; ytimen raportoima `-EIO` merkintöjen rajoilla (kumppanin `close_notify`) normalisoidaan siistiksi EOF:ksi.
- `NetCfg::tls_mode` tarjoaa tilat `Disabled`, `Allow` ja `Require`: kun varmennetta ei ole määritetty, `Allow` alenee tilaan `Disabled`, mikä mahdollistaa nollavarmenteisen käynnistyksen; `Require` palauttaa SQLSTATE-koodin `28000` tekstimuotoiselle `StartupMessage`-viestille.
- TLS-varmenteet vaihdetaan kuumana ydinkohtaisesti `TlsAcceptorSlot`-toiminnolla; SIGHUP käynnistää tiedoston uudelleenluku, kun taas kesken olevat käsittelyt jatkuvat vanhalla varmenteella.
- `PgStream` lainaa 4 KiB:n lohkon puskuripoolista vain ensimmäisen lukukerran yhteydessä; tavallisia kehyksiä ei kopioida. Joutilaisuuden aikana lukemis- tai kirjoituspuskureita ei pidetä; joutilaisuusodotus ympäröi ainoastaan `AsyncReadable::readable()`-toimintoa, eikä aikakatkaisu peruuta kesken olevaa `io.read`-operaatiota.
- Sekä tekstimuotoisia että kTLS-yhteyksiä voidaan kuivata tilaan `IdleState` `into_idle`-toiminnolla ja pysäyttää `hio::idle::IdleTcpSet`-rakenteeseen; `from_idle` jatkaa seuraavia lukemisia ja palauttaa `WouldBlock`-virheen, jos puskuroituja tavuja on jäljellä. Ensimmäinen tekstimuotoinen lukeminen kulkee `recv_managed()`-toiminnon kautta.
- `CancelHub` ohjeistaa `CancelReq`-viestin istunnon ydintä varten `pid % core_cnt`-lausekkeella; `CancelRegistry` säilyttää vain 16 tavun avaimellinen MAC, ja `derive_cancel_secret` johtaa avaimet tilattomasti `pid`:stä, yhteyssukupolvesta ja protokollaversiosta.
- `Shutdown` herätetään `watch_shutdown_with`-funktiolla ja `hio::chan`-kanavan sulkeutumisen levittämisellä; `wait()` ei käytä pollausväliä.
- Asiakasohjelma yhdistää `connect_tcp`- (Happy Eyeballs v2) ja `connect_uds`-sovitukset; `PgReplClient` tarjoaa ulospäin suuntautuvia loogisen replikoinnin yhteyksiä.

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
    // Kirjoittaa vastauksen välittömästi, kun lukuja ei ole odottamassa, välttääkseen viivästyneen ACK:n.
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

Moniydinajentojen tapauksessa käytä `#[hio::main(core_cnt = 2, mode = "each")]`-attribuuttia; jokainen ydin suorittaa saman sitomislogiikan osoitteen jakamiseksi. Katso `examples/echo.rs`-tiedostosta täydellinen esimerkki.

## API

### Kuuntelu

- `Listener::bind_tcp`: sitoo TCP-yhteyden `bind_reused`-metodilla; useampi ydin voi sitoa saman osoitteen.
- `Listener::bind_uds`: sitoo Unix-domain-kaapelin; `uds_path(port)` palauttaa PostgreSQLin oletuspolun.
- `Listener::accept`: hyväksyy yhteyden ja suorittaa tarvittaessa `SSLRequest`/TLS-neuvottelut, palauttaen joko `Incoming::Conn`- tai `Incoming::Cancel`-arvon.
- `Listener::serve`: käsittelee jokaisen istunnon suorassa koodissa; samanaikaiset istunnot ohjataan tasaisesti `anydb_net::CoreServer`-toteutukseen.
- `NetCfg`: määrittää ruutukanavat, TLS:n, `TlsMode`, peruutusreitityksen, käynnistysaikakatkaisun ja `TCP_NODELAY` (oletusarvoltaan käytössä); `tcp_defer_accept`, `keep_alive` ja `tcp_user_timeout` vastaavat vastaavasti kohteita `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ja `TCP_USER_TIMEOUT`, ja kaikki ovat oletusarvoltaan pois päältä—jos taustajärjestelmä ei tue jotakin asetusta, siitä kirjataan debug-loki keskeyttämättä hyväksyntöjä; `effective_tls_mode` ilmoittaa todellisen toimeenpanopolitiikan.
- Kuuntelijat eivät aseta `SO_RCVBUF`/`SO_SNDBUF`-parametreja; vastaanotto- ja lähetyspuskurit jätetään ytimen automaattisen säätelyn varaan.

### Istunnot

- `Conn::read_startup`: lukee käynnistyspaketin.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tyypitetyt ruutujen syöttö- ja lähetystoiminnot.
- `PgStream::buffered_in`: pyyntöbaittien määrä, jotka on puskuroitu mutta joita ei ole vielä käsitelty.
- `PgStream::pending_out`: vastausbaittien määrä, jotka odottavat tyhjennystä.
- `Conn::into_idle` / `Conn::from_idle`: joutilaan yhteyden purkaminen ja palauttaminen; `PgStream::into_idle` palauttaa `Error::IdleWouldBlock`-virheen, jos lähetys- tai vastaanottopuskureita on vielä jäljellä.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: salaamaton yhteys, sekayhteys ja pakotettu TLS; `Require` torjuu salaamattoman käynnistyksen ja vastaa virhekoodia `28000`.
- `TlsSource::pem` / `der`: varmenteen lähde, joka tukee PEM-tiedostoja tai ajoaikana luotuja DER-muotoisia varmenteita.
- `TlsAcceptorSlot::new` / `with_pool`: luo tämän ytimen hyväksyjän, jaetaan puskuripooli.
- `TlsAcceptorSlot::reload` / `install`: lataa varmenne uudelleen tai korvaa se.
- `TlsAcceptorSlot::arm_reload`: automaattinen kuumakorvaus SIGHUP-signaalilla.

### Peruutus ja sammutus

- `CancelReq`: kiinteäkokoinen POD, joka sisältää prosessin tunnuksen, avaimen pituuden ja 256 baitin avainpuskurin; `new` tarkistaa, että pituus on 4–256 baittia, ja `secret_slice` palauttaa pätevän etuliitteen.
- `CancelHub::new`: luo lukituksettomat saapuvat jonot jokaiselle ytimelle.
- `CancelHub::pid_for` / `owner_of` / `route`: allokoi, paikantaa ja reitittää kokonaisen `CancelReq`-pyynnön prosessin tunnuksen perusteella; `route_u32` on yhteensopiva vanhempien nolla-avaimisten kutsujen kanssa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: rekisteröi istunnon tälle ytimelle vakioajassa toteutettavalla tarkistuksella; tietueet tallentavat vain 16 baitin MAC-arvon; `register_u32` on yhteensopiva vanhempien kutsujen kanssa.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: johtaa tilattomasti `CancelKey`-avaimen prosessin tunnuksesta, `conn_epoch`-arvosta ja protokollaversiosta; joutilaat istunnot eivät tarvitse avainten tallentamista.
- `is_ktls_close_notify`: havaitsee `EIO`-virheen kTLS-tallennusyksiköiden rajapinnoilla.
- `serve_cancel`: käsittelee peruutuspyynnöt siinä ytimessä, jossa istunto sijaitsee; tarkistusvirheet eivät käynnistä `AbortToken`-toimea.
- `Shutdown`: kloonaa jaetun SIGINT/SIGTERM-lukon ja sammutusviestin; `wait` pysähtyy tapahtumavetoisesti, ja `trigger` käynnistää toimen manuaalisesti.

### Asiakas

- `connect_tcp`: Happy Eyeballs v2 – ratkaisee isännän nimen ensin kaksipinoisen verkon osalta, sitten vuorottelee yhteyksiä.
- `connect_uds`: muodostaa yhteyden paikalliseen pistorasiaan.
- `dial`: valitsee tasaisesti `Endpoint`-parametrin perusteella.
- `ReplCfg`, `PgReplClient`: aloitus `replication=database`-moodilla, SCRAM-SHA-256-tunnistautuminen, valinnainen käyttäjätilan TLS (ilman avaimen noutoa); `start_replication` lähettää `START_REPLICATION`-kutsun ja kuluttaa yhden `CopyBothResponse`-vastauksen, jonka jälkeen se vaihtaa `XLogData`-, `PrimaryKeepalive`- ja `StandbyStatusUpdate`-viestejä; `stream_mut` mahdollistaa muiden replikointikomentojen käyttää samaa ruutukanavaa uudelleen.

## Suunnittelun keskeiset piirteet

Lukupuskurit vuokrataan `BufPool`-resurssista: ensimmäinen lohko on kiinteästi 4 KiB:n kokoinen, ja kun ruutu saapuu yhden tai kahden lukukerran sisällä, se lainataan suoraan ilman ruutukohtaista kopiointia. Yli 64 KiB:n poolirajan ylittävät ruudut siirtyvät käyttämään pinonpuskuria, jonka kapasiteetti kaksinkertaistuu nykyisen koon perusteella ja joiden lukutoiminnot vievät amortisoituna O(n) aikaa; täydellisen kulutuksen jälkeen yli neljän lukulohkon kokoiset puskurit vapautetaan. Kirjoituspuskurit palautetaan välittömästi tyhjennyksen jälkeen, ja joutilaat yhteydet eivät pidä käyttäjätilan puskureita.

Kirjoitukset niputetaan ruutukohtaisesti. Kun nippu ylittää ensimmäisen segmentin kapasiteetin, toinen segmentti avataan sen sijaan, että koko ensimmäinen segmentti kopioitaisiin suurempaan puskuriin; tyhjennys luovuttaa molemmat segmentit yhdelle `writev`-kutsulle `hio_buf::IoPair`-rajan kautta, joten putkitetut vastaukset tuottavat tyypillisesti yhden järjestelmäkäytön.

TLS-asetukset säilytetään rustlsin sisällä `Arc`-viittauksen takana — tämä on ainoa jaettu rajapinta tässä moduulissa; yhteyden muodostamisen jälkeen jokainen ydin säilyttää vain `Rc<TlsAcceptor>`- ja `Rc<BufPool>`-viittaukset.

Peruutuspyyntöjä voi saapua mille tahansa ytimelle; `CancelHub` valitsee postilaatikon pelkän pid:n perusteella ilman lukkoja. Kohdeytin tarkistaa 16 tavun MAC-koodin tai johdetun avaimen vakioajassa toteutettavalla vertailulla, ja vasta tarkistuksen jälkeen kyseisen ytimen `AbortSource` ilmoittaa istunnolle.

Suora TLS käyttää `MSG_PEEK`-lippua yhden tavun tutkimiseen kuluttamatta vastaanottotukkoa; kädessäpysyntä, tunnistautuminen ja replikointiruudut käyttävät samaa `PgStream`-virtaa sekä ydinkohtaisia puskuriresursseja.

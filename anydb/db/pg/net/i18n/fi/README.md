# anydb_pg_net

anydb:n verkkopääsykerros: jokainen hio-työydin kuuntelee itsenäisesti TCP- ja Unix-domain-soketteja, suorittaa PostgreSQL-aloitusneuvottelun ja TLS-päivityksen sekä tarjoaa kierrätettävän pakkauksenjakovirran, ydinten välisen peruutusreitityksen ja siistynyt sulkeutumisen.

[hio](https://atomgit.com/net3/hio) -pohjainen yhden ytimen ajoaika: kuumat reitit eivät jaa tilaa säikeiden välillä. Sulkeutuminen ajaa signaalin watch-mekanismin ja nollapuskurisen sulkeutumisbroadcastin, eikä kausittuja kyselyitä ole.

## Ominaisuudet

- Jokainen ydin kuuntelee samaa TCP-osoitetta `bind_reused`-ominaisuudella, ja ydin jakaa yhteydet ytimien vakoille; sama rajapinta tukee myös `/tmp/.s.PGSQL.<port>` -muotoisia paikallisia soketteja.
- Aloituspaketti hyväksyy pääversion 3 minkä tahansa aliversion; aliversiot, jotka ovat korkeampia kuin 3.2, ohjataan palvelimelle takaisinvetoon, ja se lähettää `NegotiateProtocolVersion`-viestin. Siirto-okerros ei hylkää niitä etukäteen.
- `SSLRequest` päivitetään paikan päällä [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) -toteutukseksi, ja yhteys käyttää tämän ytimen `NetCore::shared_pool()` -puskurialuetta.
- Kun ensimmäinen tavu on `0x16`, yhteys käsitellään suorana TLS-yhteytenä (`sslnegotiation=direct`): ensin tehdään peek-tunnistus, tavut jäävät ytimen vastaanottojonoon, ja TLS-kerros lukee ClientHelon suoraan ilman etuliitteen yhdistelyä tai `SSLRequest`-viestin odottamista.
- Kun `hio`-ominaisuuden `tls`-tuki on käytössä, siirretään kTLS:ään: käsittelyllä valmistaessa salausavain luovutetaan ytimelle, ja käyttäjätilan TLS-tila nollataan. Ytimen merkintöjen rajalla ilmoittama `-EIO` (etäpään `close_notify`) normalisoidaan tavalliseksi EOF:ksi.
- `NetCfg::tls_mode` tarjoaa tilat `Disabled`, `Allow` ja `Require`: jos varmenteita ei ole määritetty, `Allow` palautuu tilaan `Disabled`, joten palvelin voidaan käynnistää ilman varmenteita; `Require` palauttaa selkokieliselle `StartupMessage`-viestille SQLSTATE-koodin `28000`.
- TLS-varmenteet voidaan vaihtaa kuumana yhdellä ytimellä `TlsAcceptorSlot`-ominaisuuden avulla. SIGHUP käynnistää tiedostojen uudelleenlatauksen, ja kesken olevat käsittelyt jatkavat vanhoilla varmenteilla.
- `PgStream` vuokraa 4 KiB:n lohkon puskurialueelta vasta ensimmäisen lukan yhteydessä, eikä tavallisia paketteja kopioida. Tyhjäkäynnillä se ei pidä hallussaan luku- tai kirjoituspuskureita, ja odotus rajoittuu `AsyncReadable::readable()`-kutsuun; aikakatkaisu ei peruuta kesken olevaa `io.read`-operaatiota.
- Selkokielisiä ja kTLS-yhteyksiä voidaan kuivata `into_idle`-operaatiolla tilaan `IdleState` ja parkkeerata `hio::idle::IdleTcpSet` -joukkoon. `from_idle` palauttaa yhteyden jatkolukemiseen; jos puskurissa on vielä tavuja, palautetaan `WouldBlock`. Selkokielinen ensimmäinen luku käyttää `recv_managed()`-operaatiota.
- `CancelHub` reitittää `CancelReq`-viestit istunnon ytimeen kaavalla `pid % core_cnt`; `CancelRegistry` säilyttää vain 16 tavun avainistetun MAC-arvon, ja `derive_cancel_secret` voi tuottaa tilattoman avaimen `pid`:n, yhteyden sukupolven ja protokollaversion perusteella.
- `Shutdown` herää `watch_shutdown_with`- ja `hio::chan`-sulkeutumisbroadcasteista, eikä `wait()` käytä kyselyjaksoa.
- Asiakkaat käyttävät yhtenäisesti `connect_tcp` (Happy Eyeballs v2) - ja `connect_uds`-operaatioita yhteyden muodostamiseen; `PgReplClient` tarjoaa lähtevän loogisen kopioinnin yhteyden.

## Käyttö

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Kaikki protokollapaketit aloituspaketin echo-vastauksen jälkeen.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Jos luettavia pyyntöjä ei ole, data kirjoitetaan välittömästi takaisin viiveisen ACK:n välttämiseksi.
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

Moniydinkäytössä käytetään `#[hio::main(core_cnt = 2, mode = "each")]`-annotaatiota; jokainen ydin suorittaa saman kiinnityksen logiikan, jolloin osoite voidaan kierrättää. Täydellinen esimerkki on tiedostossa `examples/echo.rs`.

## Rajapinnat

### Kuuntelu

- `Listener::bind_tcp`: kiinnittää TCP:n `bind_reused`-ominaisuudella; useat ytimet voivat kiinnittyä samaan osoitteeseen.
- `Listener::bind_uds`: kiinnittää Unix-domain-soketin; `uds_path(port)` antaa PostgreSQL:n oletuspolun.
- `Listener::accept`: hyväksyy yhteyden ja suorittaa tarvittaessa `SSLRequest`-/TLS-neuvottelun; palauttaa `Incoming::Conn`- tai `Incoming::Cancel`-arvon.
- `Listener::serve`: käsittelee jokaisen istunnon inline-tilassa; samanaikaiset istunnot ohjataan yhtenäisesti `anydb_net::CoreServer`-sääntelijälle.
- `NetCfg`: määrittää pakettikanavan, TLS:n, `TlsMode`-tilan, peruutusreitityksen, aloituksen aikarajan ja `TCP_NODELAY`-asetuksen (oletusarvoisesti käytössä). `tcp_defer_accept`, `keep_alive` ja `tcp_user_timeout` vastaavat vastaavasti `TCP_DEFER_ACCEPT`-, `TCP_KEEP*`- ja `TCP_USER_TIMEOUT`-asetuksia; ne ovat oletusarvoisesti pois päältä, ja jos alusta ei tue niitä, niistä kirjoitetaan vain debug-logeja ilman vastaanoton keskeyttämistä. `effective_tls_mode` kertoo käytännössä toteutetun TLS-strategian.
- Kuuntelija ei aseta `SO_RCVBUF`-/`SO_SNDBUF`-arvoja, vaan jättää vastaanotto- ja lähetyspuskurit ytimen automaattisen säätelyn varaan.

### Istunnot

- `Conn::read_startup`: lukee aloituspaketin.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tyypitetyt pakettien luku- ja kirjoitusoperaatiot.
- `PgStream::buffered_in`: puskuroitujen mutta käyttämättömien pyyntötavujen määrä.
- `PgStream::pending_out`: flushia odottavien vastaustavujen määrä.
- `Conn::into_idle` / `Conn::from_idle`: tyhjäkäyntiyhteyden kuivaus ja palautus; `PgStream::into_idle` palauttaa `Error::IdleWouldBlock`-virheen, jos vastaanotto- tai lähetyspuskureita on vielä jäljellä.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: selkokielinen, sekasortoinen ja pakollinen TLS; `Require` hylkää selkokielisen aloituksen ja vastaa SQLSTATE-koodilla `28000`.
- `TlsSource::pem` / `der`: Sertifikaatin lähde; tukee PEM-tiedostoja tai ajoaikana generoituja DER-tiedostoja.
- `TlsAcceptorSlot::new` / `with_pool`: Luo tämän ytimen acceptorin ja jakaa puskuripoolin.
- `TlsAcceptorSlot::reload` / `install`: Lue sertifikaatti uudelleen tai korvaa se.
- `TlsAcceptorSlot::arm_reload`: SIGHUP käynnistää automaattisen kuumakorvauksen.

### Peruutukset ja sammutus

- `CancelReq`: Kiinteäkokoinen POD, joka sisältää pid:n, avaimen pituuden ja 256 tavun avainpuskurin; `new` tarkistaa 4–256 tavun pituuden, ja `secret_slice` ottaa voimassa olevan etuliitteen.
- `CancelHub::new`: Luo jokaiselle ytimelle lukittoman vastaanottolaatikon.
- `CancelHub::pid_for` / `owner_of` / `route`: Määritä, paikanna ja reititä täydellinen `CancelReq` pid:n perusteella; `route_u32` on yhteensopiva vanhojen ilman avainta tehtyjen kutsujen kanssa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Rekisteröi tämän ytimen istunto ja suorita vakioajoinen tarkistus; merkintä tallentaa vain 16 tavun MAC:n; `register_u32` on yhteensopiva vanhojen kutsujen kanssa.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Johda tilattomasti `CancelKey` `pid:n`, `conn_epoch:n` ja protokollaversion perusteella; joutilaat istunnot eivät tarvitse avainten tallentamista.
- `is_ktls_close_notify`: Tunnistaa kTLS-tallenteiden rajat osoittavan `EIO`:n.
- `serve_cancel`: Käsittele peruutuspyynnöt istunnon ytimellä; epäonnistunut tarkistus ei käynnistä `AbortToken`-ilmoitusta.
- `Shutdown`: Kloonaa jaetut SIGINT/SIGTERM-lukitukset ja sammutuslähetys; `wait` odottaa tapahtumavetoisesti, ja `trigger` käynnistää manuaalisesti.

### Asiakas

- `connect_tcp`: Happy Eyeballs v2, jossa nimi ensin ratkaistaan kaksipinoisesti ja yhteydet kilpailevat vuorottelemalla.
- `connect_uds`: Yhteyden muodostaminen paikalliseen pistorasiaan.
- `dial`: Valinta yhdistetysti `Endpoint`-määritteen perusteella.
- `ReplCfg`, `PgReplClient`: Käynnistyy parametrilla `replication=database` ja käyttää SCRAM-SHA-256-tunnistautumista; käyttäjätilan TLS on valinnainen (avainten poiminta ei ole käytössä); `start_replication` lähettää `START_REPLICATION`-käsikytkeen ja kuluttaa syötettä `CopyBothResponse`:een asti, minkä jälkeen välitetään `XLogData`, `PrimaryKeepalive` ja `StandbyStatusUpdate`; `stream_mut` mahdollistaa muiden replikointikomentojen käyttää samaa kehyskanavaa.

## Suunnittelun keskeiset kohdat

Lukupuskurit vuokrataan `BufPool`-poolista: ensimmäinen lohko on kiinteästi 4 KiB, ja kun kehys saapuu yhden tai kahden lukuoperaation aikana, se lainataan suoraan ilman kehyskohtaista kopiointia. Yli 64 KiB:n poolin rajan ylittävät kehykset siirtyvät pinopuskuriin, jonka kapasiteetti kaksinkertaistetaan nykyisen koon mukaan; lukeminen on amortisoidusti O(n). Kun puskuri on kulutettu kokonaan, yli neljän lukupalkin puskurit vapautetaan; kirjoituspuskurit palautetaan heti flushin jälkeen, eivätkä joutilaat yhteydet käytä käyttäjätilan puskureita.

Kirjoitukset kertyvät erinä kehyksittäin. Kun erä ylittää ensimmäisen osion kapasiteetin, avataan toinen osio, eikä ensimmäistä osiota enää kopioida kokonaan suurempaan puskuriin; flush välittää molemmat osiot `hio_buf::IoPair`-parina yhdelle `writev`-kutsulle, jolloin putkitettu vastaus aiheuttaa yleensä vain yhden järjestelmäkutsun.

TLS-konfiguraation pitää rustls `Arc`-viittauksella, mikä on tämän crate:n ainoa jaettu rajapinta; yhteyden muodostamisen jälkeen kukin ydin säilyttää vain `Rc<TlsAcceptor>`- ja `Rc<BufPool>`-viittaukset.

Peruutuspyynnöt voivat kohdistua mille tahansa ytimelle; `CancelHub` valitsee vastaanottolaatikon vain pid:n perusteella ilman lukkoja. Kohdeydin tarkistaa 16 tavun MAC:n tai johdetun avaimen vakioajoisella vertailulla, ja vasta hyväksynnän jälkeen tämän ytimen `AbortSource` ilmoittaa asiasta istunnolle.

Suoraan TLS:iin käytetään `MSG_PEEK`-merkintää ainoastaan yhden tavun tutkimiseen kuluttamatta vastaanottojonon dataa; kätisotku, tunnistautuminen ja replikointikehykset käyttävät samaa `PgStream`-kanavaa sekä ydinperusteista puskuripoolia.

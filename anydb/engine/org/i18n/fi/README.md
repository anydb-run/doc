# AnyDB-organisaatiorekisteri

Organisaatiot on jaettu moottorien yli. Järjestelmähakemisto yhdistää luotettavat lähteet ja lähteiden sisäiset sidonnan tunnuksen organisaation tunnuksiin. Erilaiset lähteet voivat käyttää samoja sidonnan tunnuksia. Liikejärjestelmät pitävät omat jäsenet, hankkeet ja maksusuhteensa.

## Organisaation tila

`TiKvOrgStore::set_org_suspended` päivittää vain organisaation päätietueen. Kirjautuminen, yhteyskäyttöoikeus, käyttäjasidonta ja tietokannan luonti käyttävät uudelleen `OrgMeta::check_engine`-metodia, joka tarkistaa ensin organisaation käytettävyyden ja sitten moottorin oikeudet. Organisaation palautuksessa erikseen poistetuista käytöstä olleet moottorit ja kirjautumiset säilyvät. Organisaation luomisen uudelleenyritys ei nollaa tilaa.

Organisaation pysäyttäminen kirjoittaa yhden tietueen; toistuva asetus ei kirjoita mitään. Työydin katkaisee vanhat yhteydet organisaation tunnuksen ja ensimmäisen käyttöönoton aikaleiman perusteella pysäytystapahtuman vastaanotettua. Valvovien yhteyksien herättäessä samaa aikaleimaa käytetään. Pysäytys ja palautus käsitellään erikseen myös samassa ilmoituspakkaessa; myöhästynyt pysäytysilmoitus ei saa katkaista palautuksen jälkeen uudelleen autentikoitua yhteyttä. Tavanomaista kyselyä varten ei tarvitse hakea organisaatiotietoa takaisin.

Kun hallinnointikomento palautuu, organisaation tila on commitoitu. Solmujen välinen yhteyden katkaisu riippuu silti ilmoituksen toimittamisesta. Eriyksellisesti käyttöönotettujen strategian ja käytön lukutilit on kumottava erikseen.

## Tietokannan luominen

`TiKvOrgStore::create_db` poistaa päällekkäisyydet lähteen, organisaation, nimiavaruuden ja lipun tunnuksen perusteella. Näyttönimi on yksilöllinen organisaation, tilan ja moottorin välillä. Moottori asettaa resurssit idempotentisti `DbEngine`-rajapinnan kautta, ja järjestelmähakemisto julkaisee viimeisenä omistetun käyttäjän ja kirjautumisen. Yhteyden katkeamisen jälkeen toistetaan samat parametrit ja tarkistusmerkkijono. Uudelleensuoritus ei nollaa salasanaa eikä palauta kumottuja oikeuksia.

Fyysinen tietokannannimi ja oletuskirjautuminen nimeetään muodossa `db_<tunnus>`. Valkeyn logiinen tietokannunnus vaikuttaa vain kyseisen tietokannan avainväliin; logiisen tietokannan vaihtaminen ei muuta organisaatiota, tietokannuntnusta tai laskutuksen käyttäjää. Tavanomaiset liiketoimintakyselyt eivät ratkaise resurseja näyttönimen perusteella.

## Kahden kirjautumisen sidonta samaan käyttäjään

Hallintiohjelma suodattaa ensin, varmistaen että molemmat kirjautumiset kuuluvat nykyiseen organisaatioon. Seuraavassa esimerkissä Valkey-kirjautuminen sidotaan olemassa olevaan PostgreSQL-kirjautumiseen ennen yhteyden avaamista. Täysi esimerkki: `examples/bind_user.rs`.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- Kun argumenttina annetaan `None`, sitomaton kirjautuminen saa uuden käyttäjätunnuksen. Kun annetaan lähteen kirjautuminen, lähteen on oltava jo sidottu. Molemmille kirjautumisille on oltava kirjautumisoikeus. Toistuva sidonta palauttaa alkuperäisen numeron, ja muutos toiseen käyttäjään epäonnistuu.
- Hallinnointitietokannalle siirretään organisaation tunnus ja `owner.get()`. Roolin tunnus on voimassa vain moottorin sisällä; sama nimi tai numero ei vakuuta, että kyseessä on sama käyttäjä. Jos vanha kirjautuminen on sitomaton, käytetään vain oletusryhmää.
- `TiKvOrgStore::bind_user` palauttaa käyttäjätunnuksen ja valinnaisen commit-ajanleiman. Kirjoittaessa kirjautumiskeskitietokannan on mitätöitävää. Toimittaessa PostgreSQL-isännän `EngineCtx::bind_user`-rajapinnassa ilmoitetaan rekisteröidylle kirjautumiskeskitietokannalle. Kirjautunut istunto täytyy uudelleenautentikoida saadakseen uuden identiteetin.
- Käyttäjätunnus säilytetään kirjautumistietueen mukana TiKV:ssä. Tällä hetkellä sidonnalle täytyy kutsua Rust-rajapintaa. Strategiaa ja käyttöä voidaan hakea `hivk`:llä tai `valkey-cli`:llä.

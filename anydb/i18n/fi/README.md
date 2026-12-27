<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/mobile.24.svg" width="100%" alt="Klikkaa ja kokeile AnyDB:ä – hajautettua moniprotokollatietokantaa" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB on kokonaan Rust-kielillä kirjoitettu moniprotokollatietokanta, joka perustuu yhtenäiseen avain–arvo-tallennusrakenteeseen, yhteisiin lukitusvapaaseen yksiydinajonaikakenttään ja paikalliseen tiheään tallennusmoottoriin.

Se yhdistää useat protokollat yhtenäisen tallennusmoottorin, monivuokraaja- ja käyttömittausrakenteiden päälle, joten erillisiä instansseja ei tarvitse ylläpitää eri moottoreille. Skaalaus on suhdetoimintainen, ja miljoonia odottavia yhteyksiä voidaan kuivata ja pitää valmiustilassa.

Paitsi itsenäisenä pääpäänä toimiminen, AnyDB voidaan kiinnittää suoraan olemassa olevan PostgreSQL (PG) tai Valkey (Redis) pääpään replikaksi etävaraukseen, luku-analytiikan siirtoon ja inkrementaaliin migraatioon. MariaDB:n ja Oracle:n vastaavat ominaisuudet ovat edelleen tiemallissa.

## Protokollatuki

PostgreSQL ja Valkey ovat oletuksena käytössä palvelimessa, ja niitä voi rajata tarpeen mukaan Cargo-ominaisuuslipuilla. MariaDB ja Oracle eivät kuulu oletusominaisuuksiin, joten ne on otettava käyttöön erikseen. Jokainen protokolla kuuntelee omalla portillaan, ja avain-tila-etuliitteillä eristetään sen omat data-alueet, jolloin yhtä instanssia voi käyttää useassa työtilassa ilman ristejä.

- PostgreSQL (`pg`, oletuksena käytössä, oletusportti `5432`): PostgreSQL 19 -protokolla ja `pgoutput`-pohjainen kaksisuuntainen looginen replikointi.
- Valkey (`valkey`, oletuksena käytössä, oletusportti `6379`): Valkey 9.2 -protokolla (oletus RESP2, päivitys RESP3:een komennolla `HELLO 3`), Lua 5.1/funktiot (oletus RESP2, RESP3 aktivoitu komennolla `setresp(3)`) sekä `PSYNC2`/AOF-replikointi.
- MariaDB (`mariadb`, oletuksena poissa, tiekartta, oletusportti `3306`): MariaDB 13.2 -protokolla ja kaksisuuntainen Binlog-replikointi.
- Oracle (`oracle`, oletuksena poissa, tiekartta, oletusportti `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) -perusteiset semantiikat, TNS-protokolla ja looginen muutosvirta.

Päästä päähän ulottuva regressiontestaus, joka kattaa avoimen lähdekoodin sovellusten ja hallintatyökalujen ydintehtavirtojen yhteensopivuuden, lisätietoa: [compat](https://atomgit.com/anydb/compat).

## Replikat ja etävaraus

Omahtaa protokollien natiivit replikavirrat, AnyDB voi synkronoida dataa replikana ilman, että olemassa olevaa pääpää tai sovelluskoodia tarvitsee muuttaa:

- Etäpoikkeustilanteiden varmuuskopiointi: datakeskusten välisten päämuistien muutosten tilaaminen ja niiden pysyvä tallentaminen yhtenäiseen avain–arvo-tallennusrakenteeseen.
- Luku-analytiikan siirto: käsittele vain lukevat liiketoimintakyselyt, tilastojen vienti ja varauksen haku, jotta lähteeksi toimivan pääpään kuormitus kevenee.
- Kaksisuuntaisten replikaatiolenkkien estäminen ja vaiheittainen siirto: käytä transaktiolähteen tunnisteita estämään replikaatiolenkit, ja tue migraation aikana tuplakirjoituksen vertailua ja siirtökoulutusta.

## Monivuokraus ja hallinta

- Organisaatioiden ja tietokantojen eristys: tukee `u64`-organisaatio- ja `u64`-tietokantatunnisteita. Vapaana oleva organisaatio käyttää vain noin 1 KB metatietoa eikä varaa omia säieitä tai tyhjää aluetta.
- Yhteysjärjestely ja tilan dehydraatio: [hio](https://crates.io/crates/hio) avulla toteutetaan ydinkohtainen sitominen ja lukittomat verkkotapahtumakisat. Irtotilassa olevien yhteyksien tila voidaan dehydrooida ja keskeyttää, jotta muistipohja pysy hallittuna.
- Nelitasoinen aikakatkaisun hallinta: otetaan pienin ei-nollan arvo organisaatio-, tietokanta-, käyttäjä- ja istunnotasojen joukosta aikakatkaisun ylärajaksi, mikä asettaa yhdenmukaisen rajoituksen hidas kyselyille ja pitkille transaktioille.
- Kulutusmittaus ja kustannusjakotapa: kirjaa reaaliajassa luku-, kirjoitus-, laskenta- ja tallennuskulut organisaation, tietokannan ja käyttäjän mukaan, mikä helpottaa monen organisaation laskutussysteemiä rakentamaan.

## Ultra-suuret konteerit ja kiinalaisen kielen segmentointi

- Satojen miljoonien kokoiset astiainerakenteiden tallennus: Valkeyn (Redisin) Hash-, Set-, ZSet-, List-, Stream- ja Bitmap-astiainerakenteet jaetaan versioituiksi aliaivaimiksi ja tallennetaan avain–arvo-tallennusrakenteeseen. Suurten astiainerakenteiden poisto tapahtuu versiojännityksen ja asynkronisen taustasiivouksen avulla, ja blockeerattujen jonojen herätys ohjataan muutosvirran ja ydin- välisten ilmoitusten avulla.
- Kiinalaisen kielen segmentointi ja koko-tekstihaku: SQL:n koko-tekstihaku ja Valkey Search käyttävät molemmat [mcut](https://crates.io/crates/mcut) kiinalaiskielen segmentointiin ja [lexf](https://crates.io/crates/lexf) lemmatointiin käänteisindexin rakentamiseksi.

## Tiemalli: MariaDB ja Oracle

Käyttäjäpohjainen toimitusalue tällä vaiheella sisältää PostgreSQLin, Valkeyn ja jaetut peruskomponentit. MariaDB:n ja Oracle:n protokollat, dialektit, järjestelmäkäynnit, replikaatio ja yhteensopivuussarjat ovat edelleen koodivarastossa ja regressiontestien porttina, mutta ne eivät sisälly oletusjulkaisuun:

- `app/srv`:n ja `app/embed`:n oletus-Cargo-ominaisuudet sisältävät vain `pg`, `valkey`, `builtin_all` ja `pg_abi`; MariaDB- tai Oracle-käännös vaatii `mariadb`- tai `oracle`-ominaisuuden nimenomaisen aktivoimisen.
- Konteerien ja paikallisen kehityksen oletusasetukset asettavat `mariadb.enabled` ja `oracle.enabled` arvoksi `false`; omat integraatioasetukset voivat ottaa ne uudelleen käyttöön.
- Liittyvät tehtäväkortit sijaitsevat hakemistossa `issue/next/` jaettuna luokkiin yhteensopivuussarjat, hallinta, replikaatio, ekosysteemisovellukset ja suorituskyky. Nykyinen päähaara ei vielä ole osoittanut niille erillisiä kehityskanavia.
- `./test.sh` ja `./sh/clippy.sh` käyttävät edelleen `--all-features`-valintaa, joten kummallekin moottorille olemassa olevat testit toimivat edelleen regressiontestien porttina, ei nykysen hyväksymiskriteerinä.

Jotta ne voidaan ottaa uudelleen käyttöön, on ensin käsiteltävä PostgreSQLin, Valkeyn ja jaettujen peruskomponenttien P0/P1-työjärjestyksen tehtävät, toimitettava vähintään yksi toistettava todellisen sovelluksen hyväksymiskriteeri ja varmistettava, etteivät ne vie uudelleen jaettua suorittajaa tai protokollapolkua resurssejaan.

## Moduulin rakenne

- `core/`: protokollasta riippumattomat perustyyppit, aritmeettinen koodaus, tuplejen serialisointi, kokometsän rakenne ja vektorisoitujen lausekkeiden arvonmääritys.
- `net/`: protokollat ylittävät jaetut verkkoperusoskumot ja kuuntelijoiden asennus.
- `kv/`: yhtenäinen tallennusrajapinta (`spi`), tiukka formaatti, paikallinen LSM-moottori, MVCC-transaktiot, sharding-reititys, RPC ja asynkroninen kompressio.
- `engine/`: hakemiston metatiedot, AutoID, indekset, transaktiotallennus, online-DDL, partitiot, kokometsän haku, organisaatioiden hakemistot, käyttömittaukset ja muutoskaappaus.
- `sql/`: SQL-dialekkit, väliesitys, suunnittelun optimointi, suoritin, virtuaalikone ja triggerit.
- `db/pg/`: PostgreSQL-protokolla, syntaksianalyysi, sitominen, verkkopääsy, moottori, järjestelmänäkymät ja looginen replikointi.
- `db/valkey/`: Valkey-protokolla, tallennus, palvelin, replikointi, jonot, Lua, JSON ja haku.
- `db/mariadb/`, `db/oracle/`: tiekartan mukaiset MariaDB- ja Oracle-protokollat ja -implementaatiot.
- `plugin/`: sisäänrakennetut laajennuslisäosat ja PG:n C-ABI-yhteensopiva adapteri.
- `app/`: upotettu ajonaikakenttä, palveluprosessi, hallintarajapinta ja komentorivityökalut.
- `dev/`: testausdopit ja kehitystä tukeva ajonaikakenttä.
- `tests/`: ydin yhteensopivuuden arviointi ja päästä päähän -validointitestaukset.

## Nopea aloitus konteilla

Kloonaa erillinen [AnyDB:n kontineraattorijulkaisun varasto](https://github.com/anydb-run/docker), jotta voit käynnistää paikallisen yksittäisen solmun tai sisäänrakennetun hallintapaneelin kehitysympäristön yhdellä komennolla:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Vähimmäisyksittäisen solmun palvelu (tietojen pysyvä asennus ./data/anydb)
./up.js

# tai käynnistyksen yhdellä komennolla paikallinen kehitysympäristö, joka sisältää salasanattomina pgAdmin 4, phpMyAdmin ja DbGate -hallintapanelit
./dev.js
```

Kiinan mantereella sijaitseville verkoille voi käyttää AtomGit-osoitetta `https://atomgit.com/anydb/docker.git` korvaavana; lisätietoja määritysvaihtoehdoista ja parametreista on [docker](https://atomgit.com/anydb/docker).

## Kääntäminen ja suorittaminen

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testien suorittaminen

Suorita `./test.sh` arkiston juurikansiossa; se aktivoi kaikki ominaisuudet, ajaa tavanomaiset testit ja koostaa epäonnistuneet kohdat. Kehitystyössä `-p` valitsee paketin ja `--test` testiryhmän, jotta vältetään epäolennaisten testien kääntäminen. Loppuun voi lisätä testitapauksen nimen osuuden.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkeyn käyttöoikeus-, komento-, verkko-, putkisto- ja tallennustapaukset sijaitsevat vastaavasti kansioissa `access`, `command`, `network`, `pipeline` ja `storage`. Lisää uudet tapaukset asiaankuuluvaan kansioon ja rekisteröi moduuli tiedostossa `main.rs`. Testit, jotka vaativat erillisen globaalin allokaattorin, käännetään erikseen.

Hallintaliittymällä on oma työtilansa. Suorita `./app/admin/test.sh` tarkistaaksesi paikalliset käyttöoikeudet sekä käytön luku- ja kirjoitusmittaukset. Lisäällä `--all` validoit samalla todellisen tietokannan avaamisen, laskentaryhmän ja mittausprosessin; ensin on kuitenkin koottava `anydbd`.

### Määritykset

Määritystiedostot käyttävät [NestedText](https://nestedtext.org/)-muotoa, jonka [serde_nt](https://crates.io/crates/serde_nt) jäsentää:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: kaikilla moottoreilla jaettavissa oleva avain-tila-etuliite.
- `node_id`: globaalisti yksilöllinen solmun tunnus.
- `auto_create_keyspace`: luodaanko avain-tila automaattisesti, jos sitä ei ole olemassa.
- `worker_core_cnt`: Työydinten määrä. Järjestelmä varaa automaattisesti yhden ylimääräisen infrastruktuuriydin CDC:lle ja GC:lle.
- `admin_listen`: Hallintaliittymän ja valvontamittareiden kuunteluosoite.
- `default_org_timeout`: Uusille organisaatioille oletuksena käytettävä aikakatkaisu millisekunteina (`0` tarkoittaa rajatonta aikaa).
- `tls_mode`: Siirroturvallisuustila; tuetut arvot ovat `disabled`, `allow` ja `require`. Kaksi jälkimmäistä edellyttävät sekä `tls_cert`:n että `tls_key`:n samanaikaista määritystä.
- `pg`, `mariadb`, `oracle`, `valkey`: Kunkin moottorin erilliset määritysosiot. `enabled` ohjaa kuuntelun kytkemistä, ja `plain_listen` määrittää salaukseton kuunteluosoitteen.
- `valkey.inline_value_max_byte`: Arvon inline-tallennuksen enimmäismitta; tätä suuremmat arvot siirretään lohkomaiseen tallennuspolkuun.

## Valmiikompiloidut julkaisut ja alustariippumaton koonti

Kun `pg-v*`-merkkiä lähetetään, työnkulku koontaa rinnakkain Linux-säiliössä kuuden kohteen julkaisupaketit (`anydb.pg-<os>-<arch>.tar.zst` ja `SHA256SUMS.txt`) Linux-, macOS- ja Windows- (MSVC) -alustoille ja julkaisee ne GitHub Releases -palvelussa.

Paikallinen esikatselu-, tarkistus- ja yhdellä komennolla toteutettava julkaisuprosessi:

```bash
# Paikallinen Docker-käyttöön perustuva ristikoonti ja kaikkien kohteiden tarkistus (oletusarvoisesti käytetään ci/env/local.env -kuvalähdettä)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Esikatselu tai yhdellä komennolla toteutettava julkaisu (VERSION-päivitys, lähettäminen, merkin luominen ja SSH:n kautta lähettäminen GitHub-palveluun)
./dist.js --dry-run
./dist.js
```

Kerrokselliset ympäristömuuttujat (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), säännölliset kuvapäivitykset ja työnkulkuohjelmien selitykset löytyvät osiosta [Alustariippumaton julkaisu ja jatkuva integrointi](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Lisätietoja suorituskykykuormitustesta ja vertailutuloksista on [bench](https://atomgit.com/anydb/bench).

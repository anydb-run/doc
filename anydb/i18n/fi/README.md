<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fi/mobile.24.svg" width="100%" alt="Napsauta kokeilla AnyDB – moniprotokollinen jaettu tietokanta" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB on kokonaan Rustilla kirjoitettu hajautettu moniprotokollainen tietokanta. Sen perustana on [TiKV](https://github.com/tikv/tikv) avain

Se yhdistää useat protokollat yhteiseen hajautettuun varastointiin, monivuokraaja-arkkitehtuuriin ja kulutusmittaukseen ilman erillisten klusterien ylläpitoa eri moottoreille. Tukee sulavaa vaakasuuntaista skaalausta kymmenien miljoonien luokkaan ja pystyy käsittämään miljoonia valmiina olevia yhteyksiä.

Paitsi itsenäisenä pääpäänä toimiminen, AnyDB voidaan kiinnittää suoraan olemassa olevan PostgreSQL (PG) tai Valkey (Redis) pääpään replikaksi etävaraukseen, luku-analytiikan siirtoon ja inkrementaaliin migraatioon. MariaDB:n ja Oracle:n vastaavat ominaisuudet ovat edelleen tiemallissa.

## Protokollatuki

PostgreSQL ja Valkey ovat käytössä oletuksena palvelinpuolella, ja niitä voi rajata tarpeiden mukaan Cargo-ominaisuuslipuilla. MariaDB ja Oracle eivät kuulu oletusominaisuuspakettiin, vaan ne on otettava käyttöön nimenomaisesti. Jokainen protokolla kuuntelee omalla portillaan, ja sen omat avaintilat eristetään konfiguroitavilla etuliitteillä, jolloin yhdestä TiKV-klusterista voi isännöidä useita AnyDB-tapoja toistaan häiritsemättä.

| Protokolla | Oletusportti | Ominaisuuslippu | Oletustila | Yhteensopivuus ja replikaation laajuus |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Käytössä | PostgreSQL 19 -protokolla ja `pgoutput`-pohjainen kaksisuuntainen looginen replikaatio |
| Valkey(Redis) | `6379` | `valkey` | Käytössä | Valkey 9.2 -protokolla (oletus RESP2, päivitys RESP3:lle komennolla `HELLO 3`), Lua 5.1/funktiot (oletus RESP2, RESP3 otetaan käyttöön `setresp(3)`-kutsulla) ja `PSYNC2`/AOF-replikaatio |
| MariaDB(MySQL) | `3306` | `mariadb` | Pois käytöstä, tiemalli | MariaDB 13.2 -protokolla ja kaksisuuntainen Binlog-replikaatio |
| Oracle(IvorySQL) | `1521` | `oracle` | Pois käytöstä, tiemalli | [IvorySQL](https://github.com/IvorySQL/IvorySQL)-pohjainen semantiikka, TNS-protokolla ja looginen muutosvirta |

Päästä päähän ulottuva regressiontestaus, joka kattaa avoimen lähdekoodin sovellusten ja hallintatyökalujen ydintehtavirtojen yhteensopivuuden, lisätietoa: [compat](https://atomgit.com/anydb/compat).

## Replikat ja etävaraus

Omahtaa protokollien natiivit replikavirrat, AnyDB voi synkronoida dataa replikana ilman, että olemassa olevaa pääpää tai sovelluskoodia tarvitsee muuttaa:

- Etävaraus: seuraa datakeskuksien yli ylävirtauksen pääpäiden muutoksia ja persistsoida ne keskitetysti samaan TiKV-klusteriin.
- Luku-analytiikan siirto: käsittele vain lukevat liiketoimintakyselyt, tilastojen vienti ja varauksen haku, jotta lähteeksi toimivan pääpään kuormitus kevenee.
- Kaksisuuntaisten replikaatiolenkkien estäminen ja vaiheittainen siirto: käytä transaktiolähteen tunnisteita estämään replikaatiolenkit, ja tue migraation aikana tuplakirjoituksen vertailua ja siirtökoulutusta.

## Monivuokraus ja hallinta

- Organisaatioiden ja tietokantojen eristys: tukee `u64`-organisaatiotunnisteita ja `u64`-tietokantatunnisteita. Irtotilassa oleva organisaatio kuluttaa vain noin 1 KB metatietoa, eikä sille varata omia säieitä tai tyhjää Regionia.
- Yhteysjärjestely ja tilan dehydraatio: [hio](https://crates.io/crates/hio) avulla toteutetaan ydinkohtainen sitominen ja lukittomat verkkotapahtumakisat. Irtotilassa olevien yhteyksien tila voidaan dehydrooida ja keskeyttää, jotta muistipohja pysy hallittuna.
- Nelitasoinen aikakatkaisun hallinta: otetaan pienin ei-nollan arvo organisaatio-, tietokanta-, käyttäjä- ja istunnotasojen joukosta aikakatkaisun ylärajaksi, mikä asettaa yhdenmukaisen rajoituksen hidas kyselyille ja pitkille transaktioille.
- Kulutusmittaus ja kustannusjakotapa: kirjaa reaaliajassa luku-, kirjoitus-, laskenta- ja tallennuskulut organisaation, tietokannan ja käyttäjän mukaan, mikä helpottaa monen organisaation laskutussysteemiä rakentamaan.

## Ultra-suuret konteerit ja kiinalaisen kielen segmentointi

- Satojen miljoonien mittakaavan konteeri-varastointi: Valkeyn (Redis) Hash-, Set-, ZSet-, List-, Stream- ja Bitmap-konteerit pilkotaan versioituja aliaukioita, jotka tallennetaan TiKV:hen. Suurten konteerien poisto tapahtuu versiovaihdon ja asynkronin taustapuhdistuksen avulla, ja lohkoa odottavien jonojen herätys perustuu muutosvirtaan ja ydinvälistä ilmoitusta.
- Kiinalaisen kielen segmentointi ja koko-tekstihaku: SQL:n koko-tekstihaku ja Valkey Search käyttävät molemmat [mcut](https://crates.io/crates/mcut) kiinalaiskielen segmentointiin ja [lexf](https://crates.io/crates/lexf) lemmatointiin käänteisindexin rakentamiseksi.

## Tiemalli: MariaDB ja Oracle

Käyttäjäpohjainen toimitusalue tällä vaiheella sisältää PostgreSQLin, Valkeyn ja jaetut peruskomponentit. MariaDB:n ja Oracle:n protokollat, dialektit, järjestelmäkäynnit, replikaatio ja yhteensopivuussarjat ovat edelleen koodivarastossa ja regressiontestien porttina, mutta ne eivät sisälly oletusjulkaisuun:

- `app/srv`:n ja `app/embed`:n oletus-Cargo-ominaisuudet sisältävät vain `pg`, `valkey`, `builtin_all` ja `pg_abi`; MariaDB- tai Oracle-käännös vaatii `mariadb`- tai `oracle`-ominaisuuden nimenomaisen aktivoimisen.
- Konteerien ja paikallisen kehityksen oletusasetukset asettavat `mariadb.enabled` ja `oracle.enabled` arvoksi `false`; omat integraatioasetukset voivat ottaa ne uudelleen käyttöön.
- Liittyvät tehtäväkortit sijaitsevat hakemistossa `issue/next/` jaettuna luokkiin yhteensopivuussarjat, hallinta, replikaatio, ekosysteemisovellukset ja suorituskyky. Nykyinen päähaara ei vielä ole osoittanut niille erillisiä kehityskanavia.
- `./test.sh` ja `./sh/clippy.sh` käyttävät edelleen `--all-features`-valintaa, joten kummallekin moottorille olemassa olevat testit toimivat edelleen regressiontestien porttina, ei nykysen hyväksymiskriteerinä.

Jotta ne voidaan ottaa uudelleen käyttöön, on ensin käsiteltävä PostgreSQLin, Valkeyn ja jaettujen peruskomponenttien P0/P1-työjärjestyksen tehtävät, toimitettava vähintään yksi toistettava todellisen sovelluksen hyväksymiskriteeri ja varmistettava, etteivät ne vie uudelleen jaettua suorittajaa tai protokollapolkua resurssejaan.

## Moduulin rakenne

| Hakemisto | Vastuualue |
| --- | --- |
| `core/` | Protokolla-agnostiset tyypit, kehyksen koodaus-paljakoodaus, aritmeettinen koodaus, tuplujen serialisointi, koko-tekstin perusrakenne ja vektorioidut lausekkeiden arvoreksi |
| `net/` | Protokollien yli jaettavat verkkoperusalkiot ja kuuntelijoiden kokoaminen |
| `kv/` | TiKV gRPC-lähetystaso, ydinnostot, liikennehallinta, Keyspace-kahvat ja transaktioiden koordinaatio |
| `engine/` | Katalogin metatiedot, AutoID, indeksit, transaktioiden varastointi, online-DDL, osittaminen, koko-tekstihaku, organisaatiokatalogi, kulutusmittaus ja muutosten havaitseminen |
| `sql/` | SQL-dialektit, väliesitys, suunnitelman optimointi, suoritin, virtuaalikone ja triggereitä |
| `db/pg/` | PostgreSQL-protokolla, analyysi, sitominen, verkkopääsy, moottori, järjestelmä näkymät ja looginen kopiointi |
| `db/valkey/` | Valkey-protokolla, tallennus, palvelin, kopiointi, jono, Lua, JSON ja haku |
| `db/mariadb/` ja `db/oracle/` | MariaDB- ja Oracle-protokollat sekä niiden toteutukset tiekartassa |
| `plugin/` | Sisäänrakennetut laajennusliittymät ja PG C ABI -yhteensopivuusadapterit |
| `app/` | Sisäänrakennettu ajoaika, palveludaemonit, hallintaliittymät ja komentorivityökalut |
| `dev/` | Testikorvikkeet ja kehitystä tukevat ajoajat |
| `tests/` | Ydinyhteensopivuuden arviointi sekä päästä päähän -validaatiotestitapaukset |

## Nopea aloitus konteilla

Kloonaa erillinen [AnyDB-konttitoimitusarkisto](https://github.com/anydb-run/docker), jolloin voit käynnistää yhdellä komennolla esittelyklusterin tai paikallisen kehitysympäristön sisäänrakennetulla hallintakonsolilla:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Pienin ydinklusteri (tietojen pysyvä liittäminen kohteisiin ./data/pd ja ./data/tikv)
./up.js

# Tai käynnistys yhdellä komennolla paikalliseen kehitysympäristöön, johon sisältyvät salasananvapaat pgAdmin 4 - ja phpMyAdmin -konsolit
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
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: Kaikkien moottorien yhteinen API v2 -avaintilan etuliite.
- `node_id`: Globaalisti yksikäsitteinen laskentasolmun tunniste.
- `auto_create_keyspace`: Määrittää, luodaanko puuttuva avaintila automaattisesti PD:n kautta.
- `worker_core_cnt`: Työydinten määrä. Järjestelmä varaa automaattisesti yhden ylimääräisen infrastruktuuriydin CDC:lle ja GC:lle.
- `admin_listen`: Hallintaliittymän ja valvontamittareiden kuunteluosoite.
- `default_org_timeout`: Uusille organisaatioille oletuksena käytettävä aikakatkaisu millisekunteina (`0` tarkoittaa rajatonta aikaa).
- `tls_mode`: Siirroturvallisuustila; tuetut arvot ovat `disabled`, `allow` ja `require`. Kaksi jälkimmäistä edellyttävät sekä `tls_cert`:n että `tls_key`:n samanaikaista määritystä.
- `pg`, `mariadb`, `oracle`, `valkey`: Kunkin moottorin erilliset määritysosiot. `enabled` ohjaa kuuntelun kytkemistä, ja `plain_listen` määrittää salaukseton kuunteluosoitteen.
- `valkey.inline_value_max_byte`: Arvon inline-tallennuksen enimmäismitta; tätä suuremmat arvot siirretään lohkomaiseen tallennuspolkuun.
- `tikv.pd_endpoint_li`: PD-solmujen osoitteiden pilkulla eroteltu luettelo.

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

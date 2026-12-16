# AnyDB

AnyDB on hajautettu, moniprotokollainen tietokanta, joka on kirjoitettu kokonaan Rust-kielillä. Sen perustana ovat [TiKV](https://github.com/tikv/tikv) -avainarvo-tallennusjärjestelmä ja lukitukseton per-ydin-ajoitus, ja se tarjoaa tällä hetkellä PostgreSQL (PG) ja Valkey (Redis) pääsuunnanaan, samalla kun se jatkuvasti vahvistaa yhteistä organisaatio-, kataloogijaosta, transaktio-, indeksi- ja roskankeräysperustaa. MariaDB (MySQL) ja Oracle (IvorySQL) säilyttävät toteutuksensa ja testinsä, mutta ne on poistettu käytöstä oletusarvona ja siirretty tiekarttaan.

Se tiivistää useat protokollat yhteen hajautettuun tallennus-, monivuokraus- ja mittausperustaan, poistaen tarpeen ylläpitää erillisiä klustereita eri moottoreille. Se tukee myös sulavaa vaakasuuntaa skaalausta kymmenien miljoonien mittakaavaan ja pystyy palvelemaan miljoonia odottavia yhteyksiä.

Lisäksi itsenäisenä pääasiana toimittaessaan AnyDB voidaan liittää suoraan olemassa olevan PostgreSQL (PG) tai Valkey (Redis) pääasian replikaksi paikan ulkopuolelle varakopiointia, luku-only-analyysien offloadia ja inkrementaalista migraatiota varten. Samat kyvykkyydet MariaDB:lle ja Oraclelle ovat edelleen tiekartassa.

## Protokollatuki

PostgreSQL ja Valkey ovat palvelimella oletusarvona käytössä ja niitä voi valikoivasti rajata Cargo-ominaisuuslippujen avulla. MariaDB ja Oracle eivät kuulu oletusominaisuuksiin ja vaativat nimenomaisen valinnan. Jokainen protokolla kuuntelee omaa porttiaan ja eristää oman avainavaruutensa konfiguroitavalla etuliitteellä, mikä mahdollistaa usean AnyDB-instanssin toiminnan yhtä TiKV-klusteria ilman häiriötä.

| Protokolla | Oletusportti | Ominaisuuslappu | Oletustila | Yhteensopivuus ja replikointialue |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Käytössä | PostgreSQL 19 -protokolla ja kaksisuuntainen logiikkareplikointi `pgoutput`:n kautta |
| Valkey(Redis) | `6379` | `valkey` | Käytössä | Valkey 9.2 -protokolla (RESP2 oletusarvona, RESP3-päivitys `HELLO 3`-komennolla), Lua 5.1/Funktio (RESP2 oletusarvona, RESP3 otetaan käyttöön `setresp(3)`-komennolla) sekä `PSYNC2`/AOF-replikointi |
| MariaDB(MySQL) | `3306` | `mariadb` | Poissa käytöstä, tiekartta | MariaDB 11.8 -protokolla ja kaksisuuntainen Binlog-replikointi |
| Oracle(IvorySQL) | `1521` | `oracle` | Poissa käytöstä, tiekartta | Semantiikka perustuu [IvorySQL](https://github.com/IvorySQL/IvorySQL):hin, TNS-protokollaan ja logiikkamuutosvirtauksiin |

Alusta loppuun -regressiotestit, jotka kattavat ydinprosessien yhteensopivuuden avoimen lähteen sovellusten ja hallintatyökalujen kanssa, ovat saatavilla osoitteessa [compat](https://atomgit.com/anydb/compat).

## Replikat ja paikan ulkopuolelle varakointi

Samaistamalla jokaisen protokollan natiivinen replikaatiovirta, AnyDB voi synkronoida dataa replikoina muuttamatta olemassa olevia primääritietokantia tai sovelluskoodia:

- Paikanulkinen katastrofiturvapalautus: tilaa muutokset ylävirtaprimääristä datakeskusten välillä ja tallenna ne pysyvästi keskitetysti samaan TiKV-klasteriin.
- Luku- ja raportointikuormituksen siirto: käsittele luku- ja raportointikyselyt, tilastolliset vientit sekä varmuuskopiojen haku, jotta lähdeprimäärin kuorma pienenee.
- Kaksisuuntainen silmukan esto ja vaiheittainen vaihto: käytä transaktion alkuperätunnistettavia estämään replikaatiosilmukat, tukien kaksinkertaisen kirjoituksen vertailuja ja vaihtoharjoituksia siirron aikana.

## Monivuokraus ja hallinta

- Organisaation ja tietokannan eristys: tukee `u64`-organisaatiotunnistettavia ja `u64`-tietokannatunnistettavia. Tyhjillään oleva organisaatio kuluttaa vain noin 1 KB metatietoa eikä siihen varata omia säieitä tai tyhjiä Regions-alueita.
- Yhteyden aikataulutus ja kuivattaminen: toteuttaa ydinkohtaisen kiinnittämisen ja lukuvapaat verkkotapahtumasyklit käyttäen [hio](https://crates.io/crates/hio). Tyhjillä oleva yhteyden tila voidaan kuivattaa ja pysäyttää, jotta muistipohja pysyy hallinnassa.
- Nelitasoinen aikakatkaisun hallinta: pienin nollasta poikkeava arvo organisaation, tietokannan, käyttäjän ja istunnon tasoilla käytetään aikakatkaisurajana, mikä tarjoaa yhdenmukaisen rajoituksen hitaille kyselyille ja pitkille transaktioille.
- Käytön mittaus ja kustannusten jaotus: tarjoaa reaaliaikaisen tilaston luku-, kirjoitus-, laskenta- ja tallennuskäytöstä organisaation, tietokannan ja käyttäjän mukaan, mikä tekee moniorganisaatioittaisen laskutusjärjestelmän rakentamisesta helpolta.

## Jättiläismittakaavan astelootat ja kiinalaisen kielen sananjako

- Satojen miljoonien asteloottojen tallennus: Hash, Set, ZSet, List, Stream ja Bitmap -astelootot Valkeyssa (Redis) jaotellaan versioituihin alakäysihin ja tallennetaan TiKV-klasteriin. Suuret astelootot poistetaan versiovaihdolla yhdistettynä asynkroniseen taustasiivontaan, kun taas blokaavien jonojen herättämiset ajetaan muutoksien virtauksilla ja ydinten välisillä ilmoituksilla.
- Kiinalaisen kielen sananjako ja täystekstihaku: sekä SQL:n täystekstihaku että Valkey Search käyttävät [mcut](https://crates.io/crates/mcut) kiinalaisen kielen sananjokseen ja [lexf](https://crates.io/crates/lexf) sanamuotojen normalisointiin käänteisindexien rakentamiseen.

## Tiekartta: MariaDB ja Oracle

Tämän vaiheen käyttäjille näkyvä toimituslaajuus käsittää PostgreSQLn, Valkeyn ja yhteisen perustan. MariaDB:n ja Oracle-protokolla-, dialekti-, järjestelmä-näkymä-, replikointi- ja yhteensopivuussarjat säilyvät arkistossa ja regressiotestien portilla, mutta ne eivät kuulu oletusjakeluun:

- `app/srv`- ja `app/embed`-projektien oletus-Cargo-ominaisuudet sisältävät vain `pg`, `valkey`, `builtin_all` ja `pg_abi`; MariaDB:n tai Oracleen rakentaminen edellyttää eksplisiittistä `mariadb`- tai `oracle`-ominaisuutta:
- Kontti- ja paikallisen kehityksen konfiguraatioissa `mariadb.enabled` ja `oracle.enabled` ovat oletusarvoisesti `false`; omistautuneet integraatiokonfiguraatiot voivat ottaa ne uudelleen käyttöön:
- Niiden tehtäväkortit sijaitsevat osoitteessa `issue/next/` ja on ryhmitelty yhteensopivuussarjan, hallinnoinnin, replikoinnin, ekosysteemisovellusten ja suorituskyvyn mukaan. Nykyinen päähaara ei ohjaa niille rinnakkaisia työsuorituslinjoja:
- `./test.sh` ja `./sh/clippy.sh` käyttävät edelleen `--all-features`-asetusta, joten molempien moottorien nykyiset testit toimivat edelleen regressioporttina eivätkä nykyisenä hyväksyntäkohteena:

Niiden uudelleen käyttöönotto edellyttää PostgreSQLn, Valkeyn ja yhteisen perustan P0/P1-puomin tyhjentämistä, vähintään yhden toistettavan todellisen sovelluksen hyväksyntäpolun tarjoamista sekä varmistamista, etteivät ne vie jälleen hallintaansa yhteistä suoritin- tai protokollospolkua:

## Moduulirakenne

| Hakemisto | Vastuut |
| --- | --- |
| `core/` | Protokollasta riippumattomat tyypit, aritmeettinen koodaus, tuplien sarjallistaminen ja vektoroidut lausekkeiden arviointitoiminnot |
| `codec/` | Binaarikoodaus- ja koodinluontityökalut |
| `kv/` | TiKV:n gRPC-liikenneympäristö, virtauksen hallinta, Keyspace-käsittelyt ja transaktioiden koordinointi |
| `engine/` | Luettelometa tiedot, AutoID, indeksit, transaktiokäyttöinen tallennus, online-DDL, osittelu ja täystekstihaun |
| `pg/` | PostgreSQLn johtoporttiprotokolla, verkkotulo, SPI, looginen replikointi ja palvelin |
| `sql/` | SQL-syntaksianalyysi, optimointi, suorituskaavioiden luonti, järjestelmänäkymät, proseduraaliset kielet ja laukaisimet |
| `plugin/` | Sisäänrakennetut laajennuspluginit ja PG:n C ABI -yhteensopivuussovittimet |
| `app/` | Sisäänrakennettu ajoaika, palveludemoni ja komentorivityökalut |
| `tests/` | Ydinyhteensopivuuden arvioinnit ja päästä-päähän-validointitestitapaukset |

## Nopea aloitus konteilla

Kloonaa erillinen [AnyDB-konttien käyttöönottoarkisto](https://github.com/anydb-run/docker) käynnistääksesi yhdellä napsautuksella esittelyklusterin tai paikallisen kehitysympäristön, jossa on sisäänrakennettu konsoli:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimaalinen ydinclusteri (datan pysyvyys on liitetty kohteisiin ./data/pd ja ./data/tikv)
./up.js

# Tai käynnistä yhden napsautuksen paikallinen kehitysympäristö, jossa on salasanaa vaivaamaton pgAdmin 4 ja phpMyAdmin -konsoli
./dev.js
```

Kiinan mantereen verkoissa voit käyttää AtomGit-osoitetta `https://atomgit.com/anydb/docker.git`; lisätietoja määritysvaihtoehdoista ja parametreista on kohdassa [docker](https://atomgit.com/anydb/docker).

## Kokoaminen ja suorittaminen

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Määritystiedostot käyttävät [NestedText](https://nestedtext.org/)-muotoa, ja niitä lukee [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2:n avainavaruuden nimi.
- `auto_create_keyspace`: määrittää, luodaanko avainavaruus automaattisesti PD:n kautta, jos sitä ei löydy.
- `worker_core_cnt`: työntekijäytinten määrä. Yksi ylimääräinen infrastruktuuriytin varataan automaattisesti CDC:lle ja GC:lle.
- `plain_listen`: selkokielisten palvelujen kuunteluosoite.
- `admin_listen`: hallintaliittymän ja valvontamittareiden kuunteluosoite.
- `default_org_timeout`: oletusaikakatkaisu uudelleen luotaville organisaatioille millisekunteina (`0` tarkoittaa, ettei aikakatkaisua ole).
- `tls_mode`: siirtoturvallisuustila; tuetut arvot ovat `disabled`, `allow` ja `require`.
- `tikv.pd_endpoint_li`: pilkulla erotettu luettelo PD-solmujen osoitteista.

Katso [bench](https://atomgit.com/anydb/bench) -sivulta suorituskykykuormitustestit ja vertailutulokset.

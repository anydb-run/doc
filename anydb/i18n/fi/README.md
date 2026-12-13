# AnyDB

AnyDB on puhtaalla Rustilla kirjoitettu hajautettu moniprotokollinen tietokanta, joka on rakennettu [TiKV](https://github.com/tikv/tikv) -avainarvotallennuksen ja ydintä kohden lukuttoman aikatauloinnin varaan. Se tukee natiivia yhteensopivuutta PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) ja Valkey(Redis) -protokollien kanssa.

Se yhdistää useat protokollat yhden hajautetun tallennuksen, monivuokraus- ja mittauspohjan alle, välttäen erillisten klusterien ylläpitoa eri moottoreille; tukee sileää horisontaalista skaalaamista kymmenien miljoonien kohteiden mittakaavaan saakka ja miljoonien tyhjien yhteyksien hostausta.

Lisäksi toimien itsenäisenä pääkanttana, AnyDB voidaan liittää suoraan olemassa olevien PostgreSQL(PG), MariaDB(MySQL), Oracle ja Valkey(Redis) pääkantojen jäljennöskannaksi, joka on tarkoitettu etävarauksiin, vain luku -analyyseihin ja asteittaiseen siirtoon.

## Protokollatuki

Palvelinpuolella on oletuksena kaikki protokollat käytössä, ja niitä voi rajata tarpeen mukaan Cargo-ominaisuustekijöin; jokainen protokolla kuuntelee omaa porttiaan, ja Keyspace-avaruudet eristetään määritettävillä esiletkuilla, joten yksittäinen TiKV-klusteri voi isännöidä useita toisistaan riippumattomia AnyDB-instansseja.

| Protokolla | Oletusportti | Ominaisuustekijä | Yhteensopivuus ja replikointialue |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | PostgreSQL 19 -protokolla ja `pgoutput` -kaksisuuntainen looginen replikointi |
| MariaDB(MySQL) | `3306` | `mariadb` | MariaDB 11.8 -protokolla ja Binlog-kaksisuuntainen replikointi |
| Oracle(IvorySQL) | `1521` | `oracle` | Viittaukset [IvorySQL](https://github.com/IvorySQL/IvorySQL) -semantiikkaan, TNS-protokollaan ja loogisiin muutostiloihin |
| Valkey(Redis) | `6379` | `valkey` | Valkey 9.2 -protokolla (oletuksena RESP2, tukee `HELLO 3` -päivitystä RESP3:een), Lua 5.1/Function (oletuksena RESP2, tukee `setresp(3)` -aktivointia RESP3:lle) ja `PSYNC2`/AOF-replikointi |

Päävirtauksen yhteensopivuuden ja avoimen lähdekoodin sovellusten sekä hallintatyökalujen päästä päähän regressiokokeet löytyvät osoitteesta [compat](https://atomgit.com/anydb/compat).

## Jäljennöskanta ja etävaraukset

Tukeutumalla kunkin protokollan natiiveihin replikointivirtauksiin, AnyDB voi synkronoida tietoja jäljennöskantana olemassa olevia liiketoiminnan pääkantoja ja sovelluskoodia muuttamatta:

- Etävaraukset: Tilaa ylävirtauspääkannan muutokset konehuoneiden yli ja tallenna ne pysyvästi samaan TiKV-klusteriin.
- Vain luku ja raporttien jakaminen: Käsittele liiketoiminnan vain luku -kyselyt, tilastojen vienti ja varauksien nouto, vähentäen lähdepääkannan kuormitusta.
- Kaksisuuntainen loopin estäminen ja asteittainen siirto: Transaktion lähteen tunnistus välttää loop-replikoinnin, tukee kaksinkertaisen kirjoituksen vertailua ja siirron harjoitusta migraation aikana.

## Monivuokraus ja hallinta

- Vuokranpitäjän ja tietokannan eristys: Tukee `u64` -tason vuokranpitäjän ja `u64` -tason tietokannan tunnistimia; tyhjä vuokranpitäjä käyttää vain noin 1 KB metatietoa, ei varaa erillistä säietä tai tyhjää Regionia.
- Yhteyden aikataulointi ja kuivutus: [hio](https://crates.io/crates/hio) -pohjainen ydintä kohden sitominen ja lukuton verkko-tapahtumahalu, tyhjät yhteydet voidaan kuivuttaa ja parkkeerata muistipohjan hallitsemiseksi.
- Nelitasoisen aikakatkaisun hallinta: Vuokranpitäjän, tietokannan, käyttäjän ja istunnon neljällä tasolla otetaan pienin nollasta poikkeava arvo aikakatkaisun ylärajaksi, rajoittaen yhtenäisesti hitaat kyselyt ja pitkät transaktiot.
- Käytön laskutus: Vuokranpitäjän, tietokannan ja käyttäjän mukaan reaaliaikainen lukemisen, kirjoittamisen, laskennan ja tallennuksen käyttötilasto, helpottaa monivuokrauslaskutuksen rakentamista.

## Massiiviset kontit ja kiinalainen sanoittelu

- Sadan miljoonan tason konttitarinointi: Valkey(Redis):n Hash, Set, ZSet, List, Stream ja Bitmap varustetaan versioituilla alikonteinneilla TiKV:llä, suuri kontti poistetaan versiovaihdolla ja taustalla asynkronisti siivouksella, blockeroidut jonot herätään muutostilalla ja ydinvälistä ilmoituksella.
- Kiinalainen sanoittelu ja täysihaku: SQL:n täysihakun ja Valkey-hakuien yhteinen [mcut](https://crates.io/crates/mcut) kiinalainen sanoittelu ja [lexf](https://crates.io/crates/lexf) muodon yhdistämällä rakennettu päinvastaindeksi.

## Moduulin rakenne

| Hakemisto | Vastuualue |
| --- | --- |
| `core/` | Protokollasta riippumattomat tyypit, aritmeettinen koodaus, tuplo-serialisaatio ja vektorointi lausekkeiden laskenta |
| `codec/` | Binäärikoodaus ja koodin generointityökalut |
| `kv/` | TiKV gRPC-siirroksema, virtauksen hallinta, Keyspace-kahva ja transaktion koordinaatio |
| `engine/` | Hakemiston metatietoa, AutoID, indeksi, transaktiotallennus, online DDL, partitiointi ja täysihaku |
| `pg/` | PostgreSQL wire-protokolla, verkko-tulo, SPI, looginen replikointi ja palvelinpuoli |
| `sql/` | SQL-analyysi, optimointi, suorituussuunnitelman generointi, järjestelmänäkymät, prosessikieli ja laukaisevat |
| `plugin/` | Sisäänrakennetut laajennusmoduulit ja PG C ABI yhteensopiva sovitus |
| `app/` | Sisäänrakennettu ajonaikainen ympäristö, palvelun vartija ja komentorivityökalut |
| `tests/` | Ydinyhteensopivuuden arviointi ja päästä päähän validointikokeet |

## Konteinerin nopea käynnistys

Kloonaa itsenäinen [AnyDB-kontainerin käyttöönottoarkisto](https://github.com/anydb-run/docker), niin voit yhdellä komennolla kokeilla esittelyklusteria tai sisäänrakennetulla konsolilla varustettua paikallista kehitysympäristöä:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Pienin esittelyklusteri (tietojen pysyvä tallennus on kytkettynä kohteisiin ./data/pd ja ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Tai käynnistä paikallinen yhden komennon kehitysympäristö, joka sisältää salasanaattoman pgAdmin-konsolin
cd dev && ./up.js
```

Kiinassa sijaitsevan verkon yhteydessä voit käyttää AtomGit-osoitetta `https://atomgit.com/anydb/docker.git`; lisätietoja asetuksista ja parametreista on [docker](https://atomgit.com/anydb/docker).

## Kääntäminen ja suorittaminen

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Configuraatiotiedosto käyttää [NestedText](https://nestedtext.org/) -muotoa (joka [serde_nt](https://crates.io/crates/serde_nt) jäsentää):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: API v2 Keyspace-nimi.
- `auto_create_keyspace`: Jos Keyspace puuttuu, luodaanko se automaattisesti PD:n avulla.
- `worker_core_cnt`: Työydinten määrä; lisänä 1 infrastruktuuriydin varataan CDC:lle ja GC:lle.
- `plain_listen`: Selkäsanan palvelimen kuunteluoiosoite.
- `admin_listen`: Hallinnan ja valvontaindeksien kuunteluoiosoite.
- `default_tenant_timeout`: Uuden vuokranpitäjän oletusaikakatkaisumalli (millisekunnit, `0` tarkoittaa rajoittamatonta).
- `tls_mode`: Siirron turvallisuusmalli; tukee `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: Pilkuilla eroteltu PD-solmujen osoiteluettelo.

Suorituskyvyn painotestit ja vertailutulokset löytyvät osoitteesta [bench](https://atomgit.com/anydb/bench).

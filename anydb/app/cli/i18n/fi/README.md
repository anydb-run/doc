# anydb_cli

`anydb` on anydbn yhtenäinen komentorivipääte: se toimii sekä puhtaan Rustin interaktiivisena asiakasohjelmistona PostgreSQL v3:lle että kattavana hallinnointityökaluna organisaatioille, tietokannoille, rooleille, replikoinnille ja laskutukselle. Binaarin nimi on `anydb`, craten nimi on `anydb_cli` ja se välttää tarkoituksella riippuvuutta `app/embed`-moduulista, jotta se voidaan kääntää rinnakkain sisäänrakennetun moottorin kanssa.

Protokollakerros hyödyntää suoraan [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)-moduulin paketoimisen ja TLS-siirron sekä [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)-moduulin käynnistyspaketit, SCRAM-SHA-256-protokollan, `RowDescription`- ja `DataRow`-koodauksen ja -purkamisen. Keyspace- ja terveysvalvontakomennot käytetään PD HTTP API v2:n kautta, eikä niihin tarvitse käynnistää TiKV-asiakasajuria.

## Ominaisuudet

- Yksiytimisessä `hio`-ajurissa yhteydet, TLS ja PD HTTP-pyyntöjä käsitellään kaikki nykyisellä ytimellä ilman säikeiden välistä yhteistä tilaa.
- `clap_args` käsittelee komentorivin jäsennuksen ja tukee automaattista `--version`- ja `--help`-toiminnallisuutta; jokaisella alikomentolla on oma omistettu ohjesivunsa.
- `serde_nt` lukee NestedText-asetukset; etusijajärjestys on kiinteä: komentorivi > ympäristömuuttujat > `.nt` > oletusarvot.
- Autentikaatio tukee selkosanaa, MD5:ää ja SCRAM-SHA-256:ta (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ja `--no-tls` hallitsevat siirron turvallisuutta; `--no-tls` on etusijaltaan korkein.
- Tulokset tulostetaan yhtenäisesti tasattuna taulukkona, CSV-muodossa tai JSON-muodossa; JSON:ssa kokonaisluvut, liukuluvut ja totuusarvot säilyttävät alkuperäiset tyypinsä, kun taas kaikki muut arvot tulostetaan merkkijonoina.
- Kun palvelin palauttaa virhekoodin `42501`, prosessi lopetetaan nollasta poikkeavalla poistumiskoodilla ja tulostetaan toimintakehote HINT.

## Kääntäminen ja suoritus

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Voit myös suorittaa sen suoraan:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globaalit vaihtoehdot

| Vaihtoehto | Kuvaus |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd-osoite, oletusarvo `127.0.0.1` |
| `--port <PORT>` | Portti, oletusarvo `5432` |
| `--user <USER>` | Kirjautumisrooli, joka voidaan kirjoittaa muodossa `rooli@org` |
| `--password <PASSWORD>` | Salasana; jos sitä ei anneta, lukee arvon `PGPASSWORD`-muuttujasta |
| `--database <DATABASE>` | Kohdetietokanta |
| `--org <ORG>` | Istunnon organisaatio; korvaa `rooli@org`-muotoisen organisaation |
| `--keyspace-prefix <PREFIX>` | API v2:n keyspace-etuliite, oletusarvo `anydb` |
| `--pd <PD>` | PD HTTP-osoite, oletusarvo `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Pakottaa selkokirjoituksen käytön ja sivuuttaa `sslmode`-asetuksen |
| `--format <FORMAT>` | `table`, `json`, `csv`; oletuksena `table` |
| `--config <PATH>` | Lukee `.nt`-konfiguraatiotiedoston |

Eksplisiittisesti määritetty `--keyspace-prefix` lähetetään anydbd:lle `keyspace`-käynnistysparametrina ja sitä käytetään samanaikaisesti `keyspace`- / `doctor`-alikäskyissä PD API v2:n pääsyyn.

Kirjautumisen reititys on yhdenmukainen `pg/server`-palvelimen kanssa:

1. `--org` välitetään `org`-käynnistysparametrin ja `options=-c org=...`-parametrin kautta.
2. `--user role@org` välittää yhdistetyn roolinimen suoraan palvelimelle ratkaistavaksi.
3. TLS SNI käyttää `--host`-asetusta; kun varmenne ohittaa `<org>.domain`-nimeyksen, palvelin ratkaisee organisaation vasemmanpuoleisimmasta tunnuksesta.

## Konfiguraatiotiedostot

NestedText-konfiguraation esimerkki:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` toimii `statement_timeout`-parametrin varmuusarvona vain silloin, kun `org create`- / `org set-timeout`-käskyissä ei ole määritetty eksplisiittisiä aikakatkaisuparametreja. CLI ei aseta yleistä ylärajaa; voimassa oleva raja on pienin nollasta poikkeava arvo organisaation, tietokannan, roolin ja istunnon tasoilla.

## Alikäskyt

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-parametri voidaan toistaa. Interaktiivisessa tilassa lauseet päättyvät `;`-merkkiin, ja `\q`, `quit` tai `exit` päättävät istunnon. `RowDescription`- ja `DataRow`-viestit käsitellään suoraan protokollakerroksessa; taulutila kokoaa rivit sarakkeiden leveyksien laskemista varten; myös CSV- ja JSON-muodot ovat tuettuja.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` suorittaa oletuksena vain latauksen; jos avainavaruus puuttuu, lisää `--auto-create` lähettääksesi `POST /pd/api/v2/keyspaces`-pyynnön. `state` palauttaa nollasta poikkeavan poistumiskoodin, jos tila ei ole `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` suorittaa `SET anydb.org` nykyisessä istunnossa, eikä asetusta säilytetä prosessin päätyttyä; seuraavissa komennoissa on nimenomaisesti mentävä `--org acme`-lippua.

Timeout-parametrit tukevat lisäosia `ms`, `s`, `m`, `h` ja `d` ja tuottavat komennon `CREATE ORG ... WITH (...)` tai `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kun `SET` ylittää organisaation nykyisen enimmäisrajan tai asettaa organisaation sisäisen rajan arvoon `0`, palvelin palauttaa virhekoodin `42501`; CLI näyttää sen sellaisenaan ja ehdottaa arvon pienentämistä tai yhteydenottoa `OrgAdmin`-ryhmään. `RESET` saa alimman kerroksen perimään organisaation enimmäisrajan uudelleen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roolit tallennetaan tauluun `SYS_META_ROLE` (fysikaalinen taulu 14) ja ne ovat organisaatioittain eristettyjä; samanniminen rooli ei näy muissa organisaatioissa. Myös `--conn-limit` ja timeout-rajoitukset on rajattu organisaation enimmäisrajojen mukaan.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` suorittaa avainjoukon sivutuksen komennolla `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) ja laskee 256-bittisen deterministisen XOF-haun (`ihash`) virtauksena rivi kerrallaan vakioalan muistilla O(1). Jokaisessa lohkoissa verrataan rivien määrää ja haun arvoa; ensimmäisestä poikkeamasta tulostetaan vahvistettujen rivien määrä ja palautetaan nollasta poikkeava poistumiskoodi. `--sslmode` / `--no-tls` koskevat molempia päitä samanaikaisesti.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Vain-luku-kyselyt tietokantoihin `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ja `pg_billing_usage_daily`. `export` siirtyy automaattisesti CSV-muotoon, kun globaali muoto on `table`; käytä `--format json` viedäksesi tiedot JSON-muodossa.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Tarkistaa peräkkäin PD:n version, API v2:n keyspace-tilan, alueiden määrän, tallennuspaikkaluettelon (mukaan lukien `slow_score`, jos PD tarjoaa sen) sekä selkokielisen yhteyden lisäksi `SSLRequest`-vastauksen PostgreSQL-portilla. Nollasta poikkeava poistumiskoodi palautetaan, jos PD:n, TiKV:n (alueiden määrä tai tallennuspaikan tila) tai PostgreSQL-tarkistukset epäonnistuvat, tai jos keyspace puuttuu tai on poistettu käytöstä, tallennuspaikka on offline-tilassa tai poistettu käytöstä, tai `slow_score` ylittää arvon 1; täydellinen diagnostiikkatulos tuotetaan silti.

## TLS-huomautukset

- `disable`: Lähetetään vain selkokielinen `StartupMessage`.
- `allow`: Lähetetään ensin selkokielinen `StartupMessage`; jos palvelin torjuu sen (esim. `28000`), yhteys muodostetaan uudelleen ja siirrytään TLS:ään `SSLRequest`-kyselyn avulla. Yhdenmukainen libpq:n kanssa.
- `prefer`: Lähetetään ensin `SSLRequest`; TLS:ään siirrytään, jos palvelin hyväksyy, ja selkokielelle palataan, jos se torjutaan tai käsittely epäonnistuu.
- `require`: TLS:ään siirtyminen on pakollista, mutta varmenteita ei validoida (yhdenmukainen libpq:n merkityksen kanssa).
- `verify-ca`: Validoidaan varmenteiden ketju, mutta ei isännän nimeä; `verify-full`: validoidaan sekä ketju että isännän nimi. Juurivarmenne luetaan ensin `SSL_CERT_FILE`-muuttujasta; muussa tapauksessa tavallisia järjestelmäpaketteja (Debian, RHEL, Alpine ja muut polut) tarkistetaan peräkkäin, ja lopuksi palautetaan `SSL_CERT_DIR`-hakemistoon.

## Tunnetut rajoitukset

- `repl slot-status` näyttää suoran LSN-arvon `pg_replication_slots`-tietueista; `pgoutput`- ja TiKV:n `ResolvedTs`-viiveiden loppupään latenssi vaatii suoran yhteyden TiKV/CDC-runtimeen, jota tämä CLI ei muodosta.
- `doctor` raportoi PD:n, keyspace-tilan, alueiden kokonaismäärän, tallennuspaikkojen terveydentilan (mukaan lukien PD:n paljastama `slow_score`) sekä PG-portin saavutettavuuden; taulukoittainen alueiden jakautuminen ja kuumien pisteiden havaitseminen edellyttävät lisä-PD-tilastorajapintoja.

## Testit

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testikattavuus:

- `clap_args`-kaitsinta, `serde_nt`-konfiguraation prioriteetti, `--sslmode` / `--no-tls` sekä `role@org`-kohdeformateraus.
- SQL-generointi, kestojen käsittely, JSON/CSV-formateraus sekä hajautuslohkojen jakamislogiikka.
- Kevyt mock-PG Wire -vastaaja, joka perustuu `pg/net`-kuuntelijaan: selkokielinen ja SCRAM-SHA-256-tunnistautuminen, `shell -c`, `billing current` sekä `org create`-DDL-läpäisyvalidointi ja `42501`-läpäisy.
- `sslmode=allow` muodostaa uuden yhteyden ja siirtyy TLS:ään sen jälkeen, kun selkokielinen yhteys on torjuttu koodilla `28000`; yhteys pysyy uudelleenkäytettävänä `hash_page`-virheen jälkeen.
- Simuloi PD- ja PG-päätepisteitä varmistaakseen, että `doctor` palauttaa nollasta poikkeavan poistumiskoodin, kun Store on offline-tilassa tai ylikuormitettu, alueiden lukumäärä puuttuu tai vaadittu TLS hylätään.

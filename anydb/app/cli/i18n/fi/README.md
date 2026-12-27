# anydb_cli

`anydb` on anydb:n yhtenäinen komentorivilyöntäportaali: se on sekä PostgreSQL v3:lle tarkoitettu puhdas Rustilla toteutettu interaktiivinen asiakasohjelma että ylläpitoalusta, joka kattaa organisaatiot, tietokannat, roolit, replikoinnin ja laskutuksen. Binääri on nimeltään `anydb`, crate on nimeltään `anydb_cli`, ja riippuvuutta `app/embed`:stä on vältetty tarkoituksellisesti, jotta se voidaan koota rinnakkain upotetun moottorin kanssa.

Protokollakerros käyttää suoraan [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) -osion ruutumuotoa ja TLS-siirtoa sekä [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) -osion käynnistyspaketin, SCRAM-SHA-256:n, `RowDescription`in ja `DataRow`in koodauksen ja dekoodauksen.

## Ominaisuudet

- Yhdessä ytimessä ajettavassa `hio`-ajoympäristössä yhteydet ja TLS-kätensuodot käsitellään kyseisellä ytimellä, eikä tilaa jaeta säikeiden välillä.
- `clap_args` hoitaa komentorivin jäsennyksen ja tukee `--version` / `--help`-valitsimien automaattista toimittamista; jokaisella alikomennotalla on oma ohjelmasivu.
- `serde_nt` käytetään NestedText-asetusten lukemiseen; etusija on kiinteä: komentorivi > ympäristömuuttujat > `.nt`-tiedosto > oletusarvot.
- Tunnistautuminen tukee selkeää tekstiä, MD5:tä ja SCRAM-SHA-256:ta (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ja `--no-tls` ohjaavat siirron turvallisuutta; `--no-tls`:n etusija on korkein.
- Tulokset esitetään tasattuna taulukkona, CSV:enä tai JSON:na; JSON:ssa kokonaisluvut, liukuluvut ja boolean-arvot säilytetään natiiveina tyyppejensä mukaisesti, ja kaikki muut arvot tulostetaan merkkijonoina.
- Kun palvelin palauttaa `42501`, prosessi päättyy nollasta poikkeavalla poistokoodilla ja tulostaa ohjeellisen HINT-vihjeen.

## Kääntäminen ja suoritus

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Voit myös suorittaa suoraan:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globaalit vaihtoehdot

- `--host <HOST>`: PostgreSQL / anydbd -osoite, oletusarvo `127.0.0.1`
- `--port <PORT>`: portti, oletusarvo `5432`
- `--user <USER>`: kirjautumisrooli, joka voi olla muodossa `role@org`
- `--password <PASSWORD>`: salasana; jos sitä ei ole annettu, luetaan `PGPASSWORD`
- `--database <DATABASE>`: kohdetietokanta
- `--org <ORG>`: istunnon organisaatio; sillä on suurempi etusija kuin organisaatioilla osoitteessa `role@org`
- `--keyspace-prefix <PREFIX>`: kaikkien moottorien yhteinen avainavaruuden etuliite, oletusarvo `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: pakottaa salaamattoman siirron käytön ja ohittaa `sslmode`-asetuksen
- `--format <FORMAT>`: `table`, `json`, `csv`; oletusarvo `table`
- `--config <PATH>`: lukee `.nt`-määritystiedoston

Nimenomaisesti annettu `--keyspace-prefix` välitetään anydbd:lle `keyspace`-käynnistysparametrina.

Kirjautumisreititys on `pg/server`:n kanssa yhdenmukainen:

1. `--org` välitetään `org`-käynnistysargumenttina ja `options=-c org=...`.
2. `--user role@org` välittää yhdistetyn roolin nimen suoraan palvelimelle jäsennettäväksi.
3. TLS SNIssä käytetään `--host`:a; kun varmenne kattaa `<org>.domain`-sopimuksen, palvelin tunnistaa org:in vasemmasimman nimen osan perusteella.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` toimii `statement_timeout`:n varaluna vain, jos `org create` / `org set-timeout` ei ole määrittänyt aikakatsastajaa eksplisiittisesti. CLI ei aseta globaalia kovaa ylärajaa; käytännössä voimassa oleva rajoitus on pienin nollasta poikkeava arvo organisaation, tietokannan, roolin ja istunnon tasoista.

## Alikäskyt

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` voi toistua. Interaktiivisessa tilassa lausekkeet päättyvät `;`:llä, ja `\q`, `quit` tai `exit` päättää istunnon. `RowDescription` ja `DataRow` jäsennellään protokollakerroksessa suoraan; taulukkotila kerää rivit leveyksien laskemiseksi; CSV / JSON -muodot ovat tuettuja.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` suorittaa `SET anydb.org`-komenton nykyisessä istunnossa, mutta asetusta ei säilytetä prosessin päätyttyä; myöhemmissä komennoissa on annettava `--org acme` eksplisiittisesti.

Aikakatsastusargumentit tukevat `ms`, `s`, `m`, `h` ja `d`-päätteitä ja tuottavat `CREATE ORG ... WITH (...)`- tai `ALTER ORG ... SET (...)`-komennot.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kun `SET` ylittää organisaation rajan tai sisäinen raja asetetaan `0`:ksi, palvelin palauttaa `42501`; CLI näyttää virheen sellaisenaan ja suosittelee luvun alentamista tai yhteydenottoa `OrgAdmin`:iin. `RESET` palauttaa alatasot perimään organisaation rajan uudelleen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roolit tallennetaan `SYS_META_ROLE`:en (fyysinen taulu 14) ja eristetään organisaatioiden mukaan; samaa nimeä kantavat roolit eivät ole näkyvissä muissa organisaatioissa. `--conn-limit` ja aikakatsastuksen yläraa säätelee samoin organisaation raja.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` tekee avainjoukon sivutuksen `ORDER BY <pk>`:llä (eli `WHERE (pk...) > (last_pk...)`), laskee 256-bittisen deterministisen XOF-hajautuksen (`ihash`) rivittäin virtaavasti O(1) muistilla. Jokaisessa lohossa verrataan rivien määrää ja hajautusarvoa; kun ero havaitaan ensimmäistä kertaa, tulostetaan tarkistettu rivien määrä ja palautetaan nollasta poikkeava poistokoodi. `--sslmode` / `--no-tls` käytetään molemmissa päissä.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Vain-lukukyselyt kohteille `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ja `pg_billing_usage_daily`. Kun globaali muoto on `table`, `export` palautuu automaattisesti CSV-muotoon; JSON-vientiin käytetään argumenttia `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Raportoi määritetty avainavaruuden etuliite ja valittu moottori (`--engine`) sekä tarkista PostgreSQL-portin salaamaton yhteys ja `SSLRequest`-vastaus, kun `pg` on käytössä. Jos `--engine`-arvo on virheellinen, PostgreSQL-tunnistus epäonnistuu tai aikakatkaisu ylittyy, tai TLS vaaditaan mutta hylätään, palautetaan nollasta poikkeava poistumiskoodi; täydellinen diagnostiikkatuloste luodaan silti.

## TLS-lisätiedot

- `disable`: Lähetetään vain selkokielinen `StartupMessage`.
- `allow`: Ensinnäkin lähetetään selkokielinen `StartupMessage`; jos palvelin torjuu sen (esim. palauttamalla virhekoodin `28000`), yhteys muodostetaan uudelleen ja päivitetään TLS:ään `SSLRequest`-pyynnön avulla. Toiminta vastaa libpq:n käyttäytymistä.
- `prefer`: Ensinnäkin lähetetään `SSLRequest`; jos palvelin hyväksyy sen, yhteys päivitetään TLS:ään, jos se torjutaan tai TLS-käsitteily epäonnistuu, palataan selkokieliseen yhteyteen.
- `require`: TLS päivitettävä ehdottomasti, mutta varmenteita ei tarkisteta (vastaa libpq:n merkitystä).
- `verify-ca`: Varmistetaan varmenteketju, mutta isännän nimeä ei tarkisteta; `verify-full`: Varmistetaan sekä varmenteketju että isännän nimi. Juurivarmennetta luetaan ensin tiedostosta `SSL_CERT_FILE`; jos sitä ei löydy, kokeillaan peräkkäin yleisiä järjestelmävarmentepaketteja (Debian, RHEL, Alpine ja muut polut), ja lopuksi palautetaan hakemistoon `SSL_CERT_DIR`.

## Tunnustetut rajoitukset

- `repl slot-status` palauttaa `pg_replication_slots`-tietueen alkuperäisen LSN-arvon; `pgoutput`in ja replikoinnin vesimerkin päästä päähän -viive vaatii suoraa kyselyä palvelimen replikoinnin ajonaikaisten tietojen avulla.
- `doctor` tarkistaa solujen saavutettavuuden, TLS-neuvottelun ja moottorin kytkentämääritykset, mutta ei tarjoa tietoa taulutasoisten lohkojen jakautumisesta.

## Testit

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testien kattavuus:

- `clap_args`-tulkinta, `serde_nt`-konfiguraation prioriteetit, `--sslmode` / `--no-tls` sekä `role@org`-kohdemuoto.
- SQL:n generointi, keston analysointi, JSON/CSV-muotoilu ja hajautuslohkojen logiikka.
- `pg/net`-kuuntelijan varaan rakennettu kevyt PG Wire -simulaatiovastain: tukee selkokielistä ja SCRAM-SHA-256-tunnistautumista, `shell -c`-komentoja, `billing current`-kyselyitä, `org create`-DDL-komentojen läpivientiä sekä virhekoodin `42501` läpivientiä.
- `sslmode=allow` muodostaa selkokielisen yhteyden torjumisen jälkeen virhekoodilla `28000` uuden yhteyden ja päivittää sen TLS:ään; vaikka `hash_page`-virhe ilmenee, yhteys voidaan edelleen käyttää uudelleen.
- Simuloi PostgreSQL TCP- ja `SSLRequest`-päätepisteet ja varmista, palauttaako `doctor` nollasta poikkeavan poistumiskoodin, kun portti on epäsaaavutettavissa tai vaadittu TLS hylätään.

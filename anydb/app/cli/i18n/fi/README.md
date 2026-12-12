# anydb_cli

`anydb` on anydb:n yhtenäinen komentorivipääte: sekä puhtaasti Rustilla toteutettu PostgreSQL v3 -interaktiivinen asiakasohjelma että yhden luukun ylläpitotyökalu tenanteille, tietokannoille, rooleille, replikoinnille ja laskutukselle. Suoritustiedoston nimi on `anydb`, crate-nimi `anydb_cli`; se ei tahallaan riipu moduulista `app/embed`, joten sen voi koota rinnakkain upotetun moottorin kanssa.

Protokollakerros käyttää suoraan moduulin [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) pakoittelu- ja TLS-siirtojärjestelmää sekä moduulin [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) käynnistyspaketteja, SCRAM-SHA-256-ta ja `RowDescription`- ja `DataRow`-tietojen koodauksen ja dekoodauksen. keyspace- ja tarkastuskomennot käyvät PD HTTP API v2:n kautta ilman, että TiKV-asiakasajoympäristöä tarvitsee käynnistää.

## Ominaisuudet

- Yhden ytimen `hio`-ajoympäristössä yhteydet, TLS ja PD HTTP -pyynnöt suoritetaan kaikki nykyisellä ytimellä ilman säikeiden välistä yhteistä tilaa.
- `clap_args` hoitaa komentorivin jäsennyksen ja tukee automaattisia `--version`- ja `--help`-kohtia; jokaisella alikomennolla on oma ohjesivunsa.
- `serde_nt` lukee NestedText-muotoisen konfiguraation; prioriteettijärjestys on kiinteä: komentorivi > ympäristömuuttujat > `.nt` > oletusarvot.
- Varmennus tukee cleartextia, MD5:tä ja SCRAM-SHA-256:tta (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ja `--no-tls` ohjaavat siirron turvallisuutta; `--no-tls` on korkeimman prioriteetin asetus.
- Tulokset esitetään yhtenäisesti tasattuna taulukkona, CSV:nä tai JSONina; JSONissa kokonaisluvut, liukuluvut ja totta-arvot säilyttävät alkuperäiset tyypkinsä, ja loput arvot esitetään merkkijonoina.
- Kun palvelin palauttaa koodin `42501`, prosessi päättyy nollasta poikkeavalla poistumiskoodilla ja tulostaa toiminnallisen HINT-ohjeen.

## Kokoaminen ja käyttäminen

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Ohjelman voi myös suorittaa suoraan:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Globaalit asetukset

| Asetus | Kuvaus |
| --- | --- |
| `--host <HOST>` | PostgreSQL- tai anydbd-osoite, oletusarvo `127.0.0.1` |
| `--port <PORT>` | Portti, oletusarvo `5432` |
| `--user <USER>` | Kirjautumisrooli, jonka voi kirjoittaa muodossa `role@tenant` |
| `--password <PASSWORD>` | Salasana; jos sitä ei ole annettu, arvo luetaan muuttujasta `PGPASSWORD` |
| `--database <DATABASE>` | Kohdetietokanta |
| `--tenant <TENANT>` | Istunnon tenant; menee etusijalle roolin `role@tenant` tenant-osan edelle |
| `--keyspace-prefix <PREFIX>` | API v2:n keyspace-etuliite, oletusarvo `anydb` |
| `--pd <PD>` | PD HTTP -osoite, oletusarvo `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Pakottaa käyttämään avointa tekstiä ja ohittaa `sslmode`-asetuksen |
| `--format <FORMAT>` | `table`, `json` tai `csv`, oletusarvo `table` |
| `--config <PATH>` | Lue `.nt`-konfiguraatiotiedosto |

Selkeästi annettu `--keyspace-prefix` lähetetään käynnistysparametrina `keyspace` anydbd:lle, ja sitä käytetään myös `keyspace`- ja `doctor`-alikomennoiden PD API v2 -pyynnöissä.

Kirjautumisen reititys vastaa moduulia `pg/server`:

1. `--tenant` välitetään käynnistysparametrina `tenant` sekä asetuksena `options=-c tenant=...`.
2. `--user role@tenant` välittää yhdistetyn roolinimen suoraan palvelimen käsiteltäväksi.
3. TLS SNI käyttää asetusta `--host`; jos varmenteen peitto follows sopimusta `<tenant>.domain`, palvelin määrittää tenant-kohteen vasemmanpuoleisimman osatunnuksen perusteella.

## Konfiguraatiotiedostot

Esimerkki NestedText-muotoisesta konfiguraatiosta:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` toimii `statement_timeout`-arvon varmuusvarana vain, jos komentojen `tenant create` / `tenant set-timeout` yhteydessä ei ole annettu selkeää aikakatkaisuparametria. CLI ei aseta mitään globaalia kovaa ylärajaa, vaan lopullinen raja määräytyy tenantin, tietokannan, roolin ja istunnon nollasta poikkeavista arvoista pienimpänä arvona.

## Alikomennot

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` voidaan antaa useita kertoja. Interaktiivisessa tilassa lause päättyy merkkiin `;`, ja ohjelmasta poistutaan komendoilla `\q`, `quit` tai `exit`. `RowDescription`- ja `DataRow`-tiedot käsitellään suoraan protokollakerroksessa; taulukkotilassa rivit kerätään sarakkeiden leveyksien laskemista varten. Myös CSV- ja JSON-tilat tuetaan.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ladataa oletusarvoisesti vain tiedot; jos niitä ei löydy, lisätään `--auto-create`, jolloin suoritetaan `POST /pd/api/v2/keyspaces`. Jos tila ei ole `ENABLED`, `state` palauttaa nollasta poikkeavan poistumiskoodin.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` suorittaa nykyisessä istunnossa komennon `SET anydb.tenant`, mutta asetus ei säily prosessin päätyttyä; seuraavissa komentoissa tenant on annettava selkeästi asetuksella `--tenant acme`.

Aikakatkaisuparametreissa voidaan käyttää lisäosia `ms`, `s`, `m`, `h` ja `d`, jolloin syntyy komento `CREATE TENANT ... WITH (...)` tai `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Jos `SET` ylittää nykyisen tenantin ylärajan tai asettaa tenantin sisäisen ylärajan arvoksi `0`, palvelin palauttaa koodin `42501`; CLI näyttää sen sellaisenaan ja kehottaa pienentämään arvoa tai ottamaan yhteyttä `TenantAdmin`-tukeen. `RESET` saa alittaiset tason perimään tenantin ylärajan uudelleen.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roolit tallennetaan tauluun `SYS_META_ROLE` (fysinen taulu 14) ja ne eristetään tenanteittain; samannimiset roolit eivät näy muissa tenanteissa. Myös asetukset `--conn-limit` ja aikakatkaisujen ylärajat ovat tenantin asettamien kattoarvojen alaisia.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` toteuttaa keyset-sivutuksen `ORDER BY <pk>` -järjestyksessä (`WHERE (pk...) > (last_pk...)`) ja laskee rivittäin suoratoimisesti 256-bittisen deterministisen XOF-haavin (`ihash`), jolloin muistinkäyttö on O(1). Jokaisessa lohkoissa verrataan rivien määrää ja haavia; ensimmäisestä poikkeamasta ilmoitetaan validoidut rivit ja palautetaan nollasta poikkeava poistumiskoodi. `--sslmode` / `--no-tls` vaikuttaa samanaikaisesti molempiin päihin.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Suorittaa vain luku -kyselyt taulukoista `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ja `pg_billing_usage_daily`. Kun `export` käyttää globaalia muotoa `table`, se siirtyy automaattisesti CSV-muotoon; JSON-tulosteen voi määrittää `--format json` -asetuksella.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Tarkistetaan järjestyksessä PD:n versio, API v2 -keyspace-tila, alueiden määrä, Store-luettelo (mukaan lukien `slow_score`, jos PD tarjoaa sen) sekä PostgreSQL-portin selväteksti-yhteyden toimivuus ja `SSLRequest`-vaste. Jos PD:n, TiKVin (alueiden määrän tai Store-tilan) tai PostgreSQL-pisteen havaitseminen epäonnistuu, tai jos keyspace puuttuu, ei ole käytössä, Store on offline-tilassa, on haattu pois tai `slow_score` ylittää arvon 1, palautetaan nollasta poikkeava poistumiskoodi. Diagnostinen tuloste tulostetaan kuitenkin kokonaisuudessaan.

## TLS-ohjeet

- `disable`: lähetetään vain selvätekstinen `StartupMessage`.
- `allow`: lähetetään ensin selvätekstinen `StartupMessage`; jos palvelin torjuu yhteyden (esim. koodilla `28000`), muodostetaan uusi yhteys ja TLS päivitetään `SSLRequest`-pyynnöllä. Toimii samoin kuin libpq.
- `prefer`: lähetetään ensin `SSLRequest`; jos palvelin hyväksyy, TLS päivitetään. Jos palvelin torjuu pyynnön tai käsittely epäonnistuu, palataan selvätekstiin.
- `require`: TLS-päivitys on pakollinen, mutta varmenteen tarkistusta ei suoriteta (sama merkitys kuin libpq:ssä).
- `verify-ca`: tarkistaa varmenteiden ketjun mutta ei isännän nimeä; `verify-full`: tarkistaa sekä varmenteiden ketjun että isännän nimen. Juurivarmennetta haetaan ensin `SSL_CERT_FILE` -muuttujasta; jos sitä ei ole määritetty, kokeillaan yleisiä järjestelmäpakettipolkuja (Debian, RHEL, Alpine jne.), ja lopuksi palautetaan `SSL_CERT_DIR` -hakemistoon.

## Tunnetut rajoitukset

- `repl slot-status` tulostaa `pg_replication_slots`-taulukon alkuperäisen LSN-arvon. `pgoutput`-päiden päätepisteen viiveen ja TiKVin `ResolvedTs`-arvon tarkistaminen edellyttää suoraa yhteyttä TiKV/CDC-ajonaikaiseen ympäristöön, jota tämä CLI ei muodosta.
- `doctor` ilmoittaa PD-tilan, keyspace-tilan, alueiden kokonaismäärän, Store-terveyden (mukaan lukien PD:n paljastama `slow_score`) sekä PG-portin saavutettavuuden. Taulukoittainen alueiden jakautuminen ja kuormahuiput edellyttävät lisäksi PD:n tilastointirajapintaa.

## Testaus

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testien kattavuus:

- `clap_args`-argumenttien tulkinta, `serde_nt`-konfiguraation prioriteetit, `--sslmode` / `--no-tls` sekä `role@tenant`-kohteen muotoilu.
- SQL-generointi, keston analysointi, JSON/CSV-muotoilu ja lohkoittainen haavauslogiikka.
- Kevyt mock-PG Wire -vastaaja, joka on rakennettu `pg/net`-kuuntelijan avulla: selväteksti- ja SCRAM-SHA-256-tunnistautuminen, `shell -c`, `billing current`, `tenant create` -DDL:n alkuperäisen muodon tarkistus sekä virhekoodin `42501` läpivienti.
- `sslmode=allow`: selvätekstiyhteyden hylkäämisen koodilla `28000` jälkeen muodostetaan uusi yhteys ja päivitetään TLS. `hash_page`-virheen jälkeen yhteyttä voidaan edelleen käyttää uudelleen.
- Simuloidaan PD- ja PG-pisteitä ja varmistetaan, että `doctor` palauttaa nollasta poikkeavan poistumiskoodin, kun Store on offline-tilassa tai voimakkaasti kuormitettu, alueiden määrä puuttuu tai pakollinen TLS-tuki torjutaan.

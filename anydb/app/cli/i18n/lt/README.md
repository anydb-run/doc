# anydb_cli

`anydb` yra vieningas anydb komandų eilutės įėjimo taškas: tai ir grynai Rust parašytas interaktyvus PostgreSQL v3 klientas, ir vieno langelio operacijų įrankis organizacijoms, duomenų bazėms, rolėms, replicacijai bei apskaitai. Binarinis failas vadinamas `anydb`, krova – `anydb_cli`, ir ji sąmoningai vengia priklausomybės nuo `app/embed`, kad galėtų būti statoma lygiagrečiai su įterptiniu varikliu.

Protokolo sluoksnis tiesiogiai naudoja kadravimą ir TLS transportą iš [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), taip pat pradžios paketus, SCRAM-SHA-256, `RowDescription` ir `DataRow` kodavimo/dekodavimo metodus iš [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Raktų erdvės ir sveikatos stebėjimo komandos pasiekiamos per PD HTTP API v2 ir nereikalauja paleisti TiKV kliento vykdomosios aplinkos.

## Savybės

- Vieno branduolio `hio` vykdomojoje aplinkoje jungtys, TLS ir PD HTTP užklausos apdorojamos esamame branduolyje, be bendros būsenos tarp gijų.
- `clap_args` apdoroja komandų eilutės analizavimą ir palaiko automatinį `--version` / `--help`; kiekviena pakomanda turi savo atskirą pagalbos puslapį.
- `serde_nt` skaityti NestedText konfigūraciją; prioritetas fiksuotas: komandų eilutė > aplinkos kintamieji > `.nt` > numatytosios reikšmės.
- Autentifikacija palaiko atvirąjį tekstą, MD5 ir SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ir `--no-tls` valdo transporto saugumą; `--no-tls` turi aukščiausią prioritetą.
- Rezultatai vienodai išvedami kaip išlygintos lentelės, CSV arba JSON; JSON formatu sveikieji skaičiai, slankiojo kablelio skaičiai ir loginės reikšmės išlaiko natūralius tipus, o visos kitos reikšmės išvedamos kaip eilutės.
- Kai serveris grąžina `42501`, procesas baigiasi nuliui nelygiu baigimo kodu ir atspausdina veiksmingą HINT.

## Statyti ir paleisti

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Taip pat galite paleisti tiesiogiai:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Bendrieji parametrai

| Parametras | Aprašymas |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adresas, numatytoji reikšmė `127.0.0.1` |
| `--port <PORT>` | Prievadas, numatytoji reikšmė `5432` |
| `--user <USER>` | Prisijungimo rolė, kurią galima įrašyti kaip `role@org` |
| `--password <PASSWORD>` | Slaptažodis; jei nenurodytas, skaitoma `PGPASSWORD` |
| `--database <DATABASE>` | Tikslinė duomenų bazė |
| `--org <ORG>` | Sesijos organizacija; turi pirmenybę prieš organizaciją, nurodytą `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 raktų erdvės priešdėlis, numatytoji reikšmė `anydb` |
| `--pd <PD>` | PD HTTP adresas, numatytoji reikšmė `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Priverstinai naudojami nešifruoti duomenys, ignoruojant `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; pagal nutylėjimą `table` |
| `--config <PATH>` | Skaitymo `.nt` konfigūracijos failas |

Jei `--keyspace-prefix` nurodomas aiškiai, jis perduodamas anydbd kaip paleidimo parametras `keyspace` ir kartu naudojamas subkomandoms `keyspace` / `doctor` norint pasiekti PD API v2.

Prisijungimo maršrutizavimas atitinka `pg/server`:

1. `--org` perduodamas per paleidimo parametrą `org` ir `options=-c org=...`.
2. `--user role@org` sudėtinį vaidmens pavadinimą perduoda tiesiogiai serveriui, kad jis jį išspręstų.
3. TLS SNI naudoja `--host`; kai sertifikatas pakeičia `<org>.domain` konvenciją, serveris nustato org iš kairiausios žymos.

## Konfigūracijos failai

NestedText konfigūracijos pavyzdys:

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

`default_org_timeout` naudojamas kaip atsarginis `statement_timeout` tik tada, kai `org create` / `org set-timeout` aiškiai nenurodomi jokie laiko limito parametrai. CLI netaiko globalaus griežto viršutinio ribo; veiksmingas limitas yra mažiausia nulinė vertė tarp org, duomenų bazės, vaidmens ir sesijos lygių.

## Subkomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` galima nurodyti kelis kartus. Interaktyviuoju režimu instrukcijos baigiasi `;`, o `\q`, `quit` arba `exit` baigia sesiją. `RowDescription` ir `DataRow` tiesiogiai analizuoja protokolo sluoksnis; lentelių režimas renka eilutes, kad apskaičiuotų stulpelių plotį; taip pat palaikomi CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` pagal nutylėjimą atlieka tik įkėlimą; jei keyspace trūksta, pridėkite `--auto-create`, kad būtų išsiųsta `POST /pd/api/v2/keyspaces` užklausa. `state` grąžina nenulinį išėjimo kodą, kai būsena nėra `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` dabartinėje sesijoje vykdo `SET anydb.org` ir šis nustatymas neišlieka pasibaigus procesui; tolesnėse komandose reikėtų aiškiai nurodyti `--org acme`.

Laiko limitų parametrai palaiko `ms`, `s`, `m`, `h` ir `d` priesagas, generuodami `CREATE ORG ... WITH (...)` arba `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kai `SET` viršija esamą organizacijos limitą arba nustato organizacijos vidinį limitą į `0`, serveris grąžina `42501`; CLI jį rodo nepakeistą ir siūlo sumažinti vertę arba susisiekti su `OrgAdmin`. `RESET` verčia vaikinį lygį iš naujo paveldėti organizacijos limitą.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Paskyros saugomos `SYS_META_ROLE` (fizinė lentelė 14) ir yra izoliuotos pagal organizaciją; tokio paties pavadinimo paskyra kitose organizacijose nematoma. `--conn-limit` ir laiko limitų ribos taip pat apribojamos organizacijos viršutine riba.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` atlieka raktų rinkinio puslapiavimą per `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), srautiškai, eilutė po eilutės, apskaičiuodamas 256 bitų deterministinį XOF maišą (`ihash`) su O(1) atmintimi. Kiekviename bloke palyginami eilučių skaičius ir maiša; aptikus pirmąjį neatitikimą, išvedamas patikrintų eilučių skaičius ir grąžinamas nenulinis išėjimo kodas. `--sslmode` / `--no-tls` taikomi abiem galams vienu metu.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Neskaitomieji užklausimai į `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ir `pg_billing_usage_daily`. `export` automatiškai pereina prie CSV, kai globalus formatas yra `table`; norint eksportuoti JSON formatu, naudokite `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Nuosekliai tikrinama PD versija, API v2 raktų erdvės būsena, regionų skaičius, sandėlių sąrašas (įskaitant `slow_score`, jei jį pateikia PD) bei nešifruoto ryšio prieinamumas ir `SSLRequest` atsakas PostgreSQL porte. Nulinis kitoks išėjimo kodas grąžinamas, kai nepavyksta PD, TiKV (regionų skaičiaus ar sandėlio būsenos) arba PostgreSQL bandymai, kai raktų erdvė nėra arba yra išjungta, sandėlis neprisijungęs ar pažymėtas kaip pašalintas, arba `slow_score` viršija 1; vis dėlto generuojamas pilnas diagnostikos rezultatas.

## TLS pastabos

- `disable`: Siunčiamas tik nešifruotas `StartupMessage`.
- `allow`: Pirmiausia siunčiamas nešifruotas `StartupMessage`; jei serveris jį atmeta (pvz., klaida `28000`), prisijungiama iš naujo ir ryšys atnaujinamas iki TLS per `SSLRequest`. Atitinka libpq.
- `prefer`: Pirmiausia siunčiamas `SSLRequest`; jei serveris jį priima, ryšys atnaujinamas iki TLS, o jei atmeta arba derinys nepavyksta, grįžtama prie nešifruoto ryšio.
- `require`: TLS atnaujinimas privalomas, tačiau sertifikatas netikrinamas (atitinka libpq veikimo principus).
- `verify-ca`: Tikrinama sertifikato grandinė, bet ne hostname; `verify-full`: tikrinama ir grandinė, ir hostname. Pirminis sertifikatas pirmiausia skaitomas iš `SSL_CERT_FILE`; jei jo nėra, nuosekliai tikrinami įprasti sistemos saugyklos paketai (Debian, RHEL, Alpine ir kitos vietos), o galiausiai – `SSL_CERT_DIR` katalogas.

## Žinomi apribojimai

- `repl slot-status` pateikia tiesioginį LSN iš `pg_replication_slots`; nu galų iki galų uždelsa, susijusi su `pgoutput` ir TiKV `ResolvedTs`, reikalauja tiesioginio ryšio su TiKV/CDC vykdomąja aplinka, kurio šis CLI nenustato.
- `doctor` praneša apie PD, raktų erdves, bendrą regionų skaičių, sandėlių būklę (įskaitant PD atskleistą `slow_score`) ir PG porto prieinamumą; regionų pasiskirstymui pagal lenteles ir karštųjų taškų aptikimui reikalingos papildomos PD statistikos sąsajos.

## Testai

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testų aprėptis:

- `clap_args` analizavimas, `serde_nt` konfigūracijos prioritetas, `--sslmode` / `--no-tls` ir `role@org` tikslo formatavimas.
- SQL generavimas, trukmės analizavimas, JSON/CSV formatavimas ir maišos blokavimo logika.
- Lengvas imituojamas PG Wire atsakiklis, sukurtas ant `pg/net` klausytojo: nešifruoto ryšio ir SCRAM-SHA-256 autentifikavimas, `shell -c`, `billing current`, `org create` DDL perduodamojo tikrinimas ir `42501` perdavimas.
- `sslmode=allow` prisijungia iš naujo ir atnaujina ryšį iki TLS, kai nešifruotas ryšys atmestas su klaida `28000`; po `hash_page` klaidos ryšys išlieka pakartotinai naudojamas.
- Simuliuoja PD ir PG galines taškus, kad patikrintų, ar `doctor` grąžina nenulinę baigimo kodą, kai saugykla yra neprisijungusi arba perkrauta, trūksta regionų skaičiaus arba atmetamas reikalingas TLS.

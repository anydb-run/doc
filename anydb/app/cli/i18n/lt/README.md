# anydb_cli

`anydb` yra anydb bendroji komandinės eilutės prieigos punktas: tai ir grynojo Rusto interaktyvus PostgreSQL v3 klientas, ir visapusiška operacijų valdymo priemonė organizacijoms, duomenų bazėms, vaidmenims, replikacijai bei apmokestinimui. Dvejetainis failas pavadintas `anydb`, crate – `anydb_cli`; sąmoningai vengiama priklausomybių nuo `app/embed`, kad būtų galima kurti kartu su integruotu varikliu.

Protokolo sluoksnis tiesiogiai perima [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) kadrų formatą ir TLS perdavimą, taip pat [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) paleidimo paketų, SCRAM-SHA-256, `RowDescription` ir `DataRow` kodavimą bei dekodavimą. Raktų erdvės ir sveikatos patikros komandos pasiekiamos per PD HTTP API v2, todėl TiKV kliento vykdyklės paleisti nereikia.

## Funkcinės savybės

- Vieno branduolio `hio` vykdyklo režimu ryšiai, TLS ir PD HTTP užklausos apdorojami ant to paties branduolio, o gijos tarpusavyje būsena nesidalija.
- `clap_args` atsako už komandų eilutės analizę ir automatiškai pateikia `--version` / `--help`; kiekviena subkomanda turi atskirą pagalbos puslapį.
- `serde_nt` naudojamas NestedText konfigūracijai skaityti; prioritetas fiksuotas: komandų eilutė > aplinkos kintamieji > `.nt` failas > numatytosios reikšmės.
- Autentifikavimas palaiko paprastąjį tekstą, MD5 ir SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ir `--no-tls` naudojami perdavimo saugumui valdyti; didžiausią prioritetą turi `--no-tls`.
- Rezultatai vienareikšmiškai išvedami lygiu stalu, CSV arba JSON formatu; JSON formatu sveikieji skaičiai, slankieji skaičiai ir bool reikšmės išlaiko natūraliuosius tipus, o visos kitos reikšmės išvedamos kaip eilutės.
- Kai serveris grąžina `42501`, procesas baigiamas nulinio ne lygio išėjimo kodu ir išspausdinama HINT pastaba, pagal kurią galima imtis veiksmų.

## Statyti ir paleisti

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Galite tiesiog paleisti:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Bendrieji parametrai

| Parametras | Aprašymas |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adresas, numatytoji reikšmė `127.0.0.1` |
| `--port <PORT>` | Prievadas, numatytoji reikšmė `5432` |
| `--user <USER>` | Prisijungimo vaidmuo; galima užrašyti formatu `role@org` |
| `--password <PASSWORD>` | Slaptažodis; jei nenurodytas, skaitomas iš `PGPASSWORD` |
| `--database <DATABASE>` | Tikslinė duomenų bazė |
| `--org <ORG>` | Sesijos organizacija; turi didesnį prioritetą nei `role@org` organizacija |
| `--keyspace-prefix <PREFIX>` | API v2 raktų erdvės priešdelsnis; numatytoji reikšmė — `anydb` |
| `--pd <PD>` | PD HTTP adresas, numatytoji reikšmė `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Priverstinai naudoja nešifruotą perdavimą, ignoruoja `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; numatytoji reikšmė — `table` |
| `--config <PATH>` | Skaitymo `.nt` konfigūracijos failas |

Aiškiai nurodytas `--keyspace-prefix` perduodamas anydbd kaip `keyspace` paleidimo parametras ir kartu naudojamas `keyspace` / `doctor` subkomandose siekiant PD API v2.

Prisijungimo maršrutizavimas sutampa su `pg/server`:

1. `--org` perduodamas per `org` paleidimo parametrą ir `options=-c org=...`.
2. `--user role@org` sudėtinį vaidmens pavadinimą perduoda tiesiogiai serveriui analizei.
3. TLS SNI naudoja `--host`; kai sertifikatas dengia `<org>.domain` konvenciją, serveris iš kairiausio žymens išskiria org.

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

`default_org_timeout` veikia kaip `statement_timeout` atsarginė reikšmė tik tada, kai `org create` / `org set-timeout` nenurodytas laiko limito parametras. CLI nenustato globalaus griežto viršutinio ribo; faktiškai galiojanti riba yra mažiausia nenulinė reikšmė tarp org, duomenų bazės, vaidmens ir sesijos lygių.

## Subkomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` galima naudoti kelis kartus. Interaktyviuoju režimu sakiniai baigiami `;`, o `\q`, `quit` arba `exit` baigia sesiją. `RowDescription` ir `DataRow` analizuoja pats protokolo sluoksnis; stalo režimas kaupia eilutes, kad apskaičiuotų stulpelių plotį; taip pat palaikomi CSV / JSON formatai.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` pagal nutylėjimą atlieka tik įkėlimo operaciją; jei keyspace neegzistuoja, galima pridėti `--auto-create`, kad būtų išsiųsta `POST /pd/api/v2/keyspaces` užklausa. Kai būsena nėra `ENABLED`, `state` grąžina nulinio ne lygio išėjimo kodą.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` dabartinėje sesijoje atlieka `SET anydb.org`, tačiau šis nustatymas procesui pasibaigus nenusimato; tolesnėse komandose reikės aiškiai perduoti `--org acme`.

Laiko limito parametrai palaiko `ms`, `s`, `m`, `h` ir `d` priedus, generuodami `CREATE ORG ... WITH (...)` arba `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kai `SET` viršija dabartinės organizacijos viršutinę ribą arba organizacijos vidinė riba nustatoma į `0`, serveris grąžina `42501`; CLI šią klaidą pateikia nepakeistą ir siūlo sumažinti reikšmę arba susisiekti su `OrgAdmin`. `RESET` verčia žemesnius lygius iš naujo paveldėti organizacijos viršutinę ribą.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vaidmenys saugomi `SYS_META_ROLE` (fizinė lentelė 14) ir izoliuojami pagal organizaciją; to paties pavadinimo vaidmenys kitose organizacijose nematomi. `--conn-limit` ir laiko limitai taip pat ribojami organizacijos viršutinės ribos.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` atlieka raktų rinkinio puslapiavimą per `ORDER BY <pk>` (t. y. `WHERE (pk...) > (last_pk...)`), o O(1) atminties sąnaudomis eilutiniu būdu skaičiuoja 256 bitų deterministinį XOF maišą (`ihash`). Kiekviename bloke palyginami eilučių skaičius ir maišai; pirmą kartą aptikus neatitikimą, išvedamas patikrintų eilučių skaičius ir grąžinamas nulinio ne lygio išėjimo kodas. `--sslmode` / `--no-tls` taikomi abiem galams.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Tik skaitymo užklausos į `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ir `pg_billing_usage_daily`. Kai bendrasis formatas yra `table`, `export` automatiškai pereina prie CSV; naudojant `--format json` galima eksportuoti JSON formatu.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Nuosekliai tikrinama PD versija, API v2 raktų erdvės būsena, Regionų skaičius, Store sąrašas (jei PD pateikia `slow_score`, tikrinamas ir jis), taip pat atviro teksto ryšys su PostgreSQL uostu ir `SSLRequest` atsakymas. Kai nepavyksta aptikti PD, TiKV (Regionų skaičiaus ar Store būsenos) arba PostgreSQL, arba raktų erdvė trūksta / yra išjungta, Store yra neprisijungęs / pažymėtas kaip pašalintas, o `slow_score` viršija 1, programa grąžina ne nulinį grįžimo kodą; tačiau vis tiek generuojamas išsamus diagnostikos rezultatas.

## Su TLS susiję paaiškinimai

- `disable`: siunčiamas tik atviro teksto `StartupMessage`.
- `allow`: pirmiausia siunčiamas atviro teksto `StartupMessage`; jei serveris jį atmeta (pavyzdžiui, grąžina `28000`), ryšys atnaujinamas ir per `SSLRequest` keliamas į TLS. Atitinka libpq elgseną.
- `prefer`: pirmiausia siunčiamas `SSLRequest`; jei serveris jį priima, ryšys keliamas į TLS, o jei atmetamas arba derinys nepavyksta, grįžtama prie atviro teksto ryšio.
- `require`: TLS kelimas privalomas, tačiau sertifikatai netikrinami (semantika atitinka libpq).
- `verify-ca`: tikrinama sertifikatų grandinė, tačiau ne tikrinamas pagrindinio kompiuterio vardas; `verify-full`: tikrinama ir sertifikatų grandinė, ir pagrindinio kompiuterio vardas. Pirmiausia šaknies sertifikatas skaitomas iš `SSL_CERT_FILE`; jei jis nerandamas, nuosekliai bandomi įprasti sistemos sertifikatų paketai (Debian, RHEL, Alpine ir kiti keliai), o galiausiai pereinama prie `SSL_CERT_DIR` katalogo.

## Žinomi apribojimai

- `repl slot-status` pateikia `pg_replication_slots` esantį brutinį LSN; visos grandinės `pgoutput` ir TiKV `ResolvedTs` delsos matavimui būtinas tiesioginis ryšys su TiKV/CDC vykdomąja aplinka, tačiau šis CLI tokio ryšio nenustato.
- `doctor` praneša apie PD, raktų erdves, bendrą Regionų skaičių, Store sveikatą (įskaitant PD pateikiamą `slow_score`) ir PG uosto pasiekiamumą; Regionų pasiskirstymui lentelių lygmeniu ir karštųjų taškų aptikimui reikalingos papildomos PD statistikos sąsajos.

## Testai

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testavimo aprėptis:

- `clap_args` analizavimas, `serde_nt` konfigūracijos prioritetai, `--sslmode` / `--no-tls` ir `role@org` tikslo formatas.
- SQL generavimas, trukmės analizavimas, JSON/CSV formatavimas ir maišos blokavimo logika.
- Lengvasis PG Wire imituojamasis atsakiklis, sukurtas remiantis `pg/net` klausytoju: palaiko atviro teksto ir SCRAM-SHA-256 autentifikavimą, `shell -c`, `billing current`, `org create` DDL perdavimo patikrą ir `42501` perdavimą.
- `sslmode=allow` atviro teksto ryšiui atmetus dėl `28000` klaidos atnaujina ryšį ir kelia jį į TLS; net kilus `hash_page` klaidai, ryšį vis tiek galima naudoti iš naujo.
- Imituojami PD ir PG galiniai taškai, siekiant patikrinti, ar `doctor` grąžina ne nulinį grįžimo kodą, kai Store yra neprisijungęs arba perkrautas, trūksta Regionų skaičiaus arba atmetamas reikalingas TLS.

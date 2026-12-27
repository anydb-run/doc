# anydb_cli

`anydb` yra „anydb" vieningas komandinės eilutės prieigos punktas: tai ir grynojo Rusto interaktyvusis klientas PostgreSQL v3, ir operacinių veiksmų įrankis, skirtas organizacijoms, duomenų bazėms, vaidmenims, replikacijai bei apskaitai. Dvejetainis failas vadinamas `anydb`, crate – `anydb_cli`, o priklausomybė nuo `app/embed` tyčia vengžiama, kad jį būtų galima kompiliuoti lygiagrečiai su integruotuoju varikliu.

Protokolo sluoksnis tiesiogiai naudoja [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) kadrų formatą ir TLS perdavimą bei [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) paleidimo paketus, SCRAM-SHA-256, `RowDescription` ir `DataRow` kodavimą/dekodavimą.

## Funkcinės savybės

- Vieno branduolio `hio` veikimo metu ryšys ir TLS derinimas apdorojami tame pačiame branduolyje; būsena tarp gijų nesidalijama.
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

Taip pat galima paleisti tiesiogiai:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Bendrieji parametrai

- `--host <HOST>`: PostgreSQL / anydbd adresas, pagal numatytuosius nustatymus `127.0.0.1`
- `--port <PORT>`: uostas, pagal numatytuosius nustatymus `5432`
- `--user <USER>`: prisijungimo vaidmuo, gali būti nurodytas kaip `role@org`
- `--password <PASSWORD>`: slaptažodis; jei nepateiktas, skaitomas `PGPASSWORD`
- `--database <DATABASE>`: tikslinė duomenų bazė
- `--org <ORG>`: sesijos organizacija; jos prioritetas didesnis nei organizacijos, nurodytos `role@org`
- `--keyspace-prefix <PREFIX>`: visiems varikliams bendras raktų erdvės priešdėlis, pagal numatytuosius nustatymus `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: priverstinai naudoti nešifruotą perdavimą, nepaisant `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; pagal numatytuosius nustatymus `table`
- `--config <PATH>`: nuskaito `.nt` konfigūracijos failą

Aiškiai nurodytas `--keyspace-prefix` perduodamas anydbd kaip paleidimo parametras `keyspace`.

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

Pranešama apie sukonfigūruotą raktų erdvės priešdėlį ir pasirinktą variklį (`--engine`), o kai įjungta `pg`, tikrinamas nešifruotas PostgreSQL uosto pasiekiamumas ir `SSLRequest` atsakas. Kai `--engine` reikšmė netinkama, PostgreSQL patikra nepavyksta arba baigiasi laikas, arba atmetamas reikalaujamas TLS, grąžinamas nenulinis išėjimo kodas; visa diagnostikos išvestis vis tiek sugeneruojama.

## Su TLS susiję paaiškinimai

- `disable`: siunčiamas tik atviro teksto `StartupMessage`.
- `allow`: pirmiausia siunčiamas atviro teksto `StartupMessage`; jei serveris jį atmeta (pavyzdžiui, grąžina `28000`), ryšys atnaujinamas ir per `SSLRequest` keliamas į TLS. Atitinka libpq elgseną.
- `prefer`: pirmiausia siunčiamas `SSLRequest`; jei serveris jį priima, ryšys keliamas į TLS, o jei atmetamas arba derinys nepavyksta, grįžtama prie atviro teksto ryšio.
- `require`: TLS kelimas privalomas, tačiau sertifikatai netikrinami (semantika atitinka libpq).
- `verify-ca`: tikrinama sertifikatų grandinė, tačiau ne tikrinamas pagrindinio kompiuterio vardas; `verify-full`: tikrinama ir sertifikatų grandinė, ir pagrindinio kompiuterio vardas. Pirmiausia šaknies sertifikatas skaitomas iš `SSL_CERT_FILE`; jei jis nerandamas, nuosekliai bandomi įprasti sistemos sertifikatų paketai (Debian, RHEL, Alpine ir kiti keliai), o galiausiai pereinama prie `SSL_CERT_DIR` katalogo.

## Žinomi apribojimai

- `repl slot-status` išveda pradinį LSN iš `pg_replication_slots`; `pgoutput` ir replikacijos žymės delsą nuo vieno galo iki kito reikia tikrinti tiesiogiai užklausiant serverio replikacijos vykdymo duomenis.
- `doctor` tikrina mazgų pasiekiamumą, TLS derinimą ir variklių jungiklių konfigūraciją, tačiau neteikia lentelių lygmens fragmentų paskirstymo informacijos.

## Testai

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testavimo aprėptis:

- `clap_args` analizavimas, `serde_nt` konfigūracijos prioritetai, `--sslmode` / `--no-tls` ir `role@org` tikslo formatas.
- SQL generavimas, trukmės analizavimas, JSON/CSV formatavimas ir maišos blokavimo logika.
- Lengvasis PG Wire imituojamasis atsakiklis, sukurtas remiantis `pg/net` klausytoju: palaiko atviro teksto ir SCRAM-SHA-256 autentifikavimą, `shell -c`, `billing current`, `org create` DDL perdavimo patikrą ir `42501` perdavimą.
- `sslmode=allow` atviro teksto ryšiui atmetus dėl `28000` klaidos atnaujina ryšį ir kelia jį į TLS; net kilus `hash_page` klaidai, ryšį vis tiek galima naudoti iš naujo.
- Simuliuojami PostgreSQL TCP ir `SSLRequest` galiniai taškai, tikrinant, ar `doctor` grąžina nenulinį išėjimo kodą, kai uostas nepasiekiamas arba atmetamas reikalaujamas TLS.

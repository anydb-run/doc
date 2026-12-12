# anydb_cli

`anydb` yra anydb bendra komandinės eilutės prieigos priemonė: tai ir grynuoju Rustu sukurtas interaktyvus PostgreSQL v3 klientas, ir visapusiška eksploatavimo priemonė, skirta nuomotojams, duomenų bazėms, vaidmenims, replikacijai bei apskaitai. Binarinis failas vadinamas `anydb`, crate – `anydb_cli`, sąmoningai nenaudojamas `app/embed`, todėl galima kurti lygiagrečiai su integruotu varikliu.

Protokolo sluoksnis tiesiogiai naudoja [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) kadravimo ir TLS perdavimo mechanizmus, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) paleidimo paketus, SCRAM-SHA-256, taip pat `RowDescription` ir `DataRow` kodavimo bei dekodavimo mechanizmus. Į keyspace ir patikros komandas pasiekiama per PD HTTP API v2, todėl TiKV kliento paleidimo aplinkos nereikia.

## Savybės

- Vieno branduolio `hio` paleidimo aplinkoje ryšiai, TLS ir PD HTTP užklausos apdorojami tame pačiame branduolyje, todėl tarp gijų bendra būsena nenaudojama.
- `clap_args` atsako už komandinės eilutės analizavimą, palaiko automatinį `--version` / `--help`; kiekvienas subkomandas turi atskirą pagalbos puslapį.
- `serde_nt` skaito NestedText konfigūraciją; prioritetų tvarka fiksuota: komandinė eilutė > aplinkos kintamieji > `.nt` > numatytosios reikšmės.
- Autentifikuojant palaikomi cleartext, MD5 ir SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ir `--no-tls` valdo perdavimo saugumą; `--no-tls` turi aukščiausią prioritetą.
- Rezultatai vienodai pateikiami suformuotu stalu, CSV arba JSON formatu; JSON formatu sveikieji skaičiai, skaičiai su kableliu ir loginės reikšmės išsaugomi natūraliais tipais, o visa kita pateikiama kaip tekstinės eilutės.
- Kai serveris grąžina `42501`, procesas baigiamas nenulinio grąžos kodo, o ekrane rodoma praktiškai panaudojama HINT.

## Kūrimas ir paleidimas

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Taip pat galima paleisti tiesiogiai:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Bendrieji parametrai

| Parametras | Aprašymas |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd adresas, pagal nutylėjimą `127.0.0.1` |
| `--port <PORT>` | Prievadas, pagal nutylėjimą `5432` |
| `--user <USER>` | Prisijungimo vaidmuo; galima nurodyti kaip `role@tenant` |
| `--password <PASSWORD>` | Slaptažodis; jei nenurodytas, skaitomas iš `PGPASSWORD` |
| `--database <DATABASE>` | Tikslinė duomenų bazė |
| `--tenant <TENANT>` | Sesijos nuomotojas; turi pirmenybę prieš nuomotoją, nurodytą `role@tenant` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace priešdėlis, pagal nutylėjimą `anydb` |
| `--pd <PD>` | PD HTTP adresas, pagal nutylėjimą `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Priverstinis nešifruotas ryšys; ignoruoja `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, pagal nutylėjimą `table` |
| `--config <PATH>` | Skaito `.nt` konfigūracijos failą |

Aiškiai nurodytas `--keyspace-prefix` kaip paleidimo parametras `keyspace` perduodamas anydbd, be to, jį gali naudoti subkomandos `keyspace` / `doctor` kreipdamosi į PD API v2.

Prisijungimo maršrutas suderintas su `pg/server`:

1. `--tenant` perduodamas paleidimo parametru `tenant` ir `options=-c tenant=...`.
2. `--user role@tenant` perduoda sudėtinį vaidmens pavadinimą tiesiogiai serveriui analizuoti.
3. TLS SNI naudoja `--host`; kai sertifikatas pagal `<tenant>.domain` susitarimą pakeičiamas, serveris nustato nuomotoją pagal kairiausią žymą.

## Konfigūracijos failas

NestedText konfigūracijos pavyzdys:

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

`default_tenant_timeout` naudojamas kaip galutinis `statement_timeout` rezervas tik tada, kai `tenant create` / `tenant set-timeout` nenurodomas joks aiškus laiko limito parametras. CLI netaiko jokio bendro griežto viršutinio limito; galutinį limitą lemia mažiausia nenulinė reikšmė iš nuomotojo, duomenų bazės, vaidmens ir sesijos lygių.

## Subkomandos

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` galima nurodyti kelis kartus. Interaktyviuoju režimu sakinys baigiamas `;`, o išėjimą nurodo `\q`, `quit` arba `exit`. `RowDescription` ir `DataRow` analizuoja pats protokolo sluoksnis; stalo režimas renka eilutes, kad apskaičiuotų stulpelių plotį. CSV / JSON taip pat palaikomi.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` pagal nutylėjimą tik įkelia; jei elementas trūksta, pridedamas `--auto-create` ir atliekamas `POST /pd/api/v2/keyspaces`. Jei būsena nėra `ENABLED`, `state` grąžina nenulinį grąžos kodą.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` dabartinėje sesijoje atlieka `SET anydb.tenant`; procesui pasibaigus pakeitimas neišlieka, todėl tolesnėse komandose reikia aiškiai nurodyti `--tenant acme`.

Laiko limito parametrams galima naudoti `ms`, `s`, `m`, `h` ir `d` priesagas; jais generuojama `CREATE TENANT ... WITH (...)` arba `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kai `SET` viršija dabartinio nuomotojo limitą arba nuomotojo vidinis limitas nustatomas į `0`, serveris grąžina `42501`; CLI šią klaidą rodo nepakeistą ir pataria sumažinti reikšmę arba susisiekti su `TenantAdmin`. `RESET` verčia žemesnio lygio sluoksnius iš naujo paveldėti nuomotojo limitą.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Vaidmenys saugomi `SYS_META_ROLE` (fizinis lentelės numeris 14) ir izoliuojami pagal nuomotoją; to paties pavadinimo vaidmenys kituose nuomotojose nematomi. `--conn-limit` ir laiko limitų viršutinės ribos taip pat apribojamos nuomotojo nustatytų lubų.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` atlieka keyset puslapiavimą pagal `ORDER BY <pk>` (naudojant `WHERE (pk...) > (last_pk...)`), eilutėmis srautiškai apskaičiuoja 256 bitų deterministinį XOF maišą (`ihash`), o atminties naudojimas yra O(1). Kiekviename bloke palyginamos eilučių skaičius ir maišai; aptikus pirmąjį skirtumą, išvedamas patikrintų eilučių skaičius ir grąžinamas nenulinis grįžimo kodas. Parametrai `--sslmode` / `--no-tls` veikia abiem galais vienu metu.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Skaitomosios užklausos į `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ir `pg_billing_usage_daily`. Kai `export` naudoja globalųjį formatą `table`, automatiškai perjungiamas į CSV; norint eksportuoti JSON, galima nurodyti `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Nuosekliai tikrinama PD versija, API v2 keyspace būsena, Region skaičius, Store sąrašas (įskaitant `slow_score`, jei PD jį pateikia) bei PostgreSQL uosto atvirojo teksto ryšio ir `SSLRequest` atsako patikra. Jei nepavyksta aptikti PD, TiKV (Region skaičiaus ar Store būsenos) arba PostgreSQL, taip pat jei keyspace trūksta, nėra įjungtas, Store neprisijungęs, yra tombstone arba `slow_score` viršija 1, grąžinamas nenulinis grįžimo kodas, tačiau diagnostikos rezultatai vis tiek išvedami visi.

## TLS paaiškinimas

- `disable`: siunčiamas tik atvirojo teksto `StartupMessage`.
- `allow`: pirmiausia siunčiamas atvirojo teksto `StartupMessage`; jei serveris jį atmeta (pvz., `28000`), atidaromas naujas ryšys ir per `SSLRequest` atnaujinamas TLS. Veikia taip pat kaip libpq.
- `prefer`: pirmiausia siunčiamas `SSLRequest`; jei serveris jį priima, atnaujinamas TLS, o jei atmeta arba derinys nepavyksta, grįžtama prie atvirojo teksto.
- `require`: TLS atnaujinimas privalomas, tačiau sertifikatai netikrinami (semantika sutampa su libpq).
- `verify-ca`: tikrinama sertifikatų grandinė, bet netikrinamas kompiuterio vardas; `verify-full`: tikrinamos ir sertifikatų grandinė, ir kompiuterio vardas. Šakninis sertifikatas pirmiausia siekiamas iš `SSL_CERT_FILE`, jei to nėra, nuosekliai tikrinami įprasti sisteminiai paketai (Debian, RHEL, Alpine ir kt. keliai), o galiausiai naudojamas katalogas `SSL_CERT_DIR`.

## Žinomos ribos

- `repl slot-status` išveda `pg_replication_slots` pradinį LSN; `pgoutput` galas-į-galą delsai ir TiKV `ResolvedTs` nustatyti būtinas tiesioginis ryšys su TiKV/CDC vykdomąja aplinka, tačiau šis CLI jo nenustato.
- `doctor` pateikia informaciją apie PD, keyspace, bendrą Region skaičių, Store būklę (įskaitant PD atskleidžiamą `slow_score`) ir PG uosto pasiekiamumą; Region pasiskirstymui pagal kiekvieną lentelę ir karštosioms vietoms nustatyti reikalingi papildomi PD statistikos sąsajos taškai.

## Testavimas

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Testavimo apimtis:

- `clap_args` analizė, `serde_nt` konfigūracijos prioritetai, `--sslmode` / `--no-tls` ir tikslo `role@tenant` formatavimas.
- SQL generavimas, trukmės analizė, JSON/CSV formatavimas ir maišo skaidymo logika.
- Lengvas mock PG Wire atsakiklis, sukurtas naudojant `pg/net` klausytoją: atvirojo teksto ir SCRAM-SHA-256 autentifikavimas, `shell -c`, `billing current`, `tenant create` DDL tikrinimas žodžioti, taip pat `42501` pralaidumas.
- `sslmode=allow` atveju, atvirojo teksto ryšiui atmetus su `28000`, atidaromas naujas ryšys ir atnaujinamas TLS; net ir įvykus `hash_page` klaidai, ryšis vis tiek gali būti panaudotas iš naujo.
- Imituojami PD ir PG galai, patikrinama, kad neprisijungus ar didelės apkrovos Store, trūkstant Region skaičiaus arba atmetus privalomą TLS, `doctor` grąžina nenulinį grįžimo kodą.

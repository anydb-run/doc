# anydb_cli

`anydb` је јединствени командни интерфејс за anydb: представља и интерактивни клијент написан искључиво у Rust-у за PostgreSQL v3, и оперативни алат за управљање организацијама, базама података, улогама, репликацијом и наплатом. Извршна датотека названа је `anydb`, crate `anydb_cli`, а зависност од `app/embed` намерно је избегнута како би се могла паралелно компилирати са уграђеним енџином.

Протоколни слој директно поново користи формат оквира и TLS пренос из [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), као и кодирање/декодирање пакета за покретање, SCRAM-SHA-256, `RowDescription` и `DataRow` из [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto).

## Features

- У `hio` окружењу са једним језгром, и веза и TLS руковање обрађују се на текућем језгру, без дељења стања између нити.
- `clap_args` is responsible for command-line parsing and supports automatically providing `--version` / `--help`; each subcommand has its own help page.
- `serde_nt` is used to read NestedText configuration; the priority is fixed as: command line > environment variables > `.nt` file > defaults.
- Authentication supports plaintext, MD5, and SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` and `--no-tls` are used to control transport security; among them, `--no-tls` has the highest priority.
- Results are uniformly output in aligned table, CSV, or JSON format; in JSON, integers, floating-point numbers, and booleans retain their native types, while all other values are output as strings.
- When the server returns `42501`, the process terminates with a non-zero exit code and prints an actionable HINT.

## Компилација и покретање

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Такође се може директно покренути:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобалне опције

- `--host <HOST>`: адреса PostgreSQL-а / anydbd-а, подразумевано `127.0.0.1`
- `--port <PORT>`: порт, подразумевано `5432`
- `--user <USER>`: улог за пријаву, који се може навести у облику `role@org`
- `--password <PASSWORD>`: лозинка; ако није наведена, чита се из `PGPASSWORD`
- `--database <DATABASE>`: циљна база података
- `--org <ORG>`: организација сесије; има предност над организацијом наведеном у `role@org`
- `--keyspace-prefix <PREFIX>`: заједнички префикс простора кључева за све енџине, подразумевано `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: форсира нешифровани пренос и занемарује `sslmode`
- `--format <FORMAT>`: `table`, `json`, `csv`; подразумевано `table`
- `--config <PATH>`: чита `.nt` датотеку са подешавањима

Експлицитно наведени `--keyspace-prefix` прослеђује се anydbd-у као параметар за покретање `keyspace`.

Ruta prijave je usklađena sa `pg/server`:

1. `--org` se prosleđuje kroz startni parametar `org` i `options=-c org=...`.
2. `--user role@org` direktno prosleđuje složeno ime uloge serveru na razrešavanje.
3. TLS SNI koristi `--host`; kada sertifikat pokriva konvenciju `<org>.domain`, server izdvaja org iz krajnje leve oznake.

## Датотеке конфигурације

Пример конфигурације у формату NestedText:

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

`default_org_timeout` se koristi kao rezervna vrednost za `statement_timeout` samo kada u `org create` / `org set-timeout` nije eksplicitno naveden parametar tajmauta. CLI ne postavlja globalno tvrdo ograničenje; stvarno važeće ograničenje je najmanja vrednost različita od nule na nivou org-a, baze podataka, uloge i sesije.

## Потнаредбе

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` se može koristiti više puta. U interaktivnom režimu naredbe se završavaju sa `;`, a sesija se može završiti sa `\q`, `quit` ili `exit`. `RowDescription` i `DataRow` direktno parsira protokolni sloj; tabelarni režim prikuplja redove radi izračunavanja širine kolona; CSV / JSON formati su takođe podržani.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` izvršava `SET anydb.org` u trenutnoj sesiji, ali to podešavanje se ne čuva nakon izlaska iz procesa; naredne komande treba eksplicitno da proslede `--org acme`.

Parametri tajmauta podržavaju sufikse `ms`, `s`, `m`, `h` i `d`, i generišu `CREATE ORG ... WITH (...)` ili `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Kada `SET` prekorači trenutni limit organizacije ili kada se interni limit organizacije postavi na `0`, server vraća `42501`; CLI doslovno prikazuje tu grešku i predlaže smanjenje vrednosti ili kontaktiranje `OrgAdmin`. `RESET` omogućava podnivoima da ponovo naslede limit organizacije.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Uloge se čuvaju u `SYS_META_ROLE` (fizička tabela 14) i izolovane su po organizaciji; uloge sa istim imenom nisu vidljive u drugim organizacijama. `--conn-limit` i gornje granice tajmauta takođe podležu limitu organizacije.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` izvršava keyset paginaciju pomoću `ORDER BY <pk>` (tj. `WHERE (pk...) > (last_pk...)`), uz O(1) memorije i tokovno računanje 256-bitnog determinističkog XOF heša (`ihash`) red po red. Za svaki blok upoređuje broj redova i vrednost heša; pri prvoj pronađenoj razlici ispisuje broj verifikovanih redova i vraća izlazni kod različit od nule. `--sslmode` / `--no-tls` se primenjuju na oba kraja.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Упити само за читање за `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. Када је глобални формат подешен на `table`, `export` се аутоматски враћа на CSV; помоћу `--format json` извоз је могућ у формату JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Пријављује конфигурисани префикс простора кључева и одабрани енџин (`--engine`), а када је `pg` омогућен, проверава нешифровану доступност PostgreSQL порта и одговор на `SSLRequest`. Ако је вредност `--engine` неважећа, детектовање PostgreSQL-а не успе или истекне време чекања, или је захтев за TLS одбијен, враћа се ненулти код изласка; пун дијагностички излаз ипак се генерише.

## Напомене о TLS-у

- `disable`: шаље се само нешифрован `StartupMessage`.
- `allow`: најпре се шаље нешифрован `StartupMessage`; ако сервер одбије (нпр. врати `28000`), веза се поново успоставља и преко `SSLRequest` надограђује на TLS. Понашање је у складу са libpq-ом.
- `prefer`: најпре се шаље `SSLRequest`; ако сервер прихвати, врши се надоградња на TLS, а ако одбије или дође до неуспеха рукопоdjе, враћа се на нешифровану везу.
- `require`: надоградња на TLS је обавезна, али се сертификати не проверавају (у складу са семантиком libpq-а).
- `verify-ca`: проверава се ланац сертификата, али не и име домаћина; `verify-full`: истовремено се проверавају и ланац сертификата и име домаћина. Најпре се читају коренски сертификати из `SSL_CERT_FILE`; ако нису пронађени, последично се покушавају уобичајени системски пакети сертификата (Debian, RHEL, Alpine и др. путање), а на крају се враћа на директоријум `SSL_CERT_DIR`.

## Позната ограничења

- `repl slot-status` враћа изворни LSN из `pg_replication_slots`; крај-до-крај кашњење за `pgoutput` и репликациону водену линију морају се проверавати директним упитом о раду репликације на серверу.
- `doctor` проверава доступност чворова, TLS договарање и конфигурацију укључених/искључених енџина, али не пружа информације о распореду фрагмената на нивоу табела.

## Тестови

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Обухват тестирања:

- Парсирање `clap_args`, приоритет конфигурације `serde_nt`, `--sslmode` / `--no-tls` и формат одредишта `role@org`.
- Генерисање SQL-а, парсирање трајања, форматирање JSON/CSV и логика хаш-блокова.
- Лаган PG Wire симулирани одговарач заснован на слушалици `pg/net`: подржава нешифровану и SCRAM-SHA-256 аутентификацију, `shell -c`, пропусну верификацију DDL-а за `billing current` и `org create`, као и пропус грешке `42501`.
- `sslmode=allow` се, након што нешифрована веза буде одбијена због грешке `28000`, поново повезује и надограђује на TLS; чак и у случају грешке `hash_page`, веза се и даље може поново искористити.
- Симулира TCP и `SSLRequest` крајње тачке PostgreSQL-а како би проверило да ли `doctor` враћа ненулти код изласка када је порт недоступан или је захтевани TLS одбијен.

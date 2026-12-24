# anydb_cli

`anydb` is the unified command-line entry point of anydb: it is both a pure Rust interactive client for PostgreSQL v3 and a comprehensive operations tool for organizations, databases, roles, replication, and billing. The binary is named `anydb`, the crate is named `anydb_cli`, and it intentionally avoids depending on `app/embed` so that it can be built in parallel with the embedded engine.

The protocol layer directly reuses the frame format and TLS transport from [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), as well as the encoding/decoding of startup packets, SCRAM-SHA-256, `RowDescription`, and `DataRow` from [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Keyspace and health check commands are accessed via the PD HTTP API v2 without starting the TiKV client runtime.

## Features

- Under the single-core `hio` runtime, connections, TLS, and PD HTTP requests are all handled on the current core, and no state is shared between threads.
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

You can also run directly:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобалне опције

| Опција | Опис |
| --- | --- |
| `--host <HOST>` | Адреса PostgreSQL-а / anydbd-а, подразумевано `127.0.0.1` |
| `--port <PORT>` | Порт, подразумевано `5432` |
| `--user <USER>` | Login role, can be written in the `role@org` form |
| `--password <PASSWORD>` | Password; if not provided, `PGPASSWORD` is read |
| `--database <DATABASE>` | Циљна база података |
| `--org <ORG>` | Session organization; its priority is higher than the organization in `role@org` |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace prefix, defaults to `anydb` |
| `--pd <PD>` | PD HTTP адреса, подразумевано `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | prisilno koristi prenos čistim tekstom, ignoriše `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; podrazumevano `table` |
| `--config <PATH>` | Учитава `.nt` датотеку конфигурације |

Eksplicitno naveden `--keyspace-prefix` prosleđuje se anydbd-u kao startni parametar `keyspace`, a koriste ga i podkomande `keyspace` / `doctor` za pristup PD API v2.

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
pd: 127.0.0.1:2379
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

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` podrazumevano izvršava samo operaciju učitavanja; ako keyspace ne postoji, možete dodati `--auto-create` da biste poslali zahtev `POST /pd/api/v2/keyspaces`. Kada status nije `ENABLED`, `state` vraća izlazni kod različit od nule.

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

Последично проверавају: верзију PD-а, стање простора кључева API-ја v2, број Region-а, листу Store-ова (ако PD обезбеђује `slow_score`, проверава се и та вредност), као и нешифровану везу на PostgreSQL порту и одговор на `SSLRequest`. Ако детекција PD-а, TiKV-а (број Region-а или стање Store-ова) или PostgreSQL-а не успее, или ако простор кључева недостаје или је онеспособљен, Store је ван мреже или маркиран као опустошен, или `slow_score` прелази 1, програм враћа ненуласти код изласка; пун дијагностички излаз и даље се генерише.

## Напомене о TLS-у

- `disable`: шаље се само нешифрован `StartupMessage`.
- `allow`: најпре се шаље нешифрован `StartupMessage`; ако сервер одбије (нпр. врати `28000`), веза се поново успоставља и преко `SSLRequest` надограђује на TLS. Понашање је у складу са libpq-ом.
- `prefer`: најпре се шаље `SSLRequest`; ако сервер прихвати, врши се надоградња на TLS, а ако одбије или дође до неуспеха рукопоdjе, враћа се на нешифровану везу.
- `require`: надоградња на TLS је обавезна, али се сертификати не проверавају (у складу са семантиком libpq-а).
- `verify-ca`: проверава се ланац сертификата, али не и име домаћина; `verify-full`: истовремено се проверавају и ланац сертификата и име домаћина. Најпре се читају коренски сертификати из `SSL_CERT_FILE`; ако нису пронађени, последично се покушавају уобичајени системски пакети сертификата (Debian, RHEL, Alpine и др. путање), а на крају се враћа на директоријум `SSL_CERT_DIR`.

## Позната ограничења

- `repl slot-status` враћа изворни LSN из `pg_replication_slots`; за крај-до-крај кашњење између `pgoutput`-а и TiKV-овог `ResolvedTs` потребно је директно повезивање са TiKV/CDC радним окружењем, које овај CLI не успоставља.
- `doctor` пријављује стање PD-а, простор кључева, укупан број Region-а, здравље Store-ова (укључујући `slow_score` који обезбеђује PD) и доступност PG порта; за расподелу Region-а на нивоу табеле и детекцију врућих тачака потребни су додатни PD статистички интерфејси.

## Тестови

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Обухват тестирања:

- Парсирање `clap_args`, приоритет конфигурације `serde_nt`, `--sslmode` / `--no-tls` и формат одредишта `role@org`.
- Генерисање SQL-а, парсирање трајања, форматирање JSON/CSV и логика хаш-блокова.
- Лаган PG Wire симулирани одговарач заснован на слушалици `pg/net`: подржава нешифровану и SCRAM-SHA-256 аутентификацију, `shell -c`, пропусну верификацију DDL-а за `billing current` и `org create`, као и пропус грешке `42501`.
- `sslmode=allow` се, након што нешифрована веза буде одбијена због грешке `28000`, поново повезује и надограђује на TLS; чак и у случају грешке `hash_page`, веза се и даље може поново искористити.
- Симулирају се крајње тачке PD-а и PG-а како би се проверило да ли `doctor` враћа ненуласти код изласка када је Store ван мреже или преоптерећен, када недостаје број Region-а или када је захтевани TLS одбијен.

# anydb_cli

`anydb` е единствениот команден интерфејс за anydb: тој е интерактивен клиент за PostgreSQL v3 целосно имплементиран во Rust, а воедно и сè-во-едно алатка за оперативни задачи поврзани со закупци, бази на податоци, улоги, репликација и наплата. Бинарниот датотека се вика `anydb`, а crate-от `anydb_cli`; намерно не зависи од `app/embed`, па може да се гради паралелно со вградениот механизам.

Протоколниот слој директно го користи делењето на рамки и TLS-преносот од [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), како и пакетот за иницијализација, SCRAM-SHA-256, `RowDescription` и кодирањето/декодирањето на `DataRow` од [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Командите за keyspace и проверка пристапуваат преку PD HTTP API v2, без потреба од покретување на клиентскиот runtime на TiKV.

## Карактеристики

- Во еднојадарен `hio` runtime, врските, TLS и PD HTTP-барањата се обработуваат на истото јадро, без споделена состојба меѓу нишките.
- `clap_args` се грижи за парсирањето на командната линија и автоматски ги поддржува `--version` / `--help`; секоја поткоманда има сопствена страница со помош.
- `serde_nt` ги чита конфигурациите во NestedText; редоследот на приоритет е фиксиран: командна линија > променливи на околината > `.nt` > стандардни вредности.
- Автентикацијата ги поддржува cleartext, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` го контролираат безбедносниот пренос; `--no-tls` има највисок приоритет.
- Резултатите се изведуваат во единствена форма: порамнета табела, CSV или JSON; во JSON, целобројните, соодносните и логичките вредности се задржуваат како свои типови, а сè друго се изведува како низа.
- Кога серверот враќа `42501`, процесот излегува со ненулта код за излез и печата оперативна HINT порака.

## Градење и извршување

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Може и директно да се изврши:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобални опции

| Опција | Опис |
| --- | --- |
| `--host <HOST>` | Адреса на PostgreSQL / anydbd, стандардно `127.0.0.1` |
| `--port <PORT>` | Порт, стандардно `5432` |
| `--user <USER>` | Улога за најавување; може да се напише како `role@tenant` |
| `--password <PASSWORD>` | Лозинка; ако не е зададена, се чита од `PGPASSWORD` |
| `--database <DATABASE>` | Целна база на податоци |
| `--tenant <TENANT>` | Закупец на сесијата; има приоритет над закупецот во `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Префикс на keyspace за API v2, стандардно `anydb` |
| `--pd <PD>` | PD HTTP-адреса, стандардно `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принудува обичен текст и го занемарува `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, стандардно `table` |
| `--config <PATH>` | Го чита конфигурацискиот датотека `.nt` |

Експлицитно зададениот `--keyspace-prefix` се испраќа како параметар за иницијализација `keyspace` кон anydbd, а истовремено е достапен на поткомандите `keyspace` / `doctor` за пристап до PD API v2.

Рутирањето при најавување е усогласено со `pg/server`:

1. `--tenant` се пренесува преку параметарот за иницијализација `tenant` и `options=-c tenant=...`.
2. `--user role@tenant` директно му ја предава составената улога на серверот за парсирање.
3. TLS SNI го користи `--host`; кога сертификатот се надминува според конвенцијата `<tenant>.domain`, серверот го добива закупецот според најлевиот етикет.

## Конфигурациски датотеки

Пример за конфигурација во NestedText:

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

`default_tenant_timeout` се користи како резервна вредност за `statement_timeout` само кога при `tenant create` / `tenant set-timeout` не е експлицитно зададен ниту еден параметар за истекување. CLI-от не поставува никакво глобално тврдо ограничување; конечниот лимит се определува како најмалата ненулта вредност од четирите нивоа: закупец, база на податоци, улога и сесија.

## Поткоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` може да се користи повеќепати. Во интерактивен режим, изјавите се завршуваат со `;`, а `\q`, `quit` или `exit` излегуваат. `RowDescription` и `DataRow` се парсираат директно од протоколниот слој; табеларниот режим ги собира редовите за да ги пресмета ширините на колоните, а CSV / JSON исто така се поддржуваат.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по стандард само ги вчитува; ако недостигаат, додајте `--auto-create` за да се изврши `POST /pd/api/v2/keyspaces`. `state` враќа ненулта код за излез кога состојбата не е `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ја извршува `SET anydb.tenant` во тековната сесија, но промената не се задржува по излегувањето од процесот; за следните команди експлицитно пренесете `--tenant acme`.

Параметрите за истекување ги поддржуваат суфиксите `ms`, `s`, `m`, `h` и `d` и генерираат `CREATE TENANT ... WITH (...)` или `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Кога `SET` го надминува лимитот на тековниот закупец или го поставува внатрешниот лимит на закупецот на `0`, серверот враќа `42501`; CLI-от ја прикажува пораката без промени и упатува да се намали вредноста или да се контактира `TenantAdmin`. `RESET` им овозможува на подслоевите повторно да го наследат лимитот на закупецот.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Улогите се чуваат во `SYS_META_ROLE` (физичка табела 14) и се изолирани според закупецот; улога со исто име не е видлива во други закупци. `--conn-limit` и лимитите за истекување исто така се подложни на таванот на закупецот.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` врши keyset пагинација според `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), пресметува детерминистички 256-битен XOF хеш (`ihash`) ред по ред во стрим-режим, со мемориско оптоварување O(1). Во секој блок се споредуваат бројот на редови и хешот; при првата разлика се печати бројот на проверени редови и се враќа код за излегување различен од нула. `--sslmode` / `--no-tls` важат за двата краја.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Само за читање се испраќаат `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. Кога глобалниот формат е `table`, `export` автоматски преминува на CSV; JSON се извезува со `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последователно се проверуваат верзијата на PD, состојбата на keyspace во API v2, бројот на региони, списокот на Store-ови (вклучувајќи `slow_score`, доколку PD го доставува), како и нешифрираната поврзаност и одговорот на `SSLRequest` за пристаништето на PostgreSQL. Ако тестирањето на PD, TiKV (број на региони или состојба на Store) или PostgreSQL не успее, или ако keyspace недостига, не е активиран, Store е офлајн, има надгробна ознака или `slow_score` > 1, се враќа код за излегување различен од нула; дијагностичките резултати сепак се прикажуваат целосно.

## Објаснување за TLS

- `disable`: испраќа само нешифриран `StartupMessage`.
- `allow`: прво испраќа нешифриран `StartupMessage`; ако серверот одбие (напр. `28000`), повторно се поврзува и се надградува на TLS преку `SSLRequest`. Се однесува исто како libpq.
- `prefer`: прво испраќа `SSLRequest`; ако серверот прифати, се надградува на TLS, а ако одбие или преговарањето не успее, се враќа на нешифрирана врска.
- `require`: задолжително се надградува на TLS, но сертификатите не се проверуваат (семенстиката е иста како кај libpq).
- `verify-ca`: ја проверува синџирот на сертификати, но не и домашното име; `verify-full`: ги проверува и синџирот и домашното име. Како корен сертификат прво се користи `SSL_CERT_FILE`, а во спротивно последователно се пребаруваат вообичаените системски збирки (патеки за Debian, RHEL, Alpine итн.), за на крај да се користи директориумот `SSL_CERT_DIR`.

## Познати ограничувања

- `repl slot-status` го прикажува изворниот LSN од `pg_replication_slots`; за крај-до-крај доцнењето на `pgoutput` и `ResolvedTs` на TiKV е потребна директна врска со TiKV/CDC runtime, а ова CLI не воспоставува таква врска.
- `doctor` ги прикажува состојбата на PD, keyspace, вкупниот број на региони, здравјето на Store-овите (вклучувајќи `slow_score` што го објавува PD) и достапноста на пристаништето на PG; распределбата на региони по табели и жешките точки бараат дополнителни статистички интерфејси на PD.

## Тестирање

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покриеност на тестирањето:

- Парсирање на `clap_args`, приоритети на конфигурацијата на `serde_nt`, `--sslmode` / `--no-tls` и форматирање на целта `role@tenant`.
- Генерирање SQL, парсирање на времетраењето, форматирање во JSON/CSV и логика за хеширање по блокови.
- Лесок mock-одговорувач за PG Wire изграден со слушалката `pg/net`: автентика со cleartext и SCRAM-SHA-256, `shell -c`, `billing current`, DDL од `tenant create` проверено во оригинален облик, и пренос на `42501`.
- `sslmode=allow` повторно се поврзува и се надградува на TLS откако нешифрираната порака е одбиена со `28000`; конекцијата може да се користи повторно дури и ако `hash_page` не успее.
- Се симулираат крајните точки на PD и PG за да се потврди дека `doctor` враќа код за излегување различен од нула кога Store е офлајн или претоварен, кога недостига бројот на региони или кога задолжителниот TLS е одбиен.

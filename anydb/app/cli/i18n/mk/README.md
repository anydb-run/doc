# anydb_cli

`anydb` е единствената командна влезна точка за anydb: то е и интерактивен клиент напишан целосно во Rust за PostgreSQL v3, и сеопфатен алат за одржување на организациите, базите на податоци, улогите, репликацијата и фактурирањето. Бинарниот датотека се вика `anydb`, crate-от се вика `anydb_cli`, а намерно се избегнува зависноста од `app/embed` за да може паралелно да се гради со вградениот механизам.

Протоколниот слој директно го користи форматот на рамките и TLS-преносот од [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), како и кодирањето/декодирањето на пакетот за иницијализација, SCRAM-SHA-256, `RowDescription` и `DataRow` од [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Просторот на клучеви и командите за проверка на здравјето се пристапуваат преку PD HTTP API v2, без потреба да се покрене рунтажот на клиентот на TiKV.

## Функционалности

- При еднојадрен `hio` рунтаж, врските, TLS и PD HTTP-барањата се обработуваат на тековното јадро, а состојбата не се споделува меѓу нишките.
- `clap_args` е задолжен за парсирање на командната линија и автоматски ги обезбедува `--version` / `--help`; секоја подкоманда има сопствена помошна страница.
- `serde_nt` се користи за читање на конфигурацијата во NestedText; приоритетот е фиксен: командна линија > променливи на околината > датотека `.nt` > стандардни вредности.
- Автентикацијата поддржува обичен текст, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` се користат за контрола на безбедноста на преносот; меѓу нив, `--no-tls` има највисок приоритет.
- Резултатите се изведуваат единствено како порамнета табела, CSV или JSON; во JSON, целите броеви, плочестите броеви и логичките вредности ја задржуваат својата изворна типологија, додека сите други вредности се изведуваат како низи.
- Кога серверот враќа `42501`, процесот завршува со ненулти код за излегување и прикажува практична порака HINT.

## Градење и извршување

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Можете директно да извршите и:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобални опции

| Опција | Опис |
| --- | --- |
| `--host <HOST>` | Адреса на PostgreSQL / anydbd, стандардно `127.0.0.1` |
| `--port <PORT>` | Пристаниште, стандардно `5432` |
| `--user <USER>` | Пријавна улога, може да се напише во форма `role@org` |
| `--password <PASSWORD>` | Лозинка; ако не е наведена, се чита од `PGPASSWORD` |
| `--database <DATABASE>` | Целна база на податоци |
| `--org <ORG>` | Организација на сесијата; има предност пред организацијата во `role@org` |
| `--keyspace-prefix <PREFIX>` | Префикс на просторот на клучеви за API v2, стандардно `anydb` |
| `--pd <PD>` | PD HTTP-адреса, стандардно `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принудно користи обичен текст за пренос и го занемарува `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; стандардно `table` |
| `--config <PATH>` | Чита датотека со конфигурација во формат `.nt` |

Експлицитно наведениот `--keyspace-prefix` се пренесува како стартен параметар `keyspace` кон anydbd, а воедно се користи и од подкомандите `keyspace` / `doctor` за пристап до PD API v2.

Рутирањето при пријавување е усогласено со `pg/server`:

1. `--org` се пренесува преку стартниот параметар `org` и `options=-c org=...`.
2. `--user role@org` директно ја пренесува сложената улога до серверот за парсирање.
3. TLS SNI го користи `--host`; кога сертификатот ја покрива конвенцијата `<org>.domain`, серверот ја извлекува организацијата од најлевиот таг.

## Конфигурациски датотеки

Пример за конфигурација во формат NestedText:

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

`default_org_timeout` се користи како резервна вредност за `statement_timeout` само кога при `org create` / `org set-timeout` не е експлицитно наведен параметар за временскиот лимит. CLI-от не поставува глобален апсолутен лимит; фактички важечкото ограничување е најмалата ненулта вредност меѓу нивоата на организација, база на податоци, улога и сесија.

## Поткоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` може да се користи повеќепати. Во интерактивен режим, изјавите завршуваат со `;`, а `\q`, `quit` или `exit` ја прекинуваат сесијата. `RowDescription` и `DataRow` се парсираат директно од протоколниот слој; табеларниот режим ги собира редовите за да ги пресмета ширините на колоните; поддржани се и CSV / JSON формати.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по стандард извршува само операција на вчитување; ако keyspace не постои, може да се додаде `--auto-create` за да се испрати барање `POST /pd/api/v2/keyspaces`. Кога состојбата не е `ENABLED`, `state` враќа ненулти код за излегување.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` во тековната сесија ја извршува `SET anydb.org`, но оваа поставеност не се зачувува по излегувањето од процесот; следните команди треба експлицитно да го пренесат `--org acme`.

Параметрите за временски лимит поддржуваат наставки `ms`, `s`, `m`, `h` и `d`, при што се генерираат `CREATE ORG ... WITH (...)` или `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Кога `SET` го надминува тековниот лимит на организацијата или кога внатрешниот лимит на организацијата се поставува на `0`, серверот враќа `42501`; CLI-от ја прикажува грешката онака како што е и препорачува вредноста да се намали или да се контактира `OrgAdmin`. `RESET` ги тера поднивовите повторно да го наследат лимитот на организацијата.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Улогите се чуваат во `SYS_META_ROLE` (физичка табела 14) и се изолирани по организација; улога со исто име не е видлива во други организации. `--conn-limit` и временските лимити исто така се подложни на организационите лимити.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` извршува пагинација на множество клучеви преку `ORDER BY <pk>` (односно `WHERE (pk...) > (last_pk...)`), пресметувајќи по ред 256-битен детерминистички XOF-хеш (`ihash`) со меморија од O(1). За секој блок се споредуваат бројот на редови и хешот; при првото откривање разлика, се прикажува бројот на потврдени редови и се враќа ненулти код за излегување. `--sslmode` / `--no-tls` се применуваат на двата краја.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Само за читање прашања конта `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. Кога глобалниот формат е `table`, `export` автоматски се враќа на CSV; со `--format json` може да се изведе во JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последователно се проверуваат верзијата на PD, состојбата на просторот на клучеви на API v2, бројот на Region, списокот на Store (ако PD го доставува `slow_score`, се проверува и тој), како и нешифрираната врска на портата на PostgreSQL и одговорот на `SSLRequest`. Ако детекцијата на PD, TiKV (бројот на Region или состојбата на Store) или PostgreSQL не успее, или ако просторот на клучеви недостига/е оневозможен, Store е офлајн/маркиран со гробница, или `slow_score` надминува 1, програмата ќе врати код за излегување различен од нула; сепак, целосниот дијагностички излез сè уште ќе биде генериран.

## Објаснувања за TLS

- `disable`: Се испраќа само нешифриран `StartupMessage`.
- `allow`: Прво се испраќа нешифриран `StartupMessage`; ако серверот го одбие (на пр. врати `28000`), повторно се поврзува и преку `SSLRequest` се надградува на TLS. Однесувањето е исто како кај libpq.
- `prefer`: Прво се испраќа `SSLRequest`; ако серверот го прифати, се надградува на TLS, а ако го одбие или преговарањето не успее, се враќа на нешифрирана врска.
- `require`: Задолжително мора да се надгради на TLS, но сертификатите не се проверуваат (семантиката е иста како кај libpq).
- `verify-ca`: Се проверува синџирот на сертификати, но не и името на домаќинот; `verify-full`: се проверуваат и синџирот на сертификати и името на домаќинот. Најпрво се читаат коренските сертификати од `SSL_CERT_FILE`; ако не се најдат, последователно се обидуваат со вообичаените системски пакети со сертификати (Debian, RHEL, Alpine и други патишта), а на крај се враќа на директориумот `SSL_CERT_DIR`.

## Познати ограничувања

- `repl slot-status` го прикажува оригиналниот LSN од `pg_replication_slots`; крај-до-крај доцнењето на `pgoutput` и `ResolvedTs` на TiKV бара директно поврзување со работната средина на TiKV/CDC, а овој CLI не воспоставува таква врска.
- `doctor` ги пријавува PD, просторот на клучеви, вкупниот број на Region, здравствената состојба на Store (вклучувајќи го `slow_score` што го доставува PD) и достапноста на портата на PG; распределбата на Region на ниво на табела и детекцијата на жешки точки бараат дополнителни статистички интерфејси на PD.

## Тестови

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Обем на тестирањето:

- `clap_args` за разрешување, приоритетот на конфигурацијата `serde_nt`, `--sslmode` / `--no-tls` и целниот формат `role@org`.
- Генерирање SQL, разрешување на времетраењето, форматирање во JSON/CSV и логика за хеширање на блокови.
- Лесен симулиран одговорувач за PG Wire изграден врз основа на слушалникот `pg/net`: поддржува нешифрирана и SCRAM-SHA-256 автентика, `shell -c`, `billing current`, верификација на проследувањето на DDL-ите `org create` и проследување на `42501`.
- `sslmode=allow` повторно се поврзува и се надградува на TLS откако нешифрираната врска ќе биде одбиена поради грешката `28000`; дури и ако се појави грешка `hash_page`, врската може повторно да се искористи.
- Се симулираат крајните точки на PD и PG за да се потврди дали `doctor` враќа код за излегување различен од нула кога Store е офлајн или преоптоварен, недостига бројот на Region или е одбиен потребниот TLS.

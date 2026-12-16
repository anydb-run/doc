# anydb_cli

`anydb` е единствена влезна точка преку командна линија за anydb: тој претставува и интерактивен клиент во чист Rust за PostgreSQL v3 и сè-во-едно алатка за операции на организации, бази на податоци, улоги, репликација и фактурирање. Извршната датотека се вика `anydb`, crate-от е наречен `anydb_cli` и намерно избегнува зависност од `app/embed` за да може да се гради паралелно со вградениот механизам.

Протоколниот слој директно го користи формирањето и TLS-преносот од [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), како и пакетите за почеток, SCRAM-SHA-256, `RowDescription` и кодирањето/декодирањето на `DataRow` од [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Командите за просторот на клучеви и проверка на здравјето се пристапуваат преку PD HTTP API v2 и не бараат започнување на рунтајмот на клиентот TiKV.

## Карактеристики

- На еднојадарен `hio` рунтајм, врските, TLS и PD HTTP-барањата се обработуваат сите на тековното јадро, без споделена состојба меѓу нишките.
- `clap_args` го обработува парсирањето на командната линија и поддржува автоматски `--version` / `--help`; секоја подкоманда има сопствена посебна страница за помош.
- `serde_nt` ја чита NestedText-конфигурацијата; приоритетот е фиксиран како командна линија > променливи на околината > `.nt` > стандардни вредности.
- Автентикацијата поддржува обичен текст, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` ја контролираат безбедноста на преносот; `--no-tls` има највисок приоритет.
- Резултатите се прикажуваат униформно како порамнети табели, CSV или JSON; во JSON, целите броеви, броевите со подвижна запирка и логичките вредности ги задржуваат своите изворни типови, додека сите други вредности се испишуваат како низи.
- Кога серверот враќа `42501`, процесот завршува со код различен од нула и прикажува практичен HINT.

## Градење и извршување

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Можете да го извршите и директно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобални опции

| Опција | Опис |
| --- | --- |
| `--host <HOST>` | Адреса на PostgreSQL / anydbd, стандардно `127.0.0.1` |
| `--port <PORT>` | Пристаниште, стандардно `5432` |
| `--user <USER>` | Улога за пријавување, која може да се запише како `role@org` |
| `--password <PASSWORD>` | Лозинка; ако не е наведена, ја чита `PGPASSWORD` |
| `--database <DATABASE>` | Целна база на податоци |
| `--org <ORG>` | Организација на сесијата; има предност пред организацијата во `role@org` |
| `--keyspace-prefix <PREFIX>` | Префикс на просторот на клучеви за API v2, стандардно `anydb` |
| `--pd <PD>` | PD HTTP-адреса, стандардно `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принудително користи нешифрирана врска, занемарувајќи го `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; стандардно `table` |
| `--config <PATH>` | Чита датотека со конфигурација во формат `.nt` |

Експлицитно зададениот `--keyspace-prefix` се испраќа до anydbd како почетен параметар `keyspace` и истовремено се користи од поткомандите `keyspace` / `doctor` за пристап до PD API v2.

Рутингот за пријавување е усогласен со `pg/server`:

1. `--org` се пренесува преку почетниот параметар `org` и `options=-c org=...`.
2. `--user role@org` директно го пренесува составното име на улогата до серверот за разрешување.
3. TLS SNI го користи `--host`; кога сертификатот ја надминува конвенцијата `<org>.domain`, серверот ја разрешува организацијата од најлевиот етикет.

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

`default_org_timeout` служи како резервна вредност за `statement_timeout` само кога нема експлицитно зададени параметри за временски лимит во `org create` / `org set-timeout`. CLI-от не поставува глобален апсолутен лимит; ефективниот лимит е најмалата ненулеста вредност меѓу слојевите за организација, база на податоци, улога и сесија.

## Поткоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` може да се користи повеќепати. Во интерактивен режим, изјавите завршуваат со `;`, а `\q`, `quit` или `exit` ја прекинуваат сесијата. `RowDescription` и `DataRow` се парсираат директно од слојот на протоколот; табеларниот режим ги собира редовите за да ги пресмета ширините на колоните; поддржани се и CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по стандард врши само вчитување; доколку keyspace-от недостига, додајте `--auto-create` за да испратите барање `POST /pd/api/v2/keyspaces`. `state` враќа ненулест код на излегување кога состојбата не е `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ја извршува изјавата `SET anydb.org` во тековната сесија и не ја зачувува по излезот од процесот; следните команди треба експлицитно да го зададат `--org acme`.

Параметрите за истекување ги поддржуваат наставките `ms`, `s`, `m`, `h` и `d`, генерирајќи `CREATE ORG ... WITH (...)` или `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Кога `SET` ја надминува тековната граница на организацијата или ја поставува интра-организационата граница на `0`, серверот враќа `42501`; CLI-от го прикажува тој код непроменет и предлага вредноста да се намали или да се контактира `OrgAdmin`. `RESET` предизвикува детскиот слој повторно да ја наследи организационата граница.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Улогите се чуваат во `SYS_META_ROLE` (физичка табела 14) и се изолирани според организацијата; улога со исто име не е видлива во други организации. `--conn-limit` и границите за истекување исто така се ограничени со горната граница на организацијата.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` врши пагинација на множество клучеви преку `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), пресметувајќи детерминистички XOF хеш со должина од 256 бита (`ihash`) постепено, ред по ред, со меморија O(1). Секој блок ги споредува бројот на редови и хешот; првото несовпаѓање го исписува бројот на верификувани редови и враќа код на излегување различен од нула. `--sslmode` / `--no-tls` се применуваат истовремено на двата краја.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Прашања само за читање кон `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. `export` автоматски се враќа на CSV кога глобалниот формат е `table`; користете `--format json` за извоз во JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последователно ги проверува верзијата на PD, статусот на keyspace на API v2, бројот на региони, списокот на продавници (вклучувајќи го `slow_score` ако е доставен од PD) и поврзаноста во обичен текст како и одговорот на `SSLRequest` на портата на PostgreSQL. Се враќа код за излегување различен од нула кога истражувањата на PD, TiKV (бројот на региони или статусот на продавниците) или PostgreSQL не успеваат, или кога keyspace-от недостасува или е оневозможен, продавницата е неактивна или отстранета, или `slow_score` надминува 1; целосниот дијагностички излез сепак се прикажува.

## Забелешки за TLS

- `disable`: Праќа само `StartupMessage` во обичен текст.
- `allow`: Прво праќа `StartupMessage` во обичен текст; ако серверот го одбие (на пр. `28000`), повторно се поврзува и преминува на TLS преку `SSLRequest`. Во согласност со libpq.
- `prefer`: Прво праќа `SSLRequest`; преминува на TLS ако серверот го прифати, а се враќа на обичен текст ако е одбиен или ако потфрли ракувањето.
- `require`: Преминувањето на TLS е задолжително, но сертификатот не се потврдува (во согласност со семантиката на libpq).
- `verify-ca`: Ја потврдува синџирот на сертификати, но не и домашното име; `verify-full`: ги потврдува и синџирот и домашното име. Коренскиот сертификат најпрво се чита од `SSL_CERT_FILE`; во спротивно, последователно се проверуваат вообичаените системски збирки (Debian, RHEL, Alpine и други патишта), со конечен повраток кон директориумот `SSL_CERT_DIR`.

## Познати ограничувања

- `repl slot-status` ги исписува суровите LSN вредности од `pg_replication_slots`; крај-до-крај латенцијата за `pgoutput` и `ResolvedTs` на TiKV бара директна врска со рунтајмот на TiKV/CDC, која оваа CLI не ја воспоставува.
- `doctor` ги пријавува PD, keyspace-от, вкупниот број на региони, здравјето на продавниците (вклучувајќи го `slow_score` што го објавува PD) и достапноста на портата на PG; распределбата на регионите по табели и откривањето на жешки точки бараат дополнителни интерфејси за статистика на PD.

## Тестови

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покриеност на тестовите:

- Парсирање на `clap_args`, приоритет на конфигурацијата `serde_nt`, `--sslmode` / `--no-tls` и форматирање на целта `role@org`.
- Генерирање SQL, парсирање на времетраење, форматирање JSON/CSV и логика за хеширање во делови.
- Лесен симулиран одговорувач за PG Wire изграден врз основа на слушалник `pg/net`: автентикација во обичен текст и SCRAM-SHA-256, `shell -c`, `billing current`, `org create` валидација на DDL пренос, и `42501` пренос.
- `sslmode=allow` повторно се поврзува и преминува на TLS откако обичниот текст е одбиен со `28000`; врската останува употреблива по грешката `hash_page`.
- Симулира PD и PG крајни точки за да се потврди дека `doctor` враќа код за излегување различен од нула кога еден Store е офлајн или преоптоварен, недостига бројот на региони или е одбиен потребниот TLS.

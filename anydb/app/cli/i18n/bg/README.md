# anydb_cli

`anydb` е единната входна точка на командния ред за anydb: представлява както интерактивен клиент, написан изцяло в Rust, за PostgreSQL v3, така и цялостен инструмент за администриране на организации, бази данни, роли, репликация и фактуриране. Бинарният файл се казва `anydb`, кутията — `anydb_cli`, а проектът нарочно не зависи от `app/embed`, за да може да се компилира паралелно с вградения механизъм.

Протоколният слой директно използва оформянето на съобщенията и TLS транспорта от [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), както и кодирането и декодирането на пакетите за стартиране, SCRAM-SHA-256, `RowDescription` и `DataRow` от [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Командите за ключово пространство и проверка на състоянието се изпълняват чрез PD HTTP API v2 и не изискват стартиране на клиентския времеви механизъм на TiKV.

## Функционалности

- При едноядрено изпълнително средище `hio` връзките, TLS и HTTP заявките към PD се обработват на текущото ядро, без споделяне на състояние между нишките.
- `clap_args` обработва разбора на аргументите на командния ред и поддържа автоматично `--version` / `--help`; всяка подкоманда има собствена страница с помощ.
- `serde_nt` чете конфигурация в NestedText; приоритетите са фиксирани по следния ред: команден ред > променливи на средата > `.nt` > стойности по подразбиране.
- Автентификацията поддържа обикновен текст, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` контролират сигурността на транспорта; `--no-tls` има най-висок приоритет.
- Резултатите се извеждат единообразно като подравнени таблици, CSV или JSON; при JSON целите числа, числата с плаваща запетая и логическите стойности запазват родните си типове, докато всички останали стойности се извеждат като низове.
- Когато сървърът върне `42501`, процесът се прекратява с ненулев код и отпечатва практически полезен HINT.

## Компилация и изпълнение

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Можете също да го изпълните директно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобални опции

| Опция | Описание |
| --- | --- |
| `--host <HOST>` | Адрес на PostgreSQL / anydbd, по подразбиране `127.0.0.1` |
| `--port <PORT>` | Порт, по подразбиране `5432` |
| `--user <USER>` | Входна роля, която може да бъде зададена като `role@org` |
| `--password <PASSWORD>` | Парола; ако не е посочена, се чете от `PGPASSWORD` |
| `--database <DATABASE>` | Целева база данни |
| `--org <ORG>` | Организация на сесията; има предимство пред организацията в `role@org` |
| `--keyspace-prefix <PREFIX>` | Префикс на ключовото пространство за API v2, по подразбиране `anydb` |
| `--pd <PD>` | Адрес на PD HTTP, по подразбиране `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принуждава незашифрован трафик, като пренебрегва `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; по подразбиране `table` |
| `--config <PATH>` | Чете конфигурационен файл в формат `.nt` |

Явно зададеният `--keyspace-prefix` се изпраща към anydbd като стартовия параметър `keyspace` и същевременно се използва от подкомандите `keyspace` и `doctor` за достъп до PD API v2.

Маршрутизирането при влизане е съгласувано с `pg/server`:

1. `--org` се предава чрез стартовия параметър `org` и `options=-c org=...`.
2. `--user role@org` предава пряко съставното име на ролята към сървъра за разрешаване.
3. TLS SNI използва `--host`; когато сертификатът надпише конвенцията `<org>.domain`, сървърът определя организацията от най-левия етикет.

## Конфигурационни файлове

Пример за конфигурация в NestedText:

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

`default_org_timeout` служи като резервна стойност за `statement_timeout` само когато в `org create` / `org set-timeout` не са зададени явно параметри за време на очакване. CLI не налага глобален твърд лимит; действителното ограничение е най-малката ненулева стойност от нивата на организацията, базата данни, ролята и сесията.

## Подкоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` може да се използва многократно. В интерактивен режим инструкциите завършват с `;`, а `\q`, `quit` или `exit` прекратяват сесията. `RowDescription` и `DataRow` се разглеждат директно от протоколен слой; режимът на таблица събира редовете, за да изчисли ширините на колоните; поддържат се също CSV и JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по подразбиране извършва само зареждане; ако keyspace липсва, добавете `--auto-create`, за да изпратите заявка `POST /pd/api/v2/keyspaces`. `state` връща ненулев код за излизане, когато състоянието не е `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` изпълнява `SET anydb.org` в текущата сесия и промяната не се запазва след приключване на процеса; следващите команди трябва изрично да задават `--org acme`.

Параметрите за изтичане на времето поддържат суфиксите `ms`, `s`, `m`, `h` и `d`, като генерират `CREATE ORG ... WITH (...)` или `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Когато `SET` надвиши текущия лимит на организацията или зададе вътрешноорганизационен лимит на `0`, сървърът връща `42501`; CLI-то го показва непроменено и предлага стойността да бъде намалена или да се свържете с `OrgAdmin`. `RESET` кара подслоя отново да наследи лимита на организацията.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролите се съхраняват в `SYS_META_ROLE` (физическа таблица 14) и са изолирани по организации; роля със същото име е невидима в други организации. `--conn-limit` и лимитите за изтичане на времето също са ограничени от тавана на организацията.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` извършва пагинация по ключови набори чрез `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), като изчислява детерминиран 256-битов XOF хеш (`ihash`) постредно, ред по ред, с памет O(1). Всеки блок сравнява броя на редовете и хеша; при първото несъответствие се извежда броят на проверените редове и се връща ненулев код за излизане. `--sslmode` / `--no-tls` се прилагат едновременно и към двата края.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Заявки само за четене към `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. `export` автоматично преминава към CSV, когато глобалният формат е `table`; използвайте `--format json`, за да експортирате като JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последователно проверява версията на PD, състоянието на keyspace за API v2, броя на регионите, списъка със съхранения (включително `slow_score`, ако е предоставен от PD), както и свързаността в незашифрован вид и отговора на `SSLRequest` към порта на PostgreSQL. Връща се ненулев код за излизане, когато проверките за PD, TiKV (брой региони или състояние на съхранение) или PostgreSQL не успеят, или когато някой keyspace липсва или е деактивиран, съхранение е офлайн или е маркирано за премахване, или `slow_score` надвишава 1; пълният диагностичен изход все пак се генерира.

## Забележки за TLS

- `disable`: Изпраща само незашифрован `StartupMessage`.
- `allow`: Първо изпраща незашифрован `StartupMessage`; ако сървърът го отхвърли (напр. `28000`), се преподключва и преминава към TLS чрез `SSLRequest`. В съответствие с libpq.
- `prefer`: Първо изпраща `SSLRequest`; преминава към TLS, ако сървърът го приеме, и се връща към незашифрован режим, ако бъде отхвърлен или ръкуването не успее.
- `require`: Преминаването към TLS е задължително, но сертификатът не се валидира (в съответствие със семантиката на libpq).
- `verify-ca`: Валидира веригата на сертификатите, но не и името на хоста; `verify-full`: валидира както веригата, така и името на хоста. Кореновият сертификат първо се чете от `SSL_CERT_FILE`; в противен случай последователно се проверяват стандартните системни хранилища (Debian, RHEL, Alpine и други пътеки), като крайният резерв е директорията `SSL_CERT_DIR`.

## Известни ограничения

- `repl slot-status` извежда необработения LSN от `pg_replication_slots`; крайната латентност за `pgoutput` и `ResolvedTs` на TiKV изисква директна връзка към средата за изпълнение на TiKV/CDC, която този CLI не установява.
- `doctor` докладва състоянието на PD, keyspace, общия брой региони, здравето на съхраненията (включително `slow_score`, предоставен от PD) и достъпността на порта на PG; разпределението на регионите по таблици и откриването на горещи точки изискват допълнителни интерфейси за статистика на PD.

## Тестове

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покритие на тестовете:

- Разглеждане на `clap_args`, приоритет на конфигурацията `serde_nt`, `--sslmode` / `--no-tls` и форматиране на целта `role@org`.
- Генериране на SQL, разглеждане на продължителността, форматиране на JSON/CSV и логика за разделяне на хешове на блокове.
- Лековат симулиран отговорчик на PG Wire, изграден върху слушател `pg/net`: удостоверяване в незашифрован вид и SCRAM-SHA-256, `shell -c`, валидация на преминаване на DDL за `billing current` и `org create`, и преминаване на `42501`.
- `sslmode=allow` се преподключва и преминава към TLS, след като незашифреният режим бъде отхвърлен с `28000`; връзката остава годна за повторно използване след грешка `hash_page`.
- Имитира крайните точки PD и PG, за да провери дали `doctor` връща ненулев код за излизане, когато хранилище е офлайн или претоварено, липсва броят на регионите или е отхвърлен необходимият TLS.

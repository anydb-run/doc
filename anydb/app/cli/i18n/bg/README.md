# anydb_cli

`anydb` е единният команден входен пункт на anydb: той е както интерактивен клиент, написан изцяло на Rust, за PostgreSQL v3, така и цялостен инструмент за експлоатация и поддръжка, предназначен за организации, бази данни, роли, репликация и фактуриране. Бинарният файл се казва `anydb`, crate-ът — `anydb_cli`, а зависимостта към `app/embed` нарочно се избягва, за да може той да се компилира паралелно с вградения двигател.

Слойът на протокола директно използва формата на кадрите и TLS предаването от [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), както и кодирането/декодирането на пакета за стартиране, SCRAM-SHA-256, `RowDescription` и `DataRow` от [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Пространството от ключове и командите за проверка на здравословното състояние се достъпват чрез PD HTTP API v2, без да е необходимо да се стартира клиентският runtime на TiKV.

## Функционални възможности

- В едноядрения `hio` runtime връзките, TLS и HTTP заявките към PD се обработват на текущото ядро; между нишките не се споделя състояние.
- `clap_args` отговаря за разбора на командния ред и автоматично предоставя `--version` / `--help`; всяка подкоманда разполага със самостоятелна страница с помощ.
- `serde_nt` се използва за четене на NestedText конфигурация; приоритетът е фиксиран: команден ред > променливи на средата > `.nt` файл > стойности по подразбиране.
- Автентификацията поддържа plain text, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` управляват сигурността на предаването; `--no-tls` има най-висок приоритет.
- Резултатите се извеждат единно в подравнена таблица, CSV или JSON; в JSON целите, плаващите и булевите стойности запазват своя роден тип, а всички останали се извеждат като низове.
- Когато сървърът върне `42501`, процесът се прекратява с ненулев код и се изпечатва практически приложима HINT подказка.

## Компилация и изпълнение

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Можете също да изпълните директно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобални опции

| Опция | Описание |
| --- | --- |
| `--host <HOST>` | Адрес на PostgreSQL / anydbd, по подразбиране `127.0.0.1` |
| `--port <PORT>` | Порт, по подразбиране `5432` |
| `--user <USER>` | Роля за вход; може да се запише във формата `role@org` |
| `--password <PASSWORD>` | Парола; ако не е посочена, се чете от `PGPASSWORD` |
| `--database <DATABASE>` | Целева база данни |
| `--org <ORG>` | Организация за сесията; има по-висок приоритет от организацията в `role@org` |
| `--keyspace-prefix <PREFIX>` | Префикс на keyspace за API v2; по подразбиране `anydb` |
| `--pd <PD>` | Адрес на PD HTTP, по подразбиране `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принежава plain text предаване, игнорира `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; по подразбиране `table` |
| `--config <PATH>` | Чете конфигурационен файл в формат `.nt` |

Явно зададеният `--keyspace-prefix` се предава като стартов параметър `keyspace` към anydbd, а също така се използва от подкомандите `keyspace` / `doctor` за достъп до PD API v2.

Маршрутизацията при вход е съвместима с `pg/server`:

1. `--org` се предава чрез стартовия параметър `org` и `options=-c org=...`.
2. `--user role@org` предава сложното име на ролята директно на сървъра за анализ.
3. TLS SNI използва `--host`; когато сертификатът покрива конвенцията `<org>.domain`, сървърът извлича org от най-левия етикет.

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

`default_org_timeout` служи като резервна стойност за `statement_timeout` само когато параметърът за изчакване не е зададен изрично при `org create` / `org set-timeout`. CLI не задава глобален твърд лимит; действително приложимото ограничение е най-малката ненулева стойност на ниво org, база данни, роля и сесия.

## Подкоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` може да се използва многократно. В интерактивен режим изказванията завършват с `;`, а `\q`, `quit` или `exit` прекратяват сесията. `RowDescription` и `DataRow` се разглеждат директно от протоколния слой; табличният режим събира редовете, за да изчисли ширините на колоните; поддържат се също формати CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по подразбиране изпълнява само операция по зареждане; ако keyspace не съществува, може да се добави `--auto-create`, за да се изпрати заявка `POST /pd/api/v2/keyspaces`. Когато състоянието не е `ENABLED`, `state` връща ненулев код за излизане.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` изпълнява `SET anydb.org` в текущата сесия, но тази настройка не се запазва след излизане от процеса; следващите команди трябва изрично да предават `--org acme`.

Параметрите за изчакване поддържат суфикси `ms`, `s`, `m`, `h` и `d` и генерират `CREATE ORG ... WITH (...)` или `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Когато `SET` надвиши текущия лимит на организацията или когато вътрешният лимит на организацията бъде зададен на `0`, сървърът връща `42501`; CLI показва грешката без промени и препоръчва стойността да бъде намалена или да се свържете с `OrgAdmin`. `RESET` кара подслоеве отново да наследяват лимита на организацията.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролята се съхранява в `SYS_META_ROLE` (физическа таблица 14) и е изолирана по организации; роли с едно и също име не са видими в други организации. `--conn-limit` и лимитите за изчакване също са обвързани с лимита на организацията.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` изпълнява пагинация по ключов набор чрез `ORDER BY <pk>` (т.е. `WHERE (pk...) > (last_pk...)`), като изчислява детерминиран 256-битов XOF хеш (`ihash`) на потоци по редове с O(1) памет. За всеки блок се сравняват броят на редовете и хешът; при първото откриване на разлика се извежда броят на проверените редове и се връща ненулев код за излизане. `--sslmode` / `--no-tls` се прилагат и към двата края.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Само за четене заявки към `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. Когато глобалният формат е `table`, `export` автоматично преминава към CSV; използвайте `--format json` за експорт в JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последователно се проверяват версията на PD, състоянието на ключовите пространства на API v2, броят на Region-ите, списъкът на Store-овете (ако PD предоставя `slow_score`, той също се проверява), както и нешифрираната връзка към порта на PostgreSQL и отговорът на `SSLRequest`. Ако откриването на PD, TiKV (броят на Region-ите или състоянието на Store-овете) или PostgreSQL се провали, или ако ключовото пространство липсва/е забранено, Store-ът е офлайн/тумбиран, или `slow_score` надвишава 1, програмата връща ненулев код за излизане; пълният диагностичен изход обаче все пак се генерира.

## Информация относно TLS

- `disable`: Изпраща само нешифриран `StartupMessage`.
- `allow`: Първо изпраща нешифриран `StartupMessage`; ако сървърът го отхвърли (например върне `28000`), установява нова връзка и преминава към TLS чрез `SSLRequest`. Поведението е същото като при libpq.
- `prefer`: Първо изпраща `SSLRequest`; ако сървърът го приеме, преминава към TLS; ако го отхвърли или ръкуването се провали, се връща към нешифрирана връзка.
- `require`: Преминаването към TLS е задължително, но сертификатът не се проверява (семантиката е същата като при libpq).
- `verify-ca`: Проверява веригата на сертификатите, но не и името на хоста; `verify-full`: Проверява както веригата на сертификатите, така и името на хоста. Първо се зареждат кореновите сертификати от `SSL_CERT_FILE`; ако не бъдат намерени, последователно се опитват обичайните системни пакети със сертификати (Debian, RHEL, Alpine и други пътеки), като накрая се преминава към директорията `SSL_CERT_DIR`.

## Известни ограничения

- `repl slot-status` показва оригиналния LSN от `pg_replication_slots`; крайната до крайна латентност между `pgoutput` и TiKV `ResolvedTs` изисква директна връзка с работната среда на TiKV/CDC, а този CLI не установява такава връзка.
- `doctor` докладва за PD, ключовите пространства, общия брой на Region-ите, здравето на Store-овете (включително `slow_score`, предоставян от PD) и достъпността на порта на PG; разпределението на Region-ите на ниво таблица и откриването на горещи точки изискват допълнителни статистически интерфейси на PD.

## Тестове

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Обхват на тестовете:

- Разпознаване на `clap_args`, приоритет на конфигурацията `serde_nt`, `--sslmode` / `--no-tls` и целевият формат `role@org`.
- Генериране на SQL, анализиране на продължителността, форматиране на JSON/CSV и логика за хеширане на блокове.
- Лек симулатор на отговори PG Wire, изграден върху слушателя `pg/net`: поддържа нешифрирана и SCRAM-SHA-256 аутентификация, `shell -c`, `billing current`, верификация чрез прозрачно предаване на DDL `org create` и прозрачно предаване на `42501`.
- `sslmode=allow` установява нова връзка и преминава към TLS, след като нешифрираната връзка бъде отхвърлена поради грешка `28000`; връзката може да се използва повторно дори при възникване на грешка `hash_page`.
- Симулират се крайните точки на PD и PG, за да се провери дали `doctor` връща ненулев код за излизане, когато Store-ът е офлайн или претоварен, липсва броят на Region-ите или нужният TLS е отхвърлен.

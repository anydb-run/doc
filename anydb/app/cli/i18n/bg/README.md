# anydb_cli

`anydb` е единният команден вход за anydb: както интерактивен клиент за PostgreSQL v3, реализиран изцяло в Rust, така и обединен инструмент за експлоатация на наематели, бази данни, роли, репликация и таксуване. Бинарната програма се казва `anydb`, crate-ът — `anydb_cli`; нарочно не зависи от `app/embed`, поради което може да се компилира паралелно с вградения механизъм.

Протоколният слой директно ползва разделянето на пакети и TLS предаването от [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), както и стартовите пакети, SCRAM-SHA-256, кодиране/декодиране на `RowDescription` и `DataRow` от [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Командите за keyspace и диагностика минават през PD HTTP API v2 и не изискват стартиране на клиентския runtime на TiKV.

## Характеристки

- Едноядрен `hio` runtime — връзките, TLS и заявките към PD HTTP се изпълняват изцяло на текущото ядро, без споделяне на състояние между нишки.
- `clap_args` отговаря за разбора на командния ред и поддържа автоматично `--version` / `--help`; всяка подкоманда има собствен помощен екран.
- `serde_nt` чете конфигурация в NestedText; приоритетът е фиксиран: команден ред > променливи на средата > `.nt` > стойности по подразбиране.
- Автентификацията поддържа cleartext, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` контролират сигурността на предаването; `--no-tls` има най-висок приоритет.
- Резултатите се извеждат единообразно като подравнена таблица, CSV или JSON; в JSON целите числа, числата с плаваща запетая и булевите стойности запазват родния си тип, а останалите се извеждат като низове.
- Когато сървърът върне `42501`, процесът излиза с ненулев код и изпечатава практически HINT.

## Компилиране и изпълнение

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Може също да се изпълни директно:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобални опции

| Опция | Описание |
| --- | --- |
| `--host <HOST>` | Адрес на PostgreSQL / anydbd, по подразбиране `127.0.0.1` |
| `--port <PORT>` | Порт, по подразбиране `5432` |
| `--user <USER>` | Роля за влизане; може да се запише като `role@tenant` |
| `--password <PASSWORD>` | Парола; ако не е зададена, се чете от `PGPASSWORD` |
| `--database <DATABASE>` | Целева база данни |
| `--tenant <TENANT>` | Наемател на сесията; има приоритет пред наемателя в `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Префикс на keyspace за API v2, по подразбиране `anydb` |
| `--pd <PD>` | Адрес на PD HTTP, по подразбиране `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принуждава на нешифрован текст и игнорира `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, по подразбиране `table` |
| `--config <PATH>` | Чете конфигурационен файл `.nt` |

Явно зададеният `--keyspace-prefix` се изпраща на anydbd като стартов параметър `keyspace` и едновременно с това се ползва от подкомандите `keyspace` / `doctor` за достъп до PD API v2.

Маршрутизирането при влизане е съгласувано с `pg/server`:

1. `--tenant` се предава чрез стартовия параметър `tenant` и `options=-c tenant=...`.
2. `--user role@tenant` предава директно сложното име на ролята на сървъра за обработка.
3. TLS SNI ползва `--host`; когато сертификати покриват според конвенцията `<tenant>.domain`, сървърът определя наемателя по най-лявото етикет.

## Конфигурационен файл

Пример за конфигурация в NestedText:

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

`default_tenant_timeout` служи като резервен `statement_timeout` само когато при `tenant create` / `tenant set-timeout` не е зададен явно никой параметър за изчакване. CLI не налага никаква глобална твърда горна граница; крайното ограничение е най-ниската ненулева стойност от четирите нива — наемател, база данни, роля и сесия.

## Подкоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` може да се повтаря. В интерактивния режим заявките завършват с `;`, а `\q`, `quit` и `exit` излизат. `RowDescription` и `DataRow` се разбират директно от протоколният слой; табличният режим събира редовете, за да изчисли ширините на колоните; CSV / JSON също се поддържат.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по подразбиране само зарежда; при липса добавянето на `--auto-create` изпълнява `POST /pd/api/v2/keyspaces`. `state` връща ненулев код за излизане, ако състоянието не е `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` изпълнява `SET anydb.tenant` в текущата сесия, но промяната не се запазва след излизането на процеса; за следващите команди задайте явно `--tenant acme`.

Параметрите за изчакване поддържат суфикси `ms`, `s`, `m`, `h`, `d` и генерират `CREATE TENANT ... WITH (...)` или `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Когато `SET` надвиши горната граница на текущия наемател или зададе вътрешната горна граница на `0`, сървърът връща `42501`; CLI го показва непроменено и предлага да намалите стойността или да се свържете с `TenantAdmin`. `RESET` кара подслоя отново да наследи горната граница на наемателя.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролите се съхраняват в `SYS_META_ROLE` (физическа таблица 14) и са изолирани по наематели; роли със същото име не са видими в други наематели. `--conn-limit` и горните граници за изчакване също са обвързани с тавана на наемателя.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` извършва странично пагинаране с ключов набор според `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), като поотделно изчислява детерминирани 256-битови XOF хешове (`ihash`) чрез потокова обработка, при паметова употреба O(1). За всеки блок се сравняват броят редове и хешът; при първото несъответствие се извежда броят на успешно проверените редове и се връща ненулев код за излизане. `--sslmode` / `--no-tls` се прилагат едновременно и за двата края.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Само за четене се извършват заявки към `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. Когато глобалният формат е `table`, `export` автоматично преминава към CSV; за експорт в JSON може да се използва `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последователно се проверяват версията на PD, състоянието на keyspace за API v2, броят на Region-ите, списъкът на Store-овете (включително `slow_score`, ако PD го предоставя), както и ясно-текстовата свързаност и отговорът на `SSLRequest` за порта на PostgreSQL. При неуспешно откриване на PD, TiKV (броят на Region-ите или състоянието на Store-овете) или PostgreSQL, както и при липсващ или неактивиран keyspace, офлайн Store, надгробен запис или `slow_score` над 1, се връща ненулев код за излизане, но пълният диагностичен резултат все пак се извежда.

## Обяснение за TLS

- `disable`: изпраща само ясно-текстов `StartupMessage`.
- `allow`: първо изпраща ясно-текстов `StartupMessage`; ако сървърът го отхвърли (например с `28000`), се установява нова връзка и TLS се надгражда чрез `SSLRequest`. Поведението е същото като при libpq.
- `prefer`: първо изпраща `SSLRequest`; ако сървърът го приеме, TLS се надгражда, а при отказ или неуспешно ръкостискане се връща към ясно-текстова комуникация.
- `require`: TLS задължително трябва да бъде надграден, но сертификатите не се проверяват (семантиката е същата като при libpq).
- `verify-ca`: проверява веригата на сертификатите, но не и името на хоста; `verify-full`: проверява както веригата на сертификатите, така и името на хоста. За кореновия сертификат първо се прочита стойността на `SSL_CERT_FILE`; при липса се проверяват последователно обичайните системни пакети (пътища за Debian, RHEL, Alpine и др.), а накрая се използва директорията `SSL_CERT_DIR`.

## Известни ограничения

- `repl slot-status` извежда първоначалния LSN от `pg_replication_slots`; за крайната латентност на `pgoutput` и `ResolvedTs` на TiKV е необходимо директно свързване към работното време на TiKV/CDC, но този CLI не установява такава връзка.
- `doctor` предоставя информация за PD, keyspace, общия брой Region-и, състоянието на Store-овете (включително `slow_score`, експониран от PD) и достъпността на порта на PG; за разпределението на Region-ите по таблици и горещите точки са необходими допълнителни статистически интерфейси на PD.

## Тестване

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покритие на тестовете:

- Разбиране на `clap_args`, приоритетите на конфигурацията на `serde_nt`, форматирането на `--sslmode` / `--no-tls` и целта `role@tenant`.
- Генериране на SQL, анализиране на продължителността, форматиране на JSON/CSV и логиката за разделяне на хеша на блокове.
- Лековат mock PG Wire отговорчик, създаден със слушателя на `pg/net`: автентификация чрез ясно-текстова комуникация и SCRAM-SHA-256, `shell -c`, `billing current`, DDL за `tenant create` с непроменена проверка, както и прозрачно пренасяне на `42501`.
- `sslmode=allow` установява нова връзка и надгражда TLS след отхвърляне на ясно-текстовата комуникация с `28000`; при грешка в `hash_page` връзката все още може да се използва повторно.
- Имитират се крайните точки на PD и PG, за да се провери дали `doctor` връща ненулев код за излизане при офлайн или натоварен Store, липсващ брой Region-и или отказ на задължителен TLS.

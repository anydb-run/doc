# anydb_cli

`anydb` — единая точка входа в командную строку anydb: как интерактивный клиент PostgreSQL v3, полностью реализованный на Rust, так и единый инструмент эксплуатации для работы с арендаторами, базами данных, ролями, репликацией и биллингом. Имя двоичного файла — `anydb`, имя crate — `anydb_cli`; намеренно не зависит от `app/embed`, поэтому может собираться параллельно со встроенным движком.

Протокольный уровень напрямую использует разбивку на кадры и TLS-передачу из [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а также пакеты инициализации, SCRAM-SHA-256, кодирование и декодирование `RowDescription` и `DataRow` из [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Команды для работы с ключевым пространством и инспекции выполняются через PD HTTP API v2, без необходимости запуска клиентского времени выполнения TiKV.

## Возможности

- Одноядерное время выполнения `hio`: соединения, TLS и HTTP-запросы к PD выполняются на текущем ядре, без обмена состоянием между потоками.
- `clap_args` отвечает за разбор командной строки, поддерживает автоматические `--version` / `--help`; у каждой подкоманды есть отдельная страница справки.
- `serde_nt` читает конфигурацию NestedText; приоритет фиксирован: командная строка > переменные окружения > `.nt` > значения по умолчанию.
- Аутентификация поддерживает cleartext, MD5 и SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` и `--no-tls` управляют безопасностью передачи; `--no-tls` имеет наивысший приоритет.
- Результаты выводятся в виде выровненной таблицы, CSV или JSON; в JSON целые числа, числа с плавающей точкой и булевы значения сохраняют нативные типы, остальные значения выводятся как строки.
- При получении от сервера `42501` процесс завершается с ненулевым кодом и печатает полезную подсказку HINT.

## Сборка и запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Также можно запустить напрямую:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобальные опции

| Опция | Описание |
| --- | --- |
| `--host <HOST>` | Адрес PostgreSQL / anydbd, по умолчанию `127.0.0.1` |
| `--port <PORT>` | Порт, по умолчанию `5432` |
| `--user <USER>` | Роль для входа; можно указать как `role@tenant` |
| `--password <PASSWORD>` | Пароль; при отсутствии читается из `PGPASSWORD` |
| `--database <DATABASE>` | Целевая база данных |
| `--tenant <TENANT>` | Арендатор сессии; имеет приоритет над арендатором в `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Префикс ключевого пространства для API v2, по умолчанию `anydb` |
| `--pd <PD>` | Адрес PD HTTP, по умолчанию `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Принудительно использовать незашифрованное соединение, игнорируя `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, по умолчанию `table` |
| `--config <PATH>` | Читать конфигурационный файл `.nt` |

Явно указанный `--keyspace-prefix` передаётся anydbd как параметр запуска `keyspace` и одновременно используется подкомандами `keyspace` / `doctor` для доступа к PD API v2.

Маршрутизация входа согласована с `pg/server`:

1. `--tenant` передаётся через параметр запуска `tenant` и `options=-c tenant=...`.
2. `--user role@tenant` передаёт составное имя роли напрямую серверу для разбора.
3. TLS SNI использует `--host`; при покрытии сертификатов по соглашению `<tenant>.domain` сервер определяет арендатора по самой левой метке.

## Конфигурационный файл

Пример конфигурации NestedText:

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

`default_tenant_timeout` используется как резервное значение для `statement_timeout` только тогда, когда при `tenant create` / `tenant set-timeout` явно не указан ни один параметр таймаута. CLI не накладывает никаких глобальных жёстких ограничений; итоговое ограничение определяется как наименьшее ненулевое значение из четырёх уровней: арендатор, база данных, роль и сессия.

## Подкоманды

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можно указывать несколько раз. В интерактивном режиме оператор завершается `;`, а `\q`, `quit` или `exit` завершают работу. `RowDescription` и `DataRow` разбираются непосредственно протокольным уровнем; табличный режим собирает строки для вычисления ширины столбцов; CSV / JSON также поддерживаются.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` по умолчанию только загружает; при отсутствии нужно добавить `--auto-create` для отправки `POST /pd/api/v2/keyspaces`. Если состояние не `ENABLED`, `state` возвращает ненулевой код завершения.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` выполняет `SET anydb.tenant` в текущей сессии; после завершения процесса изменения не сохраняются. Для последующих команд следует явно указывать `--tenant acme`.

Параметры таймаута поддерживают суффиксы `ms`, `s`, `m`, `h`, `d` и генерируют `CREATE TENANT ... WITH (...)` или `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Если `SET` превышает лимит текущего арендатора или устанавливает лимит внутри арендатора в `0`, сервер возвращает `42501`; CLI выводит значение без изменений и подсказывает уменьшить число или связаться с `TenantAdmin`. `RESET` заставляет нижележащие уровни снова унаследовать лимит арендатора.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Роли хранятся в `SYS_META_ROLE` (физическая таблица 14) и изолированы по арендаторам; роли с одинаковыми именами в других арендаторах не видны. `--conn-limit` и лимиты таймаутов также ограничены потолком, установленным для арендатора.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` выполняет keyset-постраничную выборку по `ORDER BY <pk>` (условие `WHERE (pk...) > (last_pk...)`), потоково вычисляя для каждой строки детерминированный 256-битный XOF-хэш (`ihash`); потребление памяти — O(1). Для каждого блока сравниваются число строк и хэш; при первом расхождении выводится количество проверенных строк и возвращается ненулевой код завершения. `--sslmode` / `--no-tls` действуют одновременно на обеих концах.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Выполняются только чтения из `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` и `pg_billing_usage_daily`. При экспорте в глобальном формате `table` автоматически используется CSV; для вывода JSON можно указать `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Последовательно проверяются версия PD, состояние keyspace API v2, число регионов, список хранилищ (включая `slow_score`, если его предоставляет PD), а также доступность порта PostgreSQL по незашифрованному соединению и реакция на `SSLRequest`. Ненулевой код завершения возвращается при сбое обнаружения PD, TiKV (число регионов или состояние хранилищ) или PostgreSQL, а также при отсутствии или отключении keyspace, неактивном хранилище, наличии «надгробия» или `slow_score` выше 1; при этом диагностическая информация всё равно выводится полностью.

## Примечания о TLS

- `disable`: отправляется только незашифрованный `StartupMessage`.
- `allow`: сначала отправляется незашифрованный `StartupMessage`; если сервер отклоняет (например, кодом `28000`), соединение пересоздаётся и обновляется до TLS через `SSLRequest`. Поведение соответствует libpq.
- `prefer`: сначала отправляется `SSLRequest`; если сервер принимает — соединение обновляется до TLS, при отклонении или сбое согласования — возврат к незашифрованному каналу.
- `require`: обновление до TLS обязательно, но сертификаты не проверяются (семантика соответствует libpq).
- `verify-ca`: проверяется цепочка сертификатов, но не имя хоста; `verify-full`: проверяются и цепочка, и имя хоста. В качестве корня сначала используется `SSL_CERT_FILE`; при её отсутствии последовательно прощаются стандартные системные бандлы (пути для Debian, RHEL, Alpine и др.), затем — каталог `SSL_CERT_DIR`.

## Известные ограничения

- `repl slot-status` выводит исходное значение LSN из `pg_replication_slots`; для измерения сквозной задержки `pgoutput` и `ResolvedTs` TiKV требуется прямое подключение к среде выполнения TiKV/CDC, которое данный CLI не устанавливает.
- `doctor` выводит сведения о PD, keyspace, общем числе регионов, исправности хранилищ (включая `slow_score`, предоставляемый PD) и доступности порта PG; для распределения регионов по таблицам и «горячих» точек требуются дополнительные статистические интерфейсы PD.

## Тестирование

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покрытие тестами:

- Парсинг `clap_args`, приоритеты конфигурации `serde_nt`, форматирование целевых адресов `--sslmode` / `--no-tls` и `role@tenant`.
- Генерация SQL, анализ длительности, форматирование JSON/CSV и логика разбиения на блоки по хэшу.
- Лёгкий mock-ответчик протокола PG Wire на основе слушателя `pg/net`: аутентификация cleartext и SCRAM-SHA-256, команды `shell -c`, `billing current`, проверка DDL `tenant create` в исходном виде, а также сквозная передача `42501`.
- При `sslmode=allow` после отклонения незашифрованного соединения кодом `28000` выполняется переподключение с обновлением до TLS; после ошибки в `hash_page` соединение остаётся доступным для повторного использования.
- Имитация конечных точек PD и PG для проверки того, что `doctor` возвращает ненулевой код завершения при неактивном или перегруженном хранилище, отсутствии требуемого числа регионов или отклонении обязательного TLS.

# anydb_cli

`anydb` — це єдиний вхідний пункт командного рядка для anydb: він є одночасно і повністю написаним Rust інтерактивним клієнтом для PostgreSQL v3, і комплексним інструментом адміністрування для організацій, баз даних, ролей, реплікації та обліку. Назва двійкового файла — `anydb`, назва crate — `anydb_cli`; залежність від `app/embed` навмисно уникнуто, щоб забезпечити паралельне збирання з вбудованим рушієм.

Протокольний шар безпосередньо використовує формат кадрів і TLS-передачу з [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а також кодування/декодування пакету ініціалізації, SCRAM-SHA-256, `RowDescription` і `DataRow` з [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Команди простору ключів і перевірки працездатності доступні через PD HTTP API v2 без запуску клієнтського середовища TiKV.

## Можливості

- У рушії `hio` з одним ядром підключення, TLS і запити PD HTTP обробляються на поточному ядрі, а між потоками стан не обмінюється.
- `clap_args` відповідає за розбір командного рядка й автоматично забезпечує `--version` / `--help`; кожна підкоманда має окрему сторінку довідки.
- `serde_nt` використовується для читання конфігурацій NestedText; пріоритетність фіксована: командний рядок > змінні середовища > файл `.nt` > значення за замовчуванням.
- Автентифікація підтримує відкритий текст, MD5 і SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` та `--no-tls` керують безпекою передавання; пріоритет `--no-tls` є найвищим.
- Результати виводяться у вигляді вирівняної таблиці, CSV або JSON; у JSON цілі числа, числа з плаваючою комою та булеві значення зберігають свої рідні типи, а всі інші значення виводяться як рядки.
- Коли сервер повертає `42501`, процес завершується з ненульовим кодом виходу й виводить практичну підказку HINT.

## Збирання та запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Ви також можете безпосередньо запустити:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобальні параметри

| Параметр | Опис |
| --- | --- |
| `--host <HOST>` | Адреса PostgreSQL / anydbd, за замовчуванням `127.0.0.1` |
| `--port <PORT>` | Порт, за замовчуванням `5432` |
| `--user <USER>` | ролі входу; можна вказати у форматі `role@org` |
| `--password <PASSWORD>` | пароль; якщо не надано, читається з `PGPASSWORD` |
| `--database <DATABASE>` | Цільова база даних |
| `--org <ORG>` | організація сесії; має вищий пріоритет, ніж організація в `role@org` |
| `--keyspace-prefix <PREFIX>` | префікс простору ключів для API v2, за замовчуванням `anydb` |
| `--pd <PD>` | Адреса PD HTTP, за замовчуванням `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | примусово використовувати передавання у відкритому тексті, ігноруючи `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; за замовчуванням `table` |
| `--config <PATH>` | Зчитує файл конфігурації `.nt` |

Явно заданий `--keyspace-prefix` передається як параметр запуску `keyspace` для anydbd, а також використовується підкомандами `keyspace` / `doctor` для доступу до PD API v2.

Маршрутизація входу зберігає сумісність із `pg/server`:

1. `--org` передається через параметр запуску `org` та `options=-c org=...`.
2. `--user role@org` передає складене ім'я ролі безпосередньо серверу для розбору.
3. TLS SNI використовує `--host`; коли сертифікат охоплює угоду `<org>.domain`, сервер визначає org за найлівішою міткою.

## Файли конфігурації

Приклад конфігурації NestedText:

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

`default_org_timeout` використовується як резервне значення для `statement_timeout` лише тоді, коли в `org create` / `org set-timeout` явно не задано параметр таймауту. CLI не встановлює глобального жорсткого ліміту; фактично застосовується найменше ненульове значення на рівнях організації, бази даних, ролі та сесії.

## Підкоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можна використовувати багаторазово. В інтерактивному режимі оператори завершуються `;`, а `\q`, `quit` або `exit` завершують сесію. `RowDescription` і `DataRow` розбираються безпосередньо протокольним шаром; табличний режим збирає рядки для обчислення ширини стовпців; формати CSV / JSON також підтримуються.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` за замовчуванням виконує лише операцію завантаження; якщо keyspace не існує, можна додати `--auto-create`, щоб надіслати запит `POST /pd/api/v2/keyspaces`. Якщо стан не `ENABLED`, `state` повертає ненульовий код виходу.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` виконує в поточній сесії `SET anydb.org`, але це налаштування не зберігається після завершення процесу; наступні команди мають явно передавати `--org acme`.

Параметри таймауту підтримують суфікси `ms`, `s`, `m`, `h` і `d`, утворюючи `CREATE ORG ... WITH (...)` або `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Коли `SET` перевищує поточний ліміт організації або внутрішній ліміт організації встановлено в `0`, сервер повертає `42501`; CLI виводить цю помилку без змін і рекомендує зменшити значення або зв'язатися з `OrgAdmin`. `RESET` змушує нижчі рівні повторно успадковувати ліміти організації.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролі зберігаються в `SYS_META_ROLE` (фізична таблиця 14) й ізольовані за організаціями; ролі з однаковими іменами в інших організаціях не видно. `--conn-limit` і ліміти таймауту також підпорядковуються організаційним обмеженням.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` виконує сторінкування набору ключів за допомогою `ORDER BY <pk>` (тобто `WHERE (pk...) > (last_pk...)`), по рядках обчислюючи 256-бітовий детермінований хеш XOF (`ihash`) з пам'яттю O(1). Для кожного блоку порівнюються кількість рядків і хеш; за першої виявленої відмінності виводиться кількість перевірених рядків і повертається ненульовий код виходу. `--sslmode` / `--no-tls` застосовуються до обох кінців.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Запити лише для читання до `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` та `pg_billing_usage_daily`. Коли глобальний формат встановлено як `table`, `export` автоматично перемикається на CSV; для експорту у JSON використовуйте `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Послідовно перевіряються версія PD, стан простору ключів API v2, кількість Region, список Store (якщо PD надає `slow_score`, його також перевіряють), а також незашифроване з'єднання через порт PostgreSQL і відповідь на `SSLRequest`. Якщо виявлення PD, TiKV (кількість Region або стан Store) чи PostgreSQL виявилося невдалим, або простір ключів відсутній/вимкнено, Store офлайн/помічений тобстоном, або `slow_score` перевищує 1, програма повертає ненульовий код завершення; однак повний діагностичний вивід усе одно формується.

## Примітки щодо TLS

- `disable`: надсилається лише незашифрований `StartupMessage`.
- `allow`: спочатку надсилається незашифрований `StartupMessage`; якщо сервер відхиляє його (наприклад, повертає `28000`), з'єднання перепідключається й оновлюється до TLS за допомогою `SSLRequest`. Поведінка відповідає libpq.
- `prefer`: спочатку надсилається `SSLRequest`; якщо сервер приймає — оновлення до TLS, якщо відхилено або узгодження не вдалося — повернення до незашифрованого з'єднання.
- `require`: обов'язкове оновлення до TLS, але без перевірки сертифікатів (семантика відповідає libpq).
- `verify-ca`: перевіряється ланцюжок сертифікатів, але не ім'я хоста; `verify-full`: перевіряються і ланцюжок сертифікатів, і ім'я хоста. Спочатку кореневі сертифікати читаються з `SSL_CERT_FILE`; якщо їх не знайдено, послідовно перевіряються типові системні пакети сертифікатів (Debian, RHEL, Alpine та інші шляхи), зрештою використовується каталог `SSL_CERT_DIR`.

## Відомі обмеження

- `repl slot-status` виводить початкове значення LSN з `pg_replication_slots`; для вимірювання затримки «кінець–кінець» між `pgoutput` і `ResolvedTs` TiKV потрібне безпосереднє з'єднання з середовищем виконання TiKV/CDC, якого цей CLI не встановлює.
- `doctor` звітує про стан PD, простору ключів, загальну кількість Region, здоров'я Store (включно з `slow_score`, наданим PD) та доступність порту PG; для виявлення розподілу Region на рівні таблиць і гарячих точок потрібні додаткові статистичні інтерфейси PD.

## Тести

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покриття тестами:

- Розбір аргументів `clap_args`, пріоритетність конфігурації `serde_nt`, `--sslmode` / `--no-tls` та формат призначення `role@org`.
- Генерація SQL, розбір тривалості, форматування JSON/CSV і логіка розбиття на хеш-блоки.
- Легкий імітатор відповідей PG Wire на основі слухача `pg/net`: підтримує незашифровану та SCRAM-SHA-256 автентифікацію, `shell -c`, `billing current`, верифікацію пропускання DDL `org create` та пропускання `42501`.
- `sslmode=allow`: після відхилення незашифрованого з'єднання через помилку `28000` відбувається перепідключення та оновлення до TLS; навіть за виникнення помилки `hash_page` з'єднання можна повторно використати.
- Симулюються кінцеві точки PD і PG для перевірки того, чи повертає `doctor` ненульовий код завершення, коли Store офлайн або перевантажений, кількість Region відсутня або потрібний TLS відхилено.

# anydb_cli

`anydb` — це єдиний вхідний пункт командного рядка для anydb: водночас інтерактивний клієнт PostgreSQL v3, повністю реалізований на Rust, і комплексний інструмент адміністрування орендарів, баз даних, ролей, реплікації та обліку. Ім'я бінарного файлу — `anydb`, ім'я crate — `anydb_cli`; він навмисно не залежить від `app/embed`, тому його можна збирати паралельно з вбудованим рушієм.

Протокольний рівень безпосередньо використовує фреймінг і TLS-передавання з [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а також пакети запуску, SCRAM-SHA-256, кодування та декодування `RowDescription` і `DataRow` з [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Доступ до keyspace і команд інспекції здійснюється через PD HTTP API v2, без потреби запускати середовище виконання клієнта TiKV.

## Можливості

- Одноядерне середовище виконання `hio`: з'єднання, TLS і запити PD HTTP виконуються на поточному ядрі, без спільного стану між потоками.
- `clap_args` відповідає за розбір командного рядка й підтримує автоматичні `--version` / `--help`; кожна підкоманда має окрему сторінку довідки.
- `serde_nt` зчитує конфігурацію NestedText; пріоритет фіксований: командний рядок > змінні середовища > `.nt` > значення за замовчуванням.
- Автентифікація підтримує cleartext, MD5 і SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` і `--no-tls` керують безпекою передавання; `--no-tls` має найвищий пріоритет.
- Результати однаково виводяться як вирівняна таблиця, CSV або JSON; у JSON цілі числа, числа з плаваючою комою та булеві значення зберігають рідні типи, а решта виводиться як рядки.
- Коли сервер повертає `42501`, процес завершується з ненульовим кодом і друкує практичну підказку HINT.

## Збирання та запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Також можна запустити безпосередньо:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобальні опції

| Опція | Опис |
| --- | --- |
| `--host <HOST>` | Адреса PostgreSQL / anydbd, за замовчуванням `127.0.0.1` |
| `--port <PORT>` | Порт, за замовчуванням `5432` |
| `--user <USER>` | Роль для входу, можна записати як `role@tenant` |
| `--password <PASSWORD>` | Пароль; якщо не вказано, зчитується `PGPASSWORD` |
| `--database <DATABASE>` | Цільова база даних |
| `--tenant <TENANT>` | Орендар сеансу; має пріоритет над орендарем у `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Префікс keyspace API v2, за замовчуванням `anydb` |
| `--pd <PD>` | Адреса PD HTTP, за замовчуванням `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Примусовий відкритий текст, ігнорує `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, за замовчуванням `table` |
| `--config <PATH>` | Зчитує файл конфігурації `.nt` |

Явно вказаний `--keyspace-prefix` надсилається anydbd як параметр запуску `keyspace`, а також використовується підкомандами `keyspace` / `doctor` для доступу до PD API v2.

Маршрутизація входу узгоджена з `pg/server`:

1. `--tenant` передається через параметр запуску `tenant` та `options=-c tenant=...`.
2. `--user role@tenant` передає складене ім'я ролі безпосередньо на розбір серверу.
3. TLS SNI використовує `--host`; коли сертифікати перекриваються за угодою `<tenant>.domain`, сервер визначає орендаря за найлівішою міткою.

## Файл конфігурації

Приклад конфігурації NestedText:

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

`default_tenant_timeout` використовується як запасне значення для `statement_timeout` лише тоді, коли в `tenant create` / `tenant set-timeout` явно не задано жодного параметра таймауту. CLI не накладає жодної глобальної жорсткої верхньої межі; остаточне обмеження визначається як найменше ненульове значення серед чотирьох рівнів: орендаря, бази даних, ролі та сеансу.

## Підкоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можна повторювати. В інтерактивному режимі оператор завершується символом `;`, а `\q`, `quit`, `exit` завершують роботу. `RowDescription` і `DataRow` розбираються безпосередньо протокольним рівнем; табличний режим збирає рядки, щоб обчислити ширину стовпців; CSV / JSON також підтримуються.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` за замовчуванням лише завантажує; якщо бракує, додайте `--auto-create`, щоб виконати `POST /pd/api/v2/keyspaces`. `state` повертає ненульовий код виходу, якщо стан не `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` виконує `SET anydb.tenant` у поточному сеансі, після завершення процесу це не зберігається; для наступних команд передавайте `--tenant acme` явно.

Параметри таймауту підтримують суфікси `ms`, `s`, `m`, `h`, `d`, утворюючи `CREATE TENANT ... WITH (...)` або `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Коли `SET` перевищує поточну верхню межу орендаря або встановлює внутрішню межу орендаря в `0`, сервер повертає `42501`; CLI показує це без змін і радить зменшити значення або звернутися до `TenantAdmin`. `RESET` змушує підрівні знову успадкувати верхню межу орендаря.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролі зберігаються в `SYS_META_ROLE` (фізична таблиця 14) і ізольовані за орендарями; роль з тим самим ім'ям в інших орендарів невидима. `--conn-limit` і верхні межі таймаутів також підпорядковані верхній межі орендаря.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` виконує keyset-пагінацію за `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), потоково обчислює по рядках детермінований 256-бітовий XOF-хеш (`ihash`), обсяг пам’яті — O(1). Для кожного блоку порівнюються кількість рядків і хеш; у разі першої розбіжності виводиться кількість перевірених рядків і повертається ненульовий код виходу. `--sslmode` / `--no-tls` діють одночасно на обох кінцях.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Виконує лише читальні запити до `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` і `pg_billing_usage_daily`. Коли глобальний формат `export` дорівнює `table`, автоматично використовується CSV; для експорту в JSON можна використати `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Послідовно перевіряє версію PD, стан keyspace API v2, кількість Region, список Store (зі `slow_score`, якщо PD його надає), а також доступність порту PostgreSQL у відкритому вигляді та відповідь на `SSLRequest`. У разі невдалої перевірки PD, TiKV (кількість Region або стан Store) чи PostgreSQL, а також відсутності, вимкнення keyspace, офлайн-стану Store, його tombstone або значення `slow_score` понад 1 повертається ненульовий код виходу, але діагностичний результат усе одно виводиться повністю.

## Пояснення щодо TLS

- `disable`: надсилає лише `StartupMessage` у відкритому вигляді.
- `allow`: спочатку надсилає `StartupMessage` у відкритому вигляді; якщо сервер відхиляє (наприклад, `28000`), повторно підключається й оновлює з’єднання до TLS через `SSLRequest`. Сумісно з libpq.
- `prefer`: спочатку надсилає `SSLRequest`; якщо сервер приймає — оновлює до TLS, у разі відхилення або невдалого рукостискання повертається до відкритого тексту.
- `require`: обов’язково оновлює до TLS, але не перевіряє сертифікат (семантика як у libpq).
- `verify-ca`: перевіряє ланцюжок сертифікатів, але не ім’я хоста; `verify-full`: перевіряє і ланцюжок сертифікатів, і ім’я хоста. Кореневий сертифікат спершу читається з `SSL_CERT_FILE`, інакше послідовно перевіряються типові системні bundle (шляхи Debian, RHEL, Alpine тощо), останнім варіантом є каталог `SSL_CERT_DIR`.

## Відомі обмеження

- `repl slot-status` виводить необроблений LSN з `pg_replication_slots`; для наскрізної затримки `pgoutput` і TiKV `ResolvedTs` потрібне пряме підключення до середовища виконання TiKV/CDC, але цей CLI такого з’єднання не встановлює.
- `doctor` надає інформацію про PD, keyspace, загальну кількість Region, стан Store (зі `slow_score`, який надає PD) і доступність порту PG; для розподілу Region за таблицями та гарячих точок потрібні додаткові статистичні інтерфейси PD.

## Тестування

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покриття тестів:

- Розбір `clap_args`, пріоритет конфігурації `serde_nt`, параметри `--sslmode` / `--no-tls` і форматування цілі `role@tenant`.
- Генерація SQL, розбір тривалості, форматування JSON/CSV і логіка блокового хешування.
- Легкий mock-відповідач PG Wire, побудований на слухачі `pg/net`: автентифікація cleartext і SCRAM-SHA-256, `shell -c`, `billing current`, перевірка DDL `tenant create` у незмінному вигляді, а також наскрізне передавання `42501`.
- `sslmode=allow`: після відхилення відкритого з’єднання кодом `28000` виконується повторне підключення й оновлення до TLS; після помилки `hash_page` з’єднання все ще можна повторно використати.
- Моделюються кінцеві точки PD і PG, щоб перевірити, що `doctor` повертає ненульовий код виходу, коли Store офлайн або під високим навантаженням, кількість Region відсутня або обов’язкове TLS відхилено.

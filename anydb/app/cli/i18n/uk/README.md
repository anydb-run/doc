# anydb_cli

`anydb` — єдиний вхідний пункт командного рядка для anydb: він є одночасно інтерактивним клієнтом на чистому Rust для PostgreSQL v3 та універсальним інструментом адміністрування організацій, баз даних, ролей, реплікації та виставлення рахунків. Бінарний файл називається `anydb`, кринт — `anydb_cli`, і він навмисно не залежить від `app/embed`, щоб його можна було збирати паралельно з вбудованим рушієм.

Протокольний шар безпосередньо використовує формування кадрів і TLS-транспорт із [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а пакети ініціалізації, SCRAM-SHA-256, кодування/декодування `RowDescription` і `DataRow` — із [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Команди для роботи з простором ключів та перевірки працездатності доступні через PD HTTP API v2 і не потребують запуску клієнтського середовища TiKV.

## Можливості

- У середовищі `hio` з одним ядром підключення, TLS та HTTP-запити до PD обробляються на поточному ядрі без спільного стану між потоками.
- `clap_args` відповідає за розбір командного рядка і підтримує автоматичні `--version` / `--help`; кожна підкоманда має власну сторінку довідки.
- `serde_nt` читає конфігурацію NestedText; пріоритет визначено як: командний рядок > змінні середовища > `.nt` > значення за замовчуванням.
- Автентифікація підтримує відкритий текст, MD5 і SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` і `--no-tls` керують безпекою транспорту; `--no-tls` має найвищий пріоритет.
- Результати однаково виводяться у вигляді вирівняних таблиць, CSV або JSON; у JSON цілі числа, числа з плаваючою комою та булеві значення зберігають рідні типи, а всі інші значення виводяться як рядки.
- Якщо сервер повертає `42501`, процес завершується з ненульовим кодом і виводить практичну підказку HINT.

## Збирання та запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Також можна запустити його безпосередньо:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобальні параметри

| Параметр | Опис |
| --- | --- |
| `--host <HOST>` | Адреса PostgreSQL / anydbd, за замовчуванням `127.0.0.1` |
| `--port <PORT>` | Порт, за замовчуванням `5432` |
| `--user <USER>` | Роль входу, яку можна вказати як `role@org` |
| `--password <PASSWORD>` | Пароль; якщо не вказано, читається з `PGPASSWORD` |
| `--database <DATABASE>` | Цільова база даних |
| `--org <ORG>` | Організація сесії; має пріоритет над організацією в `role@org` |
| `--keyspace-prefix <PREFIX>` | Префікс простору ключів API v2, за замовчуванням `anydb` |
| `--pd <PD>` | Адреса PD HTTP, за замовчуванням `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Вимкнути TLS, ігноруючи налаштування `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; за замовчуванням `table` |
| `--config <PATH>` | Зчитує файл конфігурації `.nt` |

Якщо `--keyspace-prefix` задано явно, його передається до anydbd як параметр запуску `keyspace` і водночас використовується підкомандами `keyspace` / `doctor` для доступу до PD API v2.

Маршрутизація входу до системи узгоджена з `pg/server`:

1. `--org` передається через параметр запуску `org` та `options=-c org=...`.
2. `--user role@org` передає складене ім’я ролі безпосередньо серверу для розв’язання.
3. TLS SNI використовує `--host`; якщо сертифікат перевищує угоду `<org>.domain`, сервер визначає org за найлівішим міткою.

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

`default_org_timeout` слугує резервним значенням для `statement_timeout` лише тоді, коли в `org create` / `org set-timeout` явно не задано жодних параметрів таймауту. Інтерфейс командного рядка не встановлює глобальної жорсткої межі; фактичне обмеження визначається найменшим ненульовим значенням серед рівнів org, бази даних, ролі та сесії.

## Підкоманди

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можна вказувати багаторазово. В інтерактивному режимі оператори завершуються на `;`, а `\q`, `quit` або `exit` завершують сесію. `RowDescription` і `DataRow` розбираються безпосередньо шаром протоколу; табличний режим збирає рядки для обчислення ширини стовпців; також підтримуються CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` за замовчуванням виконує лише завантаження; якщо ключовий простір відсутній, додайте `--auto-create`, щоб надіслати запит `POST /pd/api/v2/keyspaces`. `state` повертає ненульовий код виходу, якщо стан не дорівнює `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` виконує `SET anydb.org` у поточній сесії й не зберігає зміни після завершення процесу; наступні команди мають явно передавати `--org acme`.

Параметри таймауту підтримують суфікси `ms`, `s`, `m`, `h` та `d`, формуючи `CREATE ORG ... WITH (...)` або `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Якщо `SET` перевищує поточний ліміт організації або встановлює внутрішньоорганізаційний ліміт на `0`, сервер повертає `42501`; CLI відображає його без змін і рекомендує зменшити значення або звернутися до `OrgAdmin`. `RESET` змушує дочірній рівень повторно успадкувати ліміт організації.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролі зберігаються в `SYS_META_ROLE` (фізична таблиця 14) та ізольовані за організаціями; роль із тим самим іменем невидима в інших організаціях. `--conn-limit` і обмеження таймаутів також обмежені верхньою межею організації.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` виконує пагінацію за набором ключів через `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), обчислюючи детермінований 256-бітовий хеш XOF (`ihash`) потоково, рядок за рядком, з пам'яттю O(1). Кожен блок порівнює кількість рядків і хеш; за першої невідповідності виводиться кількість перевірених рядків і повертається ненульовий код виходу. `--sslmode` / `--no-tls` застосовуються одночасно до обох кінців.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Запити лише для читання до `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` та `pg_billing_usage_daily`. `export` автоматично переходить на CSV, якщо глобальний формат — `table`; щоб експортувати в JSON, використовуйте `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Послідовно перевіряє версію PD, стан простору ключів API v2, кількість регіонів, список сховищ (включно з `slow_score`, якщо він наданий PD), а також підключення у відкритому вигляді та відповідь `SSLRequest` на порт PostgreSQL. Ненульовий код виходу повертається у разі невдалої перевірки PD, TiKV (кількість регіонів або стан сховищ) або PostgreSQL, а також якщо простір ключів відсутній або вимкнений, сховище неактивне чи видалене, або `slow_score` перевищує 1; повний діагностичний вивід усе одно генерується.

## Примітки щодо TLS

- `disable`: Надсилає лише повідомлення `StartupMessage` у відкритому вигляді.
- `allow`: Спочатку надсилає повідомлення `StartupMessage` у відкритому вигляді; якщо сервер відхиляє його (наприклад, із кодом `28000`), повторно підключається та переходить на TLS за допомогою `SSLRequest`. Відповідає поведінці libpq.
- `prefer`: Спочатку надсилає `SSLRequest`; переходить на TLS, якщо сервер приймає запит, і повертається до відкритого підключення, якщо запит відхилено або узгодження не вдалося.
- `require`: Перехід на TLS є обов'язковим, але сертифікат не перевіряється (відповідає семантиці libpq).
- `verify-ca`: Перевіряє ланцюжок сертифікатів, але не ім'я хоста; `verify-full`: перевіряє і ланцюжок, і ім'я хоста. Кореневий сертифікат спочатку зчитується з `SSL_CERT_FILE`; у разі відсутності послідовно перевіряються стандартні системні набори сертифікатів (Debian, RHEL, Alpine та інші шляхи), а наприкінці використовується каталог `SSL_CERT_DIR`.

## Відомі обмеження

- `repl slot-status` виводить необроблене значення LSN із `pg_replication_slots`; для вимірювання кінцевої затримки `pgoutput` і `ResolvedTs` у TiKV потрібне пряме підключення до середовища виконання TiKV/CDC, яке цей CLI не створює.
- `doctor` повідомляє стан PD, простору ключів, загальну кількість регіонів, працездатність сховищ (включно з `slow_score`, що надається PD) та доступність порту PG; для отримання розподілу регіонів за таблицями та виявлення гарячих точок потрібні додаткові інтерфейси статистики PD.

## Тести

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покриття тестами:

- розбір `clap_args`, пріоритет конфігурації `serde_nt`, параметри `--sslmode` / `--no-tls` і форматування цільового значення `role@org`.
- генерація SQL, розбір тривалості, форматування JSON/CSV і логіка розбиття на хеш-чанки.
- легковаговий макетний відповідник протоколу PG Wire, створений на основі слухача `pg/net`: автентифікація у відкритому вигляді та SCRAM-SHA-256, виконання команд через `shell -c`, перевірка пропуску DDL для `billing current` і `org create`, а також пропускання коду `42501`.
- `sslmode=allow` повторно підключається та переходить на TLS після відхилення відкритого підключення з кодом `28000`; після помилки `hash_page` з'єднання залишається придатним для повторного використання.
- Імітує кінцеві точки PD і PG для перевірки того, що `doctor` повертає ненульовий код виходу, коли сховище недоступне або перевантажене, відсутня кількість регіонів або відхилено необхідний TLS.

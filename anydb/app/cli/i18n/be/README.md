# anydb_cli

`anydb` — адзіны ўваходны пункт каманднага радка anydb: ён адначасова з'яўляецца інтэрактыўным кліентам PostgreSQL v3, цалкам рэалізаваным на Rust, і ўніверсальным інструментам абслугоўвання для арэндатараў, баз даных, роляў, рэплікацыі і ўліку. Назва бінарнага файла — `anydb`, назва crate — `anydb_cli`; ён наўмысна не залежыць ад `app/embed`, таму яго можна збіраць паралельна з убудаваным рухавіком.

Пратакальны ўзровень непасрэдна выкарыстоўвае разбіццё на кадры і TLS-перадачу з [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а таксама пачатковыя пакеты, SCRAM-SHA-256, кодзіраванне і дэкодзіраванне `RowDescription` і `DataRow` з [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Доступ да keyspace і каманд дыягностыкі ажыццяўляецца праз PD HTTP API v2 без неабходнасці запускаць час выканання кліента TiKV.

## Асаблівасці

- У аднаядзерным асяроддзі выканання `hio` злучэнні, TLS і запыты PD HTTP выконваюцца на бягучым ядры, без агульнага стану паміж патокі.
- `clap_args` адказвае за разбор каманднага радка і падтрымлівае аўтаматычныя `--version` / `--help`; кожная падкаманда мае ўласную старонку дапамогі.
- `serde_nt` чытае канфігурацыю NestedText; парадак прыярытэтаў нязменны: камандны радок > зменныя асяроддзя > `.nt` > значэнні па змаўчанні.
- Аўтэнтыфікацыя падтрымлівае cleartext, MD5 і SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` і `--no-tls` кіруюць бяспекай перадачы; `--no-tls` мае найвышэйшы прыярытэт.
- Вынікі аднастайна выводзяцца ў выглядзе выраўнаванай табліцы, CSV або JSON; у JSON цэлыя, звычайныя і булевыя значэнні захоўваюць свае родныя тыпы, а ўсё астатняе выводзіцца як радкі.
- Калі сервер вяртае `42501`, працэс завяршаецца з ненулявым кодам і выведвае даступную для дзеянняў падказку HINT.

## Зборка і запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Таксама можна запусціць непасрэдна:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глабальныя параметры

| Параметр | Апісанне |
| --- | --- |
| `--host <HOST>` | Адрас PostgreSQL / anydbd, па змаўчанні `127.0.0.1` |
| `--port <PORT>` | Порт, па змаўчанні `5432` |
| `--user <USER>` | Роля для ўваходу; можна запісаць як `role@tenant` |
| `--password <PASSWORD>` | Пароль; калі не зададзены, чытаецца з `PGPASSWORD` |
| `--database <DATABASE>` | Мэтавая база даных |
| `--tenant <TENANT>` | Арэndataтар сеансу; мае прыярытэт над арэndataтарам у `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Прэфікс keyspace для API v2, па змаўчанні `anydb` |
| `--pd <PD>` | Адрас PD HTTP, па змаўчанні `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Прымусова выкарыстоўваць адкрыты тэкст, ігнаруючы `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, па змаўчанні `table` |
| `--config <PATH>` | Чытаць канфігурацыйны файл `.nt` |

Выразна зададзены `--keyspace-prefix` перадаецца anydbd як параметр запуску `keyspace` і адначасова становіцца даступным падкамандам `keyspace` / `doctor` для доступу да PD API v2.

Маршруты ўваходу ў сістэму ўзгадняюцца з `pg/server`:

1. `--tenant` перадаецца праз параметр запуску `tenant` і `options=-c tenant=...`.
2. `--user role@tenant` перадае злучаную назву ролі непасрэдна серверу для разбору.
3. TLS SNI выкарыстоўвае `--host`; калі сертыфікат перакрыто ў адпаведнасці з канвенцыяй `<tenant>.domain`, сервер вызначае арэndataтар па самым левым тэзе.

## Канфігурацыйныя файлы

Прыклад канфігурацыі NestedText:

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

`default_tenant_timeout` выкарыстоўваецца як запасны `statement_timeout` толькі тады, калі пры `tenant create` / `tenant set-timeout` выразна не зададзены ніводны параметр часу чакання. CLI не ўводзіць ніякага глабальнага жорсткага ліміту; канчатковае абмежаванне вызначаецца як найменшае ненулявое значэнне сярод чатырох узроўняў: арэndataтара, базы даных, ролі і сеансу.

## Падкаманды

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можна паўтараць. У інтэрактыўным рэжыме сказ завяршаецца сімвалам `;`, а `\q`, `quit`, `exit` выходзяць з праграмы. `RowDescription` і `DataRow` разбіраюцца непасрэдна пратакальным узроўнем; таблічны рэжым збірае радкі для вылічэння шырыні слупкоў; CSV / JSON таксама падтрымліваюцца.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` па змаўчанні толькі загружае; калі аб'ект адсутнічае, дадайце `--auto-create` для выканання `POST /pd/api/v2/keyspaces`. `state` вяртае ненулявы код завяршэння, калі стан не роўны `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` выконвае ў бягучым сеансе `SET anydb.tenant`; пасля завяршэння працэсу змяненне не захоўваецца, таму для наступных каманд неабходна выразна перадаваць `--tenant acme`.

Параметры часу чакання падтрымліваюць суфіксы `ms`, `s`, `m`, `h`, `d` і генеруюць `CREATE TENANT ... WITH (...)` або `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Калі `SET` перавышае ліміт бягучага арэndataтара або ўсталёўвае ўнутрыарэndataцкі ліміт у `0`, сервер вяртае `42501`; CLI выведвае яго без змяненняў і рэкамендуе знізіць значэнне або звярнуцца да `TenantAdmin`. `RESET` прымушае ніжэйшыя ўзроўні зноў узяць ліміт арэndataтара.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролі захоўваюцца ў `SYS_META_ROLE` (фізічная табліца 14) і ізаляваныя паводле арэndataтараў; роля з такой самай назвай у іншым арэndataтары не будзе бачнай. `--conn-limit`, а таксама ліміты часу чакання таксама падпарадкоўваюцца верхняй мяжы арэndataтара.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` выконвае keyset-пагінатарку паводле `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), паслядоўна па радку вылічвае 256-бітовы дэтэрмінаваны XOF-хэш (`ihash`), выкарыстоўваючы O(1) памяці. Для кожнага блока параўноўваюцца колькасць радкоў і хэш; пры першай розніцы выводзіцца колькасць правераных радкоў і вяртаецца ненулявы код выхаду. Пераключальнікі `--sslmode` / `--no-tls` дзейнічаюць адначасова на абодвух канцах.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Выконвае толькі чытальныя запыты да `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` і `pg_billing_usage_daily`. Пры экспарце ў глабальным фармаце `table` аўтаматычна пераключаецца на CSV; для экспарту ў JSON можна выкарыстоўваць `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Паслядоўна праверана: версія PD, стан keyspace API v2, колькасць Region, спіс Store (уключаючы `slow_score`, калі PD яго прадастаўляе), а таксама адкрытая сувязь на парты PostgreSQL і адказ `SSLRequest`. Пры няўдачы праверкі PD, TiKV (колькасці Region або стану Store) ці PostgreSQL, а таксама пры адсутнасці keyspace, яго неактыўнасці, афлайн-стане Store, наяўнасці надпісу або значэнні `slow_score` вышэй за 1 вяртаецца ненулявы код выхаду; пры гэтым поўныя вынікі дыягностыкі ўсё роўна выводзяцца.

## Заўвагі пра TLS

- `disable`: адпраўляецца толькі адкрыты `StartupMessage`.
- `allow`: спачатку адпраўляецца адкрыты `StartupMessage`; калі сервер адхіляе злучэнне (напрыклад, кодам `28000`), злучэнне перападключаецца і абнаўляецца да TLS праз `SSLRequest`. Дзейнічае гэтак жа, як libpq.
- `prefer`: спачатку адпраўляецца `SSLRequest`; калі сервер яго прымае, злучэнне абнаўляецца да TLS, пры адхіленні або няўдачы ўзаемадзеяння пераключаецца на адкрытае злучэнне.
- `require`: абнаўленне да TLS абавязковае, але сертыфікаты не праверяюцца (сэнтыка супадае з libpq).
- `verify-ca`: праверка ланцуга сертыфікатаў без праверкі імя хоста; `verify-full`: адначасовая праверка ланцуга сертыфікатаў і імя хоста. Караневыя сертыфікаты спачатку чытаюцца з `SSL_CERT_FILE`, затым — з распаўсюджаных сістэмных набораў (шляхі Debian, RHEL, Alpine і інш.), а ўрэшце — з каталога `SSL_CERT_DIR`.

## Вядомыя абмежаванні

- `repl slot-status` выводзіць першапачатковы LSN з `pg_replication_slots`; вымярэнне канцавой затрымкі `pgoutput` і `ResolvedTs` TiKV патрабуе непасрэднага злучэння з рункоўным рэжымам TiKV/CDC, які гэты CLI не ўстанаўлівае.
- `doctor` паказвае стан PD, keyspace, агульную колькасць Region, здароўе Store (уключаючы `slow_score`, якія раскрывае PD) і даступнасць парты PG; для размеркавання Region па табліцах і выяўлення гарачых кропкаў патрабуюцца дадатковыя інтэрфейсы статыстыкі PD.

## Тэставанне

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Покрыва тэстаў:

- разбор `clap_args`, прыярытэт налад `serde_nt`, фарматаванне мэтавых адрасоў `--sslmode` / `--no-tls` і `role@tenant`.
- генерацыя SQL, разбор працягласці, фарматаванне JSON/CSV і лагіка разбіцця хэшаў на блокі.
- лёгкі mock-адызвараднік PG Wire, пабудаваны на слухачы `pg/net`: аўтэнтыфікацыя cleartext і SCRAM-SHA-256, `shell -c`, праверка DDL `billing current` і `tenant create` у нязменным выглядзе, а таксама прапуск праз `42501`.
- пры `sslmode=allow` пасля адхілення адкрытага злучэння кодам `28000` злучэнне перападключаецца і абнаўляецца да TLS; пасля памылкі `hash_page` злучэнне ўсё яшчэ можна паўторна выкарыстоўваць.
- мадэлююцца канчатковыя пункты PD і PG для праверкі таго, што `doctor` вяртае ненулявы код выхаду пры афлайн-стане або перагружанасці Store, недастатковай колькасці Region або адхіленні абавязковага TLS.

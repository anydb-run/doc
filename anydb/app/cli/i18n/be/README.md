# anydb_cli

`anydb` — гэта адзіны ўваходны пункт anydb праз камандны радок: ён з’яўляецца як чыстым Rust-інтэрактыўным кліентам для PostgreSQL v3, так і комплексным інструментам эксплуатацыі для працы з арганізацыямі, базамі даных, ролямі, рэплікацыяй і білінгам. Бінарны файл называецца `anydb`, crate — `anydb_cli`; пры гэтым наўмысна пазбягаюцца залежнасці ад `app/embed`, каб яго можна было паралельна збіраць разам з убудаваным рухавіком.

Пратакольны ўзровень непасрэдна перакарыстоўвае фармат кадраў і TLS-трансляцыю з [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а таксама кадыраванне/дэкадаванне пакетаў ініцыялізацыі, SCRAM-SHA-256, `RowDescription` і `DataRow` з [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Доступ да прасторы ключоў і каманд праверкі стану ажыццяўляецца праз PD HTTP API v2 без неабходнасці запускаць час выканання кліента TiKV.

## Функцыянальныя магчымасці

- У аднаядзерным рэжыме працы `hio` злучэнні, TLS і запыты PD HTTP апрацоўваюцца на тым жа ядры, прычым паміж патокамі стан не абменьваецца.
- `clap_args` адказвае за разбор каманднага радка і аўтаматычна забяспечвае падтрымку `--version` / `--help`; кожная падкаманда мае ўласную даведачную старонку.
- `serde_nt` выкарыстоўваецца для чытання канфігурацый NestedText; парадак прыярытэтаў зафіксаваны: камандны радок > зменныя асяроддзя > файл `.nt` > значэнні па змаўчанні.
- Аўтэнтыфікацыя падтрымлівае адкрыты тэкст, MD5 і SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` і `--no-tls` служаць для кіравання бяспекай трансляцыі; пры гэтым `--no-tls` мае найвышэйшы прыярытэт.
- Вынікі аднастайна выводзяцца ў выглядзе выраўнаванай табліцы, CSV або JSON; у JSON цэлыя лікі, лікі з плаваючай коскай і булевы значэнні захоўваюць свае родныя тыпы, а ўсе астатнія значэнні выводзяцца ў выглядзе радкоў.
- Калі сервер вяртае `42501`, працэс завершваецца з ненулявым кодам выхаду і выводзіць зразумелую падказку HINT.

## Зборка і запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Вы таксама можаце проста запусціць:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глабальныя параметры

| Параметр | Апісанне |
| --- | --- |
| `--host <HOST>` | Адрас PostgreSQL / anydbd, па змаўчанні `127.0.0.1` |
| `--port <PORT>` | Порт, па змаўчанні `5432` |
| `--user <USER>` | роля для ўваходу; можна задаць у выглядзе `role@org` |
| `--password <PASSWORD>` | пароль; калі ён не зададзены, чытаецца з `PGPASSWORD` |
| `--database <DATABASE>` | Мэтавая база даных |
| `--org <ORG>` | арганізацыя сеансу; мае вышэйшы прыярытэт, чым арганізацыя ў `role@org` |
| `--keyspace-prefix <PREFIX>` | прэфікс прасторы ключоў для API v2; па змаўчанні `anydb` |
| `--pd <PD>` | Адрас PD HTTP, па змаўчанні `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | прымусова выкарыстоўваць трансляцыю ў адкрытым тэксце, ігнаруючы `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; па змаўчанні `table` |
| `--config <PATH>` | Чытае канфігурацыйны файл `.nt` |

Выразна зададзены `--keyspace-prefix` перадаецца anydbd як параметр запуску `keyspace`, а таксама выкарыстоўваецца падкамандамі `keyspace` / `doctor` для доступу да PD API v2.

Маршруты ўваходу застаюцца такімі ж, як у `pg/server`:

1. `--org` перадаецца праз параметр запуску `org` і `options=-c org=...`.
2. `--user role@org` перадае складанае імя ролі непасрэдна серверу для разбору.
3. TLS SNI выкарыстоўвае `--host`; калі сертыфікат пакрывае канвенцыю `<org>.domain`, сервер вызначае org з самага левага ярлыка.

## Канфігурацыйныя файлы

Прыклад канфігурацыі NestedText:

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

`default_org_timeout` выкарыстоўваецца як запасное значэнне для `statement_timeout` толькі тады, калі ў `org create` / `org set-timeout` не зададзены выразны параметр часу чакання. CLI не ўстанаўлівае глабальнага жорсткага ліміту; фактычнае абмежаванне вызначаецца найменшым ненулявым значэннем на ўзроўнях org, базы даных, ролі і сеансу.

## Падкаманды

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можна паўтараць. У інтэрактыўным рэжыме інструкцыі завяршаюцца сімвалам `;`, а `\q`, `quit` або `exit` завершаюць сеанс. `RowDescription` і `DataRow` разбіраюцца непасрэдна пратакольным узроўнем; таблічны рэжым збірае радкі для вылічэння шырыні слупкоў; фарматы CSV / JSON таксама падтрымліваюцца.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` па змаўчанні выконвае толькі загрузку; калі keyspace не існуе, можна дадаць `--auto-create`, каб адправіць запыт `POST /pd/api/v2/keyspaces`. Калі стан не роўны `ENABLED`, `state` вяртае ненулявы код выхаду.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` выконвае ў бягучым сеансе `SET anydb.org`, але гэтая налада не захоўваецца пасля выхаду працэсу; у наступных камандах трэба выразна перадаваць `--org acme`.

Параметры часу чакання падтрымліваюць суфіксы `ms`, `s`, `m`, `h` і `d` і генеруюць `CREATE ORG ... WITH (...)` або `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Калі `SET` перавышае бягучы ліміт арганізацыі або ўнутраны ліміт арганізацыі ўсталёўваецца ў `0`, сервер вяртае `42501`; CLI выводзіць гэтую памылку без змен і рэкамендуе знізіць значэнне або звярнуцца да `OrgAdmin`. `RESET` прымушае падпарадкаваныя ўзроўні зноў атрымаць ліміт арганізацыі.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролі захоўваюцца ў `SYS_META_ROLE` (фізічная табліца 14) і ізаляваныя паводле арганізацый; ролі з аднолькавымі імёнамі ў іншых арганізацыях не бачныя. `--conn-limit` і ліміты часу чакання таксама падпарадкоўваюцца арганізацыйным лімітам.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` выконвае пастаронкавы перабор па ключы з дапамогай `ORDER BY <pk>` (гэта значыць `WHERE (pk...) > (last_pk...)`), па радках вылічваючы 256-бітны дэтэрмінаваны хэш XOF (`ihash`) з выкарыстаннем O(1) памяці. Для кожнага блока параўноўваюцца колькасць радкоў і хэш; пры першым выяўленні адрознення выводзіцца колькасць правераных радкоў і вяртаецца ненулявы код выхаду. `--sslmode` / `--no-tls` прымяняюцца да абодвух бакоў.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Чытаючыя запыты да `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` і `pg_billing_usage_daily`. Калі глабальны фармат — `table`, каманда `export` аўтаматычна пераключаецца на CSV; для экспарту ў JSON выкарыстоўвайце `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Па чарзе правяраюцца версія PD, стан прасторы ключоў API v2, колькасць Region, спіс Store (калі PD прадастаўляе `slow_score`, яе таксама правяраюць), а таксама злучэнне ў адкрытым выглядзе і адказ `SSLRequest` на порце PostgreSQL. Калі праверка PD, TiKV (колькасць Region або стан Store) ці PostgreSQL не ўдаецца, або калі прастора ключоў адсутнічае/забаронена, Store афлайн/адзначаны як выдалены, а `slow_score` перавышае 1, праграма вяртае ненулявы код завяршэння; аднак поўны дыягнастычны выхад усё роўна генеруецца.

## Заўвагі пра TLS

- `disable`: адпраўляецца толькі `StartupMessage` у адкрытым выглядзе.
- `allow`: спачатку адпраўляецца `StartupMessage` у адкрытым выглядзе; калі сервер адхіляе (напрыклад, вяртае `28000`), злучэнне пераўтвараецца і пераходзіць на TLS праз `SSLRequest`. Паводзіны супадаюць з libpq.
- `prefer`: спачатку адпраўляецца `SSLRequest`; калі сервер яго прымае, злучэнне пераходзіць на TLS, а калі адхіляе або ўзгадненне не ўдаецца, пераключаецца на злучэнне ў адкрытым выглядзе.
- `require`: абавязковы пераход на TLS, але сертыфікаты не правяраюцца (сэнтыка супадае з libpq).
- `verify-ca`: правяраецца ланцужок сертыфікатаў, але імя хоста не правяраецца; `verify-full`: адначасова правяраюцца ланцужок сертыфікатаў і імя хоста. Спачатку караневыя сертыфікаты чытаюцца з `SSL_CERT_FILE`; калі яны не знойдзены, па чарзе спрабуюцца стандартныя сістэмныя пакункі сертыфікатаў (Debian, RHEL, Alpine і іншыя шляхі), а ўрэшце выкарыстоўваецца каталог `SSL_CERT_DIR`.

## Вядомыя абмежаванні

- `repl slot-status` вываджыць першапачатковы LSN з `pg_replication_slots`; для вымярэння канцавай затрымкі паміж `pgoutput` і `ResolvedTs` TiKV неабходна непасрэднае злучэнне з асяроддзем выканання TiKV/CDC, але гэты CLI такога злучэння не стварае.
- `doctor` паведамляе пра стан PD, прастору ключоў, агульную колькасць Region, стан Store (уключаючы `slow_score`, прадастаўленую PD), а таксама даступнасць порта PG; для выяўлення размеркавання Region на ўзроўні табліц і гарачых кропак патрабуюцца дадатковыя інтэрфейсы статыстыкі PD.

## Тэсты

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Прыкритасць тэставання:

- Разбор `clap_args`, прыярытэт наладкі `serde_nt`, `--sslmode` / `--no-tls` і фармат мэты `role@org`.
- Генерацыя SQL, разбор працягласці, фарматаванне JSON/CSV і лагіка разбіўкі на хэш-блокі.
- Лёгкі эмулятар адказаў PG Wire на аснове слухача `pg/net`: падтрымлівае аўтэнтыфікацыю ў адкрытым выглядзе і SCRAM-SHA-256, `shell -c`, праверку празрыстай перадачы DDL для `billing current` і `org create`, а таксама празрыстую перадачу коду `42501`.
- `sslmode=allow` пасля адхілення злучэння ў адкрытым выглядзе з-за памылкі `28000` пераўтварае злучэнне і пераходзіць на TLS; нават пры памылцы `hash_page` злучэнне можна выкарыстоўваць паўторна.
- Эмуляцыя канцавых пунктаў PD і PG для праверкі таго, ці вяртае `doctor` ненулявы код завяршэння, калі Store афлайн або перагружаны, адсутнічае падлік Region або запатрабаваны TLS адхіляецца.

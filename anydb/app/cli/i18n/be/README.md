# anydb_cli

`anydb` — гэта адзіная кропка ўваходу праз камандны радок для anydb: ён адначасова з'яўляецца інтэрактыўным кліентам на чыстым Rust для PostgreSQL v3 і ўніверсальным інструментам для кіравання арганізацыямі, базамі даных, ролямі, рэплікацыяй і білінгам. Выконвальны файл называецца `anydb`, крэйт — `anydb_cli`, і ён наўмысна не залежыць ад `app/embed`, каб яго можна было збіраць паралельна з убудаваным рухавіком.

Пратакальны ўзровень непасрэдна выкарыстоўвае афармленне паведамленняў і TLS-транспарт з [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), а пачатковыя пакеты, SCRAM-SHA-256, `RowDescription` і кадаванне/дэкадаванне `DataRow` — з [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Каманды для кіравання прасторай ключоў і праверкі стану даступныя праз PD HTTP API v2 і не патрабуюць запуску кліентскага асяроддзя выканання TiKV.

## Магчымасці

- У асяроддзі выканання `hio` з адным ядром злучэнні, TLS і запыты PD HTTP абслугоўваюцца на бягучым ядры без агульнага стану паміж патракамі.
- `clap_args` адказвае за разбор каманднага радка і падтрымлівае аўтаматычныя `--version` / `--help`; кожная падкаманда мае ўласную старонку дапамогі.
- `serde_nt` чытае канфігурацыю NestedText; парадак прыярытэтаў фіксаваны: камандны радок > зменныя асяроддзя > `.nt` > значэнні па змаўчанні.
- Аўтэнтыфікацыя падтрымлівае адкрыты тэкст, MD5 і SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` і `--no-tls` кантралююць бяспеку транспарту; `--no-tls` мае найвышэйшы прыярытэт.
- Вынікі аднастайна выводзяцца ў выглядзе выраваных табліц, CSV або JSON; у JSON цэлыя лікі, лікі з плаваючай коскай і лагічныя значэнні захоўваюць свае родныя тыпы, а ўсе астатнія значэнні выдаюцца як радкі.
- Калі сервер вяртае `42501`, працэс завяршаецца з ненулявым кодам і выводзіць дзеяннае HINT.

## Зборка і запуск

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Таксама яго можна запусціць непасрэдна:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глабальныя параметры

| Параметр | Апісанне |
| --- | --- |
| `--host <HOST>` | Адрас PostgreSQL / anydbd, па змаўчанні `127.0.0.1` |
| `--port <PORT>` | Порт, па змаўчанні `5432` |
| `--user <USER>` | Роля для ўваходу, якую можна запісаць як `role@org` |
| `--password <PASSWORD>` | Пароль; калі не зададзены, чытаецца з `PGPASSWORD` |
| `--database <DATABASE>` | Мэтавая база даных |
| `--org <ORG>` | Арганізацыя сеансу; мае перавагу над арганізацыяй у `role@org` |
| `--keyspace-prefix <PREFIX>` | Прэфікс прасторы ключоў API v2, па змаўчанні `anydb` |
| `--pd <PD>` | Адрас PD HTTP, па змаўчанні `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Прымусова выкарыстоўваць адкрыты тэкст, ігнаруючы `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; па змаўчанні `table` |
| `--config <PATH>` | Чытае канфігурацыйны файл `.nt` |

Выразна зададзены `--keyspace-prefix` перадаецца ў anydbd як стартавы параметр `keyspace` і адначасова выкарыстоўваецца падкамандамі `keyspace` / `doctor` для доступу да PD API v2.

Маршрутызаванне ўваходу ў сістэму ўзгоднена з `pg/server`:

1. `--org` перадаецца праз стартавы параметр `org` і `options=-c org=...`.
2. `--user role@org` перадае складанае імя ролі непасрэдна на сервер для разбору.
3. TLS SNI выкарыстоўвае `--host`; калі сертыфікат перапісвае канвенцыю `<org>.domain`, сервер вызначае org з найлевайшага лабела.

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

`default_org_timeout` служыць запасным значэннем для `statement_timeout` толькі тады, калі параметры тэрміну выканання не зададзеныя выразна ў `org create` / `org set-timeout`. Кліентскі інтэрфейс не ўводзіць агульнага жорсткага абмежавання; фактычны ліміт вызначаецца як найменшае ненулявое значэнне на ўзроўнях org, базы даных, ролі і сесіі.

## Падкаманды

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` можна паўтараць. У інтэрактыўным рэжыме інструкцыі завяршаюцца сімвалам `;`, а `\q`, `quit` або `exit` заканчваюць сесію. `RowDescription` і `DataRow` разбіраюцца непасрэдна ўзроўнем пратакола; таблічны рэжым збірае радкі для вылічэння шырыні слупкоў; таксама падтрымліваюцца CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` па змаўчанні выконвае толькі загрузку; калі keyspace адсутнічае, дадайце `--auto-create`, каб адправіць запыт `POST /pd/api/v2/keyspaces`. `state` вяртае ненулявы код выхаду, калі стан не роўны `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` выконвае `SET anydb.org` у бягучай сесіі і не захоўвае змены пасля завяршэння працэсу; наступныя каманды павінны выразна перадаваць `--org acme`.

Параметры таймаўту падтрымліваюць суфіксы `ms`, `s`, `m`, `h` і `d`, фармуючы `CREATE ORG ... WITH (...)` або `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Калі `SET` перавышае бягучы ліміт арганізацыі або ўсталёўвае ўнутраны ліміт арганізацыі на `0`, сервер вяртае `42501`; CLI адлюстроўвае яго як ёсць і прапануе знізіць значэнне або звярнуцца да `OrgAdmin`. Каманда `RESET` прымушае даччыны ўзровень зноў унаследваць ліміт арганізацыі.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролі захоўваюцца ў `SYS_META_ROLE` (фізічная табліца 14) і ізаляваныя паводле арганізацыі; роля з такім жа імем невідная ў іншых арганізацыях. Ліміт падключэнняў `--conn-limit` і ліміты таймаўту таксама абмяжоўваюцца верхняй мяжой арганізацыі.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` выконвае пагінкаванне па наборе ключоў праз `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), вылічваючы 256-бітны дэтэрмінаваны стрым хэшу XOF (`ihash`) памеркавана, радок за радком, з памяццю O(1). Кожны блок параўноўвае колькасць радкоў і хэш; пры першай неадпаведнасці выводзіцца колькасць правераных радкоў і вяртаецца ненулявы код завяршэння. Пераключальнікі `--sslmode` / `--no-tls` прымяняюцца адначасова да абодвух канцоў злучэння.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Запыты толькі для чытання да `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` і `pg_billing_usage_daily`. Каманда `export` аўтаматычна пераключаецца на CSV, калі глабальны фармат зададзены як `table`; выкарыстоўвайце `--format json`, каб экспартаваць у JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Паслядоўна працярае версію PD, стан простору ключоў API v2, колькасць рэгіёнаў, спіс сховішчаў (уключаючы `slow_score`, калі ён падаецца ад PD) і злучальнасць у адкрытым выглядзе, а таксама адказ `SSLRequest` на порце PostgreSQL. Ненулявы код завяршэння вяртаецца, калі праверкі PD, TiKV (колькасць рэгіёнаў або стан сховішчаў) або PostgreSQL не ўдаліся, або калі простор ключоў адсутнічае ці адключаны, сховішча ў афлайн-статусе або выдалена (tombstoned), або `slow_score` перавышае 1; поўны дыягнастычны выхад пры гэтым усё роўна фарміруецца.

## Заўвагі пра TLS

- `disable`: Адпраўляе толькі `StartupMessage` у адкрытым выглядзе.
- `allow`: Спачатку адпраўляе `StartupMessage` у адкрытым выглядзе; калі сервер адхіляе яе (напрыклад, з кодам `28000`), перападключаецца і пераходзіць на TLS праз `SSLRequest`. Адпавядае libpq.
- `prefer`: Спачатку адпраўляе `SSLRequest`; пераходзіць на TLS, калі сервер прымае, і вяртаецца да адкрытага падключэння, калі запыт адхілены або ўзаемадзеянне не ўдалося.
- `require`: Пераход на TLS абавязковы, але сертыфікат не праверваецца (адпавядае сэнтыцы libpq).
- `verify-ca`: Працярае ланцуг сертыфікатаў, але не імя хоста; `verify-full`: працярае і ланцуг, і імя хоста. Караневы сертыфікат спачатку чытаецца з `SSL_CERT_FILE`; у адваротным выпадку паслядоўна выпрабавваюцца агульныя сістэмныя наборы (Debian, RHEL, Alpine і іншыя шляхі), а ўрэшце выкарыстоўваецца каталог `SSL_CERT_DIR`.

## Вядомыя абмежаванні

- `repl slot-status` выводзіць сырае значэнне LSN з `pg_replication_slots`; для вымярэння канцавай затрымкі `pgoutput` і `ResolvedTs` у TiKV патрабуецца непасрэднае падключэнне да асяроддзя выканання TiKV/CDC, якое гэты CLI не ўсталёўвае.
- `doctor` паведамляе пра стан PD, простор ключоў, агульную колькасць рэгіёнаў, стан сховішчаў (уключаючы `slow_score`, які адкрываецца праз PD) і даступнасць порта PG; размеркаванне рэгіёнаў па табліцах і выяўленне гарачых кропак патрабуюць дадатковых інтэрфейсаў статыстыкі PD.

## Тэсты

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Прыкрыццё тэстамі:

- Разбор `clap_args`, прыярытэт канфігурацыі `serde_nt`, параметры `--sslmode` / `--no-tls` і фарматаванне мэт у выглядзе `role@org`.
- Генерацыя SQL, разбор працягласці, фарматаванне JSON/CSV і лагіка падзелу на хэш-часткі.
- Лёгкі макетны сервер адказу на пратакол PG Wire, пабудаваны на слухачы `pg/net`: аўтэнтыфікацыя ў адкрытым выглядзе і SCRAM-SHA-256, `shell -c`, праверка перадачы DDL для `billing current` і `org create`, а таксама перадача зыходнага зместу `42501`.
- `sslmode=allow` перападключаецца і пераходзіць на TLS пасля адхілення адкрытага падключэння з кодам `28000`; злучэнне застаецца прыдатным для паўторнага выкарыстання пасля памылкі `hash_page`.
- Сімулюе канчатковыя пункты PD і PG, каб праверыць, ці вяртае `doctor` ненулявы код завяршэння, калі сховішча знаходзіцца ў рэжыме анлайн або перагружана, колькасць рэгіёнаў адсутнічае або запатрабаваны TLS адхіляецца.

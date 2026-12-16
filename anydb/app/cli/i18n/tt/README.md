# anydb_cli

`anydb` — anydb өчен бердәм команд юлы кереш ноктасы: ул PostgreSQL v3 өчен саф Rust телендә ясалган интерактив клиент та, оешмалар, базалар, рольләр, репликация һәм түләүләр белән идарә итү өчен бердәм корал да. Бинар файл `anydb` дип, crate исе `anydb_cli` дип атала; ул `app/embed`-ка бәйле булудан махсус баш тарта, шуңа күрә уны эчке куелган двигатель белән бер үк вакытта төзеп була.

Протокол катламы [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) модуленнән кадрлауны һәм TLS транспортын, ә [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) модуленнән старт пакетларын, SCRAM-SHA-256, `RowDescription` һәм `DataRow` кодлау/кодтан чыгаруны турыдан-туры куллана. Keyspace һәм сәламәтлек тикшерү командаларына PD HTTP API v2 аша керелә, шуңа күрә TiKV клиент эшчәнлеген башлау кирәкми.

## Мөмкинлекләр

- Бер үзәкле `hio` эшчәнлегендә тоташулар, TLS һәм PD HTTP соравлары барысы да хәзерге үзәктә эшкәрелә, потоклар арасында уртак хәл булмый.
- `clap_args` команд юлын парслый һәм `--version` / `--help` параметрларын автоматик рәвештә хуплый; һәр асораманда үзенең аерым ярдәм бите бар.
- `serde_nt` NestedText конфигурациясен укый; өстенлек тәртибе саба: команд юлы > мохит үзгәрмәләре > `.nt` > стандарт кыйммәтләр.
- Аутентификация ачык текстны, MD5 һәм SCRAM-SHA-256 (RFC 5802 / 7677) хуплый.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` һәм `--no-tls` транспорт иминлеген көйли; `--no-tls` иң югары өстенлеккә ия.
- Нәтиҗәләр бердәй рәвештә тигезләнгән таблицалар, CSV яки JSON форматында чыгарыла; JSONда бөтен саннар, йөзле саннар һәм логик кыйммәтләр үз төрләрен саклый, ә башка барлык кыйммәтләр җепсел булып чыгарыла.
- Сервер `42501` кодын кайтарганда, процесс нульдән аерым код белән тәмамлана һәм гамәлгә ашырырлык HINT язмасы чыгара.

## Төзү һәм эшләтү

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Аны турыдан-туры да эшләтеп җибәрергә мөмкин:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобаль параметрлар

| Параметр | Тасвирлама |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd адресы, стандарт `127.0.0.1` |
| `--port <PORT>` | Порт, стандарт `5432` |
| `--user <USER>` | Керү роле, аны `role@org` рәвешендә язарга мөмкин |
| `--password <PASSWORD>` | Пароль; бирелмәсә, `PGPASSWORD` үзгәрмәсеннән укыла |
| `--database <DATABASE>` | Максатлы база |
| `--org <ORG>` | Утыру оешмасы; `role@org` составындагы оешмадан өстенрәк |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префиксы, стандарт `anydb` |
| `--pd <PD>` | PD HTTP адресы, стандарт `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Яшеренмәгән мәгълүмат режимына мәҗбүри күчә, `sslmode`-ны игътибарсыз калдыра |
| `--format <FORMAT>` | `table`, `json`, `csv`; стандарт — `table` |
| `--config <PATH>` | `.nt` конфигурация файлы укыла |

Ачыктан-ачык бирелгән `--keyspace-prefix` anydbd-га `keyspace` башлангыч параметры итеп җибәрелә һәм шул ук вакытта `keyspace` / `doctor` аскорамбалары тарафыннан PD API v2-гә керү өчен кулланыла.

Керү юнәлеше `pg/server` белән туры китерелгән:

1. `--org` `org` башлангыч параметры һәм `options=-c org=...` аша тапшырыла.
2. `--user role@org` кулланучының берләштерелгән роль исемен чишелеш өчен турыдан-туры серверга тапшыра.
3. TLS SNI өчен `--host` кулланыла; сертификат `<org>.domain` килешенә каршы килсә, сервер org-ны иң сул яктагы билгедән ачыклый.

## Конфигурация файллары

NestedText конфигурациясе мисалы:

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

`default_org_timeout` `statement_timeout` өчен резерв вариант буларак `org create` / `org set-timeout` эчендә вакыт чикләүләре ачыктан-ачык күрсәтелмәгән очракта гына кулланыла. CLI глобаль каты чик куймый; гамәлдәге чик — org, база, роль һәм сессия катламнарындагы нульдән зур булмаган иң кечкенә кыйммәт.

## Аскорамбалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` кабатлана ала. Интерактив режимда белдерүләр `;` белән тәмамлана, ә `\q`, `quit` яки `exit` сессияне тәмамлый. `RowDescription` һәм `DataRow` протокол катламы тарафыннан турыдан-туры эшкәртелә; таблица режимы баганалар киңлеген исәпләү өчен юлларны җыя; CSV / JSON да хуплана.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` буенча ишетләнмәгән очракта йөкләүне генә башкара; әгәр ключ киңлеге юк булса, `POST /pd/api/v2/keyspaces` соравын җибәрү өчен `--auto-create` флагын өстәгез. `state` халәт `ENABLED` булмаса, нульдән аерым чыгу кодын кайтара.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` хәзерге сессиядә `SET anydb.org` башкара һәм процесс тәмамланганнан соң сакланмый; алдагы командаларда `--org acme` ачыктан-ачык күрсәтергә кирәк.

Timeout параметрлары `ms`, `s`, `m`, `h` һәм `d` суффиксларын кабул итә, нәтиҗәдә `CREATE ORG ... WITH (...)` яки `ALTER ORG ... SET (...)` тудырыла.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` гамәле хәзерге org чигеннән артса яки org эчендәге чикне `0` итеп куйса, сервер `42501` хатасын кайтара; CLI аны үзгәртмичә күрсәтә һәм кыйммәтне киметергә яки `OrgAdmin` белән элемтәгә керергә тәкъдим итә. `RESET` гамәле бала катламга org чиген яңадан мирас итеп алырга мөмкинлек бирә.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Рольләр `SYS_META_ROLE` (физик таблица 14) саклана һәм org буенча аерыла; бер үк исемдәге роль башка orgларда күренми. `--conn-limit` һәм timeout чикләре дә org түбәсе белән чикләнә.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) аша ключлар җыелмасы пагинациясен башкара, һәр юлны O(1) хәтер белән агымлы рәвештә эшкәртеп, 256 битлы детерминистик XOF хэшын (`ihash`) исәпли. Һәр блок юллар санын һәм хэшны чагыштыра; беренче аерма табылганда тикшерелгән юллар саны чыгарыла һәм нульдән аерым чыгу коды кайтарыла. `--sslmode` / `--no-tls` ике очка да берьюлы кулланыла.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` һәм `pg_billing_usage_daily` таблицаларына карата бары тик уку соравлары. Глобаль формат `table` булганда `export` автоматик рәвештә CSVга күчә; JSON форматында экспортлау өчен `--format json` кулланыгыз.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD версиясен, API v2 keyspace торышын, Region санын, Store исемлеген (PD биргән очракта `slow_score` белән) һәм PostgreSQL портында ябай текст тоташуын шулай ук `SSLRequest` җавабын чиратлап тикшерә. PD, TiKV (Region саны яки Store торышы) яки PostgreSQL тикшерүләре уңышсыз булганда, keyspace юк яки сүндерелгән булганда, Store офлайн яки tombstoned булганда, яки `slow_score` 1дән артканда нульдән аерым чыгу коды кайтарыла; тулы диагностика чыгарылышы барыбер ясала.

## TLS турындагы искәрмәләр

- `disable`: Ябай тексттагы `StartupMessage` гына җибәрә.
- `allow`: Башта ябай тексттагы `StartupMessage` җибәрә; сервер аны кире какса (мәсәлән, `28000`), яңадан тоташа һәм `SSLRequest` аша TLSка күчә. libpq белән туры килә.
- `prefer`: Башта `SSLRequest` җибәрә; сервер кабул итсә TLSка күчә, кире какса яки кул селтәшүе уңышсыз булса ябай текстка кайта.
- `require`: TLSка күчү мәҗбүри, әмма сертификат тикшерелми (libpq семантикасына туры килә).
- `verify-ca`: Сертификатлар чылбырын тикшерә, әмма хост исемен тикшерми; `verify-full`: чылбырны да, хост исемен дә тикшерә. Тамыр сертификаты башта `SSL_CERT_FILE`дән укыла; юк булса, гадәти система тупланмалары (Debian, RHEL, Alpine һәм башка юллар) чиратлап тикшерелә, ахырда `SSL_CERT_DIR` каталогына кайтып кала.

## Билгеле чикләүләр

- `repl slot-status` `pg_replication_slots`тан башлангыч LSNны чыгара; `pgoutput` һәм TiKV `ResolvedTs` өчен очтан-очка тоткарлык TiKV/CDC эшләү мохитенә турыдан-туры тоташуны таләп итә, ә бу CLI андый тоташу булдырмый.
- `doctor` PD, keyspace, гомуми Region саны, Store сәламәтлеге (PD ачкан `slow_score` белән) һәм PG портына ирешү мөмкинлеге турында хәбәр итә; таблица саен Region бүленеше һәм кайнар нокталарны ачыклау өчен өстәмә PD статистика интерфейслары кирәк.

## Тестлар

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тест колавы:

- `clap_args` парсингы, `serde_nt` конфигурациясе өстенлеге, `--sslmode` / `--no-tls` һәм `role@org` максат форматы.
- SQL генерациясе, вакыт дәвамлылыгын парсинг, JSON/CSV форматы һәм хэш-чүпләргә бүлү логикасы.
- `pg/net` тыңлаучысы нигезендә ясалган җиңел PG Wire җавап бирүчесе: ябай текст һәм SCRAM-SHA-256 аутентификациясе, `shell -c`, `billing current`, `org create` DDL үткәрү тикшерүе һәм `42501` үткәрүе.
- `sslmode=allow` ябай текст `28000` белән кире кагылганнан соң яңадан тоташа һәм TLSка күчә; `hash_page` хатасыннан соң да тоташуны яңадан кулланып була.
- PD һәм PG очлыкларын симуляцияләп, Store офлайн яки артык йөкләнгән булганда, Region саны күрсәтелмәгән яки таләп ителгән TLS кире кагылган очракта, `doctor` нульдән аерым чыгу коды кайтара икәнен тикшерә.

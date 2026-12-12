# anydb_cli

`anydb` — anydb өчен бердәм командлы юл кереш ноктасы: ул чиста Rust телендә эшләнгән PostgreSQL v3 интерактив клиенты да, tenantлар, базалар, рольләр, репликация һәм түләүләрне бер урында идарә итү коралы да. Бинар файл исеме — `anydb`, crate исеме — `anydb_cli`; ул махсус рәвештә `app/embed`-ка бәйле түгел, шуңа күрә урнаштырылган двигатель белән бергә төзелә ала.

Протокол катламы [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) модуленнән кадрларга бүлү һәм TLS аша тапшыруны, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) модуленнән башлангыч пакетларны, SCRAM-SHA-256ны, шулай ук `RowDescription` һәм `DataRow` кодлау-кодтан чыгаруны турыдан-туры куллана. keyspace һәм тикшерү командалары PD HTTP API v2 аша эшкәртелә, TiKV клиенты эш вакытын башлау кирәкми.

## Мөмкинлекләр

- Бер үзәкле `hio` эш вакытында тоташулар, TLS һәм PD HTTP соравлары шул ук үзәктә башкарыла, потокар арасында уртак хәл уртаклашылмый.
- `clap_args` командлы юлны анализлау өчен җаваплы һәм `--version` / `--help` командаларын автоматик рәвештә хуплый; һәр аскораманда аерым ярдәм битенә ия.
- `serde_nt` NestedText көйләнешләрен укый; өстенлекләр тәртибе даими: командлы юл > мохит үзгәрмәләре > `.nt` > стандарт кыйммәтләр.
- Танып белү cleartext, MD5 һәм SCRAM-SHA-256ны (RFC 5802 / 7677) хуплый.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` һәм `--no-tls` тапшыру иминлеген көйли; `--no-tls` иң югары өстенлеккә ия.
- Нәтиҗәләр бердәй рәвештә тезелгән таблица, CSV яки JSON форматында чыгарыла; JSONда бөтен саннар, йөзле саннар һәм логик кыйммәтләр үз төрләрендә кала, калганнары җеп булып чыгарыла.
- `42501` сервердан кайтарылганда, процесс нульдән аерым чыгу коды белән тәмамлана һәм гамәлгә ашырырлык HINT язасын күрсәтә.

## Төзү һәм эшләтү

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Шулай ук турыдан-туры эшләтергә мөмкин:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Гомуми опцияләр

| Опция | Аңлатма |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd адресы, стандарт — `127.0.0.1` |
| `--port <PORT>` | Порт, стандарт — `5432` |
| `--user <USER>` | Керү роле; `role@tenant` рәвешендә язылырга мөмкин |
| `--password <PASSWORD>` | Пароль; күрсәтелмәсә, `PGPASSWORD` үзгәрмәсеннән укыла |
| `--database <DATABASE>` | Максатлы база |
| `--tenant <TENANT>` | Утыру tenantsы; `role@tenant` эчендәге tenantsка өстенлек бирә |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префиксы, стандарт — `anydb` |
| `--pd <PD>` | PD HTTP адресы, стандарт — `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Яшеренмәгән текстны мәҗбүри куллана, `sslmode` игътибарга алынмый |
| `--format <FORMAT>` | `table`, `json`, `csv`, стандарт — `table` |
| `--config <PATH>` | `.nt` көйләнеш файлын укый |

Ачыктан-ачык бирелгән `--keyspace-prefix` башлангыч параметр буларак `keyspace` белән anydbd-ка җибәрелә, шул ук вакытта `keyspace` / `doctor` аскорамандаларына PD API v2гә керү өчен дә кулланыла.

Кереш юнәлеше `pg/server` белән туры китерелгән:

1. `--tenant` башлангыч параметр `tenant` һәм `options=-c tenant=...` аша тапшырыла.
2. `--user role@tenant` кушма роль исемен турыдан-туры серверга анализлау өчен тапшыра.
3. TLS SNI өчен `--host` кулланыла; сертификатлар `<tenant>.domain` килешүе буенча каплап торганда, сервер иң сулдагы тамганы алып tenantsны билгели.

## Көйләнеш файлы

NestedText көйләшенә мисал:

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

`default_tenant_timeout` `tenant create` / `tenant set-timeout` командаларында бернинди таймаут параметры ачыктан-ачык бирелмәгәндә генә `statement_timeout` өчен запастагы кыйммәт буларак кулланыла. CLI бернинди глобаль каты чикләү кертми; ахыргы чик tenants, база, роль һәм утыру дәрәҗәләрендәге нульдән аерым кыйммәтләр арасыннан иң кечесен ала.

## Аскорамандалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` берничә тапкыр кулланылырга мөмкин. Интерактив режимда белдерү `;` белән тәмамлана, ә `\q`, `quit` яки `exit` белән чыгарга мөмкин. `RowDescription` һәм `DataRow` протокол катламы тарафыннан турыдан-туры анализлана; таблица режимы баганалар киңлеген исәпләү өчен юлларны җыя, CSV / JSON да шулай ук хуплана.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` стандарт рәвештә бары тик йөкли; параметр бирелмәсә, `--auto-create` өстәп, `POST /pd/api/v2/keyspaces` соравы башкарыла. `state` хәл `ENABLED` булмаса, нульдән аерым чыгу коды кайтара.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` хәзерге утыруда `SET anydb.tenant` башкара, әмма процесс тәмамланганнан соң үзгәреш сакланмый; киләсе командаларда `--tenant acme` параметрын ачыктан-ачык күрсәтергә кирәк.

Таймаут параметрлары `ms`, `s`, `m`, `h`, `d` суффиксларын хуплый һәм `CREATE TENANT ... WITH (...)` яки `ALTER TENANT ... SET (...)` тудыра.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` хәзерге tenants чигеннән ашса яки tenants эчендәге чикне `0` итеп куйса, сервер `42501` кайтара; CLI аны үзгәртмичә күрсәтә һәм кыйммәтне киметергә яки `TenantAdmin` белән элемтәгә керергә киңәш итә. `RESET` аскатламаларга tenants чиген яңадан мирас итеп алырга мөмкинлек бирә.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Рольләр `SYS_META_ROLE` физик таблицасында (14 нче таблица) саклана һәм tenants буенча аерылган; бер исемдәге рольләр башка tenantларда күренми. `--conn-limit` һәм таймаут чикләре дә tenants өстен чикләре белән билгеләнә.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` буенча keyset-пагинация ясый (`WHERE (pk...) > (last_pk...)`), юл саен 256 битлы детерминатив XOF хэшне (`ihash`) агымлы рәвештә исәпли, хәтер куллануы O(1) була. Һәр блокта юллар саны белән хэш чагыштырыла; беренче аерма табылганда тикшерелгән юллар саны чыгарыла һәм нульдән аерым чыгу коды кайтарыла. `--sslmode` / `--no-tls` ике очка да берьюлы гамәлдә була.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` һәм `pg_billing_usage_daily` күренмәләреннән бары укылу соравлары гына башкарыла. `export` глобаль формат `table` булганда автоматик рәвештә CSV-га күчә; JSON экспорты өчен `--format json` кулланырга мөмкин.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Бер-бер артлы PD версиясе, API v2 keyspace торышы, Region саны, Store исемлеге (`slow_score` белән, әгәр PD аны тәкъдим итсә), шулай ук PostgreSQL портына яшеренмәгән тоташу һәм `SSLRequest` җавабы тикшерелә. PD, TiKV (Region саны яки Store торышы) яки PostgreSQL тикшерүе уңышсыз булса, яки keyspace юк, активлаштырылмаган, Store офлайн, мәрхүм яки `slow_score` 1 дән югары булса, нульдән аерым чыгу коды кайтарыла, әмма диагностика нәтиҗәләре тулысынча барыбер чыгарыла.

## TLS аңлатмасы

- `disable`: бары яшеренмәгән `StartupMessage` җибәрелә.
- `allow`: башта яшеренмәгән `StartupMessage` җибәрелә; сервер кире какса (мәсәлән, `28000` белән), тоташу яңадан башлана һәм `SSLRequest` аша TLS-ка күчерелә. libpq белән бер үк.
- `prefer`: башта `SSLRequest` җибәрелә; сервер кабул итсә, TLS-ка күчерелә, кире какса яки кул савыштыру уңышсыз булса, яшеренмәгән режимга кире кайтыла.
- `require`: TLS-ка күчү мәҗбүри, әмма сертификатлар тикшерелми (libpq белән мәгънәсе бер үк).
- `verify-ca`: сертификатлар чылбыры тикшерелә, әмма хост исемен тикшерми; `verify-full`: сертификатлар чылбыры да, хост исемен дә тикшерә. Тамыр сертификатлар өчен башта `SSL_CERT_FILE` укыла; ул булмаса, киң таралган система пакетларының юллары (Debian, RHEL, Alpine һ.б.) чиратлап тикшерелә, ә ахырда `SSL_CERT_DIR` каталогына күчелә.

## Беленгән чикләр

- `repl slot-status` чыгарылышы `pg_replication_slots`ның башлангыч LSN-ын күрсәтә; `pgoutput`ның очтан-очка тоткарлыгы һәм TiKV `ResolvedTs` өчен TiKV/CDC эш вакытына турыдан-туры тоташу кирәк, ә бу CLI мондый тоташу булдырмый.
- `doctor` PD, keyspace, Region гомуми саны, Store сәламәтлеге (PD тәкъдим иткән `slow_score` белән) һәм PG портына тоташу мөмкинлеге турында мәгълүмат бирә; таблицалар буенча Region таралышы һәм кызу нокталар өчен өстәмә PD статистика интерфейслары кирәк.

## Тестлар

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тестлар колачы:

- `clap_args` парсингы, `serde_nt` көйләүләренең өстенлекләр тәртибе, `--sslmode` / `--no-tls` һәм `role@tenant` максат форматы.
- SQL генерациясе, вакытны анализлау, JSON/CSV форматлау һәм хэшны блокларга бүлү логикасы.
- `pg/net` тыңлаучысы нигезендә төзелгән җиңел mock PG Wire җавап бирүчесе: яшеренмәгән һәм SCRAM-SHA-256 аутентификациясе, `shell -c`, `billing current`, `tenant create` DDL-ларын үзгәртмичә тикшерү, шулай ук `42501`-не үткәрү.
- `sslmode=allow` режимында яшеренмәгән тоташу `28000` белән кире кагылганнан соң, тоташу яңадан башланып TLS-ка күчерелә; `hash_page` хатасыннан соң да тоташуны яңадан кулланырга мөмкин.
- PD һәм PG очларын симуляцияләп, офлайн яки югары йөкләнешле Store, юкка чыккан Region саны, мәҗбүри TLS кире кагу очракларында `doctor` нульдән аерым чыгу коды кайтаруын тикшерә.

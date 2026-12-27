# anydb_cli

`anydb` — anydb өчен бердәм команда сызыгы керү ноктасы: ул PostgreSQL v3 өчен саф Rustта язылган интерактив клиент та, оешмалар, базалар, рольләр, репликация һәм түләүләр белән идарә итү коралы да. Бинар файл `anydb` дип, crate исеме `anydb_cli` дип атала; `app/embed`-ка бәйлелектән махсус баш тартыла, эчке куелган двигатель белән параллель төзергә мөмкин булсын өчен.

Протокол катламы [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) эчендәге кадр форматын һәм TLS тапшыруын, шулай ук [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) эчендәге башлангыч пакетны, SCRAM-SHA-256ны, `RowDescription` һәм `DataRow` кодлау/декодлауын турыдан-туры кабат куллана.

## Мөмкинлекләр

- Бер үзәкле `hio` эшләү мохитендә тоташулар да, TLS кул селтәшүе дә шул ук үзәктә эшкәртелә, төрле потоклар арасында хәл уртаклашылмый.
- `clap_args` команданан юлны аңлату өчен җаваплы һәм `--version` / `--help` параметрларын автоматик рәвештә тәкъдим итә; һәр аскораманда аерым ярдәм битенә ия.
- `serde_nt` NestedText көйләүләрен уку өчен кулланыла; өстенлекләр тәртибе даими: команданан юл > мохит үзгәрмәләре > `.nt` файлы > килешелгән кыйммәтләр.
- Аутентификация ябай текстны, MD5не һәм SCRAM-SHA-256не (RFC 5802 / 7677) хуплый.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` һәм `--no-tls` тапшыру куркынычлыгын көйләү өчен кулланыла; алар арасында `--no-tls` иң югары өстенлеккә ия.
- Нәтиҗәләр бердәй рәвештә тезелгән таблица, CSV яки JSON форматында чыгарыла; JSONда бөтен саннар, йөзле саннар һәм логик кыйммәтләр үз төрләрен саклый, ә калган барлык кыйммәтләр җеп кыйммәте рәвешендә чыгарыла.
- Сервер `42501` хатасын кайтарганда, процесс нульдән аерым чыгу коды белән тәмамлана һәм гамәлгә ашырырлык HINT искәрмәсен чыгара.

## Төзү һәм эшләтү

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Шулай ук түбәндәгечә турыдан-туры эшләтә аласыз:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобаль параметрлар

- `--host <HOST>`: PostgreSQL / anydbd адресы, стандарт — `127.0.0.1`
- `--port <PORT>`: порт, стандарт — `5432`
- `--user <USER>`: керү роле, `role@org` форматында язылырга мөмкин
- `--password <PASSWORD>`: пароль; бирелмәсә, `PGPASSWORD` үзгәрмәсеннән укыла
- `--database <DATABASE>`: максатчан база
- `--org <ORG>`: утырыш оешмасы; аның өстенлеге `role@org` эчендәге оешмага караганда югарырак
- `--keyspace-prefix <PREFIX>`: барлык двигательләр өчен уртак ачкычлар киңлеге префиксы, стандарт — `anydb`
- `--sslmode <MODE>`: `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full`
- `--no-tls`: яшерелмәгән тапшыруны мәҗбүри куллану, `sslmode` игътибарга алынмый
- `--format <FORMAT>`: `table`, `json`, `csv`; стандарт — `table`
- `--config <PATH>`: `.nt` конфигурация файлынан укыу

Ачыктан-ачык бирелгән `--keyspace-prefix` anydbd-ка `keyspace` башлангыч параметры буларак тапшырыла.

Керү юнәлеше `pg/server` белән бер үк:

1. `--org` параметры `org` башлангыч параметры һәм `options=-c org=...` аша тапшырыла.
2. `--user role@org` кушма роль исемен аңлату өчен турыдан-туры серверга тапшыра.
3. TLS SNI өчен `--host` кулланыла; сертификат `<org>.domain` килешенә туры килсә, сервер org-ны иң сул яктагы тамгадан аңлата.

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
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` `org create` / `org set-timeout` командаларында тайм-аут параметры ачык рәвештә күрсәтелмәгәндә генә `statement_timeout` өчен запастагы кыйммәт булып хезмәт итә. CLI глобаль катгый югары чик билгеләмәй; чынлыкта гамәлдәге чик — org, база, роль һәм утыру катламнары арасындагы нульдән аерым иң кечкенә кыйммәт.

## Аскорамбалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` параметрын берничә тапкыр кулланырга мөмкин. Интерактив режимда белдерүләр `;` белән тәмамлана, ә `\q`, `quit` яки `exit` утыруны тәмамлый. `RowDescription` һәм `DataRow` протокол катламы тарафыннан турыдан-туры аңлатыла; таблица режимы баганалар киңлеген исәпләү өчен юлларны җыя; CSV / JSON форматлары да хуплана.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` хәзерге утыруда `SET anydb.org` белдерүен башкара, әмма бу көйләү процесс тәмамланганнан соң сакланмый; киләсе командаларга `--org acme` параметрын ачык рәвештә тапшырырга кирәк.

Тайм-аут параметрлары `ms`, `s`, `m`, `h` һәм `d` суффиксларын хуплый һәм `CREATE ORG ... WITH (...)` яки `ALTER ORG ... SET (...)` белдерүләрен генерацияли.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` хәзерге оешма чиген узып китсә яки оешма эчендәге чикне `0` итеп куйса, сервер `42501` хатасын кайтара; CLI бу хатаны үзгәртмичә күрсәтә һәм кыйммәтне киметергә яки `OrgAdmin` белән элемтәгә керергә тәкъдим итә. `RESET` аскатламга оешма чиген яңадан мирас итеп алырга мөмкинлек бирә.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Рольләр `SYS_META_ROLE` (физик таблица 14) эчендә саклана һәм оешмалар буенча аерылган; бер исемдәге рольләр башка оешмаларда күренми. `--conn-limit` һәм тайм-аут чикләре дә оешма чикләренә буйсына.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (ягъни `WHERE (pk...) > (last_pk...)`) ярдәмендә ачарлар җыелмасын битләп эшкәрә һәм O(1) хәтер белән юл саен 256 битлы детерминистик XOF хэшын (`ihash`) исәпли. Һәр блок өчен юллар саны һәм хэш чагыштырыла; беренче аерма табылганда, тикшерелгән юллар саны чыгарыла һәм нульдән аерым чыгу коды кайтарыла. `--sslmode` / `--no-tls` ике очында да кулланыла.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` һәм `pg_billing_usage_daily` өчен бары тик уку соравлары. Глобаль формат `table` булганда, `export` автоматик рәвештә CSV-га кире кайта; JSON-да экспортлау өчен `--format json` кулланыгыз.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Конфигурацияләнгән ачкычлар киңлеге префиксы һәм сайланган двигатель (`--engine`) турында хәбәр итә, `pg` активлаштырылганда PostgreSQL портының яшерелмәгән тоташуын һәм `SSLRequest` җавабын тикшерә. `--engine` дөрес булмаган кыйммәткә ия булса, PostgreSQL тикшерүе уңышсыз яки вакыты чыкса, яки TLS таләп ителсә дә кире кагылса, нульдән аерым чыгу коды кайтарыла; тулы диагностика чыгарылышы барыбер формалаштырыла.

## TLS белән бәйле аңлатмалар

- `disable`: бары тик яшеренмәгән `StartupMessage` җибәрә.
- `allow`: башта яшеренмәгән `StartupMessage` җибәрә; сервер аны кире кагса (мәсәлән, `28000` кайтарса), яңадан тоташа һәм `SSLRequest` аша TLS-ка күчә. libpq эшчәнлегенә туры килә.
- `prefer`: башта `SSLRequest` җибәрә; сервер кабул итсә, TLS-ка күчә, ә кире кагса яки кул селтәшүе уңышсыз булса, яшеренмәгән тоташуга кире кайта.
- `require`: TLS-ка күчү мәҗбүри, әмма сертификатлар тикшерелми (libpq мәгънәсенә туры килә).
- `verify-ca`: сертификатлар чылбырын тикшерә, әмма хост исемен тикшерми; `verify-full`: сертификатлар чылбырын да, хост исемен дә тикшерә. Башта тамыр сертификатларын `SSL_CERT_FILE` дан укый; табылмаган очракта, киң таралган система сертификат җыентыкларын (Debian, RHEL, Alpine һәм башка юлларны) бер-бер артлы тикшерә, ахыр чиктә `SSL_CERT_DIR` каталогына кире кайта.

## Беленгән чикләүләр

- `repl slot-status` чыгарылышы `pg_replication_slots` эчендәге оригиналь LSNны күрсәтә; `pgoutput` белән репликация дәрәҗәсе арасындагы очтан-очка тоткарлыкны серверның репликация эшләү мәгълүматларын турыдан-туры сораштыру аша гына билгеләргә кирәк.
- `doctor` төеннәрнең ирешелүчәнлеген, TLS килешүен һәм двигательне кабызу-сүндерү конфигурациясен тикшерә, әмма таблицалар дәрәҗәсендәге фрагментлар урнашуы турында мәгълүмат бирми.

## Тестлар

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тестлар колачы:

- `clap_args` аңлап алу, `serde_nt` көйләүләренең өстенлек тәртибе, `--sslmode` / `--no-tls` һәм `role@org` максат форматы.
- SQL булдыру, вакыт аралыгын аңлап алу, JSON/CSV форматлау һәм хэш-блоклау логикасы.
- `pg/net` тыңлаучысы нигезендә төзелгән җиңел PG Wire җавап симуляторы: яшеренмәгән тоташуны һәм SCRAM-SHA-256 аутентификациясен, `shell -c`, `billing current`, `org create` DDL-ларын турыдан-туры үткәреп тикшерүне, шулай ук `42501`-не турыдан-туры үткәрүне хуплый.
- `sslmode=allow` режимында яшеренмәгән тоташу `28000` хатасы аркасында кире кагылганнан соң, яңадан тоташып, TLS-ка күчә; `hash_page` хатасы килеп чыкса да, тоташуну яңадан кулланырга мөмкин.
- PostgreSQL TCP һәм `SSLRequest` очларын симуляцияләп, портка ирешеп булмаса яки таләп ителгән TLS кире кагылса, `doctor` нульдән аерым чыгу кодын кайтарамы-юкмы икәнен тикшерә.

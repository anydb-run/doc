# anydb_cli

`anydb` — anydb үчүн бирдиктүү команда сабынын кирүү чекити: ал таза Rust тилинде ишке ашырылган PostgreSQL v3 интерактивдүү клиенти гана эмес, ошондой эле тенанттарды, базаларды, ролдорду, репликацияны жана эсеп алууну башкаруу үчүн комплекстүү курал. Бинардык файлдын аты `anydb`, crate аты `anydb_cli`; ал атайын түрдө `app/embed`ке көз каранды эмес, ошондуктан аны встроенный кыймылдаткыч менен параллелдүү курууга болот.

Протоколдук катмар [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) модулунун кадрларга бөлүү жана TLS аркылуу өткөрүү механизмдерин, [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) модулунун иштетүү пакетин, SCRAM-SHA-256, `RowDescription` жана `DataRow` коддоо/чечүүнү түздөн-түз кайра колдонот. keyspace жана текшерүү командалары PD HTTP API v2 аркылуу жеткиликтүү, TiKV клиентинин иштөө чөйрөсүн иштетүүнүн кереги жок.

## Өзгөчөлүктөрү

- Бир өзөктүү `hio` иштөө чөйрөсүндө туташуулар, TLS жана PD HTTP сурамдары ошол эле өзөктө аткарылат, потоктор аралык бөлүшүлгөн абал жок.
- `clap_args` команда сабын талдоого жооп берет, автоматтык `--version` / `--help` колдоого алынат; ар бир кошумча команданын өзүнчө жардам баракчасы бар.
- `serde_nt` NestedText конфигурациясын окуйт; артыкчылык тартиби туруктуу: команда сабы > чөйрө өзгөрмөлөрү > `.nt` > демейки маанилер.
- Аутентификация cleartext, MD5 жана SCRAM-SHA-256 (RFC 5802 / 7677) колдойт.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` жана `--no-tls` транспорт коопсуздугун көзөмөлдөйт; `--no-tls` эң жогорку артыкчылыкка ээ.
- Жыйынтыктар бирдиктүү түрдө тегизделген таблица, CSV же JSON катары чыгарылат; JSON ичинде бүтүн сандар, калкыма сандар жана логикалык маанилер түпнуска түрүндө сакталат, калгандары сап катары чыгарылат.
- `42501` сервер тарабынан кайтарылганда, процесс нөлдөн айырмалуу код менен чыгып, аткарууга боло турган HINT басып чыгарат.

## Куруу жана иштетүү

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Түздөн-түз иштетүүгө да болот:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Глобалдык параметрлер

| Параметр | Түшүндүрмө |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd дареги, демейки `127.0.0.1` |
| `--port <PORT>` | Порт, демейки `5432` |
| `--user <USER>` | Кириш ролу, `role@tenant` түрүндө жазууга болот |
| `--password <PASSWORD>` | Парол; берилбесе `PGPASSWORD` окулат |
| `--database <DATABASE>` | Максаттуу база |
| `--tenant <TENANT>` | Сессия тенанты; `role@tenant` ичиндеги тенанттан артыкчылыктуу |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префикси, демейки `anydb` |
| `--pd <PD>` | PD HTTP дареги, демейки `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Ачык текстти милдеттүү кылат, `sslmode` эске алынбайт |
| `--format <FORMAT>` | `table`, `json`, `csv`, демейки `table` |
| `--config <PATH>` | `.nt` конфигурация файлын окуйт |

Ачык берилген `--keyspace-prefix` иштетүү параметри катары `keyspace` деп anydbdге жөнөтүлөт жана ошол эле учурда `keyspace` / `doctor` кошумча командаларынын PD API v2ге кайрылуусу үчүн колдонулат.

Кириш маршруттоо `pg/server` менен шайкеш:

1. `--tenant` иштетүү параметри `tenant` жана `options=-c tenant=...` аркылуу берилет.
2. `--user role@tenant` курама роль атын түздөн-түз серверге талдоого берет.
3. TLS SNI үчүн `--host` колдонулат; сертификаттар `<tenant>.domain` келишими боюнча капталганда, сервер эң сол жактагы белги боюнча тенантты алат.

## Конфигурация файлы

NestedText конфигурациясынын мисалы:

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

`default_tenant_timeout` `tenant create` / `tenant set-timeout` командаларында эч кандай таймаут параметри ачык берилбегенде гана `statement_timeout` үчүн запастык маани катары колдонулат. CLI эч кандай глобалдык катуу чекти киргизбейт; акыркы чек тенант, база, роль жана сессия деңгээлдеринин төртөөнүн ичинен нөлдөн айырмалуу эң кичине мааниден алынат.

## Кошумча командалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` кайталанышы мүмкүн. Интерактивдүү режимде сүйлөмдөр `;` менен аяктайт, `\q`, `quit`, `exit` менен чыгылат. `RowDescription` жана `DataRow` протоколдук катмар тарабынан түздөн-түз талданат; таблица режими тилке туурасын эсептөө үчүн саптарды чогултат; CSV / JSON да колдоого алынат.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` демейкиде гана жүктөйт; жок болсо `--auto-create` кошулуп `POST /pd/api/v2/keyspaces` аркылуу аткарылат. `state` абалы `ENABLED` болбосо нөлдөн айырмалуу чыгуу кодун кайтарат.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` учурдагы сессияда `SET anydb.tenant` аткарат, процесс чыккандан кийин сакталбайт; кийинки командаларда `--tenant acme` параметрин ачык бериңиз.

Таймаут параметрлери `ms`, `s`, `m`, `h`, `d` суффикстерин колдойт жана `CREATE TENANT ... WITH (...)` же `ALTER TENANT ... SET (...)` түзөт.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` учурдагы тенанттын чегинен ашып кетсе же тенант ичиндеги чекти `0` кылса, сервер `42501` кайтарат; CLI аны өзгөртпөй көрсөтүп, маанини азайтууну же `TenantAdmin` менен байланышууну сунуштайт. `RESET` кошумча катмарлардын тенанттык чекти кайрадан мурастоосун камсыздайт.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролдор `SYS_META_ROLE` (14-физикалык таблица) ичинде сакталат жана тенанттар боюнча обочолонуу менен; бирдей аттагы ролдор башка тенанттарда көрүнбөйт. `--conn-limit` жана таймаут чектери да тенанттын жогорку чеги менен чектелет.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` боюнча keyset барактоосун аткарат (`WHERE (pk...) > (last_pk...)`), сап сайын агымдык түрдө 256 биттик детерминирленген XOF хэшин (`ihash`) эсептейт, эстутум колдонуусу O(1) болот. Ар бир блокто саптардын саны менен хэш салыштырылат, биринчи айырма табылганда текшерилген саптардын саны чыгарылып, нөлдөн айырмалуу чыгуу коду кайтарылат. `--sslmode` / `--no-tls` эки тарапка тең бирдей таасир этет.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` жана `pg_billing_usage_daily` боюнча окууга гана арналган сурамдарды аткарат. `export` глобалдык формат `table` болгондо автоматтык түрдө CSVге өтөт, JSON экспорттоо үчүн `--format json` колдонсо болот.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Кезеги менен PD версиясын, API v2 keyspace абалын, Region санын, Store тизмесин (PD камсыздаган учурда `slow_score` менен бирге), ошондой эле PostgreSQL портуна түз тексттеги туташууну жана `SSLRequest` жообун текшерет. PD, TiKV (Region саны же Store абалы) же PostgreSQL текшерүүсү ишке ашпаса, ошондой эле keyspace жок болсо, иштетилбесе, Store офлайн болсо, өлүк белгиси бар болсо же `slow_score` 1ден жогору болсо, нөлдөн айырмалуу чыгуу коду кайтарылат, бирок диагностикалык натыйжалар толук чыгарылат.

## TLS жөнүндө түшүндүрмө

- `disable`: болгону түз тексттеги `StartupMessage` жөнөтүлөт.
- `allow`: адегенде түз тексттеги `StartupMessage` жөнөтүлөт; сервер кабыл албаса (мисалы, `28000`), кайрадан туташып, `SSLRequest` аркылуу TLSке өтөт. libpq менен шайкеш.
- `prefer`: адегенде `SSLRequest` жөнөтүлөт; сервер кабыл алса, TLSке өтөт, кабыл албаса же кол алышуу ишке ашпаса, түз текстке кайра өтөт.
- `require`: TLSке сөзсүз өтүү зарыл, бирок сертификаттар текшерилбейт (libpq мааниси менен шайкеш).
- `verify-ca`: сертификаттар чынжыры текшерилет, бирок хост аты текшерилбейт; `verify-full`: сертификаттар чынжыры да, хост аты да текшерилет. Тамыр сертификаттар адегенде `SSL_CERT_FILE` аркылуу окулат, болбосо кеңири таралган системалык bundle'дар (Debian, RHEL, Alpine ж.б. жолдору) кезеги менен текшерилет, акырында `SSL_CERT_DIR` каталогуна өтөт.

## Белгилүү чектөөлөр

- `repl slot-status` `pg_replication_slots` ичиндеги түпнуска LSNди чыгарат; `pgoutput` эки четтеги задержканы жана TiKV `ResolvedTs` көрсөткүчүн алуу үчүн TiKV/CDC иштөөчү чөйрөсүнө түз туташуу талап кылынат, бирок бул CLI мындай туташууну түзбөйт.
- `doctor` PD, keyspace, Region жалпы саны, Store ден соолугу (PD ачыкка чыгарган `slow_score` менен бирге) жана PG портуна жеткиликтүүлүк жөнүндө маалымат берет; ар бир таблица боюнча Region бөлүштүрүлүшүн жана ысык чекиттерди алуу үчүн кошумча PD статистикалык интерфейстери талап кылынат.

## Тесттер

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тесттердин камтылышы:

- `clap_args` парсинги, `serde_nt` конфигурациясынын артыкчылыктуулук тартиби, `--sslmode` / `--no-tls` жана `role@tenant` максат форматташы.
- SQL генерациясы, убакыт аралыгын талдоо, JSON/CSV форматташы жана хэшти блоктоп бөлүү логикасы.
- `pg/net` угуучусу негизинде курулган жеңил mock PG Wire жооп бергич: cleartext жана SCRAM-SHA-256 аутентификациясы, `shell -c`, `billing current`, `tenant create` DDL командаларын түпнускадай текшерүү, ошондой эле `42501` өткөрүп берүү.
- `sslmode=allow` режиминде түз текст `28000` коду менен кабыл алынбагандан кийин туташуу кайра ачылып, TLSке өтөт; `hash_page` катасынан кийин да туташууну кайра колдонууга болот.
- PD жана PG чекиттерин симуляциялап, офлайн же жогорку жүктөмдөгү Store, жок Region саны, талап кылынган TLS кабыл алынбаган учурларда `doctor` нөлдөн айырмалуу чыгуу коду кайтарарын текшерет.

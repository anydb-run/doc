# anydb_cli

`anydb` — anydb үчүн бирдиктүү командалык сап кирүү чекити: ал PostgreSQL v3 үчүн таза Rust интерактивдүү кардар болу менен катар, уюмдарды, маалыматтар базаларын, ролдорду, репликацияны жана акы төлөмдөрүн башкаруучу бирдиктүү операциялык курал болуп саналат. Бинардык файлдын аталышы `anydb`, crate'тин аталышы `anydb_cli`, жана ал `app/embed` модулуна көз каранды болбоого атайын аракет кылат, ошондуктан аны интеграцияланган кыймылдаткыч менен параллелдүү курууга болот.

Протоколдук катмар [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) модулуна таандык каптоо жана TLS транспортун, ал эми [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) модулуна таандык иштетүү пакеттерин, SCRAM-SHA-256, `RowDescription` жана `DataRow` коддоо/декоддоо механизмдерин түздөн-түз кайра колдонот. Keyspace жана ден соолукту текшерүү командаларына PD HTTP API v2 аркылуу кирүүгө болот жана алар үчүн TiKV кардарынын иштөө чөйрөсүн иштетүүнүн кереги жок.

## Мүмкүнчүлүктөр

- Бир өзөктүү `hio` иштөө чөйрөсүндө байланыштар, TLS жана PD HTTP сурамдары баары эле учурдагы өзөктө иштетилет, түйүндөр ортосунда биргелешкен абал жок.
- `clap_args` командалык сапты талдоону камсыздайт жана `--version` / `--help` параметрлерин автоматтык түрдө колдойт; ар бир кошумча команданын өзүнө таандык жардам баракчасы бар.
- `serde_nt` NestedText конфигурациясын окуп алат; артыкчылык тартиби бекин: командалык сап > чөйрө өзгөрмөлөрү > `.nt` > демейки маанилер.
- Аутентификация ачык текстти, MD5ти жана SCRAM-SHA-256ны (RFC 5802 / 7677) колдойт.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` жана `--no-tls` транспорттук коопсуздукту жөнгө салат; `--no-tls` эң жогорку артыкчылыкка ээ.
- Натыйжалар бир калыпта тизилген таблицалар, CSV же JSON форматында чыгарылат; JSON форматында бүтүн сандар, үтүрлүү сандар жана логикалык маанилер өз түрүн сактайт, ал эми калган бардык маанилер сап катары берилет.
- Серверден `42501` коду кайтарылганда, процесс нөлдөн айырмалуу код менен токтоп, ишке ашырууга мүмкүндүк берген HINT билдирүүсүн чыгарат.

## Куруу жана иштетүү

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Ошондой эле аны түздөн-түз иштете аласыз:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Жалпы параметрлер

| Параметр | Сүрөттөмө |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd дареги, демейки `127.0.0.1` |
| `--port <PORT>` | Порт, демейки `5432` |
| `--user <USER>` | Кирүү ролу, `role@org` түрүндө жазылышы мүмкүн |
| `--password <PASSWORD>` | Парол; берилбесе, `PGPASSWORD` өзгөрмөсүнөн окуп алат |
| `--database <DATABASE>` | Максаттуу маалыматтар базасы |
| `--org <ORG>` | Отурумдун уюму; `role@org` ичиндеги уюмга караганда жогорку артыкчылыкка ээ |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace префикси, демейки `anydb` |
| `--pd <PD>` | PD HTTP дареги, демейки `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` параметрин эске албастан, ачык текстти колдонууга мажбурлайт |
| `--format <FORMAT>` | `table`, `json`, `csv`; демейки мааниси — `table` |
| `--config <PATH>` | `.nt` конфигурация файлын окуп алат |

Ачык түрдө берилген `--keyspace-prefix` anydbd'ге `keyspace` иштетүү параметри катары жөнөтүлөт жана ошол эле учурда `keyspace` / `doctor` субкомандалары тарабынан PD API v2'ге кирүү үчүн колдонулат.

Кириш маршрутизациясы `pg/server` менен шайкеш келтирилген:

1. `--org` параметри `org` иштетүү параметри жана `options=-c org=...` аркылуу берилет.
2. `--user role@org` комплекстүү рольдун атын түздөн-түз серверге чечүү үчүн жөнөтөт.
3. TLS SNI үчүн `--host` колдонулат; сертификат `<org>.domain` конвенциясын алмаштырганда, сервер органды эң солдогу белгиден аныктайт.

## Конфигурация файлдары

NestedText конфигурациясынын мисалы:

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

`default_org_timeout` `org create` / `org set-timeout` командаларында убакыт чектери ачык түрдө көрсөтүлбөгөндө гана `statement_timeout` үчүн запастык маани катары кызмат кылат. CLI жалпы глобалдык катуу чек койбойт; натыйжалуу чек — органдын, базанын, рольдүн жана сессиянын деңгээлдериндеги нөлдөн айырмалуу эң кичине маани.

## Субкомандалар

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` кайталануучу. Интерактивдүү режимде буйруктар `;` белгиси менен аяктайт, ал эми `\q`, `quit` же `exit` сессияны бүтүрөт. `RowDescription` жана `DataRow` протокол катмары тарабынан түздөн-түз иштетилет; таблица режиминде баганалардын туурасын эсептөө үчүн саптар чогултулат; CSV / JSON да колдоого алынат.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` демейкиде жүктөө гана жүргүзөт; эгерде keyspace жок болсо, `POST /pd/api/v2/keyspaces` сурамын жөнөтүү үчүн `--auto-create` кошуңуз. `state` абалы `ENABLED` болбосо, нөлдөн айырмалуу чыгуу коду менен аяктайт.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` учурдагы сессияда `SET anydb.org` буйругун аткарат жана процесс бүткөндөн кийин сакталбайт; кийинки командаларда `--org acme` ачык түрдө берилиши керек.

Timeout параметрлери `ms`, `s`, `m`, `h` жана `d` суффикстерин колдоп, `CREATE ORG ... WITH (...)` же `ALTER ORG ... SET (...)` командаларын түзөт.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` учурунда учурдагы org чегинен ашып кетсе же org ичиндеги чекти `0` кылып коюлса, сервер `42501` катасын кайтарат; CLI аны өзгөртпөй көрсөтүп, маанини азайтууну же `OrgAdmin` менен байланышууну сунуштайт. `RESET` балдар катмарына org чегин кайрадан мураска алууга мүмкүндүк берет.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Ролдор `SYS_META_ROLE` таблицасында (физикалык таблица 14) сакталып, org боюнча обочолонот; бирдей аттагы роль башка org'лордо көрүнбөйт. `--conn-limit` жана timeout чектери да org чегине жараша чектелет.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` аркылуу ачкычтар жыйындысы боюнча пагинацияны (`WHERE (pk...) > (last_pk...)`) аткарып, 256 биттик детерминисттик XOF хэшин (`ihash`) сап сайын агымдык режимде O(1) эстутум менен эсептейт. Ар бир блок үчүн саптардын саны жана хэш салыштырылат; биринчи шайкеш келбөөчү учурда текшерилген саптардын саны чыгарылып, нөлдөн айырмалуу чыгуу коду кайтарылат. `--sslmode` / `--no-tls` эки тарапка тең бир убакта колдонулат.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Бул `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` жана `pg_billing_usage_daily` таблицаларына карата окуп гана иштеген суроолор. `export` глобалдык формат `table` болгондо CSV форматына автоматтык түрдө өтөт; JSON форматында экспорттоо үчүн `--format json` колдонуңуз.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Кезек менен PD версиясын, API v2 keyspace абалын, Region санын, Store тизмесин (PD тарабынан берилсе, `slow_score` камтылат) жана PostgreSQL портуна plaintext байланышты жана `SSLRequest` жообун текшерет. PD, TiKV (Region саны же Store абалы) же PostgreSQL пробалары ийгиликсиз болсо, же keyspace жок же өчүрүлгөн болсо, Store офлайн же tombstoned болсо, же `slow_score` 1ден ашса, нөлдөн айырмалуу чыгуу коду кайтарылат; толук диагностикалык чыгарылыш дагы берилет.

## TLS жөнүндө белгилер

- `disable`: Болгону plaintext `StartupMessage` жөнөтөт.
- `allow`: Адегенде plaintext `StartupMessage` жөнөтөт; сервер четке кагууда (мисалы, `28000`), кайра байланышып, `SSLRequest` аркылуу TLSге өтөт. libpq менен шайкеш.
- `prefer`: Адегенде `SSLRequest` жөнөтөт; сервер кабыл алса TLSге өтөт, четке кагууда же кол макулдашуусу ийгиликсиз болсо plaintextке кайтат.
- `require`: TLSке өтүү милдеттүү, бирок сертификат тастыкталбайт (libpq семантикасы менен шайкеш).
- `verify-ca`: Сертификат чындыгын текшерет, бирок хост атын текшербейт; `verify-full`: чындыкты жана хост атын тең текшерет. Тамыр сертификат адегенде `SSL_CERT_FILE`ден окулат; атайлап, жалпы системалык пакеттер (Debian, RHEL, Alpine жана башка жолдор) кезектеп текшерилет, акыркы кайтуу болжолу катары `SSL_CERT_DIR` каталогу колдонулат.

## Белгилүү чектөөлөр

- `repl slot-status` `pg_replication_slots` ичиндеги түз LSNди чыгарат; `pgoutput` жана TiKV `ResolvedTs` үчүн туюнтма аягына чейинки латенттүүлүк TiKV/CDC иштөөчү системасына түз байланышты талап кылат, бирок бул CLI андай байланышты түзбөйт.
- `doctor` PD, keyspace, жалпы Region саны, Store ден-соолугу (PD тарабынан берилген `slow_score` камтылат) жана PG портуна жеткиликтүүлүк жөнүндө маалымат берет; ар бир таблица боюнча Region бөлүштүрүлүшү жана ысык чекиттерди аныктоо кошумча PD статистика интерфейсдерин талап кылат.

## Тесттер

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Тест камтуусу:

- `clap_args` парсинги, `serde_nt` конфигурациясынын артыкчылыгы, `--sslmode` / `--no-tls` жана `role@org` максат форматташтыруусу.
- SQL генерациясы, убакыт аралыгын парсингдөө, JSON/CSV форматташтыруу жана хэш-бөлүктөрдү бөлүү логикасы.
- `pg/net` угучусуна негизделген жеңил mock PG Wire жоопчусу: ачык текст жана SCRAM-SHA-256 аутентификациясы, `shell -c`, `billing current`, `org create` DDL аркылуу өткөрүү текшерүүсү жана `42501` аркылуу өткөрүү.
- `sslmode=allow` plaintext `28000` менен четке кагуудан кийин кайра байланышып, TLSге өтөт; `hash_page` катасынан кийин да байланыш кайра колдонууга жарактуу бойдон калат.
- PD жана PG чекиттерин симуляциялоо аркылуу `doctor` Store офлайн же ашыкча жүктөлгөндө, Region саны жок болгондо же талап кылынган TLS четке кагылганда нөлдөн айырмалуу чыгуу кодуна ээ болорун текшерет.

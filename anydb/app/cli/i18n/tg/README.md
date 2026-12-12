# anydb_cli

`anydb` нуқтаи ягонаи дохилии фармонҳо (CLI) барои anydb мебошад: ҳам муштарии интерактивии PostgreSQL v3 аст, ки комилан бо Rust навишта шудааст, ҳам васи ягонаи амалиётӣ барои ҷанба, мағоза, нақшҳо, такрор ва ҳисобубарорӣ. Номи бинарӣ `anydb` ва номи crate `anydb_cli` аст; ба таври ҳадсӣ ба `app/embed` вобастагӣ надорад, бинобар ин метавонад ҳамзамон бо муҳаррики ҷисмшуда сохта шавад.

Сатҳи протокол барои тақсимоти ҳиссаҳо ва интиқоли TLS бевосита аз [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), барои пакетаи оғоз, SCRAM-SHA-256 ва кодишикунии `RowDescription` ва `DataRow` аз [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) истифода мекушояд. Фармонҳои keyspace ва санҷиш тавассути PD HTTP API v2 дастрасанд; лозим нест, ки муҳаррики истифодабарандаи TiKV-ро оғоз кард.

## Хусусиятҳо

- Муҳаррики `hio`-и якҳаста: пайвастшавӣ, TLS ва дархостҳои PD HTTP ҳама дар ҳастаи ҷорӣ иҷро мешаванд, ҳолати иштироки байнирезӣ нест.
- `clap_args` таҳлили сатҳи фармонро ба уҳда дорад, дастиги худкори `--version` / `--help`-ро дорад; ҳар як зерфармон саҳифаи мустақили кӯмак дорад.
- `serde_nt` созаи NestedText-ро меخوانад; тартиби афзалӣ собит аст: сатҳи фармон > тағйирёбҳои муҳит > `.nt` > қимматҳои пешфарз.
- Санҷиши ҳуши дастрасӣ cleartext, MD5 ва SCRAM-SHA-256-ро (RFC 5802 / 7677) дастгирӣ мекунад.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ва `--no-tls` амнияти интиқолро идора мекунанд; `--no-tls` афзалияти баландтарин дорад.
- Натиҷаҳо бошакл ба якҷадвали мутобиқ, CSV ё JSON хориҷ карда мешаванд; дар JSON қимматҳои бутун, даҳӣ ва мантиқӣ намуди аслии худро нигоҳ медоранд, боқимондаҳо ҳамчун рӯйхати аломҳо хориҷ мешаванд.
- Вақте `42501` аз сервер бармегардад, раванд бо коди ғайри-сифрӣ хатм мешавад ва HINT-и амалишавандаро чоп мекунад.

## Сохтан ва иҷро

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Метавонед бевосита иҷро кунед:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Интихоботи ҷамъиятӣ

| Интихобот | Шарҳ |
| --- | --- |
| `--host <HOST>` | Суроғаи PostgreSQL / anydbd, пешфарз `127.0.0.1` |
| `--port <PORT>` | Порту, пешфарз `5432` |
| `--user <USER>` | Нақши даромиш, метавонад ба шакли `role@tenant` нависанда шавад |
| `--password <PASSWORD>` | Парол; агар надиҳа шавад, аз `PGPASSWORD` меояд |
| `--database <DATABASE>` | Мағозаи маълумоти мақсаднок |
| `--tenant <TENANT>` | Ҷанбаи сессия; афзалтар аз ҷанбаи `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Қаблаи keyspace-и API v2, пешфарз `anydb` |
| `--pd <PD>` | Суроғаи PD HTTP, пешфарз `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Маҷбуркунии матни ошкор, `sslmode`-ро бовоб мекунад |
| `--format <FORMAT>` | `table`, `json`, `csv`, пешфарз `table` |
| `--config <PATH>` | Хондани файли созаи `.nt` |

`--keyspace-prefix`, ки ба таври равшан дода шудааст, ҳамчун параметри оғозии `keyspace` ба anydbd фиристода мешавад ва ҳамзамон барои зерфармонҳои `keyspace` / `doctor` барои дастрасӣ ба PD API v2 истифода мешавад.

Рутинги даромиш бо `pg/server` мувофиқ аст:

1. `--tenant` тавассути параметри оғозии `tenant` ва `options=-c tenant=...` гузарида мешавад.
2. `--user role@tenant` номи нақши мураккабро бевосита ба сервер барои таҳлил супорад.
3. TLS SNI аз `--host` истифода мекунад; вақте гувоҳнома тибқи муқарради `<tenant>.domain` вобаста аст, сервер ҷанбаро аз чапи чаптарини ному мегиряд.

## Файли соза

Намунаи созаи NestedText:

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

`default_tenant_timeout` танҳо вақте, ки `tenant create` / `tenant set-timeout` ҳеҷ параметри таъхирро равшан надиҳа бошад, ҳамчун `statement_timeout`-и охирин истифода мешавад. CLI ҳеҷ сарҳади сахти ҷамъиятӣ қатъ намекунад; маҳдудияти ниҳоӣ аз рӯи чор қабати ҷанба, мағоза, нақш ва сессия қиммати минималии ғайри-сифрӣ гирифта мешавад.

## Зерфармонҳо

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` такрорӣ кардан мумкин аст. Дар ҳолати интерактивӣ ҷумлаҳо бо `;` мепаймоянд; `\q`, `quit`, `exit` барои хатм истифода мешаванд. `RowDescription` ва `DataRow` бевосита аз сатҳи протокол таҳлил мешаванд; дар ҳолати ҷадвалӣ сатрҳо ҷамъ карда мешаванд, то андозаи сутунҳоро ҳисоб кунанд; CSV / JSON низ дастгирӣ мешаванд.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` пешфарз танҳо бор мекунад; агар не бошад, `--auto-create`-ро илова кунед ва `POST /pd/api/v2/keyspaces`-ро иҷро кунед. `state` вақте ҳолат `ENABLED` набошад, коди хатми ғайри-сифриро бармегардонад.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` дар сессияи ҷорӣ `SET anydb.tenant`-ро иҷро мекунад; баъд аз хатми раванд нигоҳ нашуда мешавад. Дар фармонҳои оянда `--tenant acme`-ро равшан гузаронед.

Параметрҳои таъхир пасономаҳои `ms`, `s`, `m`, `h`, `d`-ро дастгирӣ мекунанд ва `CREATE TENANT ... WITH (...)` ё `ALTER TENANT ... SET (...)`-ро ҳосил мекунанд.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Вақте `SET` аз сарҳади ҷанбаи ҷорӣ баробар шавад ё сарҳади дохили ҷанбаро `0` гузорад, сервер `42501`-ро бармегардонад; CLI онро ҳамон тавр нишон медиҳад ва бовар медиҳад, ки қимматро паст кунед ё бо `TenantAdmin` тамос гиред. `RESET` қабати зеринро дубора мероси сарҳади ҷанба мекунад.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Нақшҳо дар `SYS_META_ROLE` (ҷадвали физикӣ 14) нигоҳ дошта мешаванд, аз рӯи ҷанба ҷудокӣ карда мешаванд; нақшҳои ҳамном дар ҷанбаҳои дигар надида мешаванд. `--conn-limit` ва сарҳади таъхир низ бо сарҳади ҷанба (ceiling) муқайданд.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` тавассути `ORDER BY <pk>` паҳншавии keyset-ро анҷом медиҳад (`WHERE (pk...) > (last_pk...)`), хэши муайянкунандаи XOF-и 256-битиро (`ihash`) хат ба хат бо ҷараён ҳисоб мекунад ва истеъмолоти хотира O(1) аст. Дар ҳар блок шумораи сатрҳо ва хэш муқоиса мешаванд; дар аввалин фарқ шумораи сатрҳои санҷидашуда маълум карда шуда, рамзи баромади ғайрисифр баргардонда мешавад. `--sslmode` / `--no-tls` ҳамзамон ба ҳарду тараф таъсир мерасонанд.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Пурсишҳои танҳо-хонданӣ аз `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ва `pg_billing_usage_daily`. Ҳангоми `export`, агар форматҳои умумӣ `table` бошад, ба таври худкор ба CSV мегузарад; барои содир кардани JSON метавон `--format json`-ро истифода бурд.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Пайдарпай версияи PD, ҳолати keyspace-и API v2, шумораи Region, рӯйхати Store (аз ҷумла `slow_score`, агар PD онро пешниҳод кунад), инчунин пайвастшавии матни одӣ ва вокуниши `SSLRequest`-ро дар порти PostgreSQL месанҷад. Агар санҷиши PD, TiKV (шумораи Region ё ҳолати Store) ё PostgreSQL ноком шавад, ё keyspace вуҷуд надошта бошад, фаъол нашуда бошад, Store офлайн бошад, дар ҳолати қабр бошад ё `slow_score` аз 1 зиёд бошад, рамзи баромади ғайрисифр баргардонда мешавад; бо вуҷуди ин, натиҷаҳои ташхис пурра маълум карда мешаванд.

## Шарҳи TLS

- `disable`: танҳо `StartupMessage`-и матни одиро мефиристад.
- `allow`: аввал `StartupMessage`-и матни одиро мефиристад; агар сервер рад кунад (масалан, бо `28000`), дубора пайваст шуда, тавассути `SSLRequest` ба TLS мегузарад. Бо libpq мувофиқ аст.
- `prefer`: аввал `SSLRequest` мефиристад; агар сервер қабул кунад, ба TLS мегузарад; агар рад кунад ё мувофиқасозӣ ноком шавад, ба матни одӣ бармегардад.
- `require`: ҳатман бояд ба TLS гузаронида шавад, аммо сертификат санҷида намешавад (маънояш бо libpq мувофиқ аст).
- `verify-ca`: занҷираи сертификатро санҷида, номи мизбонро санҷиш намекунад; `verify-full`: ҳам занҷираи сертификат ва ҳам номи мизбонро санҷиш мекунад. Сертификати реша аввалан `SSL_CERT_FILE`-ро мехонад; агар он вуҷуд надошта бошад, пайдарпай бандлҳои маъмулии система (масирҳои Debian, RHEL, Alpine ва ғайра) санҷида мешаванд ва дар ниҳоят ба паҳлуи `SSL_CERT_DIR` бармегардад.

## Сарҳадҳои маълум

- `repl slot-status` LSN-и аслии `pg_replication_slots`-ро маълум мекунад; барои таъхири саросарии `pgoutput` ва `ResolvedTs`-и TiKV пайвастшавии мустақим ба TiKV/CDC дар вақти иҷро лозим аст, аммо ин CLI чунин пайвастшавиро ташкил намекунад.
- `doctor` ҳолати PD, keyspace, шумораи умумии Region, саломатии Store (аз ҷумла `slow_score`-и аз ҷониби PD пешниҳодшуда) ва дастрасии порти PG-ро нишон медиҳад; барои тақсимоти Region-ҳо ва нуқтаҳои гарм дар ҳар ҷадвал интерфейси иловагии оморӣи PD лозим аст.

## Санҷиш

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Доираи санҷиш:

- Таҳлили `clap_args`, афзалияти конфигуратсияи `serde_nt`, форматибандии ҳадафи `--sslmode` / `--no-tls` ва `role@tenant`.
- Тавлиди SQL, таҳлили муддат, форматибандии JSON/CSV ва мантиқи ба қисмҳо ҷудо кардани хэш.
- Сервери сабукмизоҷи ҷавобдиҳандаи PG Wire, ки бо listener-и `pg/net` сохта шудааст: тасдиқи матни одӣ ва SCRAM-SHA-256, `shell -c`, `billing current`, DDL-и `tenant create` бо санҷиши аслӣ, инчунин гузарондани `42501`.
- `sslmode=allow` пас аз рад шудани пайвастшавии матни одӣ бо `28000` дубора пайваст шуда, ба TLS мегузарад; пас аз хатои `hash_page` ҳам пайвастшавиро боз истифода бурдан мумкин аст.
- Нуқтаҳои иттилоотии PD ва PG-ро моделсозӣ карда, санҷиш мекунанд, ки ҳангоми офлайн ё боршидид будани Store, набудани шумораи зарурии Region, ё рад шудани TLS-и ҳатмӣ `doctor` рамзи баромади ғайрисифр баргардонад.

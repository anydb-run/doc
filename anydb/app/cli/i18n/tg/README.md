# anydb_cli

`anydb` нуқтаи ягонаи дастрасии хатти фармон барои anydb мебошад: Ӯ ҳам мизоҷи интерактивии комилан Rust-барои PostgreSQL v3 ва ҳам абзори ягонаи амалиётҳо барои созмонҳо, пойгоҳҳои додаҳо, нақшҳо, репликасия ва ҳисоббарорӣ аст. Бинарӣ `anydb` номида мешавад, crate `anydb_cli` номида мешавад ва он қасдан аз вобастагӣ ба `app/embed` худдорӣ мекунад, то бо муҳаррики ҷойгиршуда ҳамзамон сохта шуда метавонад.

Қабати протокол бевосита чорчӯбабандӣ ва интиқоли TLS-ро аз [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ва бастаҳои оғозӣ, SCRAM-SHA-256, `RowDescription` ва рамзгузорӣ/рамзкушоии `DataRow`-ро аз [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) истифода мебарад. Фармонҳои фазои калидҳо ва санҷиши саломатӣ тавассути PD HTTP API v2 дастрас шуда, ба оғози муҳити иҷрои муштарии TiKV ниёз надоранд.

## Имкониятҳо

- Дар муҳити иҷрои ягона-ядрои `hio`, пайвастшавиҳо, TLS ва дархостҳои PD HTTP ҳама дар ядрои ҷорӣ коркард мешаванд, бе ҳеҷ гуна ҳолати муштарак байни риштаҳо.
- `clap_args` таҳлили хатти фармонро анҷом дода, аз `--version` / `--help`-и худкор дастгирӣ мекунад; ҳар як фармони зерӣ саҳифаи махсуси ёрирасонӣ дорад.
- `serde_nt` конфигуратсияи NestedText-ро мехонад; устуворӣ ба тартиби хатти фармон > тағйирёбандаҳои муҳит > `.nt` > пешфарзҳо муқаррар шудааст.
- Тасдиқи ҳувият аз тексти оддӣ, MD5 ва SCRAM-SHA-256 (RFC 5802 / 7677) дастгирӣ мекунад.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ва `--no-tls` амнияти интиқолро идора мекунанд; `--no-tls` устувории баландтаринро дорад.
- Натиҷаҳо ба таври яксон ҳамчун ҷадвалҳои мувофиқшуда, CSV ё JSON бароварда мешаванд; дар JSON ададҳои бутун, ададҳои нуқтаи шиновар ва қиматҳои дуруст-норо дигар гунаи аслии худро нигоҳ медоранд, дар ҳоле ки ҳамаи қиматҳои дигар ҳамчун сатрҳо бароварда мешаванд.
- Вақте ки сервер `42501`-ро бармегардонад, раванд бо коди ғайрисифрӣ хориҷ шуда, HINT-и амалшавандаро чоп мекунад.

## Сохтан ва иҷро кардан

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Шумо метавонед онро мустақиман иҷро кунед:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Ихтиёрҳои глобалӣ

| Ихтиёр | Тавсиф |
| --- | --- |
| `--host <HOST>` | Суроғаи PostgreSQL / anydbd, пешфарз `127.0.0.1` |
| `--port <PORT>` | Порт, пешфарз `5432` |
| `--user <USER>` | Нақши воридшавӣ, ки метавонад ҳамчун `role@org` навишта шавад |
| `--password <PASSWORD>` | Калимаи гузашта; агар пешниҳод нашуда бошад, аз `PGPASSWORD` мехонад |
| `--database <DATABASE>` | Пойгоҳи додаҳои ҳадаф |
| `--org <ORG>` | Созмони нишаст; аз созмони дар `role@org` омада устувортар аст |
| `--keyspace-prefix <PREFIX>` | Префикси фазои калидҳои API v2, пешфарз `anydb` |
| `--pd <PD>` | Суроғаи HTTP-и PD, пешфарз `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Маҷбуран аз рамзгузории оддӣ истифода мекунад, `sslmode`-ро нодида гирифта |
| `--format <FORMAT>` | `table`, `json`, `csv`; пешфарз `table` |
| `--config <PATH>` | Як файли танзимоти `.nt`-ро мехонад |

Агар `--keyspace-prefix` ба таври возеҳ муайян шуда бошад, он ба anydbd ҳамчун параметри оғози `keyspace` фиристода шуда, ҳамзамон аз ҷониби фармонҳои зерии `keyspace` / `doctor` барои дастрасӣ ба PD API v2 истифода мешавад.

Роҳёбии воридшавӣ бо `pg/server` мувофиқат мекунад:

1. `--org` тавассути параметри оғози `org` ва `options=-c org=...` гузаронида мешавад.
2. `--user role@org` номи комбинативии нақшро барои ҳал мустақиман ба сервер мегузаронад.
3. SNI-и TLS аз `--host` истифода мекунад; вақте ки сертификат қолаби `<org>.domain`-ро иваз мекунад, сервер org-ро аз тавнаи чаптарин муайян мекунад.

## Файлҳои танзимот

Намунаи танзимоти NestedText:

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

`default_org_timeout` танҳо ҳангоме ки дар `org create` / `org set-timeout` ягон параметри муҳлат ба таври возеҳ муайян нашудааст, ҳамчун арзизи эҳтиётии `statement_timeout` хизмат мекунад. CLI ҳеҷ гуна ҳадди умумии сахт муқаррар намекунад; ҳадди амалӣ хурдтарин арзизи ғайрисифр дар қабатҳои org, database, role ва session мебошад.

## Фармонҳои зерӣ

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c`-ро такроран истифода бурдан мумкин аст. Дар режими муоширатӣ, ибораҳо бо `;` ба охир мерасанд ва `\q`, `quit` ё `exit` сеансро ба анҷом мерасонанд. `RowDescription` ва `DataRow` мустақиман аз ҷониби қабати протокол таҳлил мешаванд; реҷаи ҷадвал сатрҳоро ҷамъоварӣ карда, барои ҳисоб кардани паҳнои сутунҳо истифода мебарад; CSV / JSON низ дастгирӣ мешаванд.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` дар ҳолати пешфарз танҳо боркуниро анҷом медиҳад; агар keyspace вуҷуд надошта бошад, барои иҷрои дархости `POST /pd/api/v2/keyspaces` `--auto-create`-ро илова кунед. `state` ҳангоме ки ҳолат `ENABLED` набошад, рамзи баромади ғайрисифр мебаргардонад.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` дар сессияи кунунӣ `SET anydb.org`-ро иҷро мекунад ва пас аз хатми раванд сабт намешавад; фармонҳои минбаъда бояд ба таври возеҳ `--org acme`-ро гузаронанд.

Параметрҳои муҳлати интизорӣ пасвандҳои `ms`, `s`, `m`, `h` ва `d`-ро дастгирӣ мекунанд, ки `CREATE ORG ... WITH (...)` ё `ALTER ORG ... SET (...)`-ро тавлид мекунанд.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Вақте ки `SET` аз ҳадди кунунии орг зиёд шавад ё ҳадди дохилии орг-ро ба `0` муқаррар кунад, сервер `42501`-ро бармегардонад; CLI онро бе тағйир нишон дода, паст кардани қимат ё муроҷиат ба `OrgAdmin`-ро тавсия медиҳад. `RESET` боиси он мегардад, ки қабати фарзандӣ ҳадди орг-ро аз нав мерос гирад.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Нақшҳо дар `SYS_META_ROLE` (ҷадвали физикӣ 14) нигоҳ дошта шуда, аз ҷониби орг ҷудо карда мешаванд; нақше бо номи яксон дар оргҳои дигар дида намешавад. `--conn-limit` ва ҳадҳои муҳлат низ аз ҷониби сарҳади орг маҳдуд карда мешаванд.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` тавассути `ORDER BY <pk>` пагинацияи маҷмӯи калидҳоро анҷом медиҳад (`WHERE (pk...) > (last_pk...)`) ва ҷараёни хэшҳои муайянкунаи 256-битии XOF-ро (`ihash`) сатр ба сатр бо хотираи O(1) ҳисоб мекунад. Дар ҳар блок шумораи сатрҳо ва хэш муқоиса карда мешаванд; дар аввалин номувофиқат шумораи сатрҳои санҷидашуда бароварда шуда, рамзи баромади ғайрисифр бармегардад. `--sslmode` / `--no-tls` ҳамзамон ба ҳар ду тараф татбиқ мешаванд.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Пурсишҳои танҳо барои хондан ба `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` ва `pg_billing_usage_daily` иҷро мешаванд. `export` вақте ки формати умумӣ `table` бошад, худкор ба CSV мегузарад; барои содир кардан ба шакли JSON аз `--format json` истифода баред.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ба таври пайдарпай версияи PD, ҳолати keyspace-и API v2, шумораи минтақаҳо, рӯйхати захираҳо (аз ҷумла `slow_score` агар аз ҷониби PD пешниҳод шуда бошад), ҳамчунин пайвастшавии plaintext ва ҷавоби `SSLRequest` дар портҳои PostgreSQL-ро месанҷад. Рақами баромади ғайрисифрӣ ҳангоми нокомии санҷишҳои PD, TiKV (шумораи минтақаҳо ё ҳолати захираҳо) ё PostgreSQL, ё ҳангоми номавҷудӣ ё ғайрифаъол будани keyspace, ғайрионлайн ё tombstoned будани захира, ё аз 1 зиёд будани `slow_score` бармегардад; ҳамаи маълумоти ташхисӣ ҳамоно пешниҳод мешавад.

## Эзоҳҳои TLS

- `disable`: Фақат `StartupMessage`-и plaintext мефиристад.
- `allow`: Аввал `StartupMessage`-и plaintext мефиристад; агар сервер онро рад кунад (масалан, `28000`), дубора пайваст шуда, тавассути `SSLRequest` ба TLS мегузарад. Мувофиқи libpq.
- `prefer`: Аввал `SSLRequest` мефиристад; агар сервер онро қабул кунад, ба TLS мегузарад, агар рад шавад ё дастдодӣ ноком шавад, ба plaintext бармегардад.
- `require`: Гузариш ба TLS ҳатмист, аммо сертификат тасдиқ намешавад (мувофиқи маънои libpq).
- `verify-ca`: Занҷираи сертификатро тасдиқ мекунад, аммо номи хостро не; `verify-full`: ҳам занҷира ва ҳам номи хостро тасдиқ мекунад. Сертификати ибтидоӣ аввал аз `SSL_CERT_FILE` хонда мешавад; дар акси ҳол, бандҳои маъмулии система (Debian, RHEL, Alpine ва роҳҳои дигар) пайдарпай санҷида мешаванд ва дар охир ба пахши `SSL_CERT_DIR` бармегардад.

## Маҳдудиятҳои маълум

- `repl slot-status` LSN-и холисро аз `pg_replication_slots` бароварда медиҳад; таъхири аз охири то охир барои `pgoutput` ва `ResolvedTs`-и TiKV пайвастшавии мустақим ба вақти иҷрои TiKV/CDC-ро талаб мекунад, ки ин CLI онро таъмин намекунад.
- `doctor` дар бораи PD, keyspace, шумораи умумии минтақаҳо, саломатии захираҳо (аз ҷумла `slow_score`-и аз ҷониби PD пешниҳодшуда) ва дастрасии порти PG хабар медиҳад; тақсимоти минтақаҳо барои ҳар як ҷадвал ва ошкоркунии нуқтаҳои гарм интерфейси иловагии оморҳои PD-ро талаб мекунад.

## Санҷишҳо

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Ғамхории санҷишҳо:

- Таҳлили `clap_args`, афзалияти конфигуратсияи `serde_nt`, `--sslmode` / `--no-tls` ва форматикунии ҳадафи `role@org`.
- Тавлиди SQL, таҳлили давомнокӣ, форматикунии JSON/CSV ва мантиқи тақсим ба қисмҳои хеш.
- Ҷавобгӯи сабуки mock-и PG Wire, ки бар асоси гӯшкунандаи `pg/net` сохта шудааст: тасдиқи plaintext ва SCRAM-SHA-256, `shell -c`, `billing current`, тасдиқи DDL-и `org create` ва гузаронидани `42501`.
- `sslmode=allow` пас аз рад шудани plaintext бо `28000` дубора пайваст шуда, ба TLS мегузарад; пайвастшавӣ пас аз хатои `hash_page` ҳамчунин истифодашаванда мемонад.
- Simulates PD ва PG endpoint-ҳо барои санҷидани он ки оё `doctor` ҳангоми офлайн ё боршикан будани Store, набудани шумораи минтақаҳо ё рад шудани TLS-и талабшуда, рамзи баромади ғайрисифр бармегардонад.

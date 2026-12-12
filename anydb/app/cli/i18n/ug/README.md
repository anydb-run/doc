# anydb_cli

`anydb` بولسا anydb نىڭ بىرلىككە كەلگەن قوماندانلىق قاتارى كىرىش نۇقتىسى: ئۇ پۈتۈنلەي Rust تا يېزىلغان PostgreSQL v3 ئۆزئارا تەسىرلىك خېرىدارى بولۇپلا قالماي، يەنە تاجىر، ئامبار، رول، كۆپەيتىش ۋە ھەق ئېلىشنى بىر گەۋدىلەشتۈرگەن مۇلازىمەت-ئاسراش قورالىدۇر. ئىككىلىك پىروگراممىنىڭ ئىسمى `anydb`، crate نىڭ ئىسمى `anydb_cli` بولۇپ، قەستەن `app/embed` غا تايانمايدۇ؛ شۇڭا ئۇنى قۇرۇلما قوزغاتقۇچ بىلەن تەڭ قۇرۇشقا بولىدۇ.

پروتوكول قاتلىمى [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) نىڭ رامكا بۆلۈش ۋە TLS يەتكۈزۈشىنى، [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) نىڭ قوزغىتىش بوغچىسى، SCRAM-SHA-256، `RowDescription` ۋە `DataRow` كودلاش-كوددىن ئايرىش ئۇسۇللىرىنى بىۋاسىتە قايتا ئىشلىتىدۇ. keyspace ۋە تەكشۈرۈش قوماندانلىقلىرى PD HTTP API v2 ئارقىلىق ئېرىشىلىدۇ، TiKV خېرىدارىنىڭ يۈرۈش مۇھىتىنى قوزغىتىش ھاجەتسىز.

## ئالاھىدىلىكلەر

- بىر يادرولۇق `hio` يۈرۈش مۇھىتىدا، ئۇلىنىش، TLS ۋە PD HTTP ئىلتىماسلىرىنىڭ ھەممىسى ھازىرقى يادرودا تاماملىنىدۇ، تالالار ئارىسىدا ھالەت ھەمبەھرىلىنىشى يوق.
- `clap_args` قوماندانلىق قاتارىنى تەھلىل قىلىشقا مەسئۇل بولۇپ، `--version` / `--help` نى ئاپتوماتىك قوللايدۇ؛ ھەر بىر تارماق قوماندانلىقنىڭ ئايرىم ياردەم بېتى بار.
- `serde_nt` NestedText تەڭشەكلىرىنى ئوقۇيدۇ؛ ئالدىنقىلىق تەرتىپى مۇقىم ھالدا قوماندانلىق قاتارى > مۇھىت ئۆزگەرگۈچىلىرى > `.nt` > كۆڭۈلدىكى قىممەت بولىدۇ.
- كىرىشنى جەزملەشتۈرۈش cleartext، MD5 ۋە SCRAM-SHA-256 نى (RFC 5802 / 7677) قوللايدۇ.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ۋە `--no-tls` يەتكۈزۈش بىخەتەرلىكىنى كونترول قىلىدۇ؛ `--no-tls` نىڭ ئالدىنقىلىقى ئەڭ يۇقىرى.
- نەتىجىلەر بىرلىككە كەلگەن ھالدا تەڭشەلگەن جەدۋەل، CSV ياكى JSON شەكلىدە چىقىرىلىدۇ؛ JSON دا پۈتۈن سان، ئۈزۈلۈكسىز سان ۋە بۇل ئۆز تۈرىنى ساقلاپ قالىدۇ، قالغانلىرى سىزىقچە شەكلىدە چىقىرىلىدۇ.
- `42501` مۇلازىمەتچى تەرەپتىن قايتۇرۇلغاندا، جەريان نۆل بولمىغان چىقىش كودى بىلەن ئاخىرلىشىپ، ئىجرا قىلىشقا بولىدىغان HINT نى چاپلايدۇ.

## قۇرۇش ۋە يۈرۈش

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

يەنە بىۋاسىتە مۇنداق يۈرۈشكە بولىدۇ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ئومۇمىي تاللاشلار

| تاللاش | چۈشەندۈرۈش |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ئادرېسى، كۆڭۈلدىكى قىممەت `127.0.0.1` |
| `--port <PORT>` | پورت، كۆڭۈلدىكى قىممەت `5432` |
| `--user <USER>` | كىرىش رولى، `role@tenant` شەكلىدە يېزىلىدۇ |
| `--password <PASSWORD>` | پارول؛ بېرىلمىگەن تەقدىردە `PGPASSWORD` دىن ئوقۇلىدۇ |
| `--database <DATABASE>` | نىشان ئامبار |
| `--tenant <TENANT>` | سىياسەت تاجىرى؛ `role@tenant` دىكى تاجىردىن ئالدىنقىلىققا ئىگە |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace ئالدىقى، كۆڭۈلدىكى قىممەت `anydb` |
| `--pd <PD>` | PD HTTP ئادرېسى، كۆڭۈلدىكى قىممەت `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`、`allow`、`prefer`、`require`、`verify-ca`、`verify-full` |
| `--no-tls` | مەجبۇرىي سىزىقچە شەكىلدە يەتكۈزۈش، `sslmode` نى نەزەرگە ئالمايدۇ |
| `--format <FORMAT>` | `table`、`json`、`csv`، كۆڭۈلدىكى شەكىل `table` |
| `--config <PATH>` | `.nt` تەڭشەك ھۆججىتىنى ئوقۇيدۇ |

ئوچۇق بەرگەن `--keyspace-prefix` قوزغىتىش پارامېتىرى `keyspace` سۈپىتىدە anydbd غا ئەۋەتىلىدۇ، شۇنىڭ بىلەن بىللە `keyspace` / `doctor` تارماق قوماندانلىقلىرىنىڭ PD API v2 غا ئېرىشىشىگە ئىشلىتىلىدۇ.

كىرىش يوللاش `pg/server` بىلەن ماسلاشتۇرۇلغان:

1. `--tenant` قوزغىتىش پارامېتىرى `tenant` ۋە `options=-c tenant=...` ئارقىلىق يەتكۈزۈلىدۇ.
2. `--user role@tenant` مۇرەككەپ رول ئىسمىنى بىۋاسىتە مۇلازىمەتچى تەرەپكە تەھلىل قىلدۇرىدۇ.
3. TLS SNI `--host` نى ئىشلىتىدۇ؛ گۇۋاھنامىلەر `<tenant>.domain` كېلىشىمى بويىچە قاپلىغاندا، مۇلازىمەتچى ئەڭ سولدىكى تېگنىڭ ئاساسىدا تاجىرنى ئالىدۇ.

## تەڭشەك ھۆججەتلىرى

NestedText تەڭشەك مىسالى:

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

`default_tenant_timeout` پەقەت `tenant create` / `tenant set-timeout` دا ھېچقانداق ۋاقىت چەكلىمىسى ئوچۇق بەرلمىگەندىلا، `statement_timeout` نىڭ ئاخىرقى كاپالىتى سۈپىتىدە ئىشلىتىلىدۇ. CLI ھېچقانداق ئومۇمىي قاتتىق چەك قويمايدۇ؛ ئاخىرقى چەك تاجىر، ئامبار، رول ۋە سىياسەت قاتلىمىدىكى نۆل بولمىغان قىممەتلەرنىڭ ئەڭ كىچىكىدىن ئېلىنىدۇ.

## تارماق قوماندانلىقلار

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` نى تەكرار ئىشلىتىشكە بولىدۇ. ئۆزئارا تەسىرلىك ھالەتتە `;` جۈملەنى تۈگىتىدۇ، `\q`、`quit`、`exit` بولسا چىقىدۇ. `RowDescription` ۋە `DataRow` پروتوكول قاتلىمى تەرىپىدىن بىۋاسىتە تەھلىل قىلىنىدۇ؛ جەدۋەل ھالىتى قۇرلارنى يىغىپ، ئۇزۇنلۇقىنى ھېسابلايدۇ، CSV / JSON مۇ شۇنىڭغا ئوخشاش قوللىنىدۇ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` كۆڭۈلدىكى ھالەتتە پەقەت يۈكلەيدۇ؛ مەۋجۇت بولمىسا، `--auto-create` قوشۇپ `POST /pd/api/v2/keyspaces` نى يۈرگۈزىدۇ. `state` ھالەت `ENABLED` بولمىسا نۆل بولمىغان چىقىش كودى قايتۇرىدۇ.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` ھازىرقى سىياسەتتە `SET anydb.tenant` نى ئىجرا قىلىدۇ، جەريان ئاخىرلاشقاندىن كېيىن ساقلانمايدۇ؛ كېيىنكى قوماندانلىقلاردا `--tenant acme` نى ئوچۇق بەرگەن ياخشى.

ۋاقىت چەكلىمىسى پارامېتىرلىرى `ms`、`s`、`m`、`h`、`d` سۇفيكسلىرىنى قوللايدۇ ۋە `CREATE TENANT ... WITH (...)` ياكى `ALTER TENANT ... SET (...)` ھاسىل قىلىدۇ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ھازىرقى تاجىرنىڭ يۇقىرى چەكىدىن ئېشىپ كەتسە ياكى تاجىر ئىچىدىكى يۇقىرى چەكنى `0` قىلىپ تەڭشەسە، مۇلازىمەتچى `42501` قايتۇرىدۇ؛ CLI بۇنى ئۆز شەكلىدە كۆرسىتىپ، قىممەتنى تۆۋەنلىتىش ياكى `TenantAdmin` بىلەن ئالاقىلىشىشنى ئەسكەرتىدۇ. `RESET` تارماق قاتلاملارنىڭ تاجىر يۇقىرى چەكىنى قايتىدىن مىراس ئېلىشىنى تەمىنلەيدۇ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

روللار `SYS_META_ROLE` (فىزىكىلىق جەدۋەل 14) دا ساقلىنىدۇ ۋە تاجىر بويىچە ئايرىلىدۇ؛ ئوخشاش ئىسىملىك روللار باشقا تاجىرلاردا كۆرۈنمەيدۇ. `--conn-limit` ۋە ۋاقىت چەكلىمىلىرىمۇ تاجىرنىڭ يۇقىرى چەكىگە بويسۇنىدۇ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` بويىچە keyset بەت بۆلۈش ئىجرا قىلىدۇ (`WHERE (pk...) > (last_pk...)`)، ھەر بىر قۇرنى ئېقىم شەكلىدە ھېسابلاپ 256 بىتلىق بەلگىلىك XOF خاشى (`ihash`) ھاسىل قىلىدۇ، ساقلىغۇچ ئىشلىتىلىشى O(1). ھەر بىر بۆلەكتىكى قۇر سانى بىلەن خاش سېلىشتۇرۇلىدۇ، تۇنجى پەرق بايقالغاندا تەكشۈرۈلگەن قۇر سانى چىقىرىلىپ نۆلدىن پەرقلىق چىقىش كودى قايتۇرۇلىدۇ. `--sslmode` / `--no-tls` ھەر ئىككى ئۇچقا ئوخشاش ۋاقىتتا كۈچكە ئىگە بولىدۇ.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

پەقەت ئوقۇشقا بولىدىغان `pg_stat_tenant_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` ۋە `pg_billing_usage_daily` سوراشلىرى. `export` دا ئومۇمىي فورمات `table` بولغاندا ئاپتوماتىك CSV غا ئۆزگىرىدۇ، `--format json` ئارقىلىق JSON شەكلىدە ئېكسپورت قىلىشقا بولىدۇ.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

تەرتىپ بويىچە PD نەشرى، API v2 keyspace ھالىتى، Region سانى، Store تىزىملىكى (`slow_score` نىمۇ ئۆز ئىچىگە ئالىدۇ، ئەگەر PD تەمىنلىسە)، شۇنداقلا PostgreSQL پورتىنىڭ ئاچىق تېكىست ئۇلىنىشچانلىقى ۋە `SSLRequest` ئىنكاسى تەكشۈرۈلىدۇ. PD، TiKV (Region سانى ياكى Store ھالىتى) ياكى PostgreSQL نى بايقاش مەغلۇپ بولسا، keyspace يوقلۇق، ئاچىلمىغان، Store توردىن ئۈزۈلگەن، مەزەييە بولغان ي

## TLS چۈشەندۈرۈشى

- `disable`: پەقەت ئوچۇق تېكىستتىكى `StartupMessage` نىلا يوللايدۇ.
- `allow`: ئالدى بىلەن ئوچۇق تېكىستتىكى `StartupMessage` نى يوللايدۇ؛ مۇلازىمەتچى تەرەپ رەت قىلغاندا (مەسىلەن، `28000`)، قايتا ئۇلىنىپ `SSLRequest` ئارقىلىق TLS غا ئۆتىدۇ. libpq بىلەن بىردەك.
- `prefer`: ئالدى بىلەن `SSLRequest` نى يوللايدۇ؛ مۇلازىمەتچى قوبۇل قىلسا TLS غا ئۆتىدۇ، رەت قىلسا ياكى قول ئېلىشىش مەغلۇپ بولسا ئوچۇق تېكىستكە قايتىدۇ.
- `require`: TLS غا چوقۇم ئۆتۈشى كېرەك، ئەمما گۇۋاھنامىنى تەكشۈرمەيدۇ (مەنىسى libpq بىلەن بىردەك).
- `verify-ca`: گۇۋاھنامە زەنجىرىنى تەكشۈرىدۇ، ئەمما خوجا نامىنى تەكشۈرمەيدۇ؛ `verify-full`: گۇۋاھنامە زەنجىرى ۋە خوجا نامىنى ھەر ئىككىسىنى تەكشۈرىدۇ. يىلتىز گۇۋاھنامىسى ئالدى بىلەن `SSL_CERT_FILE` دىن ئوقۇيدۇ؛ بولمىسا ئادەتتىكى سىستېما باغلىمىسىنىڭ (Debian، RHEL، Alpine قاتارلىق يوللار) نى تەرتىپ بويىچە ئىزدەيدۇ، ئاخىرىدا `SSL_CERT_DIR` مۇندەرىجىسىگە قايتىدۇ.

## مەلۇم چەكلىمىلەر

- `repl slot-status` نەتىجىسى `pg_replication_slots` نىڭ ئەسلى LSN نى چىقىرىدۇ؛ `pgoutput` نىڭ ئۇچتىن-ئۇچقا كېچىكىشى ۋە TiKV نىڭ `ResolvedTs` سى TiKV/CDC ئىجرا مۇھىتىغا بىۋاسىتە ئۇلىنىشنى تەلەپ قىلىدۇ، بۇ CLI بۇ ئۇلىنىشنى قۇرمايدۇ.
- `doctor` PD، keyspace، Region ئومۇمىي سانى، Store ساغلاملىقى (PD ئاشكارىلىغان `slow_score` نى ئۆز ئىچىگە ئالىدۇ) ۋە PG پورتىنىڭ يېتىپ بېرىشچانلىقىنى كۆرسىتىدۇ؛ جەدۋەل بويىچە Region تارقىلىشى ۋە قىزىق نۇقتىلار ئۈچۈن قوشۇمچە PD ستاتىستىكا ئارايۈزى كېرەك.

## سىناق

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

سىناق قاپلىشى:

- `clap_args` تەھلىلى، `serde_nt` تەڭشەك ئالدىنقىلىقى، `--sslmode` / `--no-tls` ۋە `role@tenant` نىشان فورماتلاش.
- SQL ھاسىل قىلىش، ۋاقىت ئۇزۇنلۇقىنى تەھلىل قىلىش، JSON/CSV فورماتلاش ۋە ھاش بۆلەكلەش مەنتىقىسى.
- `pg/net` ئاڭلىغۇچىسى ئارقىلىق قۇرۇلغان يېنىك mock PG Wire جاۋاب بەرگۈچ: cleartext ۋە SCRAM-SHA-256 دەلىللەش، `shell -c`، `billing current`، `tenant create` DDL نى ئەسلى ھالىتىدە تەكشۈرۈش، شۇنداقلا `42501` نى بىۋاسىتە ئۆتكۈزۈش.
- `sslmode=allow` ئوچۇق تېكىست `28000` تەرىپىدىن رەت قىلىنغاندىن كېيىن قايتا ئۇلىنىپ TLS غا ئۆتىدۇ؛ `hash_page` خاتالىققا ئۇچرىغاندىن كېيىنمۇ ئۇلىنىشنى قايتا ئىشلىتىشكە بولىدۇ.
- PD ۋە PG ئۇلىنىش نۇقتىلىرىنى تەقلىد قىلىپ، Store ئوفلاين ياكى يۇقىرى يۈكلەنگەن ھالەتتە، Region سانى كەم بولغاندا ۋە زۆرۈر TLS رەت قىلىنغاندا `doctor` نىڭ نۆلدىن پەرقلىق چىقىش كودى قايتۇرىدىغانلىقىنى دەلىللەيدۇ.

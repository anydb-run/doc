# anydb_cli

`anydb` بولسا anydb نىڭ بىرلىكلىك قۇرۇلما سىپىرى كىرگۈش ئۇقىدۇ: ئۇ PostgreSQL v3 ئۈچۈن خالص Rust بىلەن يېزىلغان ئىنتېراكتىپ كلىيېنت بولۇش بىلەن بىللە، تەشكىلات، دېيتابېس، رول، كوپلەش ۋە ھېسابلاش ئۈچۈن كۈۈملۈك ئوپېراتسىيە قورالى. بۇ بىنارنىڭ ئاتى `anydb`، crate نىڭ ئاتى `anydb_cli`، ۋە ۋىلەكە `app/embed` گە باغلارغىن بىخۇش ئېلىپ، شۇنىڭ بىلەن كىرگۈزۈلگەن موتوردەك پاراللېل تۈزۈشكە ئىمكانىيەت بېرىدۇ.

پروتوكول قاتلىمى بىۋاسىتە [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) دىكى كادىر فورماتى ۋە TLS يوللىنىشنى، شۇنداقلا [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) دىكى باشلىنىش پاكىتى، SCRAM-SHA-256، `RowDescription` ۋە `DataRow` نىڭ كودلاش/دېكودلاشنى ئىشلىتىدۇ. كىسپەس ۋە سالامەتلىك تەكشۈرۈش بۇيرۇقلىرى PD HTTP API v2 ئارقىلىق ئەڭىلىنىدۇ، TiKV كلىيېنت رۈنتىمىنى باشلىشىش زۆر يوق.

## خىزمەت ئەزالىرى

- بىر يادرو `hio` رۈنتىمىدا، ئالاقىلىشىش، TLS ۋە PD HTTP تەلىپلىرى ھەممىسى نۆۋەتتىكى يادرودا بېھىمىلىنىدۇ، ئوخشىمىغان تېرىدلار ئارىسىدا ھالەت ئورتاق ئىشلىتىلمەيدۇ.
- `clap_args` قۇرۇلما سىپىرىنى تەھلىللىشىشنى ئۆزىگە ئالىدۇ، ۋە `--version` / `--help` نى ئاپتوماتىك تەمىنلەيدۇ؛ ھەر بىر يەنە بۇيرۇقنىڭ ئۆزىگە ئائىت ياردەم بەتى بار.
- `serde_nt` NestedText سېتۇلۇشىنى ئوقۇش ئۈچۈن ئىشلىتىلىدۇ؛ بۇرۇنلۇق دەرىجىسى مۇقىم: قۇرۇلما سىپىرى > مۇھىت ئەڭگىلەشچىسى > `.nt` ھۆججىتى > بىلىم قىممىتى.
- سەمەتلاشتۇرۇشتا تېكىست، MD5 ۋە SCRAM-SHA-256 (RFC 5802 / 7677) قوللايدۇ.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ۋە `--no-tls` يوللىنىش بىخەتەرلىكىنى باشقۇرۇش ئۈچۈن ئىشلىتىلىدۇ؛ بۇنىڭ ئىچىدە `--no-tls` نىڭ بۇرۇنلۇق دەرىجىسى ئەڭ يۇقىرى.
- نەتىجىلەر بىر خىل سىزىقلىق جەدۋەل، CSV ياكى JSON شەكىلدە چىقىرىلىدۇ؛ JSON دا، پۈتۈن سان، ۋەگىل ۋە بول-بولمىسى ئۆزىنىڭ تەبىئىي تۈرى بويىچە ساقلىنىدۇ، قالغان ھەممە قىممەت ھەرپ تومبۇل شەكىلدە چىقىرىلىدۇ.
- سېرۋېر `42501` قايتۇرغاندا، پروتسېس نۆل بولمىغان ئاخىرلىنىش كودى بىلەن توختايدۇ، ۋە بىر ئىشلىتىشكە بولىدىغان HINT ئاگاھلاندۇرۇش يېزىلىدۇ.

## قۇرۇش ۋە يۈرگۈزۈش

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

سىز تۆۋەندىكىلىرىنى بىۋاسىتە ئىجرا قىلالسىز:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ئومۇمىي تاللاشلار

| تاللاش | چۈشەندۈرۈش |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ئادرېسى، كۆڭۈلدىكى قىممەت `127.0.0.1` |
| `--port <PORT>` | پورت، كۆڭۈلدىكى قىممەت `5432` |
| `--user <USER>` | كىرگۈش رولى، `role@org` شەكلىدە يېزىشقا بولىدۇ |
| `--password <PASSWORD>` | پارول؛ بېرىلمىگەن بولسا، `PGPASSWORD` دىن ئۇقۇلىدۇ |
| `--database <DATABASE>` | نىشان ئۇچۇر ئامبىرى |
| `--org <ORG>` | سۆھبەت تەشكىلاتى؛ ئۇنىڭ بۇرۇنلۇق دەرىجىسى `role@org` داكى تەشكىلاتتىن يۇقىرى |
| `--keyspace-prefix <PREFIX>` | API v2 كىسپەس ئالدىقىسىسى، بىلىمىدە `anydb` |
| `--pd <PD>` | PD HTTP ئادرېسى، كۆڭۈلدىكى قىممەت `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | تېكىست يوللىنىشنى قاتتىق ئىشلىتىش، `sslmode` نى ئىگنورلاش |
| `--format <FORMAT>` | `table`، `json`، `csv`؛ بىلىمىدە `table` |
| `--config <PATH>` | `.nt` كونفىگۇراتسىيە فىلىنى ئوقۇيدۇ |

ئاقىللىق قىلىنغان `--keyspace-prefix` `keyspace` باشلىنىش پارامېتىرى سۈپىتىدە anydbd گە يەتكۈزۈلىدۇ، شۇنداقلا `keyspace` / `doctor` يەنە بۇيرۇقلىرى PD API v2 گە بېسىش ئۈچۈن ئىشلىتىلىدۇ.

كىرگۈش يولى `pg/server` بىلەن بىرلىك ساقلانغان:

1. `--org` `org` باشلىنىش پارامېتىرى ۋە `options=-c org=...` ئارقىلىق يەتكۈزۈلىدۇ.
2. `--user role@org` بىرلەشمە رول ئاتىنى بىۋاسىتە سېرۋېرگە يەتكۈزۈپ تەھلىللىدىنىدۇ.
3. TLS SNI `--host` نى ئىشلىتىدۇ؛ سەۋاتنامە `<org>.domain` كېلىشىمىنى قاپلىغىنىدا، سېرۋېر ئەڭ سول تەرەپتىكى بەلگىدىن org نى تەھلىللىدۇ.

## كونفىگۇراتسىيە فىلىلىرى

NestedText كونفىگۇراتسىيە مىسالى:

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

`default_org_timeout` پەقەت `org create` / `org set-timeout` دا ۋاقتىڭ ئۆتۈش پارامېتىرى ئاقىللىق قىلىنمىغاندا، `statement_timeout` نىڭ زاپاس قىممىتى سۈپىتىدە ئىشلىتىلىدۇ. CLI دا جۇمانلىق قاتتىق چەكلىك بەلگىلىنمىگەن؛ ئەمەلىي ئەمەلگە ئاشقان چەكلىك org، دېيتابېس، رول ۋە سۆھبەت قاتلاملىرىدىكى ئەڭ كىچىك نۆل بولمىغان قىممەت.

## تارماق بۇيرۇقلىرى

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` قايتا-قايتا ئىشلىتىشكە بولىدۇ. ئىنتېراكتىپ ھالىتىدە، ۋېجىلەر `;` بىلەن خاتىمىلىنىدۇ، `\q`، `quit` ياكى `exit` سۆھبەتنى ئاخىرلىشتۇرىدۇ. `RowDescription` ۋە `DataRow` پروتوكول قاتلىمى تەرىپىدىن بىۋاسىتە تەھلىللىنىدۇ؛ جەدۋەل ھالىتى سەتلىرىنى توپلاپ ستون كەڭلىكىنى ھېسابلايدۇ؛ CSV / JSON شەكلىمۇ قوللايدۇ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` بىلىمىدە پەقەت يۈكلەش ئىشلىتىنىدىن ئىجرا قىلىدۇ؛ keyspace مەۋجۇت بولمىسا، `--auto-create` قوشۇپ `POST /pd/api/v2/keyspaces` تەلىپى ئەۋىتىشكە بولىدۇ. ھالەت `ENABLED` بولمىسا، `state` نۆل بولمىغان ئاخىرلىنىش كودى قايتۇرىدۇ.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` نۆۋەتتىكى سۆھبەتتە `SET anydb.org` نى ئىجرا قىلىدۇ، ئەمما بۇ سېتۇلۇش پروتسېس چىققىنى ساقلىنمايدۇ؛ كېيىنكى بۇيرۇقلاردا `--org acme` نى ئاقىللىق يەتكۈزۈش كېرەك.

ۋاقتىڭ ئۆتۈش پارامېتىرى `ms`، `s`، `m`، `h` ۋە `d` كېيىنكىسىنى قوللايدۇ، `CREATE ORG ... WITH (...)` ياكى `ALTER ORG ... SET (...)` ۋېجىسى ھاسىللانادۇ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` نۆۋەتتىكى تەشكىلاتنىڭ يۇقىرى چەكلىكىدىن ئېشىپ كەتسىنى ياكى تەشكىلات ئىچىدىكى يۇقىرى چەكلىك `0` غا بەلگىلەنسە، سېرۋېر `42501` قايتۇرىدۇ؛ CLI بۇ خاتالىقنى ئەسلىدە كۆرسىتىدۇ، ۋە قىممەتنى تۆۋەنلىتىش ياكى `OrgAdmin` غا مۇراجىئەت قىلىش تەۋسىيە قىلىدۇ. `RESET` يەنە قاتلامنى تەشكىلات چەكلىكىدىن قايتا مىراس قالدۇرۇشقا مەجبۇرلەيدۇ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

روللار `SYS_META_ROLE` (فىزىكىلىق جەدۋەل 14) دا ساقلانغان، ۋە تەشكىلات بويىچە ئايرىلغان؛ ئاتى ئوخشاش روللار باشقا تەشكىلاتلاردا كۆرۈنمەيدۇ. `--conn-limit` ۋە ۋاقتىڭ ئۆتۈش يۇقىرى چەكلىكىمۇ تەشكىلات چەكلىكى بىلەن بېسىملىق.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` `ORDER BY <pk>` (يەنى `WHERE (pk...) > (last_pk...)`) ئارقىلىق كىلېك جەڭلىمە ئاجرىلىنىشىنى ئىجرا قىلىدۇ، O(1) ئەستەلكە بىلەن سەت بويىچە ئېقىمدا 256 بىتلەك قەتئىي XOF ھاش (`ihash`) نى ھېسابلايدۇ. ھەر بىر رەۋىشتە سەت سانى ۋە ھاش قىممىتى سېلىشتۇرۇلىدۇ؛ بىرىنچى قېتىم پەرق بايقالسا، تەكشۈرۈلگەن سەت سانى چىقىرىلىدۇ ۋە نۆل بولمىغان ئاخىرلىنىش كودى قايتۇرۇلىدۇ. `--sslmode` / `--no-tls` ئىككى يەككە تەرەپكە بىرۋاقىتتا ئىشلىتىلىدۇ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` ۋە `pg_billing_usage_daily` گە بولغان پەقەت ئوقۇلۇش سۈرۈشتۈرۈشلىرى. ئومۇمىي فورمات `table` بولغاندا، `export` ئاپتوماتىك ھالدا CSV گە قايتىدۇ؛ `--format json` ئىشلىتىپ JSON دە ئېكسپورت قىلىشقا بولىدۇ.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD نەشرى، API v2 ئاچقۇچ بوشلۇقى ھالىتى، Region سانى، Store تىزىملىكى (PD `slow_score` نى تەمىنلىسە، ئۇنىمۇ بىرلەشتۈرۈپ تەكشۈرىدۇ)، شۇنداقلا PostgreSQL پورتىدىكى تېكىست شەكلىدىكى ئۇلىنىش ۋە `SSLRequest` جاۋابىنى تەرتىپ بويىچە تەكشۈرىدۇ. PD، TiKV (Region سانى ياكى Store ھالىتى) ياكى PostgreSQL بايقاش مەغلۇپ بولسا، ياكى ئاچقۇچ بوشلۇقى يوق/توختىتىلغان، Store توردىن ئۈزۈلگەن/مەزاركەلەندۈرۈلگەن، `slow_score` 1 دىن ئاشقاندا، پروگرامما نۆلدىن پەرقلىق چىقىش كودى قايتۇرىدۇ؛ ئەمما تولۇق دىئاگنوز نەتىجىسى يەنىلا ھاسىل قىلىنىدۇ.

## TLS مۇناسىۋەتلىك چۈشەندۈرۈش

- `disable`: پەقەت تېكىست شەكلىدىكى `StartupMessage` نىلا ئەۋەتىدۇ.
- `allow`: ئالدى بىلەن تېكىست شەكلىدىكى `StartupMessage` نى ئەۋەتىدۇ؛ ئەگەر مۇلازىمەتچى رەت قىلسا (مەسىلەن `28000` قايتۇرسا)، قايتا ئۇلىنىپ `SSLRequest` ئارقىلىق TLS غا يېڭىلىنىدۇ. libpq ھەرىكىتى بىلەن بىردەك.
- `prefer`: ئالدى بىلەن `SSLRequest` نى ئەۋەتىدۇ؛ مۇلازىمەتچى قوبۇل قىلسا TLS غا يېڭىلىنىدۇ، رەت قىلسا ياكى قوللاشۋۇرۇش مەغلۇپ بولسا تېكىست شەكلىدىكى ئۇلىنىشقا قايتىدۇ.
- `require`: TLS غا يېڭىلىنىش مۇقەررەر، ئەمما گۇۋاھنامە تەكشۈرۈلمەيدۇ (libpq مەنىسى بىلەن بىردەك).
- `verify-ca`: گۇۋاھنامە زەنجىرىنى تەكشۈرىدۇ، ئەمما ئاساسىي نامنى تەكشۈرمەيدۇ؛ `verify-full`: گۇۋاھنامە زەنجىرى ۋە ئاساسىي نامنى ھەر ئىككىسىنى بىللە تەكشۈرىدۇ. ئالدى بىلەن `SSL_CERT_FILE` دىن يىلتىز گۇۋاھنامىسىنى ئوقۇيدۇ؛ تېپىلمىسا، ئادەتتىكى سىستېما گۇۋاھنامە توپلىمىنى (Debian، RHEL، Alpine ۋە باشقا يوللار) تەرتىپ بويىچە سىنايدۇ، ئاخىرىدا `SSL_CERT_DIR` قىسقۇچىغا قايتىدۇ.

## مەلۇم چەكلىمىلەر

- `repl slot-status` نىڭ چىقىرىشى `pg_replication_slots` دىكى ئەسلى LSN؛ `pgoutput` ۋە TiKV نىڭ `ResolvedTs` سىدىكى ئۇچ-ئۇچقا كېچىكىش بىۋاسىتە TiKV/CDC مەشغۇلات مۇھىتىغا ئۇلىنىشنى تەلەپ قىلىدۇ، لېكىن بۇ CLI بۇنداق ئۇلىنىشنى قۇرمايدۇ.
- `doctor` PD، ئاچقۇچ بوشلۇقى، Region ئومۇمىي سانى، Store نىڭ سەھىھلىك ھالىتى (PD تەمىنلىگەن `slow_score` نىمۇ ئۆز ئىچىگە ئالغان) ۋە PG پورتى يېتىپ بېرىشچانلىقىنى دوكلات قىلىدۇ؛ جەدۋەل دەرىجىلىك Region تارقالمىسى ۋە قىزىق نۇقتا تېپىش ئۈچۈن قوشۇمچە PD ستاتىستىكا ئارايۈزى كېرەك.

## سىناقلىر

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

سىناق قاپلىما دائىرىسى:

- `clap_args` نى تەھلىل قىلىش، `serde_nt` تەڭشەك ئالدىنقى قاتلاملىق قىممىتى، `--sslmode` / `--no-tls` ۋە `role@org` نىشان فورماتى.
- SQL ھاسىل قىلىش، ۋاقىت ئۇزۇنلۇقىنى تەھلىل قىلىش، JSON/CSV فورماتلاش ۋە ھاش بۆلەكلىگەن مېخانىزم.
- `pg/net` ئاڭلىغۇچىسى ئاساسىدا قۇرۇلغان يېنىك PG Wire تەقلىدىي جاۋاب بەرگۈچى: تېكىست شەكلى ۋە SCRAM-SHA-256 ئىسپاتلىنىشى، `shell -c`، `billing current`، `org create` DDL ئۆتكۈزۈپ تەكشۈرۈلۈشى ۋە `42501` ئۆتكۈزۈشنى قوللايدۇ.
- `sslmode=allow` تېكىست شەكلىدىكى ئۇلىنىش `28000` خاتالىقى سەۋەبىدىن رەت قىلىنغاندىن كېيىن قايتا ئۇلىنىپ TLS غا يۆتكىلىدۇ؛ ھەتتا `hash_page` خاتالىقى يۈز بەرسىمۇ، ئۇلىنىشتىن قايتا پايدىلىنىشقا بولىدۇ.
- PD ۋە PG ئۇچ نۇقتىلىرىنى تەقلىد قىلىپ، Store توردىن ئۈزۈلگەن ياكى يۈك ئېغىر بولغاندا، Region سانى يوق بولغاندا، ياكى تەلەپ قىلىنغان TLS رەت قىلىنغاندا، `doctor` نىڭ نۆلدىن پەرقلىق چىقىش كودى قايتۇرامدۇ-يوق، بۇنى تەكشۈرىدۇ.

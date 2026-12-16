# anydb_cli

`anydb` — anydb ئۈچۈن بىرلەشكەن قوماندانلىق سېتىرى كىرىش نۇقتىسى: ئۇ PostgreSQL v3 ئۈچۈن ساپ Rustتا يېزىلغان ئۆزئارا تەسىرلىشىدىغان خېرىدار بولۇپلا قالماي، ئۇيۇشمىلار، ئۇچۇر ئامبىرلىرى، روللار، كۆپەيتىش ۋە ھەق تۆلەشنى باشقۇرىدىغان بىر بېكەتلىك مەشغۇلات قورالىمۇدۇر. ئىجرا قىلىنىدىغان پروگراممىنىڭ ئىسمى `anydb`، crate نىڭ ئىسمى `anydb_cli` بولۇپ، ئۇ قەستەن `app/embed` غا تايانمايدۇ، شۇنىڭ بىلەن قىستۇرۇلغان مۇھەررىگە قوشۇلۇپ پاراللېل قۇرۇلغىلى بولىدۇ.

پروتوكول قاتلىمى [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) دىكى رامكىلاش ۋە TLS توشۇش مېخانىزملىرىنى، شۇنداقلا [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) دىكى قوزغىتىش باجلىرى، SCRAM-SHA-256، `RowDescription` ۋە `DataRow` نىڭ كودلاش-كوددىن ھالقىتىش مېخانىزملىرىنى بىۋاسىتە قايتا ئىشلىتىدۇ. Keyspace ۋە سەھىيە تەكشۈرۈش قوماندانلىقلىرىغا PD HTTP API v2 ئارقىلىق كىرىلىدۇ، TiKV خېرىدار ۋاقىت مۇھىتىنى قوزغىتىش ھاجەتسىز.

## ئالاھىدىلىكلەر

- بىر يادرولۇق `hio` ۋاقىت مۇھىتىدا ئۇلىنىشلار، TLS ۋە PD HTTP ئىلتىماسلىرىنىڭ ھەممىسى ھازىرقى يادرودا بىر تەرەپ قىلىنىدۇ، تىرەكلەر ئارىسىدا ئورتاق ھالەت ئالماشتۇرۇلمايدۇ.
- `clap_args` قوماندانلىق سېتىرىنى تەھلىل قىلىدۇ ۋە `--version` / `--help` نى ئاپتوماتىك قوللايدۇ؛ ھەر بىر تارماق قوماندانلىقنىڭ ئۆزىگە مەخسۇس ياردەم بەتى بار.
- `serde_nt` NestedText تەڭشەكلىرىنى ئوقۇيدۇ؛ ئالدىنقىلىق تەرتىپى قوماندانلىق سېتىرى > مۇھىت ئۆزگەرگۈچىلىرى > `.nt` > كۆڭۈلدىكى قىممەتلەر دەپ بەلگىلەنگەن.
- ئىسپاتلاش ئېنىق تېكىست، MD5 ۋە SCRAM-SHA-256 نى (RFC 5802 / 7677) قوللايدۇ.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` ۋە `--no-tls` توشۇش بىخەتەرلىكىنى كونترول قىلىدۇ؛ `--no-tls` ئەڭ يۇقىرى ئالدىنقىلىققا ئىگە.
- نەتىجىلەر بىر تۈردە تەڭلەشتۈرۈلگەن جەدۋەل، CSV ياكى JSON شەكلىدە چىقىرىلىدۇ؛ JSON دا پۈتۈن سانلار، ئۈزۈك نومۇرلار ۋە بولۇش-بولماس قىممەتلەر ئۆزىنىڭ تۇغما تىپىنى ساقلاپ قالىدۇ، قالغان بارلىق قىممەتلەر بولسا تېكىست شەكلىدە چىقىرىلىدۇ.
- مۇلازىمەت تەرەپى `42501` نى قايتۇرغاندا، جەريان نۆل بولمىغان چىقىش كودى بىلەن توختايدۇ ۋە ئەمەلىي ھەرىكەتكە يېتەرلىك HINT نى چاپلايدۇ.

## قۇرۇش ۋە يۈرگۈزۈش

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

شۇنداقلا بىۋاسىتە يۈرگۈزۈشكە بولىدۇ:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## ئومۇمىي تاللاشلار

| تاللاش | چۈشەندۈرۈش |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd ئادرېسى، كۆڭۈلدىكى قىممەت `127.0.0.1` |
| `--port <PORT>` | پورت، كۆڭۈلدىكى قىممەت `5432` |
| `--user <USER>` | كىرىش رولى، `role@org` شەكلىدە يېزىلىدۇ |
| `--password <PASSWORD>` | پارول؛ كۆرسىتىلمىسە، `PGPASSWORD` دىن ئوقۇلىدۇ |
| `--database <DATABASE>` | نىشان ئۇچۇر ئامبىرى |
| `--org <ORG>` | سېسسىيە ئۇيۇشمىسى؛ `role@org` دىكى ئۇيۇشمىدىن يۇقىرى ئالدىنقىلىققا ئىگە |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace ئالدىقى، كۆڭۈلدىكى قىممەت `anydb` |
| `--pd <PD>` | PD HTTP ئادرېسى، كۆڭۈلدىكى قىممەت `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | `sslmode` نى نەزەرگە ئالماي، ئوچۇق ماتېرىيالنى زورلاپ ئىشلىتىدۇ |
| `--format <FORMAT>` | `table`, `json`, `csv`; كۆڭۈلدىكى تاللاش `table` |
| `--config <PATH>` | `.nt` كونفىگۇراتسىيە فىلىنى ئوقۇيدۇ |

ئاشكارا بەلگىلەنگەن `--keyspace-prefix` anydbd غا `keyspace` قوزغىلىش پارامېتىرى سۈپىتىدە يوللىنىدۇ ھەمدە شۇنىڭ بىلەن بىر ۋاقىتتا `keyspace` / `doctor` تارماق بۇيرۇقلىرى تەرىپىدىن PD API v2 غا كىرىش ئۈچۈن ئىشلىتىلىدۇ.

كىرىش يوللاش `pg/server` بىلەن بىردەك:

1. `--org`، `org` قوزغىلىش پارامېتىرى ۋە `options=-c org=...` ئارقىلىق يوللىنىدۇ.
2. `--user role@org` مۇرەككەپ رول نامىنى بىۋاسىتە مۇلازىمەتكە يوللاپ، ئۇنى ھەل قىلدۇرىدۇ.
3. TLS SNI `--host` نى ئىشلىتىدۇ؛ گۇۋاھنامە `<org>.domain` قائىدىسىنى ئۆزگەرتسە، مۇلازىمەت ئەڭ سول تەرەپتىكى بەلگىدىن org نى ھەل قىلىدۇ.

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

`default_org_timeout` پەقەت `org create` / `org set-timeout` دا ۋاقىت چەكلىمىسى پارامېتىرلىرى ئاشكارا بەلگىلەنمىگەندىلا `statement_timeout` ئۈچۈن زاپاس قىممەت بولۇپ ھېسابلىنىدۇ. CLI ھېچقانداق ئومۇمىي قاتتىق چەك قويمايدۇ؛ ئەمەلىي چەك org، ئامبار، رول ۋە سېسسىيە قاتلاملىرىدىكى نۆل بولمىغان ئەڭ كىچىك قىممەتتۇر.

## تارماق بۇيرۇقلىرى

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` نى تەكرار ئىشلىتىشكە بولىدۇ. ئۆزئارا ئالاقە ھالىتىدە بايانلار `;` بىلەن تۈگەيدۇ، `\q`، `quit` ياكى `exit` بولسا سېسسىيەنى ئاخىرلاشتۇرىدۇ. `RowDescription` ۋە `DataRow` پروتوكول قاتلىمى تەرىپىدىن بىۋاسىتە تەھلىل قىلىنىدۇ؛ جەدۋەل ھالىتى ئىستون كەڭلىكلىرىنى ھېسابلاش ئۈچۈن قۇرلارنى توپلايدۇ؛ CSV / JSON مۇ قوللىنىلىدۇ.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` كۆڭۈلدىكى ھالەتتە پەقەت يۈكلەشنىلا ئىجرا قىلىدۇ؛ ئەگەر كۇنچەڭ يوق بولسا، `--auto-create` نى قوشۇپ، `POST /pd/api/v2/keyspaces` سورىقىنى يوللاڭ. `state` ھالەت `ENABLED` بولمىسا نۆلدىن پەرقلىق چىقىش كودىنى قايتۇرىدۇ.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` ھازىرقى سېسسىيەدە `SET anydb.org` نى ئىجرا قىلىدۇ ۋە جەريان تۈگىگەندىن كېيىن ساقلىنىپ قالمىيدۇ؛ كېيىنكى بۇيرۇقلاردا `--org acme` نى ئېنىق ھالدا ئۆتكۈزۈش كېرەك.

Timeout پارامېتىرلىرى `ms`، `s`، `m`، `h` ۋە `d` سۇفىكسلىرىنى قوللايدۇ ھەمدە `CREATE ORG ... WITH (...)` ياكى `ALTER ORG ... SET (...)` نى ھاسىل قىلىدۇ.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ھازىرقى org چېكىدىن ئېشىپ كەتسە ياكى org ئىچىدىكى چېكنى `0` قىلىپ بەلگىلىسە، مۇلازىمېتىر `42501` قايتۇرىدۇ؛ CLI بۇنى ئۆزگەرتىلمەي كۆرسىتىپ، قىممەتنى تۆۋەنلىتىشنى ياكى `OrgAdmin` بىلەن ئالاقىلىشىشنى تەۋسىيە قىلىدۇ. `RESET` بالىلار قاتلىمىنىڭ org چېكىنى قايتىدىن مىراس ئېلىشىنى كەلتۈرۈپ چىقىرىدۇ.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Roleلار `SYS_META_ROLE` دا (فىزىكىلىق جەدۋەل 14) ساقلىنىدۇ ۋە org بويىچە ئايرىلىدۇ؛ ئوخشاش ئىسىمگە ئىگە role باشقا orgلاردا كۆرۈنمەيدۇ. `--conn-limit` ۋە timeout چېكلىرىمۇ org چېكى بويىچە چەكلەنىدۇ.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` ئاچقۇچ توپلىمى بويىچە پاجىرلاشنى `ORDER BY <pk>` ئارقىلىق ئىجرا قىلىدۇ (`WHERE (pk...) > (last_pk...)`) ۋە 256 بىتلىق مۇقىم XOF خاشىنى (`ihash`) قۇر بويىچە ئېقىملىق ھېسابلاپ، O(1) خاتىرە ئىشلىتىدۇ. ھەر بىر بۆلەكتە قۇر سانى ۋە خاش سېلىشتۇرۇلىدۇ؛ تۇنجى پەرق بايقالغاندا، تەكشۈرۈلگەن قۇر سانى چىقىرىلىپ، نۆلدىن پەرقلىق چىقىش كودى قايتۇرۇلىدۇ. `--sslmode` / `--no-tls` ھەر ئىككى ئۇچقا بىرلا ۋاقىتتا قوللىنىلىدۇ.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` ۋە `pg_billing_usage_daily` گە قارىتا پەقەت ئوقۇش سوراشلىرى. `export` ئومۇمىي فورمات `table` بولغاندا ئاپتوماتىك ھالدا CSV غا قايتىدۇ؛ JSON شەكلىدە ئېكسپورت قىلىش ئۈچۈن `--format json` نى ئىشلىتىڭ.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

PD نۇسخىسى، API v2 keyspace ھالىتى، Region سانى، Store تىزىملىكى (PD تەمىنلىگەن بولسا `slow_score` نىمۇ ئۆز ئىچىگە ئالىدۇ) ۋە PostgreSQL پورتىدا تېكىست شەكلىدىكى ئۇلىنىش ھالىتى بىلەن `SSLRequest` ئىنكاسىنى تەرتىپ بويىچە تەكشۈرىدۇ. PD، TiKV (Region سانى ياكى Store ھالىتى) ياكى PostgreSQL سىناقلىرى مەغلۇپ بولسا، ياكى keyspace يوق ياكى ئېتىلغان بولسا، Store توردا بولمىسا ياكى tombstoned ھالەتتە بولسا، ياكى `slow_score` 1 دىن ئېشىپ كەتسە، نۆل بولمىغان چىقىش كودى قايتۇرۇلىدۇ؛ پۈتكۈل دىئاگنوستىكىلىق نەتىجە يەنىلا چىقىرىلىدۇ.

## TLS ئىزاھاتلىرى

- `disable`: پەقەت تېكىست شەكلىدىكى `StartupMessage` نىلا ئەۋەتىدۇ.
- `allow`: ئالدى بىلەن تېكىست شەكلىدىكى `StartupMessage` نى ئەۋەتىدۇ؛ ئەگەر مۇلازىمېتىر رەت قىلسا (مەسىلەن، `28000`)، قايتا ئۇلىنىپ `SSLRequest` ئارقىلىق TLS غا يېڭىلايدۇ. libpq بىلەن بىردەك.
- `prefer`: ئالدى بىلەن `SSLRequest` نى ئەۋەتىدۇ؛ مۇلازىمېتىر قوبۇل قىلسا TLS غا يېڭىلايدۇ، رەت قىلسا ياكى قوللىشىش مەغلۇپ بولسا تېكىست شەكلىگە قايتىدۇ.
- `require`: TLS يېڭىلىشى مۇقەررەر، ئەمما گۇۋاھنامە تەكشۈرۈلمەيدۇ (libpq مەنىسى بىلەن بىردەك).
- `verify-ca`: گۇۋاھنامە زەنجىرىنى تەكشۈرىدۇ، ئەمما ئىسىم نامىنى تەكشۈرمەيدۇ؛ `verify-full`: زەنجىر ۋە ئىسىم نامىنىڭ ھەر ئىككىسىنى تەكشۈرىدۇ. يىلتىز گۇۋاھنامىسى ئالدى بىلەن `SSL_CERT_FILE` دىن ئوقۇلىدۇ؛ بولمىسا، ئادەتتىكى سىستېما توپلاملىرى (Debian، RHEL، Alpine ۋە باشقا يوللار) تەرتىپ بويىچە سىنىلىدۇ، ئاخىرىدا `SSL_CERT_DIR` قىسقۇچىغا تايىنىدۇ.

## مەلۇم چەكلىمىلەر

- `repl slot-status` نەتىجىسىدە `pg_replication_slots` دىن ئېلىنغان خام LSN چىقىرىلىدۇ؛ `pgoutput` ۋە TiKV نىڭ `ResolvedTs` ئۈچۈن ئۇچتىن-ئۇچقا كېچىكىش ۋاقتى TiKV/CDC مەشغۇلات سىستېمىسىغا بىۋاسىتە ئۇلىنىشنى تەلەپ قىلىدۇ، بۇ CLI بولسا بۇنداق ئۇلىنىشنى قۇرمايدۇ.
- `doctor` PD، keyspace، ئومۇمىي Region سانى، Store سەلامەتلىكى (PD تەمىنلىگەن `slow_score` نىمۇ ئۆز ئىچىگە ئالىدۇ) ۋە PG پورتىغا يېتىشچانلىقنى دوكلات قىلىدۇ؛ ھەر بىر جەدۋەلنىڭ Region تارقالمىسى ۋە قىزىق نۇقتا بايقاشى ئۈچۈن قوشۇمچە PD ستاتىستىكا ئارايۈزلىرى كېرەك.

## سىناقلىر

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

سىناق قاپلىمىسى:

- `clap_args` ئايرىپ ئوقۇش، `serde_nt` تەڭشەك ئالدىنقىلىقى، `--sslmode` / `--no-tls` ۋە `role@org` نىشان فورماتلاشتۇرۇش.
- SQL ھاسىل قىلىش، ۋاقىت داۋاملىقىنى ئايرىپ ئوقۇش، JSON/CSV فورماتلاشتۇرۇش ۋە ھاش بۆلەكلىگەن لوگىكا.
- `pg/net` ئاڭلىغۇچىسى ئاساسىدا ياسالغان يېنىك كۆچۈرمىچى PG Wire مۇلازىمېتىرى: تېكىست شەكلىدىكى ۋە SCRAM-SHA-256 كىرىش سىنىقى، `shell -c`، `billing current`، `org create` DDL ئۆتكۈزۈش تەكشۈرۈشى ۋە `42501` ئۆتكۈزۈش.
- `sslmode=allow` تېكىست شەكلىدىكى ئۇلىنىش `28000` بىلەن رەت قىلىنغاندىن كېيىن قايتا ئۇلىنىپ TLS غا يېڭىلىنىدۇ؛ `hash_page` خاتالىقىدىن كېيىنمۇ ئۇلىنىشنى قايتا ئىشلىتىشكە بولىدۇ.
- PD ۋە PG ئۇچ نۇقتىلىرىنى تەقلىد قىلىپ، Store ئوفلاين ياكى يۈكلىنىپ كەتكەندە، Region سانى يوق قالغاندا، ياكى تەلەپ قىلىنغان TLS رەت قىلىنغاندا `doctor` نىڭ نۆلدىن پەرقلىق چىقىش كودى قايتۇرىدىغانلىقىنى تەكشۈرىدۇ.

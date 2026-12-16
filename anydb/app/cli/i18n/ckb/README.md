# anydb_cli

`anydb` خاڵی دەستپێکی یەکگرتووی هێڵی فەرمانە بۆ anydb: هەم کڕایەنتێکی کارلێکیی پاک-ڕاستە بۆ PostgreSQL v3ـە و هەم ئامرازی یەک‌وێستگەیەکی کارگێڕی بۆ ڕێکخراوەکان، داتابەیسەکان، ڕۆڵەکان، دووبارەکردنەوە و هەژمارکردن. ناوی باینەری `anydb`ـە، ناوی کڕێتەکە `anydb_cli`ـە، و بە ئەنقەست پشت بە `app/embed` بەستنێتەوە ناخواتێت بۆئەوەی بتوانرێت بە شێوەی هاوتەریب لەگەڵ ئەنژینی جێگیرکراو دروست بکرێت.

چینی پرۆتۆکۆل ڕاستەوخۆ چوارچێوەبەندی و گواستنەوەی TLS لە [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) و هەروەها پاکێتەکانی دەستپێکردن، SCRAM-SHA-256، `RowDescription` و کۆدکردن/کۆدشکاندنی `DataRow` لە [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) دووبارە بەکار دەهێنێت. فەرمانەکانی کیسپەیس و پشکنینی تەندروستی لە ڕێگەی PD HTTP API v2ـەوە بەردەستن و پێویستیان بە دەستپێکردنی ڕان‌تایمی کڕایەنتی TiKV نییە.

## تایبەتمەندییەکان

- لەسەر ڕان‌تایمێکی `hio`ـی تاک‌کۆر، پەیوەندییەکان، TLS و داواکارییەکانی PD HTTP هەموویان لەسەر هەمان کۆر جێبەجێ دەکرێن، و هیچ دۆخێکی هاوبەش لە نێوان تڕێدەکاندا نییە.
- `clap_args` شیکردنەوەی هێڵی فەرمان جێبەجێ دەکات و پشتگیری لە `--version` / `--help`ـی خۆکار دەکات؛ هەر ژێرفەرمانێک لاپەڕەی یارمەتییەکی تایبەتی خۆی هەیە.
- `serde_nt` ڕێکخستنی NestedText دەخوێنێتەوە؛ پێشەنگی بە شێوەیەکی جێگیر وایە: هێڵی فەرمان > گۆڕاوە ژینگەییەکان > `.nt` > بەها بنەڕەتییەکان.
- ناسنامەپشکنین پشتگیری لە دەقی ڕوون، MD5 و SCRAM-SHA-256 (RFC 5802 / 7677) دەکات.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` سەلامەتیی گواستنەوە کۆنترۆڵ دەکەن؛ `--no-tls` بەرزترین پێشەنگی هەیە.
- ئەنجامەکان بە شێوەیەکی یەکێخراو وەک خشتەی ڕیزکراو، CSV یان JSON دەردەخرێن؛ لە JSONـدا، ژمارە تەواوەکان، ژمارە خاڵ‌لێخوڕەکان و بۆلیەنەکان جۆری بنەڕەتیی خۆیان دەپارێزن، لە کاتێکدا هەموو بەهاکانی دیکە وەک زنجیرە دەردەخرێن.
- کاتێک `42501` لەلایەن سێرڤەرەوە دەگەڕێندرێتەوە، پرۆسەکە بە کۆدی نەسفرۆزەوە دێتە دەرەوە و HINTـێکی کردارپذیر چاپ دەکات.

## دروستکردن و ڕاکردن

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

هەروەها دەتوانیت ڕاستەوخۆ بیڕوێنیت:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## هەڵبژاردە گشتییەکان

| هەڵبژاردە | وەسف |
| --- | --- |
| `--host <HOST>` | ناونیشانی PostgreSQL / anydbd، بەهاى بنەڕەتی `127.0.0.1` |
| `--port <PORT>` | پۆرت، بەهاى بنەڕەتی `5432` |
| `--user <USER>` | ڕۆڵی چوونەژوورەوە، کە دەتوانرێت بە شێوەی `role@org` بنووسرێت |
| `--password <PASSWORD>` | وشەی نهێنی؛ ئەگەر نەدرێت، `PGPASSWORD` دەخوێنێتەوە |
| `--database <DATABASE>` | داتابەیسە ئامانجەکە |
| `--org <ORG>` | ڕێکخراوی دانیشتن؛ پێشەنگی لەسەر ڕێکخراوی ناو `role@org` هەیە |
| `--keyspace-prefix <PREFIX>` | پێشگرەی کیسپەیس بۆ API v2، بەهاى بنەڕەتی `anydb` |
| `--pd <PD>` | ناونیشانی PD HTTP، بەهاى بنەڕەتی `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | پەیوەندیی دەقە سادە زۆرەملێ دەکات و `sslmode` پشتگوێ دەخات |
| `--format <FORMAT>` | `table`, `json`, `csv`؛ پێشوەخت `table` |
| `--config <PATH>` | فایلێکی ڕێکخستنی `.nt` دەخوێنێتەوە |

ئەگەر `--keyspace-prefix` بە ڕوونی دابین بکرێت، وەک پارامەتری دەستپێکردنی `keyspace` بۆ anydbd دەنێردرێت و لە هەمان کاتدا لەلایەن فەرمانە لاوەکییەکانی `keyspace` / `doctor`ەوە بۆ دەستگەیشتن بە PD API v2 بەکار دێت.

ڕێنوێنیی چوونەژوورەوە لەگەڵ `pg/server` هاوتەریبە:

1. `--org` لە ڕێگەی پارامەتری دەستپێکردنی `org` و `options=-c org=...`ەوە دەگوازرێتەوە.
2. `--user role@org` ناوی ڕۆڵی پێکەوە پێکهاتوو ڕاستەوخۆ بۆ سێرڤەر دەنێرێت بۆ چارەسەرکردن.
3. TLS SNI لە `--host` بەکار دەهێنێت؛ کاتێک بڕوانامەیەک ڕێسای `<org>.domain` جێگرتەوە، سێرڤەرەکە orgەکە لە چەپترین نیشانەکەوە دیاری دەکات.

## فایلەکانی ڕێکخستن

نموونەی ڕێکخستنی NestedText:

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

`default_org_timeout` تەنها وەک جێگرەوەی `statement_timeout` کار دەکات کاتێک هیچ پارامەترێکی کاتی چاوەڕوانی بە ڕوونی لە `org create` / `org set-timeout`دا دیاری نەکراوە. CLI هیچ سنوورێکی گشتی و ڕەق دانادەنێت؛ سنووری کاریگەر کەمترین بەهای نە-سفری لە نێوان چینەکانی org، داتابەیس، ڕۆڵ و دانوستاندندا دەبێت.

## فەرمانە لاوەکییەکان

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` دەکرێت چەند جار دووبارە بکرێتەوە. لە دۆخی کارلێکدا، جەملەکان بە `;` کۆتایی دێن و `\q`، `quit` یان `exit` دانوستاندنەکە کۆتایی پێ دەهێنن. `RowDescription` و `DataRow` ڕاستەوخۆ لەلایەن چینەی پرۆتۆکۆلەوە شیکاری دەکرێن؛ دۆخی جدول ڕیزەکان کۆدەکاتەوە بۆ هەژمارکردنی پانیی ستوونەکان؛ CSV / JSONیش پشتگیری دەکرێن.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` بە شێوەی پێشوەختە تەنها بارکردن ئەنجام دەدات؛ ئەگەر keyspaceەکە نەبوو، `--auto-create` زیاد بکە بۆ ناردنی داواکاریی `POST /pd/api/v2/keyspaces`. `state` کاتێک کۆدی دەرچوونی نە-سفر دەگەڕێنێتەوە کە دۆخەکە `ENABLED` نەبێت.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` فەرمانی `SET anydb.org` لە دانوستاندنی ئێستادا جێبەجێ دەکات و دوای دەرچوونی پرۆسەکە بەردەوام نابێت؛ فەرمانەکانی دواتر دەبێت بە ڕوونی `--org acme` بگوازێنەوە.

پارامەتەرەکانی کاتی چاوەڕوانی پشتگیری لە پاشگرەکانی `ms`، `s`، `m`، `h` و `d` دەکەن و `CREATE ORG ... WITH (...)` یان `ALTER ORG ... SET (...)` دروست دەکەن.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

کاتێک `SET` لە سنووری ئێستای org تێدەپەڕێت یان سنووری ناو-ڕێکخرا بە `0` دادەنێت، سێرڤەر کۆدی `42501` دەگەڕێنێتەوە؛ CLI ئەو کۆدە وەک خۆی پیشان دەدات و پێشنیار دەکات بەهاکە کەم بکرێتەوە یان پەیوەندی بە `OrgAdmin` بکرێت. `RESET` وای دەکات لایەنی منداڵ سنووری ڕێکخراو دووبارە وەرگرێتەوە.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ڕۆڵەکان لە `SYS_META_ROLE` (خشتەی فیزیکی 14) هەڵدەگیرێن و بە ڕێکخراوەکان لێک جیا دەکرێنەوە؛ ڕۆڵێک بە هەمان ناو لە ڕێکخراوەکانی دیکەدا بینراو نییە. `--conn-limit` و سنوورەکانی کاتی چاوەڕوانیش بە هەمان شێوە بە سنووری سەرەوەی ڕێکخراوە کۆنترۆڵ دەکرێن.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` بە `ORDER BY <pk>` پەڕەپەڕەکردنی کۆمەڵەی کلیلەکان ئەنجام دەدات (`WHERE (pk...) > (last_pk...)`) و بە شێوەی ڕەوتی ڕیز بە ڕیز، بە بیرکردنەوەی O(1)، ڕەوتێکی هاشی دیاریکراوی XOFی 256-بیت (`ihash`) دروست دەکات. هەر بلۆکێک ژمارەی ڕیزەکان و هاشەکە بەراورد دەکات؛ یەکەم جیاوازی ژمارەی ڕیزە پشتڕاستکراوەکان دەردەخات و کۆدی دەرچوونی جیاواز لە سفر دەگەڕێنێتەوە. `--sslmode` / `--no-tls` لە هەردوو کۆتاییدا بە یەک کات کاریگەرن.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

پرسیارە تەنها-خوێندنەوەکان لەسەر `pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` و `pg_billing_usage_daily` ئەنجام دەدرێن. `export` کاتێک شێوازی گشتی `table` بێت، بە شێوەی خۆکار دەگەڕێتەوە بۆ CSV؛ بۆ هەناردەکردن بە JSON، `--format json` بەکاربهێنە.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

بە شێوەیەکی زنجیرەیی وەشانی PD، دۆخی keyspaceی API v2، ژمارەی Region، لیستی Store (لەگەڵ `slow_score` ئەگەر PD دابین بکات)، پەیوەندیی plaintext و وەڵامی `SSLRequest` لەسەر پۆرتی PostgreSQL دەپشکنێت. کاتێک PD، TiKV (ژمارەی Region یان دۆخی Store)، یان پشکنینەکانی PostgreSQL شکست بخورن، یان کاتێک keyspaceێک ون یان نەچالاک بێت، Storeێک ئۆفلاین یان tombstoned بێت، یان `slow_score` لە 1 زیاتر بێت، کۆدی دەرچوونی نەسفرۆکەگەڕێندرێتەوە؛ هەموو دەرئەنجامی دیئاگنۆستیک هێشتا بەرهەم دەهێنرێت.

## تێبینییەکانی TLS

- `disable`: تەنها `StartupMessage`ێکی plaintext دەنێرێت.
- `allow`: سەرەتا `StartupMessage`ێکی plaintext دەنێرێت؛ ئەگەر سێرڤەر ڕەتی بکاتەوە (بۆ نموونە، `28000`)، دووبارە پەیوەندی دەکات و لە ڕێگەی `SSLRequest`ەوە بەرەو TLS بەرز دەبێتەوە. لەگەڵ libpq هاوتایە.
- `prefer`: سەرەتا `SSLRequest` دەنێرێت؛ ئەگەر سێرڤەر قبوڵی بکات بەرەو TLS بەرز دەبێتەوە، ئەگەر ڕەت بکرێتەوە یان پێکەوەگەیشتنەکە شکست بخوات، دەگەڕێتەوە بۆ plaintext.
- `require`: بەرزکردنەوە بۆ TLS پێویستە، بەڵام سەلمێندراوەکە پشتڕاست ناکرێتەوە (لەگەڵ مانای libpq هاوتایە).
- `verify-ca`: زنجیرەی سەلمێندراوەکە پشتڕاست دەکاتەوە، بەڵام ناوی هۆستەکە نەخۆ؛ `verify-full`: هەردوو زنجیرە و ناوی هۆست پشتڕاست دەکاتەوە. سەلمێندراوەی ڕەسەن سەرەتا لە `SSL_CERT_FILE` دەخوێندرێتەوە؛ ئەگەر نەبوو، پاکێجە سیستەمی باوەکان (Debian، RHEL، Alpine و ڕێڕەوەکانی دیکە) بە زنجیرە دەپشکنرێن، و لە کۆتاییدا بەرەو دایرێکتۆری `SSL_CERT_DIR` دەگەڕێتەوە.

## سنووردارییە ناسراوەکان

- `repl slot-status` LSNی ڕاستەوخۆ لە `pg_replication_slots` دەردەخات؛ درەنگی کۆتایی-بە-کۆتایی بۆ `pgoutput` و `ResolvedTs`ی TiKV پەیوەندییەکی ڕاستەوخۆ بە ڕان‌تایمی TiKV/CDC پێویستە، کە ئەم CLIیە دروستی ناکات.
- `doctor` دۆخی PD، keyspace، کۆی ژمارەی Region، تەندروستیی Store (لەگەڵ `slow_score`ی PD دەرکراو) و گەیشتنپێکردنی پۆرتی PG ڕاپۆرت دەکات؛ دابەشبوونی Region بۆ هەر جدولێک و دۆزینەوەی خاڵە گەرمەکان پێویستیان بە ڕووکارە ئامارییە زیادەکانی PD هەیە.

## تاقیکردنەوەکان

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

پۆششی تاقیکردنەوە:

- شیکردنەوەی `clap_args`، پێشینەی ڕێکخستنی `serde_nt`، `--sslmode` / `--no-tls`، و شێوەدانانی ئامانجی `role@org`.
- دروستکردنی SQL، شیکردنەوەی ماوە، شێوەدانی JSON/CSV، و لۆجیکی پارچەکردنی هاش.
- وەڵامدەرێکی سووک و ساختەی PG Wire کە لەسەر گوێگرێکی `pg/net` دروست کراوە: پشتڕاستکردنەوەی plaintext و SCRAM-SHA-256، `shell -c`، پشتڕاستکردنەوەی DDL بۆ `billing current` و `org create`، و پاس‌تراکی `42501`.
- `sslmode=allow` دوای ڕەتکردنەوەی plaintext بە کۆدی `28000` دووبارە پەیوەندی دەکات و بەرەو TLS بەرز دەبێتەوە؛ پەیوەندییەکە دوای هەڵەی `hash_page` هێشتا دەتوانرێت دووبارە بەکاربهێنرێت.
- شبیهەتسازی PD و PG endpoints دەکات بۆ پشتڕاستکردنەوەی ئەوەی کە `doctor` کۆدێکی دەرچوونی ناسفری دەگەڕێنێتەوە کاتێک Storeێک ئۆفلاینە یان بارکراوە، ژمارەی Regionەکان نەبووە، یان TLSی پێویست ڕەتکراوەتەوە.

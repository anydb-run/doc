# anydb_cli

`anydb` دەرگای یەکگرتوو بۆ ڕیزەی فەرمانە بۆ anydb: لە یەک لایەوە کلاینتی کاربەدەستی خاوێنی Rust بۆ PostgreSQL v3ە، لەو لایەشەوە ئامێرێکی فراوانی کارپێکردنە بۆ ڕێکخراو، ڤەیتەیبیس، ڕۆڵ، ڕەپڵیکەکردن و ڕێژەکردن. فایلە دووانیەکە بە `anydb` ناوبرێت، crate بە `anydb_cli` ناوبرێت، و بە ئامانجی نەهێنانی پشتگیری `app/embed`، بۆ ئەوەی بتوانێت بە هاوبەشی لەگەڵ ئینجینی تەرینکراو دروست بکرێت.

ڕەوێخی ڕووکار بە ڕاستەوخۆیی لە [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) دا ڕێکخستنی فرەی و گەیاندنی TLS ڕەوانە دەکاتەوە، هەروەها لە [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) دا پاکێتی دەستپێکردن، SCRAM-SHA-256، کۆدکردن/دیکۆدکردنی `RowDescription` و `DataRow`. کلیپاس و فەرمانی پشکی تەندروستی بە PD HTTP API v2 گەیشتوون، پێویستی چالاککردنی ڕانتایمی کلاینتی TiKV نییە.

## تایبەتمەندییەکان

- لە ژووری ڕانتایمی ڕەگی `hio`-ی، پەیوەندی، TLS و داواکارییەکانی PD HTTP هەموو لە سەری ڕەگی ئێستادا کار دەکرێنەوە، ڕەویشەکان ڕووکاری هاوبەشی نین.
- `clap_args` شیکردنەوەی ڕیزەی ڕیزەفەرمان دەکات و پشتگیری دابەشکردنی خۆکارانەی `--version` / `--help` هەیە؛ هەر فەرمانە ژێرخۆڕکەرەکە پەڕەیەکی یارمەتییەکی جیاواز هەیە.
- `serde_nt` بۆ خوێندنەوەی ڕێکخستنی NestedText بەکاردێت؛ دۆستپێکەوتی هەمیشەییە: ڕیزەی ڕیزەفەرمان > گەڕانەوەی ژینگە > فایلەکی `.nt` > بەهای بنچینەیی.
- پیمەندپێدان پشتگیری نوسراوی ڕاستەوخۆ، MD5 و SCRAM-SHA-256 (RFC 5802 / 7677) هەیە.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` بۆ کۆنترۆڵکردنی سەلامەتی گەیاندن بەکاردێن؛ لە نێویاندا `--no-tls` زۆرترین دۆستپێکەوتی هەیە.
- ئەنجامەکان بە شێوەیەکی یەکگرتوو وەک خشتەی هاوڕێک، CSV یان JSON دەر دەکرێن؛ لە JSON-دا، ژمارەی تەواو، ژمارەی فڵۆت و ڕەوانە بنەرەتییەکان جۆری بنەرەتیی خۆیان دەپارێزن، هەموو بەهای تر بە شێوەی ستینگ دەر دەکرێن.
- کاتێک سێرفەر `42501` دەگەڕێنێتەوە، پرۆسە بە کۆدی تەواوبوونی نە-سەرۆ تەواو دەبێت، و ئاماژەیەکی HINTی جێبەجێکراو چاپ دەکرێت.

## دروستکردن و ڕاکردن

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

تۆش دەتوانیت ڕاستەوخۆ جێبەجێی بکەیت:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## هەڵبژاردە گشتییەکان

| هەڵبژاردە | وەسف |
| --- | --- |
| `--host <HOST>` | ناونیشانی PostgreSQL / anydbd، بەهاى بنەڕەتی `127.0.0.1` |
| `--port <PORT>` | پۆرت، بەهاى بنەڕەتی `5432` |
| `--user <USER>` | ڕۆڵی چوونەژوورەوە، بە شێوەی `role@org` نووسراو |
| `--password <PASSWORD>` | وشەی نهێنی؛ ئەگەر دابەش نەکرێت، لە `PGPASSWORD` دەخوێنرێتەوە |
| `--database <DATABASE>` | داتابەیسە ئامانجەکە |
| `--org <ORG>` | ڕێکخراوی سێشن؛ دۆستپێکەوتییەکی بەرزتر لە ڕێکخراوەکی `role@org` هەیە |
| `--keyspace-prefix <PREFIX>` | پێشکەوتنی کلیپاسی API v2، بنچینەیی `anydb` |
| `--pd <PD>` | ناونیشانی PD HTTP، بەهاى بنەڕەتی `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ڕاستەوخۆی بەکارهێنانی گەیاندنی ڕاستەوخۆ، تێپەڕاندنی `sslmode` |
| `--format <FORMAT>` | `table`، `json`، `csv`؛ بنچینەیی `table` |
| `--config <PATH>` | فایلێکی ڕێکخستنی `.nt` دەخوێنێتەوە |

`--keyspace-prefix`ی ڕووندابەزێنراو وەک پارامەتری دەستپێکردنی `keyspace` بۆ anydbd دەڕوات، هەروەها بۆ فەرمانە ژێرخۆڕکەرەکانی `keyspace` / `doctor` بۆ گەیشتن بە PD API v2 بەکاردێت.

ڕێڕەوی چوونەژوورەوە لەگەڵ `pg/server` یەکسانە:

1. `--org` بە پارامەتری دەستپێکردنی `org` و `options=-c org=...` دەڕوات.
2. `--user role@org` ناوی ڕۆڵی پێکەوەی ڕاستەوخۆ بۆ سێرفەر دەنێرێت بۆ شیکردنەوە.
3. TLS SNI لە `--host` بەکاردێت؛ کاتێک گەرانتی لەسەر `<org>.domain` ڕەوانە بکات، سێرفەر ڕێکخراوەکی org لە لەبڵی چەپترین دەکێشێتەوە.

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

`default_org_timeout` تەنیا کاتێک لە `org create` / `org set-timeout`-دا پارامەتری کاتەمۆچە بە ڕوونی دیاری نەکرابێت، وەک بەهای هەڵگیراوی `statement_timeout` بەکاردێت. CLI سنووری سەربەخۆی گشتی نییە؛ سنووری ڕەوانەی ڕاستەوخۆکە کەمترین بەهای نە-سەرۆ لە هەر ڕەوێخێکی org، ڤەیتەیبیس، ڕۆڵ و سێشنیە.

## فەرمانە لاوەکییەکان

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` دەتوانرێت ڕەوانە بکرێتەوە. لە دۆخی کاربەدەستیدا، جملەکان بە `;` تەواو دەبن، `\q`، `quit` یان `exit` دەتوانن سێشنی تەواو بکەن. `RowDescription` و `DataRow` لەلایەن ڕەوێخی ڕووکار ڕاستەوخۆ شیکردنەوە دەکرێن؛ دۆخی خشتە ڕیزی هەردێن کۆدەکاتەوە بۆ ڕیکلامکردنی پانی ستوونەکان؛ ڕێکخستنی CSV / JSON هەروەها پشتگیریکراوە.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` بە بنچینەیی تەنیا کارەگێڕانی بارکردن جێبەجێ دەکات؛ ئەگەر کلیپاس ڕەوانە نەبوو، دەتوانرێت `--auto-create` زیاد بکرێت بۆ ئەوەی داواکارییەکی `POST /pd/api/v2/keyspaces` بنێرێت. کاتێک دۆخ `ENABLED` نەبوو، `state` کۆدی تەواوبوونی نە-سەرۆ دەگەڕێنێتەوە.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` لە سێشنی ئێستادا `SET anydb.org` جێبەجێ دەکات، بەڵام ئەم ڕێکخستنە دوای تەواوبوونی پرۆسە بەردەست نەماوە؛ فەرمانەکانی دواتر دەبێت ڕوون `--org acme` بنێرن.

پارامەتری کاتەمۆچە پشتگیری دەگەڵی `ms`، `s`، `m`، `h` و `d` هەیە، و `CREATE ORG ... WITH (...)` یان `ALTER ORG ... SET (...)` دروست دەکات.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

کاتێک `SET` سەر سنووری ڕێکخراوی ئێستای تێدەپەڕێت، یان سنووری ناوەوەی ڕێکخراو `0` دیاری بکات، سێرفەر `42501` دەگەڕێنێتەوە؛ CLI ئەم هەڵەیە بە ڕەوی ڕاستەوخۆ نمایش دەکات، و تەرخان دەکات بەهای کەمتر بکرێتەوە یان `OrgAdmin` پەیوەندیکردن بۆ. `RESET` ڕەوێخی ژێرخۆڕکەرەکانی ڕەوانە دەکاتەوە بۆ وەرگرتنی سنووری ڕێکخراو.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ڕۆڵەکان لە `SYS_META_ROLE` (خشتەی فیزیک 14) دا هەڵگیراون و بە ڕێکخراو جیاجیایان کراوە؛ ڕۆڵی ناوی یەکسان لە ڕێکخراوەکانی تر ڕەوانە نییە. `--conn-limit` و سنووری کاتەمۆچە هەروەها بە سنووری ڕێکخراو سنووردارن.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` بە `ORDER BY <pk>` (ئەمەش `WHERE (pk...) > (last_pk...)`-ە) پەڕکردنی کلیپاس جێبەجێ دەکات، بە بیرگەی O(1) ڕیز بە ڕیز بە شێوەی ڕەوت هەسکاری XOFی ڕەوانەی 256-بیتی (`ihash`) ڕیکلام دەکات. هەریەکەی بلۆک ژمارەی ڕیز و بەهای هەسکار دەرەنێتەوە؛ کاتێک سەرەتا جیاوازی دەرکەوێت، ژمارەی ڕیزە ڕەوتێنراوەکان دەر دەکرێن و کۆدی تەواوبوونی نە-سەرۆ دەگەڕێتەوە. `--sslmode` / `--no-tls` لە هەردوو لایان بەردەوام دەکرێن.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

پرسیارە خوێندنەوە-تەنهاکان بۆ `pg_stat_org_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` و `pg_billing_usage_daily`. کاتێک فۆرماتی گشتی `table` بێت، `export` بە شێوەی خۆکار دەگەڕێتەوە بۆ CSV؛ بە `--format json` دەتوانرێت بە JSON هەناردە بکرێت.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

بە ڕیز وەشانی ژیرە PD، دۆخی بۆشایی کلە API v2، ژمارەی Region، لیستی Store (ئەگەر PD `slow_score` دابین بکات، ئەویش پشکنین دەکرێت)، هەروەها پەیوەندیی دەقەڕوون و وەڵامی `SSLRequest` لە پۆرتی PostgreSQL پشکنین دەکرێت. کاتێک پشکنینی PD، TiKV (ژمارەی Region یان دۆخی Store) یان PostgreSQL شکست بهێنێت، یان بۆشایی کل نەبێت/ناچالاک کراوبێت، Store ئۆفلاین/تۆمبز کراوبێت، یان `slow_score` لە 1 زیاتر بێت، بەرنامەکە کۆدی دەرچوونی ناسفر دەگەڕێنێتەوە؛ بەڵام هەردەرچوونی تەواوی دیانۆستیک دروست دەکرێت.

## ڕوونکردنەوە پەیوەندیدار بە TLS

- `disable`: تەنها `StartupMessage`ی دەقەڕوون دەنێرێت.
- `allow`: سەرەتا `StartupMessage`ی دەقەڕوون دەنێرێت؛ ئەگەر سێرڤەر ڕەتی بکاتەوە (بۆ نموونە `28000` بگەڕێنێتەوە)، پەیوەندییەکە دووبارە دەست پێ دەکاتەوە و بە `SSLRequest` بەرەو TLS بەرز دەکرێتەوە. هەمان ڕەفتاری libpq.
- `prefer`: سەرەتا `SSLRequest` دەنێرێت؛ ئەگەر سێرڤەر قبوڵی بکات بەرەو TLS بەرز دەکرێتەوە، ئەگەر ڕەتی بکاتەوە یان دەستپێکردنی پەیوەندی شکست بهێنێت دەگەڕێتەوە بۆ پەیوەندیی دەقەڕوون.
- `require`: پێویستە TLS بەرز بکرێتەوە، بەڵام سەرتیفیکەتەکان پشتڕاست ناکرێنەوە (هاوواتای libpq).
- `verify-ca`: زنجیرەی گەڕانینەکان پشتڕاست دەکرێنەوە، بەڵام ناوی میزبان پشتڕاست ناکرێتەوە؛ `verify-full`: هەردووکی زنجیرەی گەڕانینەکان و ناوی میزبان پشتڕاست دەکرێنەوە. سەرەتا گەڕانینە ڕەسەنەکان لە `SSL_CERT_FILE` دەخرێنەوە؛ ئەگەر نەدۆزرێنەوە، بە ڕیز پاکێجە باوەکانی گەڕانینەی سیستەم (Debian، RHEL، Alpine و ڕێڕەوەکانی تر) تاقا دەکرێنەوە، و لە کۆتاییدا دەگەڕێنەوە بۆ دەرەی `SSL_CERT_DIR`.

## سنووردارییە ناسراوەکان

- `repl slot-status` ئەوە دەردەخەن کە LSNی ڕەسەن لە `pg_replication_slots` دایە؛ دواکەوتنی کۆتایی-بۆ-کۆتاییی `pgoutput` و `ResolvedTs`ی TiKV پێویستی بە پەیوەندیی ڕاستەوخۆ بە ڕووداوی TiKV/CDC هەیە، بەڵام ئەم CLIـە ئەم جۆرە پەیوەندییە دروست نەکردووە.
- `doctor` ڕاپۆرتی PD، بۆشایی کلیلەکان، کۆی گشتی Region، دۆخی تەندروستی Store (لەگەڵ `slow_score`ی پێشکەشکراو لەلایەن PD) و گەیشتنی پۆرتی PG دەداتەوە؛ دابەشبوونی Region لە ئاستی خشتە و دۆزینەوەی خاڵە گەرمەکان پێویستی بە ڕووکاری ئاماری PDی زیادە هەیە.

## تاقیکردنەوەکان

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

مەودای داپۆشینی تاقیکردنەوە:

- شیکردنەوەی `clap_args`، پێشینەی ڕێکخستنی `serde_nt`، `--sslmode` / `--no-tls` و شێوازی ئامانجی `role@org`.
- دروستکردنی SQL، شیکردنەوەی ماوە، فۆرماتکردنی JSON/CSV و لۆجیکی بلۆککردنی هەش.
- وەکڵێنەری وەڵامدەرەوەی سووکی PG Wire کە لەسەر بنەمای گوێگرەوەی `pg/net` دروست کراوە: پشتگیری لە پشتڕاستکردنەوەی
- `sslmode=allow` دوای ئەوەی پەیوەندیی ڕوون بەهۆی هەڵەی `28000` ڕەت کرایەوە، دووبارە پەیوەندی دەکات و بەرەو TLS نوێ دەکرێتەوە؛ هەروەها ئەگەر هەڵەی `hash_page` ڕوو بدات، پەیوەندییەک هێشتا دەکرێت دووبارە بەکاربهێنرێت.
- کۆتاییەکانی PD و PG شەبیه‌سازی بکە، بۆ دڵنیابوونەوەی ئەوەی `doctor` کاتێک Store ئۆفلاینە یان بارگرایی هەیە، ژمارەی Region نەنراوە، یان TLSی پێویست ڕەت کرابێتەوە، کۆدی دەرچوونی نەسەفەردەگەڕێتەوە.

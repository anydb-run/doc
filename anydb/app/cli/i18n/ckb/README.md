# anydb_cli

`anydb` خاڵی یەکگرتووی هێڵی فەرمانی anydb ـە: هەم کڕێنتێری کارلێکی PostgreSQL v3 ـە کە بە Rust ـی خاوێن جێبەجێ کراوە، هەمیش ئامرازی کارپێکردنی یەکجاری بۆ tenant، database، ڕۆڵ، replication و billing. ناوی binary ـەکە `anydb` و ناوی crate ـەکە `anydb_cli` ـە؛ بە ئەنقەست پشت بە `app/embed` نابەستێت، بۆیە دەتوانرێت لەگەڵ engine ـی embedded بە شێوەی هاوتەریب build بکرێت.

لایەنی protokۆل ڕاستەوخۆ چوارچێوەبەندی و گواستنەوەی TLS لە [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) و پاکێتی دەستپێکردن، SCRAM-SHA-256 و کۆدکردن و کۆدکردنەوەی `RowDescription` و `DataRow` لە [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) دووبارە بەکاردەهێنێت. keyspace و فەرمانەکانی پشکنین بە PD HTTP API v2 دەگەن، بێ ئەوەی پێویست بێت TiKV client runtime دەست پێ بکرێت.

## تایبەتمەندییەکان

- لە runtime ـی `hio` ـی یەک-core ـدا، پەیوەندی، TLS و داواکارییەکانی PD HTTP هەموویان لەسەر هەمان core جێبەجێ دەکرێن و هیچ دۆخێکی هاوبەش لەنێوان threads ـدا نییە.
- `clap_args` بەرپرسیارە لە شیکردنەوەی هێڵی فەرمان و پشتگیری لە `--version` / `--help` ـی خۆکار دەکات؛ هەر subcommand ـێک لاپەڕەی یارمەتیی سەربەخۆی هەیە.
- `serde_nt` ڕێکخستنی NestedText دەخوێنێتەوە؛ پلەبەندی جێگیرە: هێڵی فەرمان > گۆڕاوەکانی ژینگە > `.nt` > بەها بنەڕەتییەکان.
- پشتگیری لە authentication بە cleartext، MD5 و SCRAM-SHA-256 (RFC 5802 / 7677) دەکات.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` و `--no-tls` سەلامەتیی گواستنەوە کۆنترۆڵ دەکەن؛ `--no-tls` بەرزترین پلەبەندیی هەیە.
- ئەنجامەکان بە شێوەی یەکگرتوو وەک جدولی ڕێکخراو، CSV یان JSON دەردەچن؛ لە JSON ـدا integer، float و boolean جۆری ڕەسەنی خۆیان دەپارێزن، ئەوانەی تر وەک string دەردەچن.
- کاتێک `42501` لەلایەن server ـەوە دەگەڕێتەوە، پرۆسەکە بە کۆدی ناسفرۆکۆ دەردەچێت و HINT ـێکی کرداری چاپ دەکات.

## ساختن و ڕاکردن

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

دەتوانرێت ڕاستەوخۆیش ڕابکێشرێت:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## هەڵبژاردە گشتییەکان

| هەڵبژاردە | ڕوونکردنەوە |
| --- | --- |
| `--host <HOST>` | ناونیشانی PostgreSQL / anydbd، بنەڕەت `127.0.0.1` |
| `--port <PORT>` | پۆرت، بنەڕەت `5432` |
| `--user <USER>` | ڕۆڵی چوونەژوورەوە، دەتوانرێت بە شێوەی `role@tenant` بنووسرێت |
| `--password <PASSWORD>` | وشەی نهێنی؛ کاتێک نەدرابێت `PGPASSWORD` دەخوێنرێتەوە |
| `--database <DATABASE>` | database ـی ئامانج |
| `--tenant <TENANT>` | tenant ـی session؛ ئەرێنیشی بەسەر tenant ـی ناو `role@tenant` ـەوە هەیە |
| `--keyspace-prefix <PREFIX>` | پێشگری keyspace ـی API v2، بنەڕەت `anydb` |
| `--pd <PD>` | ناونیشانی PD HTTP، بنەڕەت `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`، `allow`، `prefer`، `require`، `verify-ca`، `verify-full` |
| `--no-tls` | بە زۆر cleartext، `sslmode` پشتگوێ بخە |
| `--format <FORMAT>` | `table`، `json`، `csv`، بنەڕەت `table` |
| `--config <PATH>` | فایلی ڕێکخستنی `.nt` بخوێنەوە |

`--keyspace-prefix` ـی بە ڕوونی دیاریکراو وەک پارامەتری دەستپێکردنی `keyspace` بۆ anydbd دەنێردرێت و هاوکات بۆ subcommand ـەکانی `keyspace` / `doctor` بۆ گەیشتن بە PD API v2 بەکاردەهێنرێت.

ڕێنوێنیی چوونەژوورەوە لەگەڵ `pg/server` هاوتەریبە:

1. `--tenant` لە ڕێگەی پارامەتری دەستپێکردنی `tenant` و `options=-c tenant=...` دەگوازرێتەوە.
2. `--user role@tenant` ناوی ڕۆڵی پێکەوەبەستراو ڕاستەوخۆ بۆ شیکردنەوە دەدات بە server.
3. TLS SNI لە `--host` بەکاردەهێنێت؛ کاتێک certificate ـەکان بەپێی ڕێککەوتنی `<tenant>.domain` داپۆشرێن، server tenant ـەکە بەپێی چەپترین تاگ دەستنیشان دەکات.

## فایلی ڕێکخستن

نموونەی ڕێکخستنی NestedText:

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

`default_tenant_timeout` تەنها کاتێک بەکاردێت وەک پشتوانەی `statement_timeout` کە `tenant create` / `tenant set-timeout` هیچ پارامەتری timeout بە ڕوونی نەدەن. CLI هیچ سنوورێکی سەختی گشتی دانانی ناکات؛ سنووری کۆتایی لە کەمترین بەهای ناسفرۆکۆ لە نێوان چوار ئاستی tenant، database، ڕۆڵ و session وەردەگیرێت.

## subcommand ـەکان

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` دەتوانرێت دووبارە بکرێتەوە. لە دۆخی کارلێکدا فەرمان بە `;` کۆتایی دێت و بە `\q`، `quit`، `exit` دەردەچێت. `RowDescription` و `DataRow` ڕاستەوخۆ لەلایەن لایەنی protokۆل شیکردنەوە دەکرێن؛ دۆخی جدول ڕیزەکان کۆدەکاتەوە بۆ هەژمارکردنی پانیی ستوونەکان؛ CSV / JSON هەمان پشتگیری دەکەن.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` بە بنەڕەت تەنها بار دەکات؛ کاتێک نەبوو، `--auto-create` زیاد بکە بۆ ڕێڕەوی `POST /pd/api/v2/keyspaces`. `state` کاتێک دۆخ `ENABLED` نییە کۆدی دەرچوونی ناسفرۆکۆ دەگەڕێنێتەوە.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` لە session ـی ئێستادا `SET anydb.tenant` جێبەجێ دەکات و دوای دەرچوونی پرۆسە ناپارێزرێت؛ بۆ فەرمانەکانی دواتر بە ڕوونی `--tenant acme` بگوازەرەوە.

پارامەترەکانی timeout پشتگیری لە پاشگرەکانی `ms`، `s`، `m`، `h`، `d` دەکەن و `CREATE TENANT ... WITH (...)` یان `ALTER TENANT ... SET (...)` بەرهەم دەهێنن.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

کاتێک `SET` لە سنووری tenant ـی ئێستا تێپەڕ دەکات یان سنووری ناو tenant بە `0` دادەنرێت، server `42501` دەگەڕێنێتەوە؛ CLI وەک خۆی پیشانی دەدات و ڕاسپاردە دەکات بەها کەم بکرێتەوە یان پەیوەندی بە `TenantAdmin` بکرێت. `RESET` وا دەکات ئاستەکانی خوارەوە دیسان سنووری tenant بەمیرات وەربگرن.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ڕۆڵەکان لە `SYS_META_ROLE` (جدولی فیزیکی 14) هەڵدەگیرێن و بەپێی tenant جیا دەکرێنەوە؛ ڕۆڵی هەمان ناو لە tenant ـەکانی دیکە دیار نییە. `--conn-limit` و سنوورەکانی timeout هەروەها لەلایەن سقفی tenant کۆنترۆڵ دەکرێن.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` بەپێی `ORDER BY <pk>` پەڕەپەڕەکردنی keyset ئەنجام دەدات (`WHERE (pk...) > (last_pk...)`)، بە شێوەی ڕەوتی هێڵ بە هێڵ هاشێکی XOFی دیاریکراوی 256 بیت (`ihash`) هەژمار دەکات، و بەکارهێنانی بیرگە O(1)ە. بۆ هەر بلۆکێک ژمارەی ڕیزەکان و هاشەکە بەراورد دەکرێن؛ لە جیاوازییەکەی یەکەم ژمارەی ڕیزە پشکنراوەکان دەردەخرێن و کۆدی دەرچوونی ناصفر دەگەڕێنرێتەوە. `--sslmode` / `--no-tls` هەردوو کۆتاییەکە بە یەکەوە کاریگەرن.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

تەنها بۆ پرسیارە خوێندنەوەکانی `pg_stat_tenant_usage`، `pg_stat_database_usage`، `pg_billing_current`، `pg_billing_usage_hourly` و `pg_billing_usage_daily` بەکار دێت. کاتێک `export` بە شێوەی گشتی `table` بێت، بە خۆکار دەگوازرێتەوە بۆ CSV؛ دەتوانرێت بە `--format json` دەرچوونی JSON بەدەست بهێنرێت.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

بە ڕیز پشکنینی وەشانی PD، دۆخی keyspaceی API v2، ژمارەی Regionەکان، لیستی Storeەکان (لەگەڵ `slow_score`، ئەگەر PD دابین بکات)، هەروەها پەیوەندیی دەقەڕوون و وەڵامی `SSLRequest` لە پۆرتی PostgreSQL ئەنجام دەدات. ئەگەر پشکنینی PD، TiKV (ژمارەی Regionەکان یان دۆخی Store) یان PostgreSQL شکست بهێنێت، یان keyspace نەبێت، چالاک نەکرابێت، Store ئۆفلاین بێت، tombstone هەبێت یان `slow_score` لە 1 زیاتر بێت، کۆدی دەرچوونی ناصفر دەگەڕێنرێتەوە؛ بەڵام ڕاپۆرتی تەواوی تەشخیصی هەر دەردەخرێت.

## ڕوونکردنەوەی TLS

- `disable`: تەنها `StartupMessage`ی دەقەڕوون دەنێرێت.
- `allow`: سەرەتا `StartupMessage`ی دەقەڕوون دەنێرێت؛ ئەگەر خزمەتگوزار ڕەتی بکاتەوە (بۆ نموونە بە `28000`)، دووبارە پەیوەندی دروست دەکات و بە `SSLRequest` بەرەو TLS نوێ دەکرێتەوە. لەگەڵ libpq هاوتایە.
- `prefer`: سەرەتا `SSLRequest` دەنێرێت؛ ئەگەر خزمەتگوزار قبوڵی بکات، بەرەو TLS نوێ دەکرێتەوە، ئەگەر ڕەتی بکاتەوە یان دەستپێکردنەوە شکست بهێنێت، دەگەڕێتەوە بۆ دەقەڕوون.
- `require`: پێویستە بەرەو TLS نوێ بکرێتەوە، بەڵام بڕوانامەکان پشتڕاست ناکرێنەوە (لەگەڵ واتای libpq هاوتایە).
- `verify-ca`: زنجیرەی بڕوانامەکان پشتڕاست دەکاتەوە، بەڵام ناوی میوان ناپشکنێت؛ `verify-full`: هەردوو زنجیرەی بڕوانامە و ناوی میوان پشتڕاست دەکاتەوە. بۆ بڕوانامەی ڕەسەن، سەرەتا `SSL_CERT_FILE` دەخوێندرێتەوە؛ ئەگەر نەبوو، بە ڕیز bundleە باوەکانی سیستەم (ڕێڕەوەکانی Debian، RHEL، Alpine و هتد) دەپشکنرێت، و لە کۆتاییدا دەگەڕێتەوە بۆ دایرێکتۆری `SSL_CERT_DIR`.

## سنوورە ناسراوەکان

- دەرچوونی `repl slot-status` LSNی ڕەسەنی `pg_replication_slots` دەخاتە ڕوو؛ بۆ دواکەوتنی کۆتایی‌بەکۆتاییی `pgoutput` و `ResolvedTs`ی TiKV پێویستە ڕاستەوخۆ بە TiKV/CDC Runtime پەیوەست بکرێت، بەڵام ئەم CLIیە ئەو پەیوەندییە دروست ناکات.
- `doctor` زانیاریی PD، keyspace، کۆی ژمارەی Regionەکان، تەندروستی Store (لەگەڵ `slow_score`ی PD ڕوونکراوە) و گەیشتنپذیری پۆرتی PG دەدات؛ بۆ دابەشبوونی Regionەکان بەپێی هەر جدولێک و خاڵە گەرمەکان، پێویستە ڕووکارێکی ئاماری PDی زیادە بەکاربهێنرێت.

## تاقیکردنەوە

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

مەودای تاقیکردنەوە:

- شیکردنەوەی `clap_args`، پێشینەیی ڕێکخستنی `serde_nt`، `--sslmode` / `--no-tls` و شێوازی فۆرماتکردنی ئامانجی `role@tenant`.
- دروستکردنی SQL، شیکردنەوەی ماوە، فۆرماتکردنی JSON/CSV و لۆجیکی بلۆکبەندی هاش.
- وەڵامدەرەوەیەکی سووک بۆ PG Wire کە بە listenerی `pg/net` دروست کراوە: پشتڕاستکردنەوەی cleartext و SCRAM-SHA-256، `shell -c`، `billing current`، DDLی `tenant create` بە شێوەی ڕەسەن، هەروەها ڕەواندنی `42501`.
- کاتێک `sslmode=allow` هەیە، دوای ڕەتکردنەوەی دەقەڕوون بە `28000`، پەیوەندی دووبارە دروست دەکرێتەوە و بەرەو TLS نوێ دەکرێتەوە؛ دوای هەڵەی `hash_page`یش هەر پەیوەندییەکە دەتوانرێت دووبارە بەکاربهێنرێت.
- کۆتاییەکانی PD و PG هاوشێوە دەکرێنەوە، بۆ پشتڕاستکردنەوەی ئەوەی کاتێک Store ئۆفلاین یان ژێر فشاری زۆرە، ژمارەی Regionەکان نەبوو، یان TLSی پێویست ڕەت کراوەتەوە، `doctor` کۆدی دەرچوونی ناصفر دەگەڕێنێتەوە.

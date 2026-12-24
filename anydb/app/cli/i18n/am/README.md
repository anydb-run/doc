# anydb_cli

`anydb` የanydb አስተላለፊ ትናንት መስጫግርት መነሻ ነው። ለPostgreSQL v3 ንጹሉ Rust መተላለፊያ ተጠቃሚ ክፈት ሆኖ፣ ለድርጅቶች፣ ሳጥኖች፣ ክፈታዎች፣ ምቅራት እና ክፍያ ለአገልግላቶች የሚያገለግል አጠቃላይ የአክስነስ መሳሪያ ነው። ይህ ባይናሪ ስም `anydb` ተብሏል፣ ክሬቱ `anydb_cli` ተብሏል፣ እና በቋሚነት `app/embed` ግጭት ሳይኑ ምድረኛ ጥንቃታ ያደርጋል፣ ማብጠሻ ኢንጂን ጎንገን ሊገነባ ይችላል ለማድረግ።

የፕሮቶኮል መሠረት በቀጥታ ከ[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) ውስጥ ያሉ የፍሬም ፎርማት እና TLS ምንባሻ ሲሁም ከ[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ውስጥ ያሉ የመነሻ ጣብቆች፣ SCRAM-SHA-256፣ `RowDescription` እና `DataRow` ማውጫ/ማቋዋሒ ያጠቀማል። የኪ-ስፔስ እና የህክምና ማረጋገጫ ተግባሮች በPD HTTP API v2 ይደርሳሉ፤ የTiKV ተጠቃሚ መስኮት ማነሳት አያዘውም።

## ይዘቶች

- በአንድ ጥንክ `hio` መስኮት ላይ፣ ገጻጮች፣ TLS እና PD HTTP ጠይቆች በአቀራረብ ጥንክ ላይ ይስሩ፣ በገጽታዎች መካከል ሁኔታ አይኝዱም።
- `clap_args` የትናንት መስጫግርት ማንቀጥጥር ያስገዳዳል፣ `--version` / `--help`ንም በራስ-ሰር ይሰጣል፤ እያንዳንዱ ንዑስ ትዕዛዝ የራሱ የጋርጉ መጋረጃ አለው።
- `serde_nt` NestedText ቅንጣት ለማንበብ ይያዛል፤ የምቹነት ቅደም ተከተል ግርጭ፦ ትናንት መስጫግርት > የአካላዊ ሁኔታ ተለዋዋ᪱ > `.nt` ፋይል > ዋና ዋጋ።
- የግንዛቤ ማረጋገጫ የግልጽ ጽሑፍ፣ MD5 እና SCRAM-SHA-256 (RFC 5802 / 7677) ይደግፋል።
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` እና `--no-tls` የምንባሻ ደህንነትን ለመቆጣጠር ይያዛሉ፤ በእነዚህ ውስጥ `--no-tls` ከሁሉም ላይ ጉልበት አለው።
- ውጤቶች በተስማሚ ጠቕላላ፣ CSV ወይም JSON ቅርጽ ይገለታሉ፤ በJSON ውስጥ ሙሉ ቁጥሮች፣ ተንቀሳቃዪ ነጥብ ቁጥሮች እና ብሉን ቅጽ በመጀመሪያ ቅርጻቸውን ይጠብቃሉ፣ የቀሩትን ሁሉም ዋጋዎች በጽሑፍ ቅርጽ ይገለታሉ።
- ማውጫው `42501` ወንጭ ሲላ፣ መስኮቱ በዜሮ-አል ውጤት ኮድ ይቆማል፣ ተጠቃሚው ማድረግ የሚችለውን HINT ማሳያም ይገልጻል።

## ግንባታ እና ማስጀመር

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

በቀጥታ ማንቃት ይችላሉ፦

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## አጠቃላይ ምርጫዎች

| ምርጫ | መግለጫ |
| --- | --- |
| `--host <HOST>` | የ PostgreSQL / anydbd አድራሻ፣ መነሻ `127.0.0.1` |
| `--port <PORT>` | ፖርት፣ መነሻ `5432` |
| `--user <USER>` | የመግባት ሚና፣ በ`role@org` ቅርጽ ሊጻf ይችላል |
| `--password <PASSWORD>` | የይለፈ-ቃ፤ ካልተሰጠ ከ`PGPASSWORD` ይነበባል |
| `--database <DATABASE>` | የሚገመግመው ዳታቤዝ |
| `--org <ORG>` | የገጻጮት ድርጅት፤ የምቹነት ቅደም ተከተሉ ከ`role@org` ውስጥ ያለው ድርጅት ላይ ከፍ ያለ ነው |
| `--keyspace-prefix <PREFIX>` | የAPI v2 ኪ-ስፔስ ቀዳሚ፣ ዋና `anydb` |
| `--pd <PD>` | የPD HTTP አድራሻ፣ መነሻ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | በግልጽ ጽሑፅ ምንባሻን ግዴታ ያደርጋል፣ `sslmode` ይተርፋል |
| `--format <FORMAT>` | `table`፣ `json`፣ `csv`፤ ዋና `table` |
| `--config <PATH>` | የ`.nt` የቅንብር ፋይልን ያንብባል |

በግልጽነት የተሰጠው `--keyspace-prefix` የመነሻ ተለዋዋ᪱ `keyspace` ሆኖ ወደ anydbd ያቀላቀላል፣ እና `keyspace` / `doctor` ንዑስ ትዕዛዞች የPD API v2ን ለማግኘትም ይጠቀሙበታል።

የመግባት መንገድ ከ`pg/server` ጋር ተመሳሳይ ነው፦

1. `--org` በመነሻ ተለዋዋ᪱ `org` እና በ`options=-c org=...` ያቀላቀላል።
2. `--user role@org` የተጣበቀ ሚና ስምን በቀጥታ ማውጫ ወደ ማውጫ ለማንቀጠቅ ይላል።
3. TLS SNI `--host` ይጠቀማል፤ ሲርትፒፌቱ `<org>.domain` ግብነትን ሲጸጣ፣ ማውጫው ድርጅቱን ከግራ-ኩሉ ላብል ይንጣል።

## የቅንብር ፋይሎች

NestedText የቅንብር ምሳሌ፦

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

`default_org_timeout` በ`org create` / `org set-timeout` ውስጥ የጊዜ-መፈናቀል ተለዋዋ᪱ በግልጽነት ከሌለ ብቻ እንደ `statement_timeout` ባዶ ዋጋ ያገለግላል። CLI አጠቃላይ ክፍተት ደረጃ አልገናቸዋልም፤ በእውነተኝነት የሚያረጋገጥ መጠን ከድርጅት፣ ሳጥን፣ ሚና እና ገጻጮት ደረጃዎች ውስጥ ያለው ዝቅተኛው ዜሮ-አል ያለ ዋጋ ነው።

## ንዑስ ትዕዛዞች

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ሲደገም ይቻላል። በመተላለፊያ ሁነታ ውስጥ ማጣራቶች በ`;` ይጫወታሉ፣ `\q`፣ `quit` ወይም `exit` ገጻጮቱን ያጫውታሉ። `RowDescription` እና `DataRow` በፕሮቶኮል መሠረት በቀጥታ ይንጠባታሉ፤ ጠቕላላ ሁነታ ሳጥኖችን በማሰብሰብ የምረጥ ስፋት ይሰላል፤ CSV / JSON ቅርጾችም ይደግፋሉ።

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` በዋናነት የመጫን ተግባር ብቻ ይገዛል፤ ኪ-ስፔስ ከሌለ `--auto-create` በመጨመር `POST /pd/api/v2/keyspaces` ጠይቆ ይላል። ሁኔታው `ENABLED` ካልሆነ `state` ዜሮ-አል ውጤት ኮድ ይላል።

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` በአቀራረብ ገጻጮት ውስጥ `SET anydb.org` ይገዛል፤ ይህ ቅንጣት ግን መስኮቱ ከጠረ በኋላ አይቆይም፤ በኋላ ትዕዛዞች `--org acme` በግልጽነት መላክ አለባቸው።

የጊዜ-መፈናቀል ተለዋዋ᪱ዎች `ms`፣ `s`፣ `m`፣ `h` እና `d` የመጨረሻ-ግዝፈት ይደግፋሉ፣ `CREATE ORG ... WITH (...)` ወይም `ALTER ORG ... SET (...)` ይፈጥራሉ።

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ከአቀራረብ ድርጅት ደረጃ በላይ ከሆነ ወይም የድርጅት ውስጣዊ ደረጃ ወደ `0` ከተገባ ማውጫው `42501` ይላል፤ CLI ይህንን ስህተት በደቀቅ ቅርጽ ይገልጻል፣ ቁጥሩን መቀነስ ወይም ከ`OrgAdmin` መገናኘት ይመኛል። `RESET` ንዑስ ደረጃዎች የድርጅት ደረጃውን እንደገና እንዲቀበሉ ያደርጋል።

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ሚናዎች በ`SYS_META_ROLE` (ሥጋ-ሰን ጠቕላላ 14) ውስጥ ይቆጥራሉ፣ በድርጅት ይለያያሉም፤ በስሜ ያሉ ሚናዎች በሌሎች ድርጅቶች ውስጥ አይታዩም። `--conn-limit` እና የጊዜ-መፈናቀል ደረጃዎችም በድርጅት ደረጃ ይጠበቃሉ።

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` በ`ORDER BY <pk>` (ማለትም `WHERE (pk...) > (last_pk...)`) የኪ-እምኒፕ ፓጂነሽን ይገዛል፣ በO(1) ማሽን መሙላት ሳጥን በጥሪ በጥሪ 256 ቢት ተደጋጋሚ XOF ሃሺንግ (`ihash`) ይሰላል። እያንዳንዱ ክፍል የሳጥን ብዛትን እና ሃሺንግ ዋጋን ያነጻጸራል፤ የመጀመሪያው ልዩነት ሲገኝ የተረጋገጡትን ሳጥኖችን ብዛት ይገልጻል እና ዜሮ-አል ውጤት ኮድ ይላል። `--sslmode` / `--no-tls` በሁለቱም ጫፎች በአንድ ጊዜ ይገታል።

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

ለ`pg_stat_org_usage`፣ `pg_stat_database_usage`፣ `pg_billing_current`፣ `pg_billing_usage_hourly` እና `pg_billing_usage_daily` የሚደረጉ የማንበብ ብቻ ጥረታት። አጠቃላይ ቅርጹ `table` ሲሆን፣ `export` በራሱ ወደ CSV ይመለሳል፤ `--format json`ን በመጠቀም ወደ JSON ማውጣት ይቻላል።

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

በቅደም ተከተል የPD ስሪትን፣ የAPI v2 የቁልፍ ስፔስ ሁኔታን፣ የRegion ብዛትን፣ የStore ዝርዝርን (PD `slow_score`ን ከሰጠ በተጨማሪ ይህንም ይመርምራል) እና የPostgreSQLን የፖርት ግልጽ ግንኙነትና የ`SSLRequest` ምላሽ ይፈትሻል። የPD፣ TiKV (የRegion ብዛት ወይም የStore ሁኔታ) ወይም PostgreSQL ምርመራ ካልተሳካ፣ የቁልፍ ስፔስ ከሌለ ወይም ተክሎ ከሆነ፣ Store ከመስመር ውጭ ከሆነ ወይም ተቀብሮ ከሆነ፣ ወይም `slow_score` ከ1 በላይ ከሆነ፣ ፕሮግራሙ ከዜሮ የተለየ የመውጫ ኮድ ይመልሳል፤ ሙሉው የመዳኛ ውጤት ግን አሁንም ይፈጠራል።

## ከTLS ጋር የተያያዙ ማብራሪያዎች

- `disable`፦ ግልጽ `StartupMessage`ን ብቻ ይልካል።
- `allow`፦ መጀመሪያ ግልጽ `StartupMessage`ን ይልካል፤ ሰርቨሩ ካስተገባለት (ለምሳሌ `28000`ን ከመለሰ)፣ እንደገና ተያይዞ በ`SSLRequest` ወደ TLS ይለወጣል። ከlibpq ተግባር ጋር ይስማማል።
- `prefer`፦ መጀመሪያ `SSLRequest`ን ይልካል፤ ሰርቨሩ ከቀበለው ወደ TLS ይለወጣል፣ ካስተገባለት ወይም የእጅ መሰብሰቡ ካልተሳካ ወደ ግልጽ ግንኙነት ይመለሳል።
- `require`፦ TLSን መለወጥ ግዴታ ነው፣ ምስክር ወረቀቶችን ግን አይፈትሽም (ከlibpq ትርጉም ጋር ይስማማል)።
- `verify-ca`፦ የምስክር ወረቀትን ሰንሰለት ይፈትሻል፣ የአስተላላፊውን ስም ግን አይፈትሽም፤ `verify-full`፦ የምስክር ወረቀትን ሰንሰለትና የአስተላላፊውን ስም ሁለቱንም ይፈትሻል። መጀመሪያ የሥር ምስክር ወረቀቱን ከ`SSL_CERT_FILE` ያነባል፤ ካላገኘው በቅደም ተከተል የተለመዱ የስርዓት ምስክር ወረቀት ጥቅሎችን (Debian፣ RHEL፣ Alpine እና ሌሎች መንገዶች) ይሞክራል፣ በመጨረሻም ወደ `SSL_CERT_DIR` ዳይሬክቶሪ ይመለሳል።

## የታወቁ ገደቦች

- `repl slot-status` የሚያሳየው በ`pg_replication_slots` ውስጥ ያለውን የመነሻ LSN ነው፤ የ`pgoutput` እና የTiKV `ResolvedTs` ከጫፍ እስከ ጫፍ ያለው መዘግየት TiKV/CDC ራንታይምን በቀጥታ መያያዝን ይፈልጋል፣ ይህ CLI ግን እንደዚያ ያለ ግንኙነት አያዘጋጅም።
- `doctor` የPDን፣ የቁልፍ ስፔስን፣ የRegion ጠቅላላ ብዛትን፣ የStore ጤና ሁኔታን (PD የሚሰጠውን `slow_score` ጨምሮ) እና የPG ፖርት መድረስን ይገልጻል፤ በሰንጠረዥ ደረጃ የRegion ስርጭትና የሙቀት ነጥብ ምርመራ ተጨማሪ የPD ስታቲስቲክስ መሳሪያዎችን ይፈልጋል።

## ሙከራዎች

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

የሙከራ ሽፋን፦

- `clap_args` ትንታኔ፣ የ`serde_nt` የመደበኛነት ቅደም ተከተል፣ `--sslmode` / `--no-tls` እና የ`role@org` የዒላማ ቅርጽ።
- SQL ማመንጨት፣ የጊዜ መጠን ትንታኔ፣ የJSON/CSV ቅርጸት እና የሃሽ ክፍፍል ሎጂክ።
- `pg/net` ሊስነርን ላይ በመመሥረት የተገነባ ቀላል PG Wire ምላሽ ሰጪ፦ ግልጽ እና SCRAM-SHA-256 ማረጋገጫን፣ `shell -c`ን፣ `billing current`ን፣ የ`org create` DDL ለግል ማረጋገጫን እና `42501` ለግል ማረጋገጫን ይደግፋል።
- `sslmode=allow`፦ ግልጽ ግንኙነት በ`28000` ስህተት ከተከለከለ በኋላ እንደገና ተያይዞ ወደ TLS ይለወጣል፤ `hash_page` ስህተት ቢኖርም ግንኙነቱን መልሶ መጠቀም ይቻላል።
- Store ከመስመር ውጭ ሲሆን ወይም ከመጠን በላይ ሲሰራ፣ የRegion ብዛት ሲጎድል ወይም የሚያስፈልገው TLS ሲከለከል `doctor` ከዜሮ የተለየ የመውጫ ኮድ እንደሚመልስ ለማረጋገጥ የPD እና የPG መግቢያዎችን ይመስላል።

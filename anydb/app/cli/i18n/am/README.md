# anydb_cli

`anydb` የ anydb ሁሉንም የገጽ ግብደታ የሚያገለግል አንድነት ኮማንድ ላይን መግቢያ ነው፤ በራስ-ሰር Rust ብቻ የተገነባ የPostgreSQL v3 መስተጋብራዊ ክላይንት ሲሆን ለታክህ፣ ጎታ፣ ገጸ ባህሪ፣ ሪፕሊኬሽን እና ክፍያ የሚያገለግል አንድ-ሂደት የአስተዳደር መሣሪያም ነው። የባይነሪው ስም `anydb`፣ የክሬት ስም `anydb_cli` ሲሆን በቋሚነት `app/embed`ን ስለማይመረኮዝ ከአንጠልጣይ ኢንጂን ጋር በተናጠል ሊገነባ ይችላል።

የፕሮቶኮል ንብርብሩ የ[`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net)ን የፍሬም መከፋፈል እና TLS ማስተላለፍ፣ የ[`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto)ን የመነሻ ፓኬት፣ SCRAM-SHA-256፣ `RowDescription` እና `DataRow` ኮድ ልቀትን በቀጥታ ይጠቀማል። keyspace እና የመገልገያ ኮማንዶች በPD HTTP API v2 ይደረሳሉ፤ የTiKV ክላይንት ራንታይምን ማቀናጅት አያስፈልግም።

## ባህሪያት

- በአንድ ኮር `hio` ራንታይም ውስጥ ግንኙነቶች፣ TLS እና የPD HTTP ጥያቄዎች በሙሉ በአሁኑ ኮር ላይ ይጨርሳሉ፤ በቀለበቶች መካከል የሚካፈል ሁኔታ የለም።
- `clap_args` የኮማንድ ላይን ትንተናን ይስጥልታል፣ `--version` እና `--help`ን በራስ-ሰር ይደግፋል፤ እያንዳንዱ ንዑስ ኮማንድ የራሱ የእርዳታ ገጽ አለው።
- `serde_nt` የNestedText ኮንፊግሬሽንን ያንብባል፤ ቅደም ተከተሉ በቋሚነት ኮማንድ ላይን > የአካባቢ ተለዋዋጮች > `.nt` > መነሻ እሴት ነው።
- ማረጋገጫ cleartext፣ MD5 እና SCRAM-SHA-256 (RFC 5802 / 7677) ይደግፋል።
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` እና `--no-tls` የማስተላለፊያ ደህንነትን ይቆጣጠራሉ፤ `--no-tls` ከሁሉም የበለጠ ቅደም ተከተል አለው።
- ውጤቶች በአንድነት በተስተካከለ ሰንጠረዥ፣ CSV ወይም JSON ይወጣሉ፤ በJSON ውስጥ የሙሉ ቁጥሮች፣ የወጥ ቁጥሮች እና ቡሊያን ተፈጥሯዊ ዓይነታቸውን ይጠብቃሉ፣ ሌሎቹ ግን እንደ ስትሪንግ ይወጣሉ።
- `42501` በአገልጋይ ሲመለስ ፕሮሰሱ ከዜሮ የተለየ የመውጫ ኮድ ይዞ ይወጣል፣ እንዲሁም ሊተገበር የሚችል HINT ያሳያል።

## ግንባታ እና ማስኬድ

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

በቀጥታም ማስኬድ ይቻላል፦

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## አጠቃላይ አማራጮች

| አማራጭ | መግለጫ |
| --- | --- |
| `--host <HOST>` | የPostgreSQL / anydbd አድራሻ፣ መነሻ `127.0.0.1` |
| `--port <PORT>` | ፖርት፣ መነሻ `5432` |
| `--user <USER>` | የመግቢያ ገጸ ባህሪ፣ `role@tenant` ተብሎ ሊጻፍ ይችላል |
| `--password <PASSWORD>` | ቃል ምስጢር፤ ካልተሰጠ `PGPASSWORD`ን ያንብባል |
| `--database <DATABASE>` | የሚደረሰው ጎታ |
| `--tenant <TENANT>` | የሰሌዳ ታክህ፤ ከ`role@tenant` ውስጥ ካለው ታክህ የበለጠ ቅደም ተከተል አለው |
| `--keyspace-prefix <PREFIX>` | የAPI v2 keyspace ቅድመ ቅጥያ፣ መነሻ `anydb` |
| `--pd <PD>` | የPD HTTP አድራሻ፣ መነሻ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`፣ `allow`፣ `prefer`፣ `require`፣ `verify-ca`፣ `verify-full` |
| `--no-tls` | በግድ cleartext ይጠቀማል፣ `sslmode`ን ይዘልላል |
| `--format <FORMAT>` | `table`፣ `json`፣ `csv`፣ መነሻ `table` |
| `--config <PATH>` | የ`.nt` ኮንፊግሬሽን ፋይልን ያንብባል |

በግልጽ የተሰጠው `--keyspace-prefix` እንደ መነሻ መለኪያ `keyspace` ለanydbd ይላካል፣ እንዲሁም `keyspace` / `doctor` ንዑስ ኮማንዶች PD API v2ን እንዲደረሱ ያገለግላል።

የመግቢያ መንገድ ማዳረሻው ከ`pg/server` ጋር ይስማማል፦

1. `--tenant` በመነሻ መለኪያ `tenant` እና `options=-c tenant=...` ይተላለፋል።
2. `--user role@tenant` የተዋሃደውን የገጸ ባህሪ ስም በቀጥታ ለአገልጋይ ይላካል።
3. TLS SNI `--host`ን ይጠቀማል፤ ምስክሮች በ`<tenant>.domain` ቅጥያ ሲሸፈኑ አገልጋዩ ታክህን ለማግኘት ከሁሉም በግራ ያለውን መለያ ይጠቀማል።

## የኮንፊግሬሽን ፋይሎች

የNestedText ኮንፊግሬሽን ምሳሌ፦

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

`default_tenant_timeout` `tenant create` / `tenant set-timeout` ምንም የጊዜ ገደብ መለኪያ በግልጽ ካላስተላለፉ ብቻ እንደ `statement_timeout` የመጨረሻ ጥበቃ ይሠራል። CLI ምንም አጠቃላይ ጥብቅ ገደብ አያስገባም፤ የመጨረሻው ገደብ ከታክህ፣ ጎታ፣ ገጸ ባህሪ እና ሰሌዳ አራት ደረጃዎች ውስጥ ከዜሮ የተለየውን ዝቅተኛ እሴት ይወስዳል።

## ንዑስ ኮማንዶች

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ደጋግሞ ሊሰጥ ይችላል። በመስተጋብራዊ ሁነታ መግለጫዎች በ`;` ይጠናቀቃሉ፣ `\q`፣ `quit`፣ `exit` ደግሞ ይወጣሉ። `RowDescription` እና `DataRow` በፕሮቶኮል ንብርብሩ በቀጥታ ይተነተናሉ፤ የሰንጠረዥ ሁነታ የኮሎም ስፋትን ለማስላት ረድፎችን ይሰበስባል፤ CSV / JSONም ይደግፋሉ።

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` በመነሻ ለመጫን ብቻ ነው፤ ምንም ካልተገኘ `--auto-create`ን በመጨመር `POST /pd/api/v2/keyspaces`ን ይከተላል። `state` ሁኔታው `ENABLED` ካልሆነ ከዜሮ የተለየ የመውጫ ኮድ ይመልሳል።

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` በአሁኑ ሰሌዳ `SET anydb.tenant`ን ያስፈጽማል፤ ፕሮሰሱ ከወጣ በኋላ አይቀመጥም፤ ቀጣይ ኮማንዶች `--tenant acme`ን በግልጽ ሊያስተላልፉ ይኖርባቸዋል።

የጊዜ ገደብ መለኪያዎች `ms`፣ `s`፣ `m`፣ `h` እና `d` ቅጥያዎችን ይደግፋሉ፣ እንዲሁም `CREATE TENANT ... WITH (...)` ወይም `ALTER TENANT ... SET (...)` ይፈጥራሉ።

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` የአሁኑን የታክህ ገደብ ከገዘበ ወይም በታክህ ውስጥ ያለውን ገደብ `0` ላይ ሲያደርግ አገልጋዩ `42501` ይመልሳል፤ CLIም እንደዚያው ያሳያል እና እሴቱን ለመቀነስ ወይም `TenantAdmin`ን ለመገናኘት ያሳስባል። `RESET` ንዑሶች የታክህን ገደብ እንደገና እንዲወርሱ ያደርጋል።

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ገጸ ባህሪዎች በ`SYS_META_ROLE` (የፊዚካል ጠረጴዛ 14) ውስጥ ይቀመጣሉ፣ በታክህም ይለያያሉ፤ ተመሳሳይ ስም ያላቸው ገጸ ባህሪዎች በሌሎች ታክህዎች ውስጥ አይታዩም። `--conn-limit` እና የጊዜ ገደቦችም በታክህ የላይኛው ገደብ ይገደባሉ።

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` በ `ORDER BY <pk>` መሠረት የ keyset ገጽ ክፍፍል ያደርጋል (`WHERE (pk...) > (last_pk...)`)፤ በየመስመሩ 256-ቢት ውሳኔያዊ XOF ሃሽ (`ihash`) በፍሰት ያሰላል፣ የሜሞሪ አጠቃቀሙም O(1) ነው። በየብሎኩ የመስመሮችን ብዛትና ሃሽ ያነጻጽራል፤ የመጀመሪያው ልዩነት ሲገኝ የተረጋገጡትን የመስመሮች ብዛት ያሳያል እና ከዜሮ የተለየ የመውጫ ኮድ ይመልሳል። `--sslmode` / `--no-tls` ለሁለቱም ጫፎች በአንድ ጊዜ ይሠራሉ።

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

`pg_stat_tenant_usage`፣ `pg_stat_database_usage`፣ `pg_billing_current`፣ `pg_billing_usage_hourly` እና `pg_billing_usage_daily`ን ለማንበብ ብቻ የሚያገለግሉ ጥያቄዎች። `export` የግሎባል ፎርማቱ `table` ሲሆን በራሱ ወደ CSV ይቀይራል፤ JSON ለማውጣት `--format json` መጠቀም ይቻላል።

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

በቅደም ተከተል የ PD ስሪት፣ የ API v2 keyspace ሁኔታ፣ የ Region ብዛት፣ የ Store ዝርዝር (`slow_score`ን ጨምሮ፣ PD ካቀረበው)፣ እንዲሁም የ PostgreSQL ወደብ ግልጽ-ጽሑፍ ግንኙነትና የ `SSLRequest` ምላሽ ይፈትሻል። የ PD፣ TiKV (የ Region ብዛት ወይም የ Store ሁኔታ) ወይም PostgreSQL ምርመራ ካልተሳካ፣ keyspace ከሌለ፣ ካልተነቃ፣ Store ከመስመር ውጭ ከሆነ፣ የመቃብር ምልክት ካለው ወይም `slow_score` ከ 1 በላይ ከሆነ ከዜሮ የተለየ የመውጫ ኮድ ይመለሳል፤ የምርመራው ውጤት ግን ሙሉ በሙሉ ይወጣል።

## የ TLS መግለጫ

- `disable`፦ ግልጽ-ጽሑፍ `StartupMessage` ብቻ ይልካል።
- `allow`፦ መጀመሪያ ግልጽ-ጽሑፍ `StartupMessage` ይልካል፤ ሰርቨሩ ሲከለክል (ለምሳሌ `28000`) እንደገና ይገናኛል እና በ `SSLRequest` ወደ TLS ያሻሽላል። ከ libpq ጋር ይስማማል።
- `prefer`፦ መጀመሪያ `SSLRequest` ይልካል፤ ሰርቨሩ ከተቀበለው ወደ TLS ያሻሽላል፣ ቢከለክል ወይም የእጅ መገናኘት ቢያልቅ ወደ ግልጽ-ጽሑፍ ይመለሳል።
- `require`፦ TLS መሻሻል ግዴታ ነው፣ ምስክር ወረቀቱን ግን አይፈትሽም (ከ libpq ትርጉም ጋር ይስማማል)።
- `verify-ca`፦ የምስክር ወረቀቱን ሰንሰለት ይፈትሻል ግን የአስተናጋጅ ስምን አይፈትሽም፤ `verify-full`፦ የምስክር ወረቀቱን ሰንሰለትና የአስተናጋጅ ስምን ሁለቱንም ይፈትሻል። የሥር ምስክር ወረቀቱን መጀመሪያ `SSL_CERT_FILE` ከመጠቀም ይጀምራል፤ ካልተገኘ በቅደም ተከተል የተለመዱ የስርዓት ስብስቦችን (የ Debian፣ RHEL፣ Alpine ወዘተ መንገዶች) ይመረምራል፤ በመጨረሻም ወደ `SSL_CERT_DIR` ዳይሬክቶሪ ይመለሳል።

## የታወቁ ወሰኖች

- `repl slot-status` የ `pg_replication_slots` መነሻ LSN ያወጣል፤ የ `pgoutput` ከጫፍ እስከ ጫፍ መዘግየትና የ TiKV `ResolvedTs` TiKV/CDC ሪንታይምን በቀጥታ መገናኘት ይፈልጋሉ፤ ይህ CLI ግን እንዲህ ያለ ግንኙነት አይፈጥርም።
- `doctor` የ PDን፣ keyspaceን፣ የ Region ጠቅላላ ብዛትን፣ የ Store ጤና (PD የሚያጋልጠውን `slow_score` ጨምሮ) እና የ PG ወደብ ተደራሽነት ይሰጣል፤ በየጠረጴዛው የ Region ስርጭትና የሙቀት ነጥቦችን ለማግኘት ተጨማሪ የ PD ስታቲስቲክስ በይነገጾች ያስፈልጋሉ።

## ሙከራ

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

የሙከራ ሽፋን፦

- የ `clap_args` ትንታኔ፣ የ `serde_nt` የቅንብር ቅደም ተከተል፣ `--sslmode` / `--no-tls` እና `role@tenant` የዒላማ ፎርማት አደራጃጀት።
- የ SQL ምርት፣ የጊዜ ቆይታ ትንታኔ፣ የ JSON/CSV ፎርማት አደራጃጀት እና የሃሽ ብሎክ አመክንዮ።
- በ `pg/net` ሊስነር የተገነባ ቀላል mock PG Wire ምላሽ ሰጪ፦ የ cleartext እና SCRAM-SHA-256 ማረጋገጫ፣ `shell -c`፣ `billing current`፣ `tenant create` DDL እንዳለ ማረጋገጥ፣ እንዲሁም `42501` ማስተላለፍ።
- `sslmode=allow` ግልጽ-ጽሑፉ በ `28000` ከተከለከለ በኋላ እንደገና ይገናኛል እና ወደ TLS ያሻሽላል፤ `hash_page` ስህተት ከፈጠረ በኋላም ግንኙነቱ አሁንም እንደገና መጠቀም ይቻላል።
- የ PD እና PG ጫፎችን በማስመሰል፣ ከመስመር ውጭ ወይም ከባድ ጫና ላይ ያለ Store፣ የጎደለ የ Region ብዛት፣ ወይም የግድ TLS ሲከለከል `doctor` ከዜሮ የተለየ የመውጫ ኮድ እንደሚመልስ ያረጋግጣል።

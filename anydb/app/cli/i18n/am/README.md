# anydb_cli

`anydb` የ anydb አጠቃላይ የኮማንድ-ላይን መግቢያ ነው፤ ለ PostgreSQL v3 ንጹህ-Rust መስተጋብራዊ ክላይንት ሆኖ ለድርጅቶች፣ ለዳታቤዞች፣ ለሚደራጆች፣ ለማብሰጭናት እና ለክፍያ አንድ-መሬት የአሠራር መሳሪያ ሆኖ ያገለግላል። ባይነሪው `anydb` ተብሎ ይጠራል፣ ክሬቱ `anydb_cli` ተብሎ ይጠራል፣ እንዲሁም ከተዋሃደው ኢንጂን ጋር በአብሮ እንዲገነባ የሚያስችልበት `app/embed` ላይ በግንዛቤ አይጋደም።

የፕሮቶኮል ሽፋን ከ [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) የፍሬሚንግን እና የTLS መተላለፊያን በቀጥታ ይጠቀማል፣ የመጀመሪያ ፓኬቶችን፣ SCRAM-SHA-256ን፣ `RowDescription`ን እና `DataRow`ን የመመዝገብ/የመፍታት ዘዴዎችንም ከ [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) ይጠቀማል። የkeyspace እና የጤና ምርመራ ትእዛዞች በPD HTTP API v2 ይደረሳሉ፣ የTiKV ክላይንት ራይትይምን መጀመር አያስፈልግም።

## ባህሪያት

- በአንድ-ኮር `hio` ራይትይም ላይ፣ ግንኙነቶች፣ TLS እና PD HTTP ጥያቄዎች ሁሉ በአሁኑ ኮር ላይ ይታሰራሉ፣ በቱራዎች መካከል የተካፈለ ሁኔታ የለም።
- `clap_args` የኮማንድ-ላይን መተርጎምን ያደራጃል እና ኦቶማቲክ `--version` / `--help`ን ይደግፋል፤ እያንዳንዱ ንዑስ ትእዛዝ የራሱ የተለየ የእርዳታ ገጽ አለው።
- `serde_nt` NestedText አወቃቀርን ያንበባል፤ ቅደም-ተከተል የኮማንድ-ላይን > የአካባቢ ተለዋዋጮች > `.nt` > መነሻ እሴቶች ተብሎ ይታወጃል።
- ማረጋገጫ ንጹህ-ጽሑፍ፣ MD5 እና SCRAM-SHA-256 (RFC 5802 / 7677)ን ይደግፋል።
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` እና `--no-tls` የመተላለፊያ ደኅንነትን ይቆጣጠራሉ፤ `--no-tls` ከሁሉም ከፍተኛ ቅደም-ተከተል አለው።
- ውጤቶች በአንድ አቀማመጥ ገጽታ፣ CSV ወይም JSON ሆነው ይወጣሉ፤ በJSON ውስጥ፣ ኢንቲጀሮች፣ የወጥ-ሙሉ ቁጥሮች እና ቦሌያኖች የራሳቸውን ተፈጥሯዊ ዓይነት ይጠብቃሉ፣ ሌሎቹ ሁሉም እሴቶች ግን እንደ ጽሑፎች ይወጣሉ።
- ሰርቨሩ `42501`ን ሲመልስ፣ ሂደቱ ከዜሮ የተለየ ኮድ ይዞ ይወጣል እና ለአሠራር የሚችል HINT ያተኛል።

## ግንባታ እና ማስጀመር

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

በቀጥታም ማሥጀመር ይችላሉ፦

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## አጠቃላይ ምርጫዎች

| ምርጫ | መግለጫ |
| --- | --- |
| `--host <HOST>` | የ PostgreSQL / anydbd አድራሻ፣ መነሻ `127.0.0.1` |
| `--port <PORT>` | ፖርት፣ መነሻ `5432` |
| `--user <USER>` | የመግቢያ ሚደራጅ፣ `role@org` ተብሎ ሊጻፍ ይችላል |
| `--password <PASSWORD>` | ቃል-ስለዋ፤ ካልተሰጠ `PGPASSWORD`ን ያንበባል |
| `--database <DATABASE>` | የሚገመግመው ዳታቤዝ |
| `--org <ORG>` | የሥራ-ጊዜ ድርጅት፤ ከ `role@org` ውስጥ ያለው ድርጅት የበለጠ ቅደም-ተከተል አለው |
| `--keyspace-prefix <PREFIX>` | የAPI v2 keyspace ቅድመ-ጥፊ፣ መነሻ `anydb` |
| `--pd <PD>` | የPD HTTP አድራሻ፣ መነሻ `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | ክሌርቴክስን ለመጠቀም ማስገደድ፣ `sslmode`ን ችላ በማለት |
| `--format <FORMAT>` | `table`, `json`, `csv`; መነሻ `table` |
| `--config <PATH>` | የ`.nt` የቅንብር ፋይልን ያንብባል |

በግልጽ የተሰጠው `--keyspace-prefix` ለanydbd እንደ `keyspace` የመነሻ መለኪያ ይላካል፣ በተመሳሳይ ጊዜም `keyspace` / `doctor` ንዑስ ትዕዛዞች PD API v2ን ለመዳሰስ ይጠቀማሉበታል።

የመግቢያ መንገድ ምርጫ ከ`pg/server` ጋር ይስማማል፦

1. `--org` በ`org` የመነሻ መለኪያ እና በ`options=-c org=...` ይላካል።
2. `--user role@org` የተዋሃደውን የሚደር ስም ለመፍታት በቀጥታ ወደ ሰርቨሩ ይላካል።
3. TLS SNI `--host`ን ይጠቀማል፤ ምስክር ወረቀት የ`<org>.domain` ልማድን ሲቀይር፣ ሰርቨሩ orgን ከግራ በኩል ያለው ምልክት ይወስናል።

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

`default_org_timeout` በ`org create` / `org set-timeout` ውስጥ የጊዜ ገደብ መለኪያዎች በግልጽ ሳይገለጹ ሲሆን ብቻ ለ`statement_timeout` እንደ ምትክ ያገለግላል። CLIው አጠቃላይ ጥብቅ ገደብ አያስገባም፤ ውጤታማው ገደብ በorg፣ በዳታቤዝ፣ በሚደር እና በሴሽን ደረጃዎች ውስጥ ካሉት ዜሮ ያልሆኑ እሴቶች መካከል ትንሹ ነው።

## ንዑስ ትዕዛዞች

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` ደጋግሞ ሊጠቀም ይችላል። በመስተጋብራዊ ሁነታ ውስጥ መግለጫዎች በ`;` ይጠናቀቃሉ፣ `\q`፣ `quit` ወይም `exit` ደግሞ ሴሽኑን ያጠናቅቃሉ። `RowDescription` እና `DataRow` በፕሮቶኮል ንብርብሩ በቀጥታ ይተረጎማሉ፤ የሰንጠረዥ ሁነታ የኮሎም ስፋቶችን ለማስላት ረድፎችን ይሰበስባል፤ CSV / JSONም ይደገፋሉ።

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` በመነሻ ሁነታ ማጭበርበር ብቻ ያከናውናል፤ keyspaceው ከጎደለ `--auto-create`ን ጨምረው `POST /pd/api/v2/keyspaces` ጥያቄ እንዲላክ ያደርጋሉ። `state` ሁኔታው `ENABLED` ሳይሆን ከሆነ ከዜሮ የተለየ የመውጫ ኮድ ይመልሳል።

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` በአሁኑ ሴሽን ውስጥ `SET anydb.org`ን ያስፈጽማል፣ ነገር ግን ፕሮሰሱ ከተዘጋ በኋላ አይቆይም፤ ቀጣዮቹ ትዕዛዞች `--org acme`ን በግልጽ መላክ አለባቸው።

የጊዜ ማቆም መለኪያዎች `ms`፣ `s`፣ `m`፣ `h` እና `d` መጨረሻዎችን ይደግፋሉ፤ `CREATE ORG ... WITH (...)` ወይም `ALTER ORG ... SET (...)`ን ይፈጥራሉ።

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` የአሁኑን የኦርጋን ወሰን ሲያልፍ ወይም በኦርጋን ውስጥ ያለውን ወሰን `0` ሲያደርግ፣ ሰርቨሩ `42501` ይመልሳል፤ CLIው ግን እንደዚያው ያሳያል እና እሴቱን መቀነስ ወይም `OrgAdmin`ን መገናኘት ይመክራል። `RESET` የታችኛውን ንብርብር የኦርጋን ወሰን እንደገና እንዲወርስ ያደርጋል።

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

ተራዎች በ`SYS_META_ROLE` (ፊዚካዊ ሰንጠረዥ 14) ውስጥ ይቀመጣሉ እና በኦርጋን ይለያያሉ፤ ተመሳሳይ ስም ያለው ተራ በሌሎች ኦርጋኖች ውስጥ አይታይም። `--conn-limit` እና የጊዜ ማቆም ወሰኖችም በኦርጋን ጣሪያ ይገደባሉ።

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` በ`ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`) አማካይነት የቁልፍ ስብስብ ገጽታዎችን ይፈጽማል፤ በO(1) ማህደረ ትውስታም በየረድፉ 256-ቢት ወሳኝ XOF ሃሽ (`ihash`)ን ያሰላል። እያንዳንዱ ብሎክ የረድፍ ብዛትን እና ሃሽን ይነጻጽራል፤ የመጀመሪያው ልዩነት የተረጋገጡትን የረድፎች ብዛት ያሳያል እና ከዜሮ የተለየ የመውጫ ኮድ ይመልሳል። `--sslmode` / `--no-tls` ለሁለቱም ጫፎች በአንድ ጊዜ ይተገበራሉ።

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

በ`pg_stat_org_usage`፣ `pg_stat_database_usage`፣ `pg_billing_current`፣ `pg_billing_usage_hourly` እና `pg_billing_usage_daily` ላይ የሚደረጉ የማንበብ ብቻ ጥያቄዎች። `export` የዓለም አቀፉ ቅርጽ `table` ሲሆን በራሱ ወደ CSV ይመለሳል፤ እንደ JSON ለማውጣት `--format json`ን ይጠቀሙ።

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

በተከታታይ የPD ስሪትን፣ የAPI v2 keyspace ሁኔታን፣ የRegion ብዛትን፣ የStore ዝርዝርን (`slow_score` በPD ከተሰጠ ጊዜ ጨምሮ)፣ እንዲሁም በPostgreSQL port ላይ የplaintext መገናኛነትን እና የ`SSLRequest` ምላሽን ይመረምራል። PD፣ TiKV (የRegion ብዛት ወይም የStore ሁኔታ) ወይም PostgreSQL ፕሮቦች ሲከሰሱ፣ keyspace ሲጎድል ወይም ሲዘገድ፣ Store ሲዘጋ ወይም tombstoned ሲሆን፣ ወይም `slow_score` ከ1 በላይ ሲሆን ዜሮ ያልሆነ የexit code ይመለሳል፤ ሙሉው የዲያግኖስቲክ ውጤት ግን ወደፊትም ይቀጥላል።

## የTLS ማስታወሻዎች

- `disable`: plaintext `StartupMessage` ብቻ ይልካል።
- `allow`: መጀመሪያ plaintext `StartupMessage` ይልካል፤ ሰርቨሩ ካስተጋባ (ለምሳሌ `28000`)፣ እንደገና ይገናኛልና በ`SSLRequest` ወደ TLS ይለወጣል። ከlibpq ጋር የሚስማማል።
- `prefer`: መጀመሪያ `SSLRequest` ይልካል፤ ሰርቨሩ ከቀበለው ወደ TLS ይለወጣል፣ ካስተጋባ ወይም የhandshake ሂደቱ ሲከሰስ ወደ plaintext ይመለሳል።
- `require`: የTLS ማሻሻያ ግዴታ ነው፣ ግን ምስክር ወረቀቱ አይፈተንም (ከlibpq ሴማንቲክስ ጋር የሚስማማ)።
- `verify-ca`: የምስክር ወረቀት ሰንሰለቱን ይፈትናል፣ ግን hostnameን አይፈትንም፤ `verify-full`: ሰንሰለቱንና hostnameን ሁለቱንም ይፈትናል። የመሠረት ምስክር ወረቀቱ መጀመሪያ ከ`SSL_CERT_FILE` ይነበባል፤ ካልተገኘ ደግሞ የተለመዱ የስርዓት ሙሌቶች (Debian, RHEL, Alpine እና ሌሎች መንገዶች) በተከታታይ ይመረምራሉ፣ በመጨረሻም ወደ `SSL_CERT_DIR` ዳይሬክቶሪ ይመለሳል።

## የታወቁ ገደቦች

- `repl slot-status` ከ`pg_replication_slots` የሚመጣውን raw LSN ያሳያል፤ ለ`pgoutput` እና ለTiKV `ResolvedTs` የጫፍ-እስከ-ጫፍ ጊዜ ለመለካት ወደ TiKV/CDC runtime ቀጥተኛ ግንኙነት ያስፈልጋል፣ ይህ CLI ግን እንዲህ ያለ ግንኙነት አያቋቁምም።
- `doctor` PDን፣ keyspaceን፣ አጠቃላይ የRegion ብዛትን፣ የStore ጤናን (በPD የተጋለጠውን `slow_score` ጨምሮ) እና የPG port መድረስን ይዘግባል፤ ለእያንዳንዱ ሰንጠረዥ የRegion ስርጭት እና የሙቀት ነጥብ ማዳሰስ ተጨማሪ የPD ስታቲስቲክስ መገናኛዎችን ይፈልጋሉ።

## ሙከራዎች

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

የሙከራ ሽፋን፦

- `clap_args` ማብራሪያ፣ `serde_nt` የኮንፊግረሽን ቅድሚያ፣ `--sslmode` / `--no-tls` እና `role@org` የዒላማ ማቀናበሪያ።
- SQL ማመንጨት፣ የጊዜ ርቀት ማብራሪያ፣ JSON/CSV ማቀናበሪያ እና የhash ቁርጥራጭ ሎጂክ።
- `pg/net` listener ላይ የተገነባ ቀላል mock PG Wire responder፦ cleartext እና SCRAM-SHA-256 ማረጋገጫ፣ `shell -c`፣ `billing current`፣ `org create` DDL pass-through ማረጋገጫ እና `42501` passthrough።
- `sslmode=allow`፣ plaintext በ`28000` ከተስተገበ በኋላ እንደገና ይገናኛልና ወደ TLS ይለወጣል፤ ከ`hash_page` ስህተት በኋላም ግንኙነቱ እንደገና ሊጠቀምበት ይችላል።
- `doctor` የማይዘጋ ወይም የተጫነ ስቶር፣ የጎታ ብዛት ሲጎድል፣ ወይም የሚፈለገው TLS ሲገፋ፣ ዜሮ ያልሆነ የመውጫ ኮድ እንደሚመልስ ለማረጋገጥ PD እና PG ኤንድፖይንቶችን ይመስላል።

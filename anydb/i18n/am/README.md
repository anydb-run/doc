<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/mobile.24.svg" width="100%" alt="AnyDB ብዙ-ፕሮቶኮል የተራበረ ዳታቤዝን ለመፈተሽ ጠቅብ" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB በRust ሙሉ በሙሉ የተጻፈረ የተከፋፈለ ብዙ-ፕሮቶኮል ዳታቤዝ ነው። በ[TiKV](https://github.com/tikv/tikv) ክይ ላይ ተመሠርቷ

ብዙ ፕሮቶኮሎችን በአንድ የተከፋፈለ ማከማቻ፣ ባለ-ብዙ-ገብታ (multi-tenant) እና የጠቀሜታ ሲጋት መሠረት ላይ ያዋሃድ፣ ለተለያዩ ኢንጂኖች ገደማ ጥልፎችን ለመጠበቅ አያስፈልግም። ስሌተኛ የጎሳ-ምዕራፍ ማጎልበጥ ይደግፋል፣ እስከ ቢለዩ ሚሊዮንዎች ደረጃ ይሰፋል፣ እና ሚሊዮኖችን ያለ-ጥያቄ ግንኙነቶችን ይሸካላል።

ከራሱ የሆነ ዋና ዳታቤዝ ሆኖ ለመሥራት ውጪ፣ AnyDB በቀጥታ የሚገኝ PostgreSQL (PG) ወይም Valkey (Redis) ዋና ዳታቤዝ ቅጅ (replica) ሆኖ ሊገባ ይችላል፣ ለገደማ-ቦታ ዋስትና፣ ለመነበብ-አንኛዩ ማስፈትሊ ይተኛ እና ለተከታታይ ማፈላፋሽ። ለMariaDB እና Oracle ተመሳሳይ አቅም ወደ መንገድ-ካርታ (roadmap) ይገኛል።

## የፕሮቶኮል ድጋፍ

PostgreSQL እና Valkey በቀላልነት በአገልጋይ ወገን ተገልግሎ ገብተዋል፣ በCargo ባህርያት ምልክቶች በአስፈላጅነት ሊቆራጩ ይችላሉ። MariaDB እና Oracle በቀላልነት ባህርያት ስብስብ አይገቡም፣ ግልጽ ማቅረጅ ያስፈልጋል። ሁሉም ፕሮቶኮል ገደማ ወገን-ዋና ስፖርት ይጠቁማል፣ እና በሚቻል ፊት-ገባ (configurable prefix) ራሱን የሚመለከት ክይ-ቦታ (keyspace) ይለይታል፣ እንዲህ ሲሆን አንድ TiKV ጥልፍ ብዙ AnyDB ምሳሌዎችን ሳይሰጋ ሊያኑላ ይችላል።

| ፕሮቶኮል | ቀላልነት ስፖርት | ባህርያት ምልክት | ቀላልነት ሁኔታ | ተመሳሳይነት እና ምቅባሽ ክልል |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | ተገልግሎ | የPostgreSQL 19 ፕሮቶኮል እና በ`pgoutput` ላይ የተመሠረተ ሁለት-አቅጣጫ ሎጂክ ምቅባሽ |
| Valkey(Redis) | `6379` | `valkey` | ተገልግሎ | የValkey 9.2 ፕሮቶኮል (ቀላልነት RESP2፣ በ`HELLO 3` ወደ RESP3 ይሻገራል)፣ Lua 5.1/ተግባራት (ቀላልነት RESP2፣ በ`setresp(3)` RESP3 ይገባል) እና `PSYNC2`/AOF ምቅባሽ |
| MariaDB(MySQL) | `3306` | `mariadb` | ውጊ የቆረጠ፣ መንገድ-ካርታ | የMariaDB 13.2 ፕሮቶኮል እና ሁለት-አቅጣጫ Binlog ምቅባሽ |
| Oracle(IvorySQL) | `1521` | `oracle` | ውጊ የቆረጠ፣ መንገድ-ካርታ | በ[IvorySQL](https://github.com/IvorySQL/IvorySQL) ላይ የተመሠረተ ማለት-ነገር፣ TNS ፕሮቶኮል እና ሎጂክ ለውጥ ፍሰት |

ከክፍት-ምንጭ ንግድ-እይታዎች እና የአስተዳደር መሣሪያዎች ዋና ስራ-ፍሰት ተመሳሳይነትን የሚሸፍኑ ከ-መጀመሪያ-ከ-መጨረሻ (end-to-end) ሪግሬስ ሙከራዎች፣ ዝርዝር ለማወቅ [compat](https://atomgit.com/anydb/compat) ይመልከቱ።

## ቅጆች እና ገደማ-ቦታ ዋስትና

ከሁክያ ፕሮቶኮሎች የተለመደ (native) ምቅባሽ ፍሰትን በመቀባብስ፣ AnyDB በቅጅ መንገድ ዳታን ማስተካከል ይችላል፣ ካለው ዋና ዳታቤዝ ወይም ንግድ-እይታ ኮድን ሳይቀይር፦

- ገደማ-ቦታ ቁጠባ-ሽንክ ቅጅ (disaster recovery backup)፦ ከሌሎች ዳታ-ማዕከላት ዋና (upstream primary) ለውጦችን ይቀበላል፣ እና በአንድ TiKV ጥልፍ ውስጥ በቋሚነት ይቀምጣል።
- መነበብ-አንኛዩ እና ሪፖርት ማስተካከያ ማሸጋገር፦ መነበብ-አንኛዩ ንግድ ጥያቄዎችን፣ ስታቲስቲክስ ማውጣት እና ቅጅ ማብረርን ይቆጣጠራል፣ በዋና ዳታቤዝ ላይ ያለውን ክብደት ለማነሳት።
- ሁለት-አቅጣጫ ሉፕ (loop) መከላከል እና ክፍል-ክፍል ግባቢ (cutover)፦ ከትራንዛክሽን ምንጭ መገለጫ (transaction source identifier) በመጠቀም ምቅባሽ ሉፕን ይከላከላል፣ በማፈላፋሽ ጊዜ ሁለት-ጽሕፈ-ሪፒት (dual-write) ማነጻጸር እና ግባቢ ርክሪትን ይደግፋል።

## ባለብዙ ተከራይ እና አስተዳደር

- ድርጅት እና ዳታቤዝ መለያ፦ `u64` ድርጅት መገለጫ እና `u64` ዳታቤዝ መገለጫ ይደግፋል። ያለ-ጥያቄ ድርጅት ወደ 1 KB ሜታዳታ ብቻ ይጠቀማል፣ ገደማ ትረድ ወይም ባዶ Region አይስጥም።
- ግንኙነት ስኬዲዩሊንግ እና ሁኔታ ጭማቂ (dehydrate)፦ በ[hio](https://crates.io/crates/hio) በመጠቀም ለእያንዳንዱ ኮር ታይትድ (per-core binding) እና ያለ-ሎክ የመረብ ኢቨንት ሉፕ ያሳካል። ያለ-ጥያቄ ግንኙነት ሁኔታ ጭማቂ ተደርጎ ለመቆየት ይችላል፣ ማሚ ግራዝ-ላይንን በመካከለኛ ደረጃ ለመቆጣጠር።
- አራት-ደረጃ ጊዜ-መጥፎት (timeout) አስተዳደር፦ ከድርጅት፣ ዳታቤዝ፣ ተጠቃሚ እና ሲሽን ደረጃዎች ውስጥ ትንሹ ዜሮ-አል ለውጥ እንደ ጊዜ-መጥፎት ደረፍ ይውሰዳል፣ ቀዝቃዛ ጥያቄዎችን እና ረጅም ትራንዛክሽኖችን በአንድ ደረጃ ይገድባል።
- ጠቀሜታ ሲጋት እና ኪሳራ ስፋት፦ በድርጅት፣ ዳታቤዝ እና ተጠቃሚ መሠረት ጽሕፈት/መነበብ፣ ስሌት እና ማከማቻ ጠቀሜታ በቀጥታ-ጊዜ ይቆጠራል፣ ባዶ-ድርጅት ብያዶ (billing) ስርዓት ለማስፈጽሞት።

## ልክ-ትልቅ ዲዞታ እና የቺንያ ስፋት ማከላ

- ቢለዩ-ሚሊዮን ደረጃ ዲዞታ ማከማቻ፦ በValkey (Redis) ውስጥ ያሉ Hash፣ Set፣ ZSet፣ List፣ Stream እና Bitmap ዲዞታዎች ወደ ተለማለዱ ወረፋ-ክይዎች (versioned sub-keys) ይከፈላሉ እና በTiKV ውስጥ ይቀመጣሉ። ትልቅ ዲዞታዎች በወረፋ-ለውጥ (version switch) ከተመሳሰለ አሲንክሮነስ ኋላ-ቀጥያ (background cleanup) ጋር ይሰረዛሉ፣ ክፍ-ማገድ (blocking queue) ማነቃት ደግሞ በለውጥ ፍሰት እና ኮር-መካከል ማሳወቂያ ይሠራል።
- የቺንያ ስፋት ማከላ እና ሙሉ-ቅጽ ፍለጋ፦ SQL ሙሉ-ቅጽ ፍለጋ እና Valkey Search ሁለቱም [mcut](https://crates.io/crates/mcut)ን ለቺንያ ስፋት ማከላ ይጠቀማሉ፣ እና [lexf](https://crates.io/crates/lexf)ን ለትክክለኛነት (word normalization) በመጠቀም ወረ-ሳድ (inverted index) ይገነባሉ።

## መንገድ-ካርታ፦ MariaDB እና Oracle

በዚህ ደረጃ ለተጠቃሚ የሚሰጥ ክልል PostgreSQL፣ Valkey እና የጋራ መሠረት ክፍሎችን ያካትታል። የMariaDB እና Oracle ፕሮቶኮሎች፣ የቋንቋ (dialect)፣ የስርዓት ድምጻ (system view)፣ ምቅባሽ እና ተመሳሳይነት ስብስብ በኮድ-ቤተ-ሙረት እና ሪግሬስ ሙከራ ግቤት (gate) ውስጥ ይቆያሉ፣ ሆኖም በቀላልነት ስርጭት (default release) ውስጥ አይገቡም፦

- የ`app/srv` እና `app/embed` ቀላልነት Cargo ባህርያት `pg`፣ `valkey`፣ `builtin_all` እና `pg_abi` ብቻ ይሳብባሉ፤ MariaDB ወይም Oracleን ለመሥሪት ግልጽ ማቅረጅ ለ`mariadb` ወይም `oracle` ባህርያት ያስፈልጋል።
- ዲዞታ እና የባቦት ማፈግገፊያ (local development) ሁኔታዎች በቀላልነት `mariadb.enabled` እና `oracle.enabled`ን `false` ይማድሙ፤ ልዩ የተካፈ ሁኔታዎች ወደ ዋናነት ሊመልሱ ይችላሉ።
- የተዛመዱ ስራ-ካርቶች በ `issue/next/` ሶሰ (directory) ውስጥ ይገኛሉ፣ በተመሳሳይነት ስብስብ፣ አስተዳደር፣ ምቅባሽ፣ የአካባቢ (ecosystem) ንግድ-እይታዎች እና አፈጻጸም ዓይነቶች ይከፈላሉ። ዛሬ ዋና ሳንቂ (main branch) ለእነዚህ ባለ-ገጽ (parallel) ማፈግገፊያ ቅጽል አልተከፋፈላም።
- `./test.sh` እና `./sh/clippy.sh` ወደፊት `--all-features`ን ይጠቀማሉ፣ ስለዚህ ለሁለቱ ኢንጂኖች የሚገኙ ሙከራዎች ሪግሬስ ሙከራ ግቤት (gate) እንደገና ይቆያሉ፣ ዛሬ ሲወስዱ ማፈግገፊያ ዓላማ ሳይሆን።

እነዚህን ወደ ዋናነት ለመመለስ፣ ጥሩ P0/P1 የተከማቸ ሥራዎች (backlog)ን ለPostgreSQL፣ Valkey እና የጋራ መሠረት ክፍሎች ማፈግገፊት ያስፈልጋል፣ ቢያንስ አንድ ሊገናዘብ (reproducible) ትክክለኛ ንግድ-እይታ ማፈግገፊያ ጊዜ መስጠት፣ እና እነዚህ ወደፊት የጋራ አስፈጻሚ (executor) ወይም ፕሮቶኮል ሳንቂን አያጠቁም እንደሆነ ማረጋገጠ።

## የሞዱል መዋቅር

| መከተ | ኃላፊነት |
| --- | --- |
| `core/` | ፕሮቶኮል-ያለ-ተመጣጣኝ (protocol-agnostic) አይነቶች፣ ፍሬም ጻት/መተረጎም (frame codec)፣ የአርዲቲክ ኮድ (arithmetic encoding)፣ ትፐል ማስተካከያ (tuple serialization)፣ ሙሉ-ቅጽ መሠረት-ግንባታ እና ቫጂናግል (vectorized) ልሳን-ተግባራት ማስላት |
| `net/` | በፕሮቶኮሎች መካከል የጋራ የመረብ ቀዳዊ (primitive) እና ጠቋሚ (listener) ሥራ-ሥገጥ |
| `kv/` | TiKV gRPC ትራንስፕርት ደረጃ፣ ኮ-ፕሮሰሰር፣ ፍሰት ቁጥጥር፣ Keyspace ግብይት (handle) እና ትራንዛክሽን ማስተካከያ |
| `engine/` | ድርድር-ማዕከል ሜታዳታ፣ AutoID፣ ኢንዴክስ፣ ትራንዛክሽን ማከማቻ፣ On-line DDL፣ ላፕቲሽን፣ ሙሉ-ቅጽ ፍለጋ፣ ድርጅት-ማዕከል፣ ጠቀሜታ ሲጋት እና ለውጥ ማግኘት (change capture) |
| `sql/` | የSQL ዘይቤ፣ መካከለኛ ውክልና፣ የእቅድ ማመቻቸት፣ አስፈጻሚ፣ ምናባዊ ማሽን እና ቀስቃሾች |
| `db/pg/` | የPostgreSQL ፕሮቶኮል፣ መተንተን፣ ማሰር፣ የኔትወርክ መዳረሻ፣ ኤንጂን፣ የስርዓት እይታዎች እና አመክንዮአዊ ማባዛት |
| `db/valkey/` | የValkey ፕሮቶኮል፣ ማከማቻ፣ አገልጋይ፣ ማባዛት፣ ወረፋዎች፣ Lua፣ JSON እና ፍለጋ |
| `db/mariadb/`、`db/oracle/` | በመንገድ ካርታው ውስጥ ያሉ የMariaDB እና Oracle ፕሮቶኮሎች እና አተገባበር |
| `plugin/` | አብሮ የተካተቱ የማስፋፊያ ተሰኪዎች እና ከPG C ABI ጋር ተኳሃኝ አስማሚዎች |
| `app/` | የተካተተ የአሂድ ጊዜ፣ የአገልግሎት ዴሞን፣ የአስተዳደር በይነገጽ እና የትዕዛዝ መስመር መሣሪያዎች |
| `dev/` | የሙከራ ተተኪዎች እና የልማት አጋዥ የአሂድ ጊዜ |
| `tests/` | ዋና ተኳኋኝነት ግምገማ እና ከጫፍ እስከ ጫፍ ማረጋገጫ የሙከራ ጉዳዮች |

## ኮንቴይነር በመጠቀም ፈጣን መጀመሪያ

ራሱን የቻለውን [AnyDB ኮንቴይነር ማሰማሪያ ማከማቻ](https://github.com/anydb-run/docker) ክሎን በማድረግ የማሳያ ክላስተር ወይም አብሮ የተሰራ ኮንሶል ያለውን የአካባቢ ልማት አካባቢ በአንድ ጠቅታ ማስጀመር ይችላሉ፦

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# አነስተኛ ዋና ክላስተር (ውሂብ በቋሚነት ወደ ./data/pd እና ./data/tikv ተጭኗል)
./up.js

# ወይም በአንድ ጠቅታ የአካባቢ ልማት አካባቢ ማስጀመር፣ እሱም ያለ ይለፍ ቃል pgAdmin 4 እና phpMyAdmin ኮንሶሎችን ያካትታል
./dev.js
```

ለቻይና ዋና ምድር አውታረ መረብ የ AtomGit አድራሻ `https://atomgit.com/anydb/docker.git` በመተካት መጠቀም ይቻላል፤ ስለ ማዋቀሪያ አማራጮች እና መለኪያዎች ተጨማሪ መረጃ ለማግኘት [docker](https://atomgit.com/anydb/docker) ይመልከቱ።

## ግንባታ እና ማስኬድ

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### ሙከራዎችን ማሄድ

በማከማቻው ስር ማውጫ ውስጥ `./test.sh` ን ያሂዱ፣ ሁሉንም ባህሪያት ያንቁ፣ መደበኛ ሙከራዎችን ያከናውኑ እና ያልተሳኩትን ያጠቃልሉ። በልማት ጊዜ ፓኬጅ ለመምረጥ `-p` ን፣ የሙከራ ቡድን ለመምረጥ `--test` ን ይጠቀሙ፣ ያልተገናኙ ሙከራዎችን ከማጠናቀር ይቆጠቡ። በመጨረሻ የጉዳይ ስም ቁራጭ ማከል ይቻላል።

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

የValkey ስብጥንት፣ ትዕዛዝ፣ ድር፣ ፒፓላይን እና ማከማቻ ሁኔታዎች በቅጽል በ `access`፣ `command`፣ `network`፣ `pipeline` እና `storage` ሚዝዞች ውስጥ ይገኛሉ። አዳዲስ ሁኔታዎችን በተገቢው ሚዝዝ ያስገቡ፣ በ `main.rs` ውስጥ ሞዴሉን ይመዝግቡ። ነጻ ጠቅላላ አሎኬተር የሚያስፈልጉ ሙከራዎች በግል ሆነው ይገልጹ።

የመካቸት መተግበሪያ የራሱ የተለየ ሥራ ገበያ አለው፤ `./app/admin/test.sh`ን በማስከላት የአካባቢዊ ስብጥንትን እና የጠቀሜያ ማነብ/መጻጠፍን ማረምጃ ይችላሉ። `--all`ን ሲጨምሩ ትክክለኛ የደብቂ ክፈት፣ የስሌት ማዕረግ እና የክፍያ ሂደትን በአንድ ጊዜ ማረጋገጥ ይችላሉ፤ ከፊት `anydbd`ን ማሳየት ያስፈልጋል ።

### ቅንብር

የቅንብር ሰነዱ [NestedText](https://nestedtext.org/) ቅጽን ይጠቀማል፣ እና በ [serde_nt](https://crates.io/crates/serde_nt) ይተሳሰራል፦

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`፦ ሁሉም ኢንጂኖች በጋራ የሚጠቀሙት የ API v2 የ keyspace ቅድመ-የሚል።
- `node_id`፦ በጠቅላላ ዋጋ ለብብ የሆነ የስሌት ነዝ ቁጥር።
- `auto_create_keyspace`፦ keyspace ካልሆነ፣ በ PD ሳይጀምር በራስ-ገዢነት መፍጠሩን ይወስናል።
- `worker_core_cnt`፡ የሥራ ኮሮች ብዛት። ሥርዓቱ ለCDC እና GC ቀጣይ ኢንፍራስትራክቸር ኮርን በራሱ ያዘጋጃል።
- `admin_listen`፡ የአስተዳደር ገጽ እና የክቀኛ መለኪያዎች የሚጫኑት አድራሻ።
- `default_org_timeout`፡ ለአዲስ የተፈጠሩ ድቦታዎች ዝቅተኛ የጊዜ ወሰን ቅጽ፣ ሙከራ ሚሊሰከንድ (`0` ማለት ደዉል የለም)።
- `tls_mode`፡ የጓደኔ ደህንነት ቅጥር፤ `disabled`፣ `allow` እና `require` ይተባበራል፣ የመጨረሻዎቹ ሁለት `tls_cert` ከ `tls_key` አብረው መደራጀት አለባቸው።
- `pg`፣ `mariadb`፣ `oracle`፣ `valkey`፡ ለእያንዳንዱ ሞተር የተለየ አቃጠፃጃ ክፍል፣ `enabled` የጭነት መክፈቻ/መዝጊያ ያቆጣጠራል፣ `plain_listen` የቀጭን ጭነት አድራሻ ያደራጃል።
- `valkey.inline_value_max_byte`፡ የእሴት ቀጭን መቆጣጠሪያ ሽፊት፣ ከዚህ በላይ ሲሆን ወደ የቅጥያ መንገድ ይተላሻል።
- `tikv.pd_endpoint_li`፡ የPD ኖድ አድራሾች በኩማ የተነጠቡ ዝርያ።

## ቅድመ-ማጻጻጫ ሥጋገት እና ክፋተ-ፕላትፎርም ህንጻ

ፊዝ `pg-v*` ማርክ ሲላክ፣ ሥራ-ፍሪ በ Linux ቆንቴነር ውስጥ Linux፣ macOS እና Windows (MSVC) ስድስት ዓላማዎችን ለሥጋገት ጥቅልቦችን (`anydb.pg-<os>-<arch>.tar.zst` እና `SHA256SUMS.txt`) በተመሳሳይ ጊዜ ይገነባል፣ ወደ GitHub Releasesም ያስተላልፋል።

ሱፍታዊ ቅድመ-ፈተና ህንጻ፣ ማረጋገጫ እና በአንድ ጠብታ ሥጋገት ሂደት፦

```bash
# በቦታ Docker ክሮስ-ማጻጻጫ ማድረግ እና ሁሉንም ዓላማዎችን ማረጋገጥ (በተጠበቀ ci/env/local.env ኢሜጅ ምንጭ ይጠቀማል)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# በአንድ ጠብታ ሥጋገትን መቀመጥ ወይም ማከላከል (VERSION ማዘመን፣ ማስገባት፣ ማርክ ማለል እና በ SSH ወደ GitHub ማስተላለፍ)
./dist.js --dry-run
./dist.js
```

ኬፍተኛ አካባቢ ተለዋዋጮች (`ci/env/base.env`፣ `ci/env/ci.env`፣ `ci/env/local.env`)፣ ተደጋጋሚ ኢሜጅ ማዘመን እና ሥራ-ፍሪ ስክፕት መግለጫ ስለ [ክፋተ-ፕላትፎርም ሥጋገት እና ቀጣይ ጥምረት](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) ይመልከቱ።

ስለ የአፈጢጣ አቅጣጠራ ሙከራ እና ሽፈጫ ውጤቶች፣ እባክዎ [bench](https://atomgit.com/anydb/bench) ይመልከቱ።

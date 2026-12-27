<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/am/mobile.24.svg" width="100%" alt="ለመሞከር ጠቅ አድርግ — AnyDB ብዙ-ፕሮቶኮል ክፍል-ያደረገ ዳታቤስ" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB በሙሉ በRust የተጻፈ ብዙ-ፕሮቶኮል ዳታቤስ ሲሆን፣ በተጠቃላይ ኪ-ቫልዩ ማከማቻ መገቢያ፣ በአንድ ቁልፍ የተጋላጭ ያለ-ጥብብ (lock-free) ራንታይም እና በአግባብ ከፍተኛ ጥግግት ማከማቻ እንጅን ላይ የተሰራ ነው።

ብዙ ፕሮቶኮሎችን በአንድ ማከማቻ እንጅን፣ በብዙ-ተጠቃሚነት እና በአቅጣጫ-ማለዛ መሠሻ ላይ ያስገባል፤ ለተለያዩ እንጁን ነጻ ጥላን (instance) መጠበቅ አያስፈልግም። በሩጋጋታ ማሰፋፋትን እና ሚሊዮንዎችን ነፃ ተገባሪዎችን መፈውስ ይግባችላል።

ከራሱ የሆነ ዋና ዳታቤዝ ሆኖ ለመሥራት ውጪ፣ AnyDB በቀጥታ የሚገኝ PostgreSQL (PG) ወይም Valkey (Redis) ዋና ዳታቤዝ ቅጅ (replica) ሆኖ ሊገባ ይችላል፣ ለገደማ-ቦታ ዋስትና፣ ለመነበብ-አንኛዩ ማስፈትሊ ይተኛ እና ለተከታታይ ማፈላፋሽ። ለMariaDB እና Oracle ተመሳሳይ አቅም ወደ መንገድ-ካርታ (roadmap) ይገኛል።

## የፕሮቶኮል ድጋፍ

PostgreSQL እና Valkey በደረጃ በአገልጋይ ጎን ይገባሉ፤ በCargo ፋክተር-ፋጋት (feature flag) በሽክ ማቅረብ ይቻላል። MariaDB እና Oracle በደረጃ-ትኩሳት ስብስብ አይገቡም፣ በግልጽ ማብቋ ያስፈልጋቸዋል። ሁለትም ፕሮቶኮሎች በነጻ ቅርንጫፍ (port) ይጠባሉ፣ እና በኪ-ስፔስ ቅድመ-ቃል የራሱን ዳታ-ዞን ሲያገላግል፣ አንድ ጥላን ልዩ የሥራ-ስፈቶችን ሲያስተባበር ሌሎች አይገፋፉም።

- PostgreSQL (`pg`፣ በደረጃ ተቋም ሲሆን፣ በደረጃ ቅርንጫፍ `5432`)፦ PostgreSQL 19 ፕሮቶኮል እና በ`pgoutput` ላይ የተመሠረተ ክፍለ-አቅጣጫ ሎጂካል ምታት።
- Valkey (`valkey`፣ በደረጃ ተቋም ሲሆን፣ በደረጃ ቅርንጫፍ `6379`)፦ Valkey 9.2 ፕሮቶኮል (በደረጃ RESP2፣ በ`HELLO 3` ወደ RESP3 ማሰፋፋት)፣ Lua 5.1/ፋንክሽን (በደረጃ RESP2፣ በ`setresp(3)` RESP3 ማብቋ) እና `PSYNC2`/AOF ምታት።
- MariaDB (`mariadb`፣ በደረጃ ደብቅ፣ ፈተና-ካርታ፣ በደረጃ ቅርንጫፍ `3306`)፦ MariaDB 13.2 ፕሮቶኮል እና ክፍለ-አቅጣጫ Binlog ምታት።
- Oracle (`oracle`፣ በደረጃ ደብቅ፣ ፈተና-ካርታ፣ በደረጃ ቅርንጫፍ `1521`)፦ በ[IvorySQL](https://github.com/IvorySQL/IvorySQL) ላይ የተመሠረተ ሰማንቲክስ፣ TNS ፕሮቶኮል እና ሎጂካል ለውጥ-ትስስር።

ከክፍት-ምንጭ ንግድ-እይታዎች እና የአስተዳደር መሣሪያዎች ዋና ስራ-ፍሰት ተመሳሳይነትን የሚሸፍኑ ከ-መጀመሪያ-ከ-መጨረሻ (end-to-end) ሪግሬስ ሙከራዎች፣ ዝርዝር ለማወቅ [compat](https://atomgit.com/anydb/compat) ይመልከቱ።

## ቅጆች እና ገደማ-ቦታ ዋስትና

ከሁክያ ፕሮቶኮሎች የተለመደ (native) ምቅባሽ ፍሰትን በመቀባብስ፣ AnyDB በቅጅ መንገድ ዳታን ማስተካከል ይችላል፣ ካለው ዋና ዳታቤዝ ወይም ንግድ-እይታ ኮድን ሳይቀይር፦

- የጉዳይ-ማጠራቀሚያ ዋሻ፦ በክፍል-ማዕከላት መካከል ያለ ላይ-ግድግዳ ዋና-ዳታቤስ ለውጥን መተከት፣ እና በተጠቃላይ ኪ-ቫልዩ ማከማቻ ውስጥ ማግኘት።
- መነበብ-አንኛዩ እና ሪፖርት ማስተካከያ ማሸጋገር፦ መነበብ-አንኛዩ ንግድ ጥያቄዎችን፣ ስታቲስቲክስ ማውጣት እና ቅጅ ማብረርን ይቆጣጠራል፣ በዋና ዳታቤዝ ላይ ያለውን ክብደት ለማነሳት።
- ሁለት-አቅጣጫ ሉፕ (loop) መከላከል እና ክፍል-ክፍል ግባቢ (cutover)፦ ከትራንዛክሽን ምንጭ መገለጫ (transaction source identifier) በመጠቀም ምቅባሽ ሉፕን ይከላከላል፣ በማፈላፋሽ ጊዜ ሁለት-ጽሕፈ-ሪፒት (dual-write) ማነጻጸር እና ግባቢ ርክሪትን ይደግፋል።

## ባለብዙ ተከራይ እና አስተዳደር

- የአባልነት እና የዳታቤስ መለያ፦ `u64` የአባልነት መለያ እና `u64` የዳታቤስ መለያ ይደገፋል። ነፃ አባልነት በግምት 1 KB ሜታዳታ ብቻ ያመጣል፣ ልዩ ውሸጣ ወይም ባዶ ዞን አይሰጥም።
- ግንኙነት ስኬዲዩሊንግ እና ሁኔታ ጭማቂ (dehydrate)፦ በ[hio](https://crates.io/crates/hio) በመጠቀም ለእያንዳንዱ ኮር ታይትድ (per-core binding) እና ያለ-ሎክ የመረብ ኢቨንት ሉፕ ያሳካል። ያለ-ጥያቄ ግንኙነት ሁኔታ ጭማቂ ተደርጎ ለመቆየት ይችላል፣ ማሚ ግራዝ-ላይንን በመካከለኛ ደረጃ ለመቆጣጠር።
- አራት-ደረጃ ጊዜ-መጥፎት (timeout) አስተዳደር፦ ከድርጅት፣ ዳታቤዝ፣ ተጠቃሚ እና ሲሽን ደረጃዎች ውስጥ ትንሹ ዜሮ-አል ለውጥ እንደ ጊዜ-መጥፎት ደረፍ ይውሰዳል፣ ቀዝቃዛ ጥያቄዎችን እና ረጅም ትራንዛክሽኖችን በአንድ ደረጃ ይገድባል።
- ጠቀሜታ ሲጋት እና ኪሳራ ስፋት፦ በድርጅት፣ ዳታቤዝ እና ተጠቃሚ መሠረት ጽሕፈት/መነበብ፣ ስሌት እና ማከማቻ ጠቀሜታ በቀጥታ-ጊዜ ይቆጠራል፣ ባዶ-ድርጅት ብያዶ (billing) ስርዓት ለማስፈጽሞት።

## ልክ-ትልቅ ዲዞታ እና የቺንያ ስፋት ማከላ

- የመቶ-ሚሊዮን ደረጃ ጥቅላት ማከማቻ፦ በValkey (Redis) ውስጥ ያሉ Hash፣ Set፣ ZSet፣ List፣ Stream እና Bitmap ጥቅሎች ወደ ተወጥጥ-ባቅ ሚ-ኪ (sub-key) ይቀየራሉ እና ወደ ኪ-ቫልዩ ማከማቻ ይቀመጣሉ። ትልልቅ ጥቅሎች በተወጥጥ-ልውጥ ጋር የተያያዙ ቀጥ-ከቀጥ የኋላ-ጎድኖ ቁስ-አጽዳ ቅንጣቶች በመጠቀም ይሰረዛሉ፣ እና የመቆረጥ ቅጥያ ማስቆም በለውጥ-ትስስር እና በቁልፍ-ቁልፍ መጠላጥፍ ይመራል።
- የቺንያ ስፋት ማከላ እና ሙሉ-ቅጽ ፍለጋ፦ SQL ሙሉ-ቅጽ ፍለጋ እና Valkey Search ሁለቱም [mcut](https://crates.io/crates/mcut)ን ለቺንያ ስፋት ማከላ ይጠቀማሉ፣ እና [lexf](https://crates.io/crates/lexf)ን ለትክክለኛነት (word normalization) በመጠቀም ወረ-ሳድ (inverted index) ይገነባሉ።

## መንገድ-ካርታ፦ MariaDB እና Oracle

በዚህ ደረጃ ለተጠቃሚ የሚሰጥ ክልል PostgreSQL፣ Valkey እና የጋራ መሠረት ክፍሎችን ያካትታል። የMariaDB እና Oracle ፕሮቶኮሎች፣ የቋንቋ (dialect)፣ የስርዓት ድምጻ (system view)፣ ምቅባሽ እና ተመሳሳይነት ስብስብ በኮድ-ቤተ-ሙረት እና ሪግሬስ ሙከራ ግቤት (gate) ውስጥ ይቆያሉ፣ ሆኖም በቀላልነት ስርጭት (default release) ውስጥ አይገቡም፦

- የ`app/srv` እና `app/embed` ቀላልነት Cargo ባህርያት `pg`፣ `valkey`፣ `builtin_all` እና `pg_abi` ብቻ ይሳብባሉ፤ MariaDB ወይም Oracleን ለመሥሪት ግልጽ ማቅረጅ ለ`mariadb` ወይም `oracle` ባህርያት ያስፈልጋል።
- ዲዞታ እና የባቦት ማፈግገፊያ (local development) ሁኔታዎች በቀላልነት `mariadb.enabled` እና `oracle.enabled`ን `false` ይማድሙ፤ ልዩ የተካፈ ሁኔታዎች ወደ ዋናነት ሊመልሱ ይችላሉ።
- የተዛመዱ ስራ-ካርቶች በ `issue/next/` ሶሰ (directory) ውስጥ ይገኛሉ፣ በተመሳሳይነት ስብስብ፣ አስተዳደር፣ ምቅባሽ፣ የአካባቢ (ecosystem) ንግድ-እይታዎች እና አፈጻጸም ዓይነቶች ይከፈላሉ። ዛሬ ዋና ሳንቂ (main branch) ለእነዚህ ባለ-ገጽ (parallel) ማፈግገፊያ ቅጽል አልተከፋፈላም።
- `./test.sh` እና `./sh/clippy.sh` ወደፊት `--all-features`ን ይጠቀማሉ፣ ስለዚህ ለሁለቱ ኢንጂኖች የሚገኙ ሙከራዎች ሪግሬስ ሙከራ ግቤት (gate) እንደገና ይቆያሉ፣ ዛሬ ሲወስዱ ማፈግገፊያ ዓላማ ሳይሆን።

እነዚህን ወደ ዋናነት ለመመለስ፣ ጥሩ P0/P1 የተከማቸ ሥራዎች (backlog)ን ለPostgreSQL፣ Valkey እና የጋራ መሠረት ክፍሎች ማፈግገፊት ያስፈልጋል፣ ቢያንስ አንድ ሊገናዘብ (reproducible) ትክክለኛ ንግድ-እይታ ማፈግገፊያ ጊዜ መስጠት፣ እና እነዚህ ወደፊት የጋራ አስፈጻሚ (executor) ወይም ፕሮቶኮል ሳንቂን አያጠቁም እንደሆነ ማረጋገጠ።

## የሞዱል መዋቅር

- `core/`፦ ፕሮቶኮል-ያለ-መጠበብ መሠረታዊ ዓይነቶች፣ አር-ሒት ኮዲንግ፣ ሙፕል ሲርያላዝጊሽን፣ ሙሉ-ጽሑፍ መሠረት እና ወደ-ቬክተር-ማወሰን መግለጫ-አሰላ።
- `net/`፦ በፕሮቶኮሎች መካከል የሚጋራ ማህደር መሠረታዊ ነገሮች እና ጠቋሚ ጥገና።
- `kv/`፦ ተጠቃላይ ማከማቻ መገቢያ (`spi`)፣ ትንሹ ወገን፣ በአግባብ LSM እንጅን፣ MVCC ግብርታ፣ ሻፍ ማድረስ፣ RPC እና ቀጥ-ከቀጥ ማጽዳት።
- `engine/`፦ መዝገብ ሜታዳታ፣ AutoID፣ ኢንዴክስ፣ ግብርታ ማከማቻ፣ በመጓዣ DDL፣ ፓርቲሽን፣ ሙሉ-ጽሑፍ ፍለጋ፣ የአባልነት መዝገብ፣ አቅጣጫ-ማለዛ እና ለውጥ-መተከት።
- `sql/`፦ SQL ዴያክተት፣ መካከለኛ-አመለክኮጅ (IR)፣ ፕላን-ማሻሻያ፣ አኪስ-ክትወር፣ ቨርቴ-ሙሺን እና ትሪገር።
- `db/pg/`፦ PostgreSQL ፕሮቶኮል፣ ማብቃ (parsing)፣ ፋይ-ቪንግ፣ ማህደር-ግባት፣ እንጅን፣ ሲስተም-ቪው እና ሎጂካል-ምታት።
- `db/valkey/`፦ Valkey ፕሮቶኮል፣ ማከማቻ፣ ሰርቨር፣ ምታት፣ ቅጥያ፣ Lua፣ JSON እና ፍለጋ።
- `db/mariadb/`፣ `db/oracle/`፦ በፈተና-ካርታ ውስጥ ያሉ MariaDB እና Oracle ፕሮቶኮሎች እና ማድረግ።
- `plugin/`፦ የተጫወተ ሁስ-ጨመሪያ ፕላጊኖች እና PG C ABI ተዛማጅ አዳፕተሮች።
- `app/`፦ የተካተተ ራንታይም፣ አገልጋይ-ጠቋሚ (daemon)፣ አስተዳደር-መገቢያ እና ቅጽ-ግራግ ማዕከላት።
- `dev/`፦ ፈተና-ተከላካይ (stub) እና ልምምድ-እገዛ ራንታይም።
- `tests/`፦ መሠረታዊ ተዛማጅነት ፍተሻ እና ከጫፍ-ከጫፍ ማረጋገጫ ፈተና-ሁኔታዎች።

## ኮንቴይነር በመጠቀም ፈጣን መጀመሪያ

ነጻ [AnyDB ኮንቴይነር መግገጫ ዳርቄ](https://github.com/anydb-run/docker) በመቅዳት፣ በአንድ ጠቅላ ከአግባብ የግል-ኩነታት ወይም በዋና ኮንሶል ያለ የልምምድ አከባቢ ማብቋ ይቻላል፦

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# የንዑስ አንድ-ቁልፍ አገልጋይ (ዳታ በ ./data/anydb ላይ ተቀምጧል)
./up.js

# ወይም በአንድ-ጠቅላ ከአግባብ የልምምድ አከባቢ ፈጸመው፣ ይህም ከፓስ-ወርድነትነት ጋር pgAdmin 4፣ phpMyAdmin እና DbGate ጥቅሎችን ያካትታል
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
```

- `keyspace_prefix`፦ ሁሉም እንጁን የሚጋሩት ኪ-ስፔስ ቅድመ-ቃል።
- `node_id`፦ በዓለም-አጂ ደረጃ ልዩ የቁልፍ ቁጥር።
- `auto_create_keyspace`፦ ኪ-ስፔስ ካልሆነ፣ በራስ-ሰር ለመፍጠር።
- `worker_core_cnt`፡ የሥራ ኮሮች ብዛት። ሥርዓቱ ለCDC እና GC ቀጣይ ኢንፍራስትራክቸር ኮርን በራሱ ያዘጋጃል።
- `admin_listen`፡ የአስተዳደር ገጽ እና የክቀኛ መለኪያዎች የሚጫኑት አድራሻ።
- `default_org_timeout`፡ ለአዲስ የተፈጠሩ ድቦታዎች ዝቅተኛ የጊዜ ወሰን ቅጽ፣ ሙከራ ሚሊሰከንድ (`0` ማለት ደዉል የለም)።
- `tls_mode`፡ የጓደኔ ደህንነት ቅጥር፤ `disabled`፣ `allow` እና `require` ይተባበራል፣ የመጨረሻዎቹ ሁለት `tls_cert` ከ `tls_key` አብረው መደራጀት አለባቸው።
- `pg`፣ `mariadb`፣ `oracle`፣ `valkey`፡ ለእያንዳንዱ ሞተር የተለየ አቃጠፃጃ ክፍል፣ `enabled` የጭነት መክፈቻ/መዝጊያ ያቆጣጠራል፣ `plain_listen` የቀጭን ጭነት አድራሻ ያደራጃል።
- `valkey.inline_value_max_byte`፡ የእሴት ቀጭን መቆጣጠሪያ ሽፊት፣ ከዚህ በላይ ሲሆን ወደ የቅጥያ መንገድ ይተላሻል።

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

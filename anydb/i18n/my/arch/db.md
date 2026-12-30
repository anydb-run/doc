# ဆက်စပ် ဒေတာဘေ့စ် အလွှာ

Object Storage အလွှာပေါ်တွင် PostgreSQL နှင့် မူရင်း ကိုက်ညီသော ချင်းကွဲ ဆက်စပ် ဒေတာဘေ့စ်ကို တည်ဆောက်ပြီး၊ တစ်စက်လွယ်ကူမှုနှင့် အခွာတန်း တိုးချဲ့နိုင်စွမ်း နှစ်မျိုးလုံးကို ထည့်သွင်းစဉ်းစားထားသည်။

## PostgreSQL နှင့် ကိုက်ညီမှု

- မူရင်း ပရိုတိုကိုလ်နှင့် Ecosystem ကိုက်ညီမှု:

  PostgreSQL Wire Protocol နှင့် တိုက်ရိုက် ကိုက်ညီပြီး `psql` နှင့် လက်ရှိ သဘာဝဘာနေချွန် driver တွေဖြင့် ပြည့်စုံစွာ ချိတ်ဆက်နိုင်သည်၊ ဘီစီးနီး့ code ပြန်ရေးရန် မလိုပါ။

  အပြည့်အစုံ transaction၊ query optimization၊ online schema change နှင့် logical replication ကို ပံ့ပိုးသည်။ တည်ရှိသော PostgreSQL logical replication stream ကို subscribe လုပ်၍ backup၊ read-only offloading သို့မဟုတ် smooth migration အတွက်လည်း သုံးနိုင်သည်။

- တိုက်ရိုက် အသုံးပြုနိုင်သော built-in extension တွေ:

  Rust ဖြင့် အောက်ပါ လက်ရှိ PostgreSQL extension တွေကို ပြန်ရေးပြီး engine တွင်းတွင် တိုက်ရိုက် ထည့်ထားသည်။ external shared library တပ်ဆင်ရန် မလိုဘဲ `CREATE EXTENSION` တစ်လျှောက် ရေးသည်နှင့် အသုံးပြုနိုင်သည်:

  - [pgvector](https://github.com/pgvector/pgvector): vector storage နှင့် similarity search၊ agent memory နှင့် semantic search အတွက်။
  - [pg_cron](https://github.com/citusdata/pg_cron): database တွင်း ပါဝင်သော scheduled task၊ standard Cron syntax ဖြင့် period တိုင်း SQL execute လုပ်သည်။
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): trigram မူပေါ်တည်သော fuzzy text matching နှင့် similarity search။
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): hash၊ encryption နှင့် password digest စသည့် လူသိများသော cryptographic function တွေ။
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): varied standard format ကို ထုတ်လုပ်နိုင်သော globally unique UUID။
  - [citext](https://www.postgresql.org/docs/current/citext.html): case-insensitive string type၊ email နှင့် username အတွက် သုံးလေ့ရှိ။
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): multilingual character accent symbol ကို ဖယ်ရှားပြီး unified search လုပ်ရန် လွယ်ကူစေသည်။
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): string edit distance နှင့် pronunciation similarity ကို compute လုပ်သည်။
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): single column တွင်းတွင် lightweight key-value pair set ကို store လုပ်သည်။

  အပြင်၊ engine သည် Chinese နှင့် multilingual full-text search ကို မူရင်း ပံ့ပိုးပြီး၊ native C extension compatibility layer ကိုလည်း ပေးထားသည်၊ လိုအပ်သလို external PostgreSQL extension တွေကို load လုပ်နိုင်သည်။

## Object Storage ပေါ်တွင် တည်ဆောက်သော Key-Value Engine

- Object Storage အတွက် Distributed Engine ([SlateDB](https://github.com/slatedb/slatedb) ကို မူတည်):

  ရိုးသား database တွေက table နှင့် index တွေကို local file အများအပြားအဖြစ် တိုက်ရိုက် ရေးသားပြီး၊ single-node capacity နှင့် file handle quantity ဖြင့် ကန့်သတ်ခံရသည်။

  AnyDB သည် [SlateDB](https://github.com/slatedb/slatedb) အယူအဆကို မူတည်၍ distributed LSM engine ကို Object Storage အလွှာပေါ်တွင် တိုက်ရိုက် တည်ဆောက်သည်။ write လုပ်ခြင်းသည် အရင် write-ahead log တွင် ရှိနေပြီး၊ data flush လုပ်ပြီးမှ immutable sorted data file နှင့် version manifest ဖြစ်ပေါ်ကာ အားလုံး Object Storage အလွှာသို့ deposit လုပ်သည်။

  ရိုးသား three-replica distributed database (data သုံးထပ် replicate၊ တစ်ခုစီ ထပ်စပ် merge) နှင့် နှိုင်းယှဉ်ပါက၊ Object Storage အလွှာပေါ် တိုက်ရိုက် deposit လုပ်ခြင်းဖြင့် erasure code နှင့် transparent compression အကျိုးကျေးဇူး မူရင်းရရှိပြီး၊ disk space သုံးဝက်ထက်ပို ချွေတာနိုင်ကာ၊ multi-replica redundant merge ကြောင့် ထပ်မံ write နှင့် compute waste ကိုလည်း ဖယ်ရှားနိုင်သည်။

  background data file compaction နှင့် garbage collection သည် တစ်ကြိမ်သာ execute လိုအပ်ပြီး၊ separate process `anydb-compactd` အဖြစ် low-cost machine ပေါ်တွင် deploy လုပ်၍ asynchronous ဖြင့် ပြီးစေနိုင်ကာ၊ online query ကို CPU နှင့် disk bandwidth မချေမးရ။

- Object Storage နှင့် Database Engine ပေါင်းစပ်ပြီး remote call overhead ကို ဖယ်ရှား:

  ပေါ်ရှိသော "database + cloud Object Storage" architecture တွေမှာ၊ တစ်ကြိမ်စီ log flush သို့မဟုတ် cold data read ပြန်လုပ်ရချိန်တွင် အပြင် S3 service သို့ HTTPS ဖြင့် call လုပ်ရပြီး DNS resolution၊ TLS handshake၊ signature authentication နှင့် gateway forwarding ကို ဖြတ်သွားရကာ၊ တစ်ကြိမ် request သာ 10 မှ 50 ms လိုအပ်သည်၊ long-tail သည် 50 မှ 150 ms အထက် သတ်မှတ်လေ့ရှိပြီး၊ high-frequency write ဖြင့် interface call bill သိသာစွာ တက်လာနိုင်သည်။

  AnyDB သည် Object Storage နှင့် Database Engine ကို system တစ်ခုတည်းတွင် ပေါင်းစပ်ပြီး၊ external S3 gateway path ကို အလုံးစုံ avoid လုပ်သည်:

  Single node သို့မဟုတ် storage-compute co-located node တွင်၊ database engine သည် same process တွင်းမှ Object Storage layer ကို တိုက်ရိုက် call လုပ်ပြီး၊ zero network serialization overhead ဖြင့် local NVMe read/write တိုက်ရိုက် လုပ်ကာ၊ တစ်ကြိမ် round-trip သည် 0.1 မှ 0.5 ms level သာ ဖြစ်သည်။

  Multi-node cluster တွင်၊ cross-machine read/write ဖြစ်စေရုံ၊ node တစ်ခုနှင့် တစ်ခုကြား သည် lightweight QUIC binary long-lived connection direct communication ဖြင့် တွဲဆက်သည် (intranet default unencrypted direct transfer + CRC32C check၊ cross-public-network တွင် on-demand bidirectional TLS encryption authentication enable)၊ LAN တွင်း round-trip သည် 0.5 မှ 2 ms လောက် သာ ဖြစ်လေ့ရှိသည်။

  မူလယူဆအရ၊ external cloud Object Storage architecture နှင့် နှိုင်းယှဉ်ပါက၊ AnyDB သည် transaction log sync flush နှင့် cold query read ပြန်လုပ်ခြင်း နှစ်ခု အဓိက path တွင်းတွင်၊ latency သည် ပုံမှန် 10 မှ 50 ဆ လျော့ပါးနိုင်သည် (တစ်စက်ပေါင်း ms မှ sub-ms သို့မဟုတ် 1 မှ 2 ms သို့)၊ အပြင် external Object Storage request-based fee ကို အလုံးစုံ ဖယ်ရှားနိုင်သည်။

  8 core YCSB benchmark တွင် တိုင်းတာမှုအရ၊ end-to-end SQL point query median latency သည် 0.13 ms လောက်၊ read-write mixed load median latency သည် 0.86 ms လောက်၊ overall response သည် local database level နီးစပ်သည်။

## Two-level Hybrid Cache နှင့် on-demand Cold Read

- Memory + Local Disk Two-level Hybrid Cache ([foyer](https://github.com/foyer-rs/foyer) ကို မူတည်):

  Object Storage ၏ low cost နှင့် unlimited capacity နှင့် local database ကဲ့သို့ low latency နှစ်ခုလုံးရရှိရန်၊ engine သည် [foyer](https://github.com/foyer-rs/foyer) ကို မူတည်၍ per-core lock-free two-level hybrid cache ကို implement လုပ်ထားသည်။

  ပထမအဆင့်တွင် Memory တွင် `S3-FIFO` cache သုံးပြီး၊ ဒုတိယအဆင့်တွင် local NVMe SSD cache သုံးကာ၊ frequency filter ဖြင့် repeated access hot data block တွေသာ disk သို့ သွားအောင် လုပ်ပြီး၊ occasional large table scan ဖြင့် hot cache ကို ဖယ်ရှားအောင် ကာကွယ်သည်။

  Same data block ၏ concurrent read ပြန်လုပ်ခြင်း request တွေသည် auto merge deduplicate ဖစ်ပြီး၊ hot data miss ကြောင့် cache breakdown ကို ကာကွယ်သည်။

- အသေးစိတ်အဆင့် လိုအပ်သလို Cold Read:

  Cold query miss ဖစ်ပါက၊ entire data file ကို download လုပ်ရန် မလိုပါ။

  Point query သည် default 16 KB data block (4 KB မှ 64 KB အထိ adjust လုပ်နိုင်) ဖြင့် precise range read လုပ်ပြီး၊ cold file tail တွင် ပထမကြိမ် read လုပ်ချိန် 64 KB တစ်ကြိမ်ပြိုင် index နှင့် filter ကို ပေါင်းသွင်း download လုပ်သည်။

  Range scan သည် adjacent block တွေကို auto merge လုပ်၍ maximum 1 MB continuous read ဖြင့် လုပ်ပြီး၊ cold start latency နှင့် sequential throughput နှစ်ခုလုံးကို ထည့်သွင်းစဉ်းစားသည်။

## Stateless Compute နှင့် Persistence Guarantee

- ပြီရင်း (compute) အဆင့် stateless ဖြစ်ပြီး မည်သည့်အချိန်တွင်မဆို scale up/down လုပ်နိုင်၊ crash ဖြစ်လျှင် ဆောင်ရွက်စရာမရှိ-

  Connection နှင့် query execution အတွက်တာဝန်ခံသော SQL gateway သည် အလုံးတိ stateless ဖြစ်ပြီး local တွင် persistent data မည်သမျှမသိမ်းဘဲ traffic volume အရ node များ မည်သည့်အချိန်တွင်မဆို increase/decrease လုပ်နိုင်သည်။

  Shard read/write ကို handle လုပ်သော key-value compute node များသည်လည်း local disk တွင် authoritative data ကိုသိမ်းဆည်းရန် မလိုအပ်ပါ။ Memory write buffer နှင့် two-level cache တို့သည် မည်သည့်အခါမဆို discard လုပ်နိုင်သော acceleration layer သာဖြစ်ပြီး၊ node များသည် lease-attached exclusive right ဖြင့်သာ shard ကို serve လုပ်သည်။

  Compute node မည်သည့်ခုနည်းမဆို unexpected power loss၊ process kill သို့မဟုတ် တိုက်ရိုက် offline ဖြစ်သွားသော် manual recovery သို့မဟုတ် local disk ကို copy လုပ်စရာမလိုပါ။

  Old node ၏ lease ကုန်ဆုံးသည့်အခါ (default 15 စက္ကန့်၊ လိုအပ်ရင် configure လုပ်နိုင်) သို့မဟုတ် active shutdown handover ပြီးသည့်အခါ၊ cluster ထဲရှိ node အခြားများ auto တွင် shard ကို takeover လုပ်သည်။ အရင်ဆုံး object storage layer တွင် epoch number ကို atomic increment လုပ်၍ fence တည်တက်စေပြီး၊ old node မှ သွင်းရောက်နိုင်သော delayed write များကို တိုက်ရိုက် reject လုပ်ကာ split-brain ကို ကာကွယ်သည်။ ပြီးနောက် object storage မှ latest manifest ကို read လုပ်ပြီး unflushed log များကို replay လုပ်လျှင် အမြန်ဆုံး service ကို restore လုပ်နိုင်သည်။

- Persistence guarantee (committed transaction မည်သမျှမဖြစ်သွား)

  Relational database ၏ transaction commit များအားလုံး—shard ဦးစီးစီးစီး shard ကိုယ့်စီး shard ဖြစ်စေ၊ cross-shard ဖြစ်စေ—sync group commit path ကို မဖြစ်မနေ လိုက်ပါရမည်။ Concurrent transaction များ၏ write-ahead log များကို batch အဖြစ် merge လုပ်ပြီး，object storage layer တွင် persistent write ပြီးမြောက်ကာ acknowledgment ချုပ်မှသာ client ကို commit success ပြန်ပို့သည်။

  Multi-node cluster တွင်，log များသည် underlying multi-redundant persistence ကို မှီတိတက်ရောက်သွားသည်။ Client က `COMMIT` success ရရှိသည့်အခါ，compute node က next millisecond တွင် power off ဖြစ်သွားစေ，committed data များသည် အတိအကျ လိုက်ပါသွားသည် (zero data loss)၊ uncommitted transaction များသည် failure recovery ပြီးနောက် auto rollback ဖြစ်သွားသည်။

  Underlying key-value engine တွင်လည်း optional async batch persistence mode ကို ထားရှိပြီး，very short window တွင် data loss ကို tolerate လုပ်နိုင်သော，maximum throughput ကို target လုပ်သော cache-type workload များအတွက် လိုအပ်ရင် ဝင်ရောက်နိုင်သည်။ Standard SQL transaction များသည် default တွင် strict sync persistence ကို guarantee လုပ်သည်။

## နီးကပ်သော transaction implement လုပ်ပုံ

- Centralized time service မရှိဘဲ multi-version snapshot

  AnyDB သည် independent centralized time service မှာမကြာဘဲ，central single point of failure ကို၊ cross-node timestamp fetch ပြီးနောက် extra round-trip ကို avoid လုပ်သည်။

  Node နေ့စဉ် hybrid logical clock (HLC) ကို သုံးပြီး globally monotonically increasing version timestamp များကို generate လုပ်သည်။ Data အားလုံးသည် key + timestamp ပေါ်မူတည်၍ multi-version storage တွင် သိမ်းဆည်းပြီး，read request များသည် corresponding snapshot version ကို တိုက်ရိုက် read လုပ်ကာ，read/write တို့သည် တစ်ခုနောက်တစ်ခုကို block မလုပ်။

- Local write buffer နှင့် lightweight savepoint

  Transaction execution အတွင်းရှိ modification များသည် အရင်ဆုံး local overlay layer တွင် buffer လုပ်ပြီး，commit မပေးမီ underlying storage ကို pollute မလုပ်။

  Nested `SAVEPOINT` နှင့် partial rollback သည် sub-transaction ၏ modification များကိုသာ undo လုပ်ပြီး，overhead သည် sub-transaction ၏ modification volume နဲ့ proportional ဖြစ်ကာ，complex business logic နှင့် exception handling အတွက် သင့်တော်သည်။

- shard တစ်ခုတည်းတွင် coordination မလိုအပ်သော fast path-

  Database/single-shard transaction အများစုအတွက် complex two-phase commit ကို start လုပ်စရာမလို။

  Commit သောအခါ modification များအားလုံး shard တစ်ခုတည်းတွင် ဖြစ်နေပါက，engine သည် shard အတွင်း write conflict နှင့် pre-condition များကို serial တွင် verify လုပ်ပြီး，sync group commit ဖြင့် log write တစ်ကြိမ်တွင် atomic effect ဖြစ်သွားသည်။ Extra transaction state record မရှိဘဲ，cross-node coordination overhead လည်းမရှိ။

- shard များကြား လိုအပ်သည့်အခါ two-phase commit-

  Transaction တစ်ခုသည် shard များကို တစ်ပြိုင်နက် modification လုပ်နေပါက，primary key ကို single atomic commit point အဖြစ်ထားသော two-phase commit သို့ auto upgrade ဖြစ်သွားသည်-

  Phase 1 (Prepare)：Participating shard များအားလုံးသို့ concurrently persistent intent lock များ (primary key location နှင့် expiration time ကို record) နှင့် pending record များကို write လုပ်ကာ sync persist လုပ်သည်။ Shard ဦးစီးစီးစီး တစ်ခုတွင် conflict ဖြစ်နေပါက，immediately abort လုပ်ပြီး intent lock များကို clean up လုပ်သည်။

  Phase 2 (Primary key atomic commit)：Primary key ရှိသော shard သို့ committed status နှင့် commit timestamp ကို write လုပ်ကာ sync persist လုပ်သည်။ Phase ဦးစီးစီးစီး တစ်ခု succeed ဖြစ်သွားပါက，entire distributed transaction သည် atomic ဖြစ်သည်ဟု declare လုပ်သည်။ Coordinator node က ဦးစီးစီးစီး ချိန် crash ဖြစ်သွားစေ，subsequent requests သည် residual intent lock များကို read ပြီး primary key status ကို auto query လုပ်ကာ commit ကို advance လုပ်သို့မဟုတ် expired lock များကို clean up လုပ်သည်။

  Phase 3 (Secondary shard activation)：အခြား participating shard များရှိ intent lock များကို concurrently formal data version သို့ convert လုပ်ပြီး lock record များကို clean up လုပ်သည်။

- Full isolation level နှင့် pessimistic row lock

  PostgreSQL standard ၏ `READ COMMITTED` (default，statement each အတွက် latest committed snapshot ကို read)、`REPEATABLE READ` (transaction-level snapshot isolation) နှင့် distributed `SERIALIZABLE` (commit တွင် read set နှင့် predicate epoch ကို verify လုပ်၍ write skew ကို ကာကွယ်) တို့ကို native support လုပ်သည်။

  `SELECT ... FOR UPDATE` နှင့် `FOR SHARE` pessimistic row lock များကိုလည်း support လုပ်ပြီး，high-contention hot row update များသည် directly queue တွင် lock ဖြစ်သွားကာ，optimistic retry spinning ကို avoid လုပ်သည်။

## Infinite database နှင့် infinite table

Native PostgreSQL တွင် database/table တစ်ခုတစ်ခုကို create လုပ်တိုင်း file system တွင် new directory များ၊ physical file များ ဦးစီးစီးစီး ဦးစီးစီးစီး၊ system catalog ကို replicate လုပ်ရပြီး，disk MB ဦးစီးစီးစီး ဦးစီးစီးစီး၊ resident memory နှင့် file handle များတန်သော overhead ရှိကာ，database/table 10,000+ create လုပ်လျှင် node ကို overload ဖြစ်စေနိုင်သည်။

AnyDB တွင်，organization၊ database၊ table အခြားသော သည်လုံး unified ordered key space ထဲက lightweight numbered prefix သာဖြစ်ပြီး，row data၊ index နှင့် system catalog အားလုံးသည် unified key-value encoding ဖြင့် သိမ်းဆည်းထားသည်။

Database/table create လုပ်သောအခါ physical file မှာမရှိ၊ independent process သို့မဟုတ် fixed memory pool မှာမရှိ—empty organization သို့မဟုတ် empty database ဦးစီးစီးစီး create လုပ်လျှင် disk တွင် metadata 1 KB အနီးတစ်မတိတိသာ တက်လာကာ，empty table ဦးစီးစီးစီး create လုပ်လျှင် table schema metadata ဘိုစီးစီးစီး bytes သာ တက်လာသည်။

Runtime metadata နှင့် data block များသည် on-demand load လုပ်ပြီး idle တွင် auto evict ဖြစ်သည်။ Cluster ထဲမှာ agent များက create လုပ်ပြီး long-term dormant ဖြစ်နေသော database/table မိတ်ဆွေးမိတ်ဖတ်ရှိသော်လည်း，request မရှိချိန်တွင် memory overhead သည် near-zero ဖြစ်ပြီး，request ရှိချိန်တွင် immediately respond လုပ်ကာ，business volume ထွန်းလျှင် underlying sharding mechanism နှင့် auto horizontal scaling ဖြစ်သည်။

## Long-term roadmap

နောက်တိုင်းတွင် same underlying platform တွင် Valkey၊ MariaDB နှင့် Oracle protocol support များကို extend လုပ်မည်။

Database များကို process တစ်ခုတည်းထဲ တိုက်ရိုက် ချိတ်ဆက်ခြင်းမဟုတ်ဘဲ，underlying decoupled design မှ ဆင်းသက်လာခြင်းဖြစ်သည်-

- Protocol နှင့် storage execution decoupling

  Object storage၊ distributed transaction key-value၊ index၊ full-text search နှင့် generic SQL query planner/executor တို့အားလုံးသည် specific database wire protocol နှင့် decouple လုပ်ထားသည်။

  New database protocol ကို add လုပ်သောအခါ，corresponding network protocol နှင့် syntax dialect adapter သာ implement လုပ်ရပြီး，validated storage နှင့် execution kernel ကို directly reuse လုပ်နိုင်သည်။

- Unified multi-tenancy နှင့် key space isolation

  Network listener၊ organization isolation၊ permission check နှင့် real-time usage metering တို့သည် design တွင် engine type ဖြင့် abstract လုပ်ထားပြီး，protocol များသည် independent key space prefix ဖြင့် data ကို store လုပ်ကာ အခြားကို မဆောမရွေ-

  နောက်တိုင်း database protocol များကို enable လုပ်သောအခါ，storage cluster နှင့် ops system တစ်ခုတည်းကိုသာ maintain လုပ်ရပြီး，database တစ်ခုတစ်ခုအတွက် separate deployment နှင့် backup လုပ်စရာမလို။

## Next steps

- [Function runtime နှင့် extension service](./runtime.md)：Same-process serverless function၊ scheduled task နှင့် website backend infrastructure အကြောင်း လေ့လာပါ။
- [PostgreSQL provisioning နှင့် permission](../pg/provision.md)：Organization၊ database၊ role create လုပ်ကာ built-in extension များကို enable လုပ်ပါ။
- [Connection နှင့် daily usage](../pg/usage.md)：`psql`၊ language driver၊ vector search၊ scheduled task နှင့် billing query ကို သုံးပါ။
- [Production cluster](../deploy/cluster.md)：3-node high-availability သို့မဟုတ် storage-compute separation cluster ကို deploy လုပ်ပါ။

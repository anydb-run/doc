# anydb_pg_repl

ମାନକ PostgreSQL 19 ଏବଂ TiKV ମଧ୍ୟରେ ଦ୍ୱିମୁଖୀ ଲଜିକାଲ୍ ରେପ୍ଲିକେସନ୍।

ବାହାରମୁଖୀ ଦିଗରେ TiKV CDCକୁ `pgoutput` v1–v4ରେ ରୂପାନ୍ତର କରାଯାଏ; ଅପରିବର୍ତ୍ତିତ PostgreSQL 19 ଷ୍ଟାଣ୍ଡବାଇରୁ ସିଧାସଳଖ `anydb` ଉପରେ `CREATE SUBSCRIPTION` ଚଳାଇହେବ।

ଭିତରମୁଖୀ ଦିଗରେ ମାନକ ପ୍ରାଇମାରି ଡାଟାବେସ୍‌ରୁ ଡାଟା ଖାପୁଡ଼ାଯାଏ, ଅପରିବର୍ତ୍ତିତ TOAST କଲମ୍‌ଗୁଡ଼ିକୁ ବଜାୟ ରଖାଯାଏ ଏବଂ ପ୍ରତ୍ୟେକ ଲେଖାକୁ ଟ୍ୟାଗ୍ ଦିଆଯାଏ, ଯାହାଦ୍ୱାରା ବାହାରମୁଖୀ CDC ଲେଖାକୁ ପୁଣି ପ୍ରାଇମାରି ଡାଟାବେସ୍‌କୁ ଫେରାଇନଥାଏ।

## ବାହାରମୁଖୀ

`LsnTsoCodec` ଏକ TiKV କମିଟ୍ ଟାଇମ୍‌ଷ୍ଟାମ୍ପକୁ ତିନୋଟି PostgreSQL ପୋଜିସନ୍‌ରେ ମ୍ୟାପ୍ କରେ:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ଏହି ମ୍ୟାପିଂ TSOର ନିମ୍ନ 59ଟି ବିଟ୍‌ରେ ଏକ ସମ୍ପୂର୍ଣ୍ଣ କ୍ରମ ସୃଷ୍ଟି କରେ। ଷ୍ଟାର୍ଟବେଳେ `assert_commit_ts` ବ୍ୟବହାର କରି ୱିଣ୍ଡୋ ବାହାରର ଟାଇମ୍‌ଷ୍ଟାମ୍ପକୁ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯାଏ।

`PrimaryKeepalive.wal_end` ମୂଲ୍ୟ `(min_unflushed_commit_ts - 1) << 1`କୁ ଅତିକ୍ରମ କରେନାହିଁ; ହାର୍ଟବିଟ୍‌ଗୁଡ଼ିକ ଷ୍ଟାଣ୍ଡବାଇକୁ ଏପର୍ଯ୍ୟନ୍ତ ପହଞ୍ଚିନଥିବା ଟ୍ରାଞ୍ଜାକ୍ସନ୍‌କୁ ସ୍ୱୀକୃତି ଦେବେନାହିଁ।

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ଏବଂ `START_REPLICATION ... LOGICAL`କୁ ପ୍ରକ୍ରିୟାକରଣ କରେ। `systemid` ପାଇଁ `hash64(pd_cluster_id, keyspace_id)` ନିଆଯାଏ ଏବଂ PD ପରିଚୟକୁ ଉନ୍ମୋଚନ କରାଯାଏନାହିଁ।

`START_REPLICATION`ର `streaming`, `two_phase` ଏବଂ `messages` ଅପ୍ସନ୍‌ଗୁଡ଼ିକୁ ଯଥାବସ୍ଥାରେ `StreamSetup` ଏବଂ ପବ୍ଲିଶିଂ ଷ୍ଟ୍ରିମ୍‌କୁ ପଠାଯାଏ। `streaming` ପାଇଁ `proto_version` ଅତିକମ୍‌ରେ 2, ଆଉ `two_phase` ପାଇଁ ଅତିକମ୍‌ରେ 3 ହେବା ଆବଶ୍ୟକ; ସେହି ସହ ସ୍ଲଟ୍ ସୃଷ୍ଟିବେଳେ `two_phase` ସକ୍ରିୟ ଥିବା ଉଚିତ, ନହେଲେ ପ୍ରୋଟୋକଲ୍ ତ୍ରୁଟି ଫେରାଯାଏ।

ସ୍ଲଟ୍‌ର ସ୍ଥିତି `SYS_REPL_SLOT`ରେ ଲେଖାଯାଏ ଏବଂ ଲିଜ୍ epoch ଏକଦିଗୀୟ ଭାବେ ବୃଦ୍ଧି ପାଏ। ଅଧିଗ୍ରହଣ, ସ୍ୱୀକୃତି ଏବଂ ମୁକ୍ତି—ସବୁ କାର୍ଯ୍ୟ ପଢ଼ାଯାଇଥିବା ରୋରେ compare-and-put ଲେଖା କରେ; ଦୁଇଟି worker ଏକାସାଙ୍ଗେ ସମାନ epoch ଜିତିପାରିବେନାହିଁ। ପୁରୁଣା workerକୁ `LeaseFenced` ମିଳିବ ଏବଂ ସେ ସ୍ୱୀକୃତ ପୋଜିସନ୍‌କୁ ଓଭରରାଇଟ୍ କରିବେନାହିଁ। ପ୍ରତ୍ୟେକ `StandbyStatusUpdate`ବେଳେ `confirmed_commit_ts - 1` ବ୍ୟବହାର କରି PDର `SetGCBarrier`କୁ କଲ୍ କରାଯାଇ GC Barrier ସ୍ଥାପନ କରାଯାଏ; ଏହା keyspace ପ୍ରିଫିକ୍ସ ସହିତ `anydb_ks{id}_slot_{id}` ଭାବେ ଚିହ୍ନିତ ହୁଏ।

`SYS_REPL_SNAPSHOT` କ୍ଲଷ୍ଟର-ସ୍ତରରେ `SNAPSHOT 'export' | 'use' | 'nothing'` ରେକର୍ଡ ସଂରକ୍ଷଣ କରେ; ଯେକୌଣସି କୋର୍‌ର `tablesync` worker ସମାନ `snapshot_ts` ପଢ଼ିପାରିବ। ସ୍ନାପ୍‌ଶଟ୍ ଏକ୍ସପୋର୍ଟ କରିବାବେଳେ PD ସର୍ଭିସ୍ ସେଫ୍‌ପଏଣ୍ଟ୍‌କୁ ମଧ୍ୟ ରେଜିଷ୍ଟର୍ କରାଯାଏ, ଯାହାଦ୍ୱାରା ପ୍ରାରମ୍ଭିକ `COPY` ସମ୍ପୂର୍ଣ୍ଣ ହେବା ପୂର୍ବରୁ ଏହା GC ଦ୍ୱାରା ଡିଲିଟ୍ ହେବନାହିଁ।

## ଫ୍ରେମ୍

`ResolvedHeap` ଡାଟା ଷ୍ଟ୍ରିମ୍ ଏବଂ `SYS_META_OBJ` / `SYS_DDL_JOB` ଇଭେଣ୍ଟ୍‌ଗୁଡ଼ିକୁ `(commit_ts, start_ts)` ଅନୁସାରେ ଏକ କ୍ରମିକ ଧାରାରେ ମର୍ଜ କରେ।

- ଏକ୍ସଟେନ୍ସନ୍ ଟାଇପ୍‌ଗୁଡ଼ିକ (`i8..u128`, `vector`) ସେଗୁଡ଼ିକୁ ସନ୍ଦର୍ଭ କରୁଥିବା ପ୍ରଥମ `Relation ('R')` ପୂର୍ବରୁ `Type ('Y')` ପଠାଯାଏ।
- `Relation` କେବଳ `0x01` ପ୍ରାଇମାରି କି ଫ୍ଲାଗ୍ ସେଟ୍ କରେ; `NOT NULL` ଏବଂ ଡିଫଲ୍ଟ ମୂଲ୍ୟ ଷ୍ଟାଣ୍ଡବାଇ ଡିରେକ୍ଟୋରି ଦ୍ୱାରା ଯୋଗାଯାଏ।
- କୋଲ୍ଡ ମିସ୍ ହୋଇଥିବା `OldValue`କୁ `commit_ts - 1`ରେ ପୁନଃଖୋଜାଯାଏ; ତଥାପି ନ ମିଳିଲେ ତ୍ରୁଟି ଦିଆଯାଏ ଏବଂ ଅପଡେଟ୍‌କୁ କେବେ ବି ଇନ୍‌ସର୍ଟ ଭାବେ ଗଣାଯାଏନାହିଁ।
- v4 ଏବର୍ଟ୍ ରେକର୍ଡରେ 24 ବାଇଟ୍‌ର `abort_lsn` / `abort_time` ଥାଏ।
- ଟ୍ରାଞ୍ଜାକ୍ସନ୍‌ଗୁଡ଼ିକ ଧାଡ଼ି-ଧାଡ଼ିରେ ଉତ୍ପନ୍ନ ହୁଏ; ପ୍ରତ୍ୟେକ ଧାଡ଼ି ମଧ୍ୟରେ ସେଣ୍ଡିଂ କ୍ୟୁ ଖାଲି କରାଯାଏ। ଏକକ ଷ୍ଟ୍ରିମ୍ ସର୍ବାଧିକ 64 MiB (`ReplConfig::max_buffer_len`) ବଫର୍ କରିପାରିବ।

## ଭିତରମୁଖୀ

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` ଏବଂ `verify-full`କୁ ସ୍ୱୀକାର କରେ।

`PgReplSubscriber` କ୍ରମାନୁସାରେ `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, ପ୍ରାରମ୍ଭିକ `COPY` ଏବଂ `START_REPLICATION ... (origin 'none', proto_version '4')` ଚଳାଏ। `applied_lsn` ଶେଷ ଡିସ୍କ-ଲେଖା କମିଟ୍ ପଏଣ୍ଟ୍ ଦିଏ; କଲର୍ ଏହାକୁ ସ୍ଥାୟୀ ଭାବେ ସଂରକ୍ଷଣ କରି ପୁନଃସଂଯୋଗ ପରେ `resume_from`କୁ ପଠାଇପାରିବ।

`InboundState` ପ୍ରାପ୍ତ ସନ୍ଦେଶଗୁଡ଼ିକୁ `InboundSink`ରେ ପ୍ରୟୋଗ କରେ। `Origin` ସର୍ବଶେଷ ଅପଷ୍ଟ୍ରିମ୍ ଉତ୍ସ ପଏଣ୍ଟ୍ ରେକର୍ଡ କରି ସେହି ଡାଟାକୁ ଖାପୁଡ଼ାଏ; `Message` ଖାପୁଡ଼ାଯାଏ କିନ୍ତୁ ସ୍ଥିତିକୁ ବଦଳାଏନାହିଁ; `BeginPrepare` ଦ୍ୱିପର୍ଯ୍ୟାୟ ଟ୍ରାଞ୍ଜାକ୍ସନ୍ ଆରମ୍ଭ କରେ, ଆଉ `Prepare` ପରେ ଏହାକୁ `InboundSink::prepare`କୁ ଦିଆଯାଏ। `'u'` କଲମ୍ ସାମ୍ନାକୁ ଆସିଲେ ପ୍ରଥମେ TiKVର ବର୍ତ୍ତମାନର ରୋ ପଢ଼ାଯାଏ ଏବଂ ମୂଲ୍ୟଟିକୁ ପୁଣି ଲେଖାଯାଏ; ଏହା କେବେ ବି `NULL` ଲେଖେନାହିଁ।

ଡିସ୍କ-ଲେଖା ହୁକ୍‌କୁ ଏକାସାଙ୍ଗେ `session_replication_role = replica` ମଧ୍ୟ ମିଳେ; ଏଞ୍ଜିନ୍ ପ୍ରତ୍ୟେକ ଟ୍ରାଞ୍ଜାକ୍ସନ୍‌କୁ `REPL_INBOUND_SOURCE = 1` ଟ୍ୟାଗ୍ ଦିଏ, ଯାହା ବାହାରମୁଖୀ `filter_loop` ସହ ମିଶି ଦ୍ୱିମୁଖୀ ଜିରୋ-ଲୁପ୍ ଗଠନ କରେ।

## ବ୍ୟାକଏଣ୍ଡ ସୀମା

`ReplBackend` ହେଉଛି ଏକମାତ୍ର ଷ୍ଟୋରେଜ୍ କନ୍ଟ୍ରାକ୍ଟ୍। ଡିପ୍ଲୟମେଣ୍ଟ ସ୍ତରରେ keyspace କ୍ଲାଏଣ୍ଟ୍, ଡିରେକ୍ଟୋରି କ୍ୟାଶ୍ ଏବଂ PD କ୍ଲାଏଣ୍ଟ୍ ବ୍ୟବହାର କରି ଏହାକୁ କାର୍ଯ୍ୟାନ୍ୱୟନ କରାଯାଏ; `pg/repl` `pg/server` ତଳେ ଅବସ୍ଥିତ ଏବଂ କେବଳ `pg/spi` ଉପରେ ନିର୍ଭର କରେ।

`PgReplService` `ReplHandlerSpi`କୁ କାର୍ଯ୍ୟାନ୍ୱୟନ କରେ; ସଂଯୋଗଟି ଏପର୍ଯ୍ୟନ୍ତ ସର୍ଭର୍ ପାଖରେ ରହେ ଏବଂ ସର୍ଭର୍ PostgreSQL 19ର `tablesync` ଆବଶ୍ୟକତା ଅନୁସାରେ SQL ଓ ରେପ୍ଲିକେସନ୍ ନିର୍ଦ୍ଦେଶଗୁଡ଼ିକୁ ମିଶାଇ ରୁଟ୍ କରେ।

## ସୀମାବଦ୍ଧତା

- ଫିଜିକାଲ୍ ପ୍ରତିରୂପନ ଇସ୍ତାଦେଶଗୁଡ଼ିକ (`BASE_BACKUP`, `UPLOAD_MANIFEST`) ଅସ୍ୱୀକୃତ କରାଯାଏ।
- `REPLICA IDENTITY NOTHING` ଠି ଥିବା ଟେବୁଲ୍ ଉପରେ `DELETE` ଅସ୍ୱୀକୃତ ହୁଏ: `pgoutput` କି-ଟ୍ୟୁପଲ୍ ପ୍ରଦାନ କରିପାରିବ ନାହିଁ।
- `prefer` ମୋଡରେ TLS ପ୍ରଥମେ ଚାଲେ, କେବଳ ସର୍ଭର୍ ଉପଗ୍ରାଦନକୁ ଅସ୍ୱୀକାର କଲେ ହିଁ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍‌କୁ ପଛକୁ ଫେରାଯାଏ; `allow` ମୋଡରେ ପ୍ରଥମେ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍ ଚାଲେ, ସର୍ଭର୍ ପ୍ଲେନ୍‌ଟେକ୍ସଟ୍‌କୁ ଅସ୍ୱୀକାର କଲେ TLSରେ ପୁଣି ପ୍ରୟାସ କରାଯାଏ। ପ୍ରମାଣିକରଣ ବିଫଳ ହେଲେ ପୁଣି ପ୍ରୟାସ କରାଯାଏ ନାହିଁ।
- ଇଞ୍ଜିନ୍ ଓ ବ୍ୟାକେଣ୍ଡ ପରସ୍ପରଠାରୁ ଅଲଗା; TiKV ଆଡାପ୍ଟର ଓ PostgreSQL 19 କଣ୍ଟେନରର ଇଣ୍ଡ-ଟୁ-ଇଣ୍ଡ ଟେଷ୍ଟିଂ ଡିପ୍ଲଏମେଣ୍ଟ ଓ ଆନ୍ତଃଯୋଗ ସ୍ତରର ଅଂଶ।

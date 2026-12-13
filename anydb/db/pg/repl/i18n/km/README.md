# anydb_pg_repl

ការចម្លងឡូជីកទ្វេទិសរវាង PostgreSQL 19 ស្តង់ដារ និង TiKV។

ទិសចេញបម្លែង TiKV CDC ទៅជា `pgoutput` v1–v4 ឈុតបន្ទាប់ PostgreSQL 19 ដែលមិនត្រូវបានកែប្រែអាចដំណើរការ `CREATE SUBSCRIPTION` លើ `anydb` ដោយផ្ទាល់។

ទិសចូលប្រើទិន្នន័យពីឈុតមេស្តង់ដារ រក្សាទុកជួរ TOAST ដែលមិនបានផ្លាស់ប្តូរ និងដាក់ស្លាកឱ្យការសរសេរនីមួយៗ ដើម្បីទប់ទល់នឹងការដែល CDC ចេញបញ្ជូនការសរសេរទាំងនោះត្រឡប់ទៅឈុតមេវិញ។

## ទិសចេញ

`LsnTsoCodec` ផ្គូផ្គងត្រាពេលវេលាបញ្ជាក់របស់ TiKV មួយទៅនឹងទីតាំង PostgreSQL ចំនួនបី៖

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

ការផ្គូផ្គងនេះបង្កើតលំដាប់ពេញលេញលើប៊ីតទាប 59 របស់ TSO។ នៅពេលចាប់ផ្តើម `assert_commit_ts` បដិសេធត្រាពេលវេលាដែលហួសពីចន្លោះ។

`PrimaryKeepalive.wal_end` មិនលើស `(min_unflushed_commit_ts - 1) << 1` ទេ ហើយសញ្ញាចិត្តមិនបញ្ជាក់ប្រតិបត្តិការដែលមិនទាន់ត្រូវបានផ្ញើទៅឈុតបន្ទាប់នោះទេ។

`ReplHandlerSpi` ដំណើរការ `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` និង `START_REPLICATION ... LOGICAL`។ `systemid` យកតម្លៃ `hash64(pd_cluster_id, keyspace_id)` ដោយមិនបង្ហាញអត្តសញ្ញាណ PD ទេ។

ជម្រើស `streaming`, `two_phase` និង `messages` របស់ `START_REPLICATION` ត្រូវបានបញ្ជូនដោយគ្មានការកែប្រែទៅកាន់ `StreamSetup` និងស្ទ្រីមផ្សព្វផ្សាយ។ `streaming` ទាមទារឱ្យ `proto_version` មានយ៉ាងហោចណាស់ 2 ខណៈ `two_phase` ទាមទារយ៉ាងហោចណាស់ 3 និងត្រូវបានបើកនៅពេលបង្កើតស្លត់ បើមិនដូច្នោះទេ វានឹងបញ្ជូនកំហុសពិធីការ។

ស្ថានភាពស្លត់ត្រូវបានសរសេរទៅ `SYS_REPL_SLOT` ហើយ epoch នៃការជួលកើនឡើងតាមលំដាប់។ ការទាញយក ការបញ្ជាក់ និងការដោះលែង ទាំងនេះសុទ្ធតែជាការសរសេរ compare-and-put លើតួរឺដែលបានអានរួចហើយ worker ពីរមិនអាចឈ្នះ epoch ដូចគ្នាក្នុងពេលតែមួយបានទេ។ worker ចាស់នឹងទទួលបាន `LeaseFenced` និងមិនសរសេរទប់ទីតាំងដែលបានបញ្ជាក់រួចទេ។ រាល់ពេល `StandbyStatusUpdate` វាហៅ `SetGCBarrier` របស់ PD ដោយប្រើ `confirmed_commit_ts - 1` ដើម្បីដំឡើង GC Barrier ដែលមានអត្តសញ្ញាណជា `anydb_ks{id}_slot_{id}` ដោយមាន prefix keyspace។

`SYS_REPL_SNAPSHOT` រក្សាទុកកំណត់ `SNAPSHOT 'export' | 'use' | 'nothing'` ក្នុងកម្រិតក្លុស ដែលធ្វើឱ្យ `tablesync` worker លើ core ណាមួយអាចអាន `snapshot_ts` ដូចគ្នាបាន។ នៅពេលនាំចេញ snapshot វាក៏ចុះបញ្ជីចំណុចសុវត្ថិភាពរបស់សេវា PD ផងដែរ ដើម្បីទប់ទល់នឹងការដែលទិន្នន័យត្រូវបាន GC ប្រមូលសម្អាតមុនពេល `COPY` ដំបូងបញ្ចប់។

## ស៊ុម

`ResolvedHeap` រួមបញ្ចូលស្ទ្រីមទិន្នន័យ និងព្រឹត្តិការណ៍ `SYS_META_OBJ` / `SYS_DDL_JOB` ទៅជាលំដាប់តែមួយតាម `(commit_ts, start_ts)`។

- ក្នុងរបៀប A បញ្ជា `TRUNCATE` បញ្ជូន `Truncate ('T')` នៅត្រាពេលវេលាបញ្ជាក់របស់វា ដោយរួមបញ្ចូលប៊ីតជម្រើស `CASCADE` និង `RESTART IDENTITY` របស់ស្ថានីយនោះ ចុះបញ្ជីដែនដែលបានឈប់ប្រើ និងបិទសោកូដលីងដែលត្រូវលុបយឺតៗរបស់ `old_scope_id`។
- ប្រភេទពង្រីក (`i8..u128`, `vector`) ត្រូវបញ្ជូន `Type ('Y')` មុនពេលមាន `Relation ('R')` ដំបូងដែលយោងទៅវា។
- `Relation` កំណត់តែសញ្ញាសម្គាល់គន្លឹះមេ `0x01` ប៉ុណ្ណោះ ខណៈ `NOT NULL` និងតម្លៃលំនាំដើមត្រូវបានផ្តល់ដោយឌីរ៉ិចទូរីរបស់ឈុតបន្ទាប់។
- `OldValue` ដែលខ្វះពេល cold miss ត្រូវបានស្វែងរកត្រឡប់នៅ `commit_ts - 1` បើវានៅតែខ្វះ វានឹងបញ្ជូនកំហុស ហើយមិនយកការធ្វើបច្ចុប្បន្នភាពជាការបញ្ចូលថ្មីឡើយ។
- កំណត់ត្រាបញ្ឈប់របស់ v4 ផ្ទុក `abort_lsn` / `abort_time` ចំនួន 24 អូក្តេត។
- ប្រតិបត្តិការត្រូវបានបង្កើតជាតាមតួរឺ ហើយកន្លែងផ្ញើត្រូវបានសម្អាតរវាងតួរឺនីមួយៗ។ ស្ទ្រីមតែមួយអាចរក្សាទុកក្នុង buffer បានច្រើនបំផុត 64 MiB (`ReplConfig::max_buffer_len`)។

## ទិសចូល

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

`SslMode` ទទួលយក `disable`, `allow`, `prefer`, `require`, `verify-ca` និង `verify-full`។

`PgReplSubscriber` ដំណើរការ `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` ដំបូង និង `START_REPLICATION ... (origin 'none', proto_version '4')` តាមលំដាប់។ `applied_lsn` ផ្តល់ទីតាំងបញ្ជាក់ចុងក្រោយដែលបានសរសេរទៅថាស ដែលភាគីហៅអាចរក្សាទុកជាអចិន្ត្រៃយ៍ និងបញ្ជូនទៅ `resume_from` ក្រោយពេលតភ្ជាប់ឡើងវិញ។

`InboundState` អនុវត្តសារដែលទទួលបានទៅកាន់ `InboundSink`។ `Origin` កត់ត្រាទីតាំងប្រភពខាងលើចុងក្រោយ និងប្រើវា ខណៈ `Message` ត្រូវបានប្រើប្រាស់ប៉ុន្តែមិនផ្លាស់ប្តូរស្ថានភាពទេ។ `BeginPrepare` បើកប្រតិបត្តិការពីរដំណាក់កាល ហើយ `Prepare` បន្តបញ្ជូនវាទៅ `InboundSink::prepare`។ នៅពេលជួបជួរ `'u'` វានឹងអានតួរឺបច្ចុប្បន្នរបស់ TiKV មុន រួចសរសេរតម្លៃដើមត្រឡប់វិញ ហើយមិនសរសេរជា `NULL` ជាដាច់ខាត។

ពេលហុកសរសេរទៅថាសទទួលបាន `session_replication_role = replica` ផងដែរ ម៉ាស៊ីននឹងដាក់ស្លាក `REPL_INBOUND_SOURCE = 1` ឱ្យប្រតិបត្តិការនីមួយៗ ដើម្បីរួមជាមួយ `filter_loop` ខាងចេញបង្កើតវដ្តសូន្យទ្វេទិស។

## ព្រំដែនខាងក្រោយ

`ReplBackend` គឺជាកិច្ចព្រមព្រៀងផ្នែកផ្ទុកទិន្នន័យតែមួយគត់។ ស្រទាប់ដាក់ឱ្យប្រើប្រាស់អនុវត្តវាដោយប្រើ client keyspace, កាស្ជឺឌីរ៉ិចទូរី និង client PD ខណៈ `pg/repl` ស្ថិតនៅក្រោម `pg/server` និងអាស្រ័យតែលើ `pg/spi` ប៉ុណ្ណោះ។

`PgReplService` អនុវត្ត `ReplHandlerSpi` ហើយការតភ្ជាប់នៅតែស្ថិតក្រោមការគ្រប់គ្រងរបស់ភាគីមេដែរ។ វារត់ SQL និងបញ្ជាចម្លងក្នុងម៉ូដកចតាមតម្រូវការរបស់ `tablesync` ក្នុង PostgreSQL 19។

## កម្រិតកំណត់

- បដិសេចមេរៀនចម្លងរូបវន្ត (`BASE_BACKUP`, `UPLOAD_MANIFEST`)។
- `DELETE` លើតារាងដែលមាន `REPLICA IDENTITY NOTHING` នឹងត្រូវបានបដិសេច: `pgoutput` មិនអាចផ្តល់តួគន្លឹះ។
- `prefer` ប្រើ TLS ជាមុន ហើយត្រឹមតែបត់ថយទៅអត្ថបទធម្មតានៅពេលម៉ាស៊ីនមេបដិសេធការអាប់ក្រេដប៉ុណ្ណោះ; `allow` ប្រើអត្ថបទធម្មតាជាមុន ហើយបើម៉ាស៊ីនមេបដិសេចអត្ថបទធម្មតា វានឹងប្តូរទៅប្រើ TLS ដើម្បីសាកល្បងឡើងវិញ។ ការផ្ទៀងផ្ទាត់បរាជ័យមិនសាកល្បងឡើងវិញទេ។
- ម៉ាស៊ីន និងផ្នែកខាងក្រោយត្រូវបានបំបែកពីគ្នា; ការធ្វើតេស្តពីដើមដល់ចុងរវាងអាដាប់ទ័រ TiKV និងកុងត័រ PostgreSQL 19 ស្ថិតក្នុងស្រទាប់ដាក់ឱ្យប្រើប្រាស់និងបញ្ចូលគ្នា។

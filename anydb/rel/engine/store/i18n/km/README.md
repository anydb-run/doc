# anydb_store

ការរក្សាទុកទិន្នន័យបន្ទាត់ និងការផ្គង់ផ្តល់ទំនួលខុសត្រូវរបស់ anydb។

ទិន្នន័យបន្ទាត់ត្រូវបាន codify តាម TiKV Row Format v2 ជាមួយ checksum CRC32។ ក្នុង `values` ជា payload v2 គ្មាន label (integer តាម width តូចបំផុត little-endian, floating-point ប្រើ 8-byte comparable encoding, text និង vector ជា raw bytes) ដូច TiKV `write_v2_as_datum` ឬ checksum bytes ត្រូវបានគណនាតាម specification នៃ `encode_for_checksum` ដែលជា `i64_le`, `u64_le`, `u32_le(len) || raw`។ Checksum ត្រូវបានគណនាឡើងវិញដោយផ្ទាល់លើ raw payload slice, partial column projection មិន decode ឬ copy column ដែលមិនបាន request។ នៅពេល read, project តាម column mask, column ដែលខ្វះ ដោយស្វ័យប្រវត្តិ យក `ColumnMeta::default_val`, ដូច្នេះ `ADD COLUMN DEFAULT <ថេរ>` មិនចាំបាច់ rewrite row ដែលមានរួចមកទេ។

នៅ Mode A, គ្រប់ read key និង write key នៃ shared table មាន `_scope_id` រាល់, scan range ត្រូវបាន clamp នៅ `[0x04 || scope, 0x04 || (scope + 1))`, ដូច្នេះ គ្មាន cross-org read។

Transaction layer បញ្ជាគ្នា 3 រាប៖ pessimistic, optimistic និង pipeline៖ single-key point lock ប្រើ `WakeUpModeForceLock`, multi-key batch lock ប្រើ `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` map ទៅ TiKV 9 shared lock, `FOR UPDATE` / `FOR NO KEY UPDATE` map ទៅ exclusive lock, ទាំងពីរ support `NOWAIT` និង `SKIP LOCKED`។

`READ COMMITTED` ដោយស្វ័យប្រវត្តិ បើក `RcCheckTs`៖ conflict ត្រូវបាន retry ដោយ bounded នៅក្នុង `TimeoutBudget`; paginated scan បើក scan ឡើងវិញ នៅពេល timestamp refresh, ដើម្បីជៀសវាង statement មួយ ឃើញ snapshot ផ្សេងគ្នា រវាង ឌើ។

`SAVEPOINT` នៅ local overlay រក្សាទុក writes, `NOTIFY` និង lock strength នៃ គ្រប់ key នៅ កម្រិត ជាន់, rollback ទៅ sub-transaction ដោះស្រាយ តែ row locks ដែល បាន បន្ថែម នៅ ជាន់ នេះ; នៅពេល ជាន់ នេះ upgrade outer shared lock ទៅ exclusive, rollback ត្រឡប់ ទៅ shared, outer lock មិន ផ្លាស់ប្តូរ។ Locks ដែល ត្រូវ release dedupe ដោយ hash set, rollback cost សមាមាត្រ តាម ចំនួន locks នៅ ជាន់ នេះ។

`SERIALIZABLE` តាមរយៈ `Mutation::Lock` នៃ point read key និង table-level `SYS_SSI_EPOCH` version row check, ត្រឹម ទំនួលខុសត្រូវ នៅពេល commit ដោយ reject concurrent write skew ហើយ return `40001`។ Read set locks និង epoch row prewrite ទាំងអស់ មាន `DoConstraintCheck`, ដើម្បីជៀសវាង TiKV 9 skip version conflict check។ ដោយផ្ទាល់ call `SqlTxn::scan*`, តាម range prefix ចុះឈ្មោះ epoch: unsigned ឬ public handle primary key និង Mode A scope មិនអាច បែងចែក បាន តាម bytes, ដូច្នេះ ចុះឈ្មោះ ទាំង epoch គ្មាន scope និង candidate scope, ដើម្បីជៀសវាង Mode B scan ខក តាម table-level phantom read។ Epoch នៃ table ឬ scope ដូចគ្នា ត្រូវបាន read តែម្តង។

## ការប្រើប្រាស់

ឧទាហរណ៍ខាងក្រោម បើក `mock` feature, បញ្ជា in-process mock cluster ដោយផ្ទាល់៖

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Writes នៅ local overlay, មិនចូល TiKV រហូតដល់ commit។
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interface

### Row Storage

- `TableStore::new`៖ តភ្ជាប់ table descriptor និង primary key columns, ពិនិត្យ physical table number និង Mode A scope។
- `TableStore::row_key`, `row_range`៖ scoped row key និង range។
- `TableStore::get`, `batch_get`, `scan`៖ read តាម column mask, missing columns បំពេញ ដោយ catalog default value; `batch_get` ពិនិត្យ transaction overlay ជាមុន, ផ្តល់ keys ដែល មិន hit ទៅ snapshot batch read ម្តង, សម្រាប់ `BatchPointGet` និង `IndexLookUp` ប្រើ។
- `TableStore::scan_index`៖ scan secondary index; នៅ `SERIALIZABLE`, ចុះឈ្មោះ table-level predicate version ផងដែរ។ Key range បំប្លែង `Included` / `Excluded` endpoint ទៅ half-open scan boundary។
- `TableStore::put_row`, `insert`, `update`, `delete`៖ writes និង secondary index maintenance; `put_row` មិន maintain index; `tier_policy` reject ពេល ពិនិត្យ ទំនួលខុសត្រូវ ត្រឡប់ `Error::ReadOnlyTier` (`25006`)។ `insert` បន្ថែម `Assertion::NotExist` សម្រាប់ primary row key និង non-degraded `NULL` unique index key, duplicate insert ត្រូវបាន prewrite reject។ Delete និង update reuse អ្វី ដែល បាន read រួច, delete តែ decode key និង predicate columns; covering index delete តែ ប្រើ `IndexSpec::key_of` សម្រាប់ បង្កើត key, ដូច្នេះ `INCLUDE` columns មិនចាំបាច់ ចូល ទៅក្នុង delete projection។
- `TableStore::prepare_backfill`៖ បង្កើត reusable index spec សម្រាប់ online index building, ផ្តល់ DDL backfill ប្រើ តាម row។
- `encode_row`, `decode_row`៖ Row v2 encoding និង decoding; payload គ្មាន label, `decode_row` គណនា CRC32 ឡើងវិញ លើ raw payload តាម TiKV specification។

### Transaction

- `SqlTxn::begin_mock`, `begin_tikv`៖ បង្កើត transaction, `SqlTxnCfg` កំណត់ isolation level, concurrency mode, `txn_source` និង timeout budget។ `begin_mock` ត្រូវបាន compile តែពេល បើក `mock` feature; production build ដោយស្វ័យប្រវត្តិ មិន បញ្ចូល in-process mock cluster។
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`៖ point read ពិនិត្យ overlay ជាមុន, បន្ទាប់មក អាន TiKV snapshot; `batch_get` ផ្តល់ តែ keys ដែល មិន hit overlay ទៅ ម្តង តែ ម្តង បាច់ សន្ញា; scan អាន pagination និង ផ្សំ ក្នុង local writes, local delete មិន make result តិចជាង `limit`; post-pipeline flush range scan មិន បាន support។
- `SqlTxn::lock_key_li`, `get_for_update`៖ lock តាម `LockStrength` និង `LockWait`; `NoWait` ត្រឡប់ `55P03`, `SkipLocked` skip ក្នុង conflicting keys។
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`៖ sub-transaction writes និង notification buffer; base depth មិន record overlay upper undo log, `RELEASE` និង `ROLLBACK TO` ផ្ទាល់ pop ចេញ ពី sub-transaction log និង បញ្ចូល ទៅ parent layer, មិន clone តាម គ្រប់ key។
- `SqlTxn::flush_chunk`៖ បើកការសរសេរតាមជួរតែនៅពេលគ្មានចាប់ជំរិតបែបប្រុងប្រយ័ត្ន និងគ្មានចំណុចរក្សាទុកប៉ុណ្ណោះ; ក្រោយសរសេររួច បដិសេធចេញ `ROLLBACK TO SAVEPOINT`។
- `SqlTxn::commit`、`rollback`៖ មុនបញ្ជូន អនុវត្តការផ្ទៀងផ្ទាត់ SSI ហើយពេលបោះបង់ ដោះចាប់ជំរិតទាំងអស់ភ្លាមៗ។ TiKV ពិតប្រាកដប្រើ `RcCheckTs` នៅលើ `start_ts` ដើម្បីរកឃើញការបញ្ជូនដែលកើតឡើងព្រមគ្នាម្តងតែមួយ ដោយលែងសុំត្រីកាលកាលពី PD បន្ថែមទៀត; កម្មវិធីក្លែងធ្វើវិញស្ទូចតារាងកំណែក្នុងស្រុក។
- `SqlTxn::attach_schema_validator`៖ ភ្ជាប់ភស្តុតាងអាជ្ញាប័ណ្ណក្នុងស្រុករបស់ថ្នាក់; ពេលអាជ្ញាប័ណ្ណនៅមានសុពលភាព និងកំណែដូចគ្នា ការបញ្ជូននឹងរំលងការស្ទូចឌីរ៉ិចទូរី ប៉ុន្តែពេលអាជ្ញាប័ណ្ណផុតកំណត់ ឬកំណែមិនត្រូវគ្នា នឹងត្រឡប់ទៅពិនិត្យរបាំងឌីរ៉ិចទូរីដែលមានសិទ្ធិជាផ្លូវការវិញ។
- `SqlTxn::record_usage`、`usage_pending`、`TxnUsageBuf`៖ កត់ត្រា `UsageDelta` (បៃត់ខ្សែទិន្នន័យ បៃត់សន្ទស្សន៍ និងចំនួនខ្សែទិន្នន័យដែលបានសរសេរ) តាមជម្រៅនៃចំណុចរក្សាទុក; `RELEASE` រួមបញ្ចូល រីឯ `ROLLBACK TO` បោះបង់ចោល ហើយត្រូវបានបង្រួបបញ្ចូលតែនៅក្នុង `TxnOutcome.usage` របស់ `COMMIT` ប៉ុណ្ណោះ។

### ស្ថានភាព និងកំហុស

- `IsolationLevel`៖ `ReadCommitted`、`RepeatableRead`、`Serializable`។
- `TxnStateTag`៖ `Idle`、`Active`、`Failed`; ក្រោយបរាជ័យ អនុញ្ញាតតែការបោះបង់ប៉ុណ្ណោះ លេខកំហុស `25P02`។
- `Error::sqlstate`៖ `40001` បរាជ័យក្នុងការធ្វើសេរីយ៉ាល់, `55P03` ក្លុកមិនអាចប្រើបាន, `57014` ពេលវេលារង់ចាំរបស់បញ្ជាបានផុត, `25P04` ពេលវេលារង់ចាំរបស់ប្រតិបត្តិការបានផុត, `25P03` ពេលវេលារង់ចាំនៅពេលស្ងប់ស្ងាត់ក្នុងប្រតិបត្តិការបានផុត, `25006` ជាន់តែអានប៉ុណ្ណោះ, `0A000` មិនទ្រទ្រង់; កំហុសដាក់ស្នាមស្ដីពីឌីរ៉ិចទូរី និងសន្ទស្សន៍ បន្តប្រើ SQLSTATE របស់ខ្លួន ហើយស្របគ្នាជាមួយ `to_pg_diag().sqlstate`។

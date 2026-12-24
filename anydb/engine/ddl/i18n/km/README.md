# anydb_ddl

ក្រាប DDL អនឡាញ និង refresh materialized view នៃ anydb។

`DdlJob` ត្រូវបានបែងចែកតាម `hash64(org_id)` ទៅក្នុង shard ច្រើនរបស់ `SYS_DDL_JOB`  មួយ organization មួយប្រើ key ផ្ទាល់ខ្លួនសម្រាប់ `CREATE` កិច្ច `ALTER` កិច្ច `DROP`  គ្មាន global lock ក៏គ្មាន hot row ទេ។

`TRUNCATE` និង `DROP TABLE` គ្រាន់តែប្តូរ physical table ID ឬ scope នៅក្នុង catalog transaction តែមួយ ដក table description ចេញ ហើយនាំ row range ចាស់ និង index range ទាំងអស់ទៅ GC queue។ ការបំបាត់ range ត្រូវបានដំណើរការដោយ `GcCoordinator` នៃរាល់ Keyspace៖ គ្រាន់តែពេល GC safe point នៃ PD API v2 និង service safe point ទាំងពីរបានឆ្លង `drop_ts` ទើបហៅ `unsafe_destroy_range` ដូច្នេះ foreground latency មិនពាក់ព័ន្ធនឹងទំហំ table ទេ។

`CREATE INDEX` ត្រូវបានអនុវត្តតាម 4 ដំណាក់កាល `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`៖ `WriteOnly` ចាប់ផ្តើម index maintenance សម្រាប់ write ថ្មី `WriteReorg` ក្នុងរយៈពេលនោះ backfill ជួរមានត្រឹមត្រូវតាម bounded transaction គ្រាន់តែ `Public` ដែល optimizer មើលឃើញ ហើយ progress នៃរាល់ដំណាក់កាលត្រូវបានសរសេរចូល `SYS_DDL_JOB`។

`ADD COLUMN DEFAULT <ថេរ>` គ្រាន់តែ update `ColumnMeta::default_val` ហើយ increment `table_version`  អ្នកអាន (read side) បំពេញ column តាម default value មិនត្រូវការ scan ទេ។ Default value ដែលផ្លាស់ប្តូរដូច `random()` ឬ sequence ប្តូរទៅ backfill ជា bounded batch។

`ALTER TABLE` គ្រាន់តែ rewrite catalog description និង OID mapping  ហាមប្តូរ physical table ID ឬ scope  ការផ្លាស់ប្តូរ physical identity ត្រូវប្រើ `TRUNCATE`។

Mode A table ដែល share Region ប្រើ `StaleRead(target_ts)` ជាមួយ transaction diff write-back  មិន freeze Region ទេ។ គ្រាន់តែ table ដែល own physical table តែមួយ ហើយ admin បានអនុម័ត ហើយ `target_ts >= gc_safe_point` ទើបហៅ Region-level flashback។

Materialized view គាំទ្រ atomic table swap សម្រាប់ full refresh និង concurrent refresh ដែលពឹងផ្អែកលើ unique key outer join។ Concurrent refresh ប្រើ unique key ជា paging ដើម្បីអាន snapshot ទាំងសង  submit តាម bounded transaction ជា diff តូចបំផុត  មិននាំ snapshot ណាមួយទាំងមូលចូល memory ទេ។ CDC incremental maintenance គ្រាន់តែ accept query ដែល algebraic maintainable ហើយប្រើ `SYS_IVM_LEASE` single-writer lease ដើម្បី fence multi-node refresh។

រាល់ catalog write ត្រូវបាន commit ជាមួយ `commit_ts` នៅក្នុង transaction តែមួយ  ហេតុការណ៍ schema ដែល CDC មើលឃើញ និង DML ត្រូវបាន sort តាម commit order ដោយត្រឹមត្រូវ។

## ការប្រើប្រាស់

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL នៃមួយ organization ត្រូវបាន serial  shard ផ្សេងៗមិនរងប៉ះពាល់។
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interface

### Queue shard

- `DdlQueue::new` កិច្ច `shard_of`  បែងចែកតាម organization ទៅក្នុង shard ថេរ។
- `DdlQueue::submit` កិច្ច `next` កិច្ច `pending` កិច្ច `complete`  សរសេរ អាន និងលុប job នៅក្នុង shard។
- `DdlQueue::try_lease`  យក lease នៃ shard តែមួយ  shard ផ្សេងៗអាចត្រូវបាន lease ប្រកួតគ្នា។

### ការ build ឡើងវិញ និង recycle table

- `DdlExecutor::truncate_table`  Mode B ប្តូរ physical table ID ថ្មី  Mode A បង្កើន scope  ត្រលកង GC job ដែលត្រូវនឹង range ចាស់។
- `DdlExecutor::drop_table`  ដក table description និង OID mapping ចេញ ហើយ register range ទាំងអស់។
- `DdlExecutor::alter_table`  increment table version ហើយ atomically rewrite description និង OID mapping  ការផ្លាស់ប្តូរ physical identity ត្រូវបាន reject។
- `DdlExecutor::create_index`  បង្កើត index អនឡាញ  ត្រលកង final description ចំនួនជួរដែល backfill `job_id` និង shard  ពេល fail ដាក់ label job ជា `Failed`  ដំណាក់កាលដែលបាន commit អាច resume តាមនេះ។
- `DdlOutcome.reset_byte_li` / `ResetTableByte`  `DROP` កិច្ច `TRUNCATE` រកសុញ logic byte counter នៃ table តំណាក់កាល  រឿង billing មិនត្រូវការរង់ចាំ drift reconciliation ទេ។
- `GcQueue::enqueue` កិច្ច `drain` កិច្ច `advance_and_drain`  លុប range គ្រាន់តែពេល safe point បានឆ្លង `drop_ts`។
- `GcQueue::acquire_lease`  យក ឬ renew lease តាម compare-and-write នៃ catalog row  ពេល concurrent race គ្រាន់តែមួយ core ដែលជោគជ័យ  expired lease ត្រូវបាន fence ដោយ `lease_epoch` ខ្ពស់ជាង។
- `prefix_next` កិច្ច `table_range`  ត្រឹមត្រូវសម្រាប់ range ដែលមិន overflow  ពេល `i64::MAX` បញ្ចប់នៅ `b'u'`។

### Column និង recovery

- `DdlExecutor::add_column`  constant default value ត្រូវបានសរសេរចូល catalog ផ្ទាល់  volatile default value ត្រលកង `BackfillJob`។
- `DdlExecutor::run_backfill`  បែងចែក scan job តាម local Region cache  បង្កើតជួរមានត្រឹមត្រូវជា batch  ចម្ងាប់រៀបចំនឹង `not_fill_cache` និង `internal_ddl` source  ពេល write conflict បន្ថយ batch size ហើយ retry  រវាង loop ធ្វើ cooperative yield  ទាំងអស់បង្គោលដោយ `TimeoutBudget`។
- `DdlExecutor::flashback_shared`  `StaleRead` scan ជាមួយ diff write-back  ជួរ និង secondary index ទាំងអស់ត្រូវបាន recovery នៅក្នុង transaction តែមួយ  មិន freeze Region ទេ។
- `DdlExecutor::flashback_isolated`  ពិនិត្យ admin authorization និង safe point រួចហៅ `RegionFlashbackHook`។
- `load_table`  អាន table description ថ្មីបំផុតតាម catalog object key។

### Materialized view និង incremental maintenance

- `MatView`  អត្តសញ្ញា ឈ្មោះ physical table ដែលមើលឃើញ refresh generation ថេរ  តើបាន fill ឬទេ និង list នៃ candidate unique index៖ `MatView::new` បង្កើត filled view  `MatView::new_without_data` បង្កើត unfilled view។
- `UniqueIndex` កិច្ច `UniqueIndexSpec`  unique index description ដែលចាំបាច់សម្រាប់ concurrent refresh  គ្រាន់តែ simple column unique index ដែល valid មិន partial មិន deferred មិន expression ដែលអាចប្រើសម្រាប់ diff matching។
- `validate_concurrent`  បដិសេធ unfilled view ឬ concurrent refresh ដែលខ្វះ unique index សមស្រប  ត្រលកង `55000`។
- `refresh_full`  atomically swap `phys_table_id`  ដាក់ old table range ទៅ `DestroyHost` សម្រាប់ delayed recycle ហើយបង្កើន refresh generation។
- `refresh_concurrently`៖ អានស្នាប់ថ្មីនិងចាស់តាមទំព័រតាមគន្លឹះតែមួយគត់ ហើយបញ្ជូនភាពខុសគ្នាអប្បបរមាតាមប្រតិបត្តិការដែលមានដែនកំណត់។ `begin_refresh` កាន់កាប់ដែនកំណត់ការធ្វើបច្ចុប្បន្នភាពតាមទស្សនៈជាមុនសិន ការធ្វើបច្ចុប្បន្នភាពព្រមគ្នាចំនួនពីរទទួល `RefreshEpochChanged` ដោយផ្ទាល់។ ប្រសិនបើបរាជ័យកណ្តាលផ្លូវ ដោះដែនកំណត់និងសម្គាល់ថាទស្សនៈត្រូវការផ្ទុកឡើងវិញពេញលេញ ជៀសវាងការឈានដល់ស្ថានភាពដែលតារាងដែលអាចមើលឃើញនៅក្នុងស្ថានភាពធ្វើបច្ចុប្បន្នភាពពាក់កណ្តាលដោយគ្មានស្លាក។
- `MatViewHost`៖ ជាតួឯកដែលទទួលបន្ទុកការប្តូរតារាង ស្តាំពេលអានដែលចែករំលែក ការស្កេនស្នាប់តាមទំព័រ ការអនុវត្តភាពខុសគ្នាតាមប្រតិបត្តិការតែមួយ ការកាន់កាប់ដែនកំណត់ការធ្វើបច្ចុប្បន្នភាពនិងការដោះដែនកំណត់នៅពេលបរាជ័យ។ ការអនុវត្តភាពខុសគ្នាត្រូវតែផ្ទៀងផ្ទាត់ `expected_phys_table_id` និង `expected_refresh_epoch`។
- `ViewShape`、`action_for`៖ កំណត់ថាតើការស្វែងរកអាចរក្សាទុកតាមបែបបន្ថែមបានឬអត់។ ការត្រួតពិនិត្យនិងការបញ្ចេញតារាងតែមួយ ការភ្ជាប់ខាងក្នុងតាមសោធននិងសោធាដែលមានដែនកំណត់ ព្រមទាំង `COUNT`/`SUM`/`AVG` បង្កើតជា `Delta`។ ករណីផ្សេងទៀតត្រឡប់ទៅធ្វើបច្ចុប្បន្នភាពពេញលេញវិញ។
- `ivm_lease_key`៖ កិច្ចសន្យាជួលសម្រាប់ការរក្សាទុកតាមបែបបន្ថែមស្ថិតនៅក្នុង `SYS_IVM_LEASE`។ គន្លឹះត្រូវបានបង្កើតឡើងពីអង្គការ មូលដ្ឋានទិន្នន័យ និងទស្សនៈ។
- `acquire`、`renew`、`mark_applied`、`release`៖ រក្សាទុកកិច្ចសន្យាជួលតាមរយៈការប្រៀបធៀបនិងការសរសេរ។ `acquire` បដិសេធសញ្ញាណអ្នកមានសិទ្ធិសូន្យ (ត្រឡប់ `22023`)។ កិច្ចសន្យាជួលដែលផុតកំណត់ត្រូវបានគ្រប់គ្រងដោយ epoch ខ្ពស់ជាង ហើយអ្នកសរសេរចាស់ត្រូវបានដាក់ក្នុងដែនកំណត់នៅពេលសរសេរលើកក្រោយ។

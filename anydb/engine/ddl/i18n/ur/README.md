# anydb_ddl

anydb کا آن لائن DDL اور materialized view refresh layer۔

`DdlJob` کو `hash64(org_id)` کے ذریعے `SYS_DDL_JOB` کے متعدد shards میں تقسیم کیا جاتا ہے؛ مختلف organization کی `CREATE`، `ALTER`، `DROP` اپنی اپنی key سے چلتی ہیں — نہ کوئی global lock ہے، نہ کوئی hot row۔

`TRUNCATE` اور `DROP TABLE` صرف ایک catalog transaction میں physical table number یا scope مبادلہ کرتے ہیں، table descriptor ہٹا دیتے ہیں، اور پرانے row ranges کے ساتھ تمام index ranges کو GC queue میں لکھتے ہیں۔ Range destruction ہر Keyspace کے `GcCoordinator` کے ذریعے چلاتا ہے: صرف جب PD API v2 کا GC safe point اور service safe point دونوں `drop_ts` سے آگے نکل جائیں، تب `unsafe_destroy_range` کال ہوتی ہے، اس لیے foreground وقت table کے سائز سے آزاد ہے۔

`CREATE INDEX` `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` چار مراحل میں آگے بڑھتا ہے: `WriteOnly` سے نئی لکھاوٹ index maintain کرتی ہے، `WriteReorg` کے دوران bounded transactions میں موجودہ rows کی backfill ہوتی ہے، صرف `Public` optimizer کے لیے قابلِ نظر ہوتا ہے، اور ہر مرحلے کی progress `SYS_DDL_JOB` میں لکھی جاتی ہے۔

`ADD COLUMN DEFAULT <مستقل مقدار>` صرف `ColumnMeta::default_val` کو اپ ڈیٹ کرتا ہے اور `table_version` بڑھاتا ہے؛ reader side default value سے column پُر کرتا ہے، کوئی scan ضروری نہیں۔ `random()`، sequence وغیرہ volatile default values کے لیے bounded batch backfill استعمال ہوتا ہے۔

`ALTER TABLE` صرف catalog description اور OID mapping دوبارہ لکھتا ہے؛ physical table number یا scope بدلنا ممنوع ہے — physical identity بدلی `TRUNCATE` سے ہی ممکن ہے۔

مشترکہ Region والی Mode A tables `StaleRead(target_ts)` کے ساتھ transaction differential writeback استعمال کرتی ہیں، Region freeze نہیں ہوتی؛ صرف exclusive physical table کے لیے، administrator authorization اور `target_ts >= gc_safe_point` کی صورت میں، Region level flashback کال ہوتی ہے۔

Materialized view atomic table-swap full refresh اور unique key outer join پر مبنی concurrent refresh سپورٹ کرتا ہے۔ Concurrent refresh unique key کی صفحہ بندی سے دونوں طرف کی snapshots پڑھتا ہے، bounded transactions میں کم از کم differential commit کرتا ہے، اور کسی بھی snapshot کو مکمل memory میں load نہیں کرتا۔ CDC incremental maintenance صرف algebraically maintainable queries قبول کرتی ہے اور `SYS_IVM_LEASE` single-writer lease سے multi-node refresh کو fence کرتی ہے۔

تمام catalog writes اپنے `commit_ts` کے ساتھ ایک ہی transaction میں commit ہوتے ہیں؛ CDC کو نظر آنے والے structural changes اور DML بالکل commit order میں مرتب ہوتے ہیں۔

## استعمال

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
  // اسی organization کی DDL serial ہوتی ہے، دوسرے shards پر کوئی اثر نہیں۔
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## انٹرفیس

### Shard Queue

- `DdlQueue::new`، `shard_of`：organization کو fixed shard میں hash کرتا ہے۔
- `DdlQueue::submit`، `next`، `pending`، `complete`：shard کے اندر tasks کی لکھاوٹ، پڑھائی اور حذف۔
- `DdlQueue::try_lease`：ایک shard کی lease لینا؛ مختلف shards ایک ساتھ leased ہو سکتے ہیں۔

### ٹیبل ری بلڈ اور ری کوری

- `DdlExecutor::truncate_table`：Mode B میں نیا physical table number مختص کرتا ہے، Mode A میں scope آگے بڑھاتا ہے، پرانے range کے مطابق GC task واپس دیتا ہے۔
- `DdlExecutor::drop_table`：table descriptor اور OID mapping ہٹاتا ہے اور تمام ranges رجسٹر کرتا ہے۔
- `DdlExecutor::alter_table`：table version بڑھاتا ہے اور description اور OID mapping کو atomic طور پر دوبارہ لکھتا ہے؛ physical identity کی تبدیلی reject کی جاتی ہے۔
- `DdlExecutor::create_index`：آن لائن index بناتا ہے، final description، backfilled rows، `job_id` اور shard واپس دیتا ہے؛ ناکامی پر task کو `Failed` نشان زد کرتا ہے، committed stages پر اسی کو واپس چلا کر آگے بڑھا جا سکتا ہے۔
- `DdlOutcome.reset_byte_li` / `ResetTableByte`：`DROP`، `TRUNCATE` commit پر متعلقہ table کے logical byte counter صفر کر دیتے ہیں، billing side کو drift reconciliation کا انتظار نہیں کرنا پڑتا۔
- `GcQueue::enqueue`، `drain`، `advance_and_drain`：صرف safe point `drop_ts` سے آگے جانے کے بعد ranges حذف ہوتی ہیں۔
- `GcQueue::acquire_lease`：catalog row کی compare-and-write کے ذریعے lease حاصل یا renew ہوتی ہے؛ concurrent contest میں صرف ایک core کامیاب ہوتا ہے، expired lease کو higher `lease_epoch` سے fence کیا جاتا ہے۔
- `prefix_next`، `table_range`：overflow-free range upper bound؛ `i64::MAX` پر `b'u'` پر ختم۔

### کالمانز اور ری کوری

- `DdlExecutor::add_column`：constant default value براہِ راست catalog میں لکھی جاتی ہے؛ volatile default value پر `BackfillJob` واپس دیتا ہے۔
- `DdlExecutor::run_backfill`：local Region cache کے ذریعے scan tasks کو تقسیم کرتا ہے، batches میں موجودہ rows دوبارہ لکھتا ہے؛ request میں `not_fill_cache` اور `internal_ddl` source شامل ہے، write conflict پر batch سڑکا کر دوبارہ کوشش کرتا ہے، loops کے درمیان cooperative yielding کرتا ہے، پورا عمل `TimeoutBudget` سے محدود ہے۔
- `DdlExecutor::flashback_shared`：`StaleRead` scan کے ساتھ differential writeback، rows اور تمام secondary indexes ایک ہی transaction میں بحال ہوتے ہیں، Region freeze نہیں ہوتا۔
- `DdlExecutor::flashback_isolated`：administrator authorization اور safe point verify کرنے کے بعد `RegionFlashbackHook` کال کرتا ہے۔
- `load_table`：catalog object key سے تازہ ترین table descriptor پڑھتا ہے۔

### مٹیریلائزڈ ویو اور incremental maintenance

- `MatView`：view identifier، نام، visible physical table، monotonic refresh generation، filled یا unfilled، اور candidate unique indexes کی فہرست؛ `MatView::new` filled view بناتا ہے، `MatView::new_without_data` unfilled view بناتا ہے۔
- `UniqueIndex`، `UniqueIndexSpec`：concurrent refresh کے لیے unique index description؛ صرف valid، non-partial، non-deferred، non-expression simple column unique indexes differential matching کے لیے قابلِ استعمال ہیں۔
- `validate_concurrent`：unfilled view یا مناسب unique index کی عدم موجودگی پر concurrent refresh مسترد کر کے `55000` واپس دیتا ہے۔
- `refresh_full`：`phys_table_id` کو atomic swap کرتا ہے، پرانی table range کو `DestroyHost` کو delayed reclamation کے لیے دیتا ہے، اور refresh generation آگے بڑھاتا ہے۔
- `refresh_concurrently`：منفرد کلید کے مطابق نئے اور پرانے اسنیشاٹس کو صفحہ بندی کرتے ہوئے پڑھیں اور محدود ٹرانزیکشن کے ذریعے کم از کم فرق جمع کرائیں؛ `begin_refresh` پہلے ویو کی ریفریش فینس پر قبضہ کرتا ہے، دوسری متوازی ریفریش کو براہِ راست `RefreshEpochChanged` موصول ہوتا ہے، درمیان میں ناکامی ہو تو فینس آزاد کیا جاتا ہے اور ویو کو مکمل دوبارہ لوڈ کے لیے نشان زد کیا جاتا ہے، تاکہ قابلِ مشاہدہ جدول بے نشان نیم ریفریش حالت میں نہ رہے۔
- `MatViewHost`：جدول کی تبدیلی، مشترکہ پڑھائی ٹائم اسٹیمپ، صفحہ بند اسنیشاٹ اسکین، ایک ہی ٹرانزیکشن میں فرق کا اطلاق، ریفریش فینس کا قبضہ اور ناکامی پر اسے آزاد کرنے کا میزبان کردار؛ فرق کے اطلاق کے لیے `expected_phys_table_id` اور `expected_refresh_epoch` کی تصدیق لازمی ہے۔
- `ViewShape`، `action_for`：یہ طے کرتے ہیں کہ کوئری کو کیا جزوی طور پر برقرار رکھا جا سکتا ہے؛ ایک ہی جدول کا فلٹرڈ پروجیکشن، محدود پرائمری-فارن کی اینر جوائن اور `COUNT`/`SUM`/`AVG` سے `Delta` تیار کیا جاتا ہے، باقی صورتوں میں مکمل ریفریش پر واپسی۔
- `ivm_lease_key`：جزوی برقراری کا لیز `SYS_IVM_LEASE` میں موجود ہے، کلید تنظیم، ڈیٹا بیس اور ویو پر مشتمل ہے۔
- `acquire`، `renew`، `mark_applied`، `release`：موازنہ اور تحریر کے ذریعے لیز برقرار رکھی جاتی ہے؛ `acquire` صفر مالک سینٹل کو مسترد کرتا ہے (واپسی `22023`)، مدت ختم لیز کو اعلیٰ epoch سے سنبھالا جاتا ہے، اور پرانا لکھنے والا اگلی تحریر کے وقت فینس میں پھنس جاتا ہے۔

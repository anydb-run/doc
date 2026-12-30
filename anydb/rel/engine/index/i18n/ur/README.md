# anydb_index

anydb کے ثانوی انڈیکس، کلسٹرڈ ویلیوز، ویکٹر انڈیکس اور آن لائن ری بیک فِل۔

کی-ویلیو انکوڈنگ کو TiKV 9 کے `IndexScanExecutor` کے ساتھ سختی سے مطابقت رکھنے کے لیے ترتیب دیا گیا ہے: منفرد کلسٹرڈ انڈیکس کو `IndexValueForClusteredIndexVersion1` میں لکھا جاتا ہے، عام انڈیکس میں ہینڈل کو کی کے آخر میں ضمیمہ کیا جاتا ہے؛ PostgreSQL کے `NULLS DISTINCT` اور `NULLS NOT DISTINCT` دونوں کے متعین معنوی اثرات ہیں۔ جزوی اور ایکسپریشن انڈیکس کو لکھنے سے پہلے مقامی طور پر قدر معلوم کی جاتی ہے، `INCLUDE` سے کور ہونے والے کالموں کی مقامی ویلیوز محفوظ کی جاتی ہیں، اور انہیں `KvScan` ڈیکوڈ کرتا ہے، TiKV تک پُش ڈاؤن نہیں کیا جاتا۔

ویکٹر انڈیکس KV ایڈجیسنسی لسٹ اور `VectorFloat32` بائنری لی آؤٹ فراہم کرتا ہے، Mode A کے `[0x04, scope]` تقسیم کے مطابق پارٹیشن بناتا ہے، اور L2، کوسائن اور داخلی ضرب کی بازیافت کی حمایت کرتا ہے۔ آن لائن انڈیکس بنانے کے لیے `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` اسٹیٹ مشین استعمال ہوتی ہے، اور صرف `Public` حالت آپٹیمائزر کے لیے مرئی ہوتی ہے۔

## استعمال

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // کی کالم، INCLUDE کالم اور ہینڈل کو ڈیکوڈ کریں، ٹیبل پر واپس جانے کی ضرورت نہیں۔
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## انٹرفیس

### کی اور ویلیو

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`۔
- `Handle`: `Int` کے مستقل آٹھ بائٹس؛ `Common` (تمام Mode A ٹیبلز سمیت) ورژن شدہ ہیڈر `tail_len | 125 | 1 | 127 | u16_be(len)` استعمال کرتا ہے۔
- `IndexSpec::entry`: `UNIQUE NULLS [NOT] DISTINCT` کے مطابق فیصلہ کرتا ہے کہ ہینڈل اور ویلیو مارکر ضمیمہ کیے جائیں یا نہیں؛ `IndexSpec::key_of` صرف کی کو انکوڈ کرتا ہے، تاکہ ڈیلیٹ اور اوور رائٹ انڈیکس اسے دوبارہ استعمال کر سکیں۔
- `IndexSpec` پہلی بار استعمال ہونے پر مشترکہ کی پریفکس کو کیش کرتا ہے، جس کے بعد آنے والے انٹریز اور ڈیکوڈنگ میں لی آؤٹ کی بار بار جانچ نہیں کی جاتی۔
- `IndexSpec::decode`: کی کالم، `INCLUDE` کالم اور ہینڈل بحال کرتا ہے۔
- `supports_tikv_index_pushdown`: اگر `INCLUDE` کالم موجود ہو تو `false` لوٹاتا ہے۔

### جزوی انڈیکس اور ایکسپریشن انڈیکس

- `ExprPlan`: `compile_expr` کے ذریعے ڈائریکٹری میں موجود بائٹس سے کمپائل کیا جاتا ہے، اور `anydb_expr` کے فلیٹ IR ایویلیویشن کو دوبارہ استعمال کرتا ہے۔
- `Maintainer::on_update`: جب شرط `false/NULL <-> true` کے درمیان تبدیل ہو، تو صرف متعلقہ انٹریز شامل یا حذف کی جاتی ہیں۔

### ویکٹر انڈیکس

- `KvHnsw`: ایڈجیسنسی قطار، ویکٹر قطار، ٹم اسٹون قطار اور یکجا کیے جانے والے قطار کے کی رینج؛ Mode A کا اسکوپ فطری طور پر الگ تھلگ رہتا ہے۔
- `KvHnswIndex::put_node`، `enqueue`، `flush_delta`، `mark_tombstone`، `search`: لکھنے، یکجا کرنے، ٹم اسٹون لگانے اور بازیافت کے افعال؛ بازیافت اسپارس گراف پر محدود پڑوس مکمل کر کے انجام پاتی ہے، اس لیے مکمل ویکٹر اسکین میں تبدیل نہیں ہوتی۔
- `KvHnswIndex::with_logical_prefix`: SQL فزیکل ٹیبل پریفکس کو کال کرنے والے کے لوژیکل پریفکس سے بدل دیتا ہے، تاکہ Valkey Search جیسے غیر SQL انجن الگ تنظیم اور ریکوری ڈومینز میں ایک ہی نفاذ استعمال کر سکیں۔
- `KvHnswIndex::with_hnsw_params`: پہلی بار کنفیگریشن قطار لکھنے پر استعمال ہونے والے `M` اور `EF_CONSTRUCTION` مقرر کرتا ہے۔
- `UpperLayerCache`: `BoundedLru` پر مبنی ایڈجیسنسی قطار کا صرف پڑھنے والا کیش؛ ہٹ ہونے پر ٹم اسٹون قطار اضافی طور پر نہیں پڑھی جاتی، اور یکجا کرنے سے صرف تبدیل کی گئی کی ختم ہوتی ہے۔

### آن لائن ری بیک فِل

- `IndexState`: `Absent`، `DeleteOnly`، `WriteOnly`، `WriteReorg`، `Public`۔
- `Maintainer::on_insert`، `on_delete`، `backfill`: حالت کے مطابق لکھنے اور حذف کرنے کی دیکھ بھال کا فیصلہ کرتے ہیں۔
- `write_reorg_batch`: ایک TiKV ٹرانزیکشن میں محدود تعداد میں تاریخی انٹریز لکھتا ہے؛ اگر پہلے مرحلے کی کمیٹ `one_pc_commit_ts` لوٹائے تو عمل فوراً ختم ہو جاتا ہے اور الگ `Commit` نہیں بھیجا جاتا۔ دو مرحلوں کی کمیٹ میں `min_commit_ts` اور `tso` میں سے زیادہ قدر لی جاتی ہے، اور کمیٹ ناکام ہونے پر قفل کو ممکن حد تک رول بیک کیا جاتا ہے۔ `NULLS DISTINCT` کے ڈی گریڈ شدہ انٹریز کے ساتھ اب `Assertion::NotExist` ضمیمہ نہیں کیا جاتا، اس لیے دوبارہ ری بیک فِل کرنے پر غلطی سے منفردت کا تضاد نہیں سمجھا جائے گا۔

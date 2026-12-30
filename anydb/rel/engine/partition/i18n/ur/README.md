# anydb_partition

anydb کا ڈیکلیرتیو پرتیشن لیول۔

`RANGE`، `LIST`، `HASH` اور کثیر تہی ذیلی پرتیشنز ایک ہی پرتیشن ڈائریکٹری شیئر کرتے ہیں۔ ہر پرتیشن کے پاس الگ `phys_table_id` ہوتا ہے، `DROP PARTITION` صرف ایک فزیکل انٹروال ختم کرتا ہے اور اس میں لگنے والا وقت تاریخی قطاروں کی تعداد سے وابستہ نہیں۔

پرتیشن پرننگ کا تعلق TiKV میں ابھی تک نافذ نہ ہونے والے `TypePartitionTableScan` سے نہیں ہے: پلانر پہلے پیشود کے مطابق پرن کرتا ہے، پھر میٹ پرتیشنز کو باؤنڈڈ متوازی `Append` میں پھیلاتا ہے۔ رینج راؤٹنگ مسلسل سرحدوں پر بائنری سرچ ہے، لسٹ راؤٹنگ ایک نارملائزڈ ٹیپل سرچ ہے، ہیش راؤٹنگ ایک ماڈیولو سرچ ہے۔

پرتیشنز کے درمیان `UPDATE` میں جب ذریعہ اور منزل کی فزیکل ٹیبلز مختلف ہوں تو ایک مرحلے کی ٹرانزیکشن ممنوع ہوتی ہے، اور سب کچھ ایک ہی Percolator ٹرانزیکشن کے ذریعے انجام پاتا ہے۔ مٹرائلائزڈ ویو رفرش اور CDC انکریمنٹل میینٹیننس کے لیے `anydb_ddl` دیکھیں۔

## استعمال

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // جب ایک پرتیشن میٹ ہو تو صرف ایک اسکین بھیجا جاتا ہے؛ جب دہزاروں پرتیشنز میٹ ہوں تو ونڈو اب بھی بجٹ سے اُتر نہیں جاتی۔
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## انٹرفیس

### پرتیشن ڈائریکٹری

- `SchemeCfg`، `PartitionScheme::new`: پارٹیشن کلید، اسٹرٹیجی اور روٹ ٹیبل شناخت کا اعلان؛ کنسٹرکشن پر باؤنڈری ودتھ، ٹائپ اور اوورلیپ کی تصدیق کی جاتی ہے۔
- `PartitionMeta`: پارٹیشن نام، لوژکل ٹیبل نمبر، فزیکل ٹیبل نمبر، اختیاری `TierPolicy` اوور رائڈ اور لائف سائیکل اسٹیٹ۔
- `PartitionDirectory::route`: ہر لیول کی پارٹیشن کلید کے ذریعے لیف پارٹیشن تک راؤٹنگ، `INSERT`/`UPDATE` کے استعمال کے لیے۔
- `PartitionDirectory::prune`: `PartPred` کے مطابق پرون کر کے رینج آرڈر میں لیف لیسٹ واپس دیا جاتا ہے؛ `Detached` پارٹیشن خودکار طور پر خارج ہو جاتے ہیں۔
- `PartitionDirectory::attach`، `create_default`: نئے پارٹیشن شامل کرنے سے پہلے `DEFAULT` پارٹیشن کے موجودہ ریز کا اسکین کیا جاتا ہے؛ نئی باؤنڈری یا اسیکلیٹ پارٹیشن پر میٹ ہونے پر رد کیا جاتا ہے۔
- `PartitionDirectory::set_tier_policy`: پارٹیشن کے لحاظ سے ٹیبل لیول اسٹرٹیجی کو اوور رائڈ؛ `Hash` پارٹیشن رینج پر مبنی آٹو ٹائرنگ کو مسترد کرتے ہیں۔
- `begin_detach`، `poll_detach`، `drop_partition`: دو مرحلے کی علیحدگی؛ پہلے نئی رائٹس مسترد کی جاتی ہیں اور اس پارٹیشن اور اس کے سب ٹری کے ہر لیف فزیکل ٹیبل پر پرانے ٹرانزیکشنز مکمل ہونے کا انتظار کیا جاتا ہے، پھر ان فزیکل ٹیبلز کو تباہ کیا جاتا ہے، ناکامی پر دوبارہ کال ممکن ہے۔
- `PartitionDirectory::publication_identity`：`publish_via_partition_root` درست ہونے پر منطقی جدول نمبر روٹ جدول سے لیا جاتا ہے، جبکہ طبعی جدول نمبر ہمیشہ پتی تقسیم کی طرف اشارہ کرتا ہے۔

### فائن آؤٹ اور منظم ابتدائی توقف

- `FanoutBudget`：`kv/flow` کی خودموافق ونڈو کو ڈھانپتا ہے، `max_in_flight` ایک ونڈو میں بیک وقت کام کرنے کی زیادہ سے زیادہ حد طے کرتا ہے۔
- `AppendPlan::execute`：ونڈوز کے مطابق اسکین جمع کرائے جاتے ہیں، میزبان ونڈو کے اندر بیک وقت عمل کرتا ہے، ونڈوز کی تعداد تقسیموں کی تعداد کے ساتھ خطی طور پر بڑھتی ہے، اور بیک وقت چل رہے اسکینز کی تعداد محدود رہتی ہے۔
- `AppendPlan::execute_stream`：ہر صفحہ مکمل ہوتے ہی اسے کال کرنے والے فریق کو استعمال کے لیے دے دیا جاتا ہے، اور سابقہ تقسیم سطریں محفوظ نہیں رکھی جاتیں؛ جب کال بیک `ControlFlow::Break` لوٹائے تو فوراً روک دیا جاتا ہے، مزید تقسیمیں اسکین نہیں کی جاتیں، اور ہر ونڈو کے آغاز میں بیان کے بجٹ کی جانچ کی جاتی ہے۔
- `OrderedAppendPlan`：جب `ORDER BY` مکمل رینج تقسیم کلید سے شروع ہو اور کوئی باقی فلٹر شرط موجود نہ ہو، تو تقسیموں کے ترتیب کے مطابق اسکین کرکے قبل از وقت اختتام کیا جاتا ہے؛ ڈیفالٹ تقسیم، غیر رینج حکمتِ عملی، یا غیر ہم آہنگ ترتیب کی صورت میں خودکار طور پر عام `Append` پر واپس آ جاتا ہے۔ مختصر صفحہ مکمل طور پر استعمال نہ ہونے کی صورت میں اسے میزبان کی خلاف ورزی سمجھا جاتا ہے۔

### تقسیموں کے درمیان سطریں کی منتقلی

- `MovePlan`：ماخذ/مقصد پاتھ، تقسیم کلید کی دو تہیں، پرانی اور نئی سطریں اور ان کے انڈیکس آئٹمز، نیز دوبارہ جانچ کی ضرورت والے منفرد قیود۔
- `move_row`：پرانی سطح کو لاک کیا جاتا ہے اور اس کی قدریں منصوبے میں درج پرانی سطح سے مطابقت رکھتی ہیں یا نہیں، اس کی تصدیق کی جاتی ہے؛ پھر پرانی سطح اور انڈیکس حذف کیے جاتے ہیں، مقصد کی حدود اور منفرد قیود کی تصدیق کی جاتی ہے، اور نئی سطح اور انڈیکس داخل کیے جاتے ہیں۔ PostgreSQL کے ترتیب کے مطابق `BEFORE UPDATE`، `BEFORE/AFTER DELETE`، `BEFORE/AFTER INSERT` اور `RETURNING` کو ٹرگر کیا جاتا ہے؛ `BEFORE UPDATE` ایونٹ میں OLD اور NEW دونوں قدریں بھی شامل ہوتی ہیں۔ لاک کی گئی قدریں مطابقت نہ رکھیں تو `40001` لوٹایا جاتا ہے، تاکہ بیک وقت ترمیم شدہ سطریں منتقل نہ ہوں۔
- ماخذ اور مقصد کے طبعی جدول مختلف ہونے کی صورت میں `MoveTxnReq::forbid_one_pc` ہمیشہ درست رہتا ہے؛ بیک اینڈ پھر بھی ون اسٹیج کمیٹ پر خطا لوٹاتا ہے۔
- `MoveHost`：ٹرانزیکشن کے اندر لاک کرنا، سطریں اور انڈیکس پڑھنا اور لکھنا، منفرد ہونے کی جانچ، اور ٹ

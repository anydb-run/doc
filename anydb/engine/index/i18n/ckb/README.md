# anydb_index

ئیندیکسی دووەمی anydb، نرخی کڵۆستەرد، ئیندیکسی ڤێکتۆری و پڕکردنەوەی ئۆنلاین.

کۆدینگە کلی-نرخی بە وردی ڕاستی TiKV 9 `IndexScanExecutor`ـە: ئیندیکسی یەکتەری کڵۆستەرد `IndexValueForClusteredIndexVersion1` تۆمار دەکات، ئیندیکسی ئاسایی هاندڵ لە کۆتایی کلیلەکە دەزێنێتەوە، `NULLS DISTINCT` و `NULLS NOT DISTINCT`ـی PostgreSQL هەردووکیان مانای دیاریکراویان هەیە. ئیندیکسی پارتیاڵ و ئیندیکسی ئیكسپرێشۆن پێش نووسین بە شێوەی ناوخۆیی پێشانە دەکەن، ستۆنە `INCLUDE` کۆڤەرەران نرخی ناوخۆیی پاشەکەوت دەکەن، کە `KvScan` دیکۆد دەکات و بۆ TiKV نەخۆڵێنێتەوە.

ئیندیکسی ڤێکتۆری خاڵی ئاڤانسیی KV و ڕێکخستنی دووانەی `VectorFloat32` پیشان دەدات، بە بەشکردنی `[0x04, scope]`ـی Mode A، پشتیوانی گەڕانی L2، کۆساین و زەرەی ناوکی دەکات. دروستکردنی ئۆنلاینی ئیندیکس مەکانیزمی دۆخی `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` بەکار دەهێنێت، تەنیا `Public` بۆ ۆپتیمایزەر دیارە.

## بەکارهێنان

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

  // دیکۆدکردن بۆ ستۆنە کلیلەکان، ستۆنە `INCLUDE`ـەکان و هاندڵ، بەبێ پێویستی گەڕانەوە بۆ تەبڵ.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## ئینتەرفەیس

### کلیل و نرخ

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` هەشت بایتی فیکسە؛ `Common` (کە هەموو تەبڵە Mode Aـەکانی تێدایە) سەرەتای ڤێژنکراوی `tail_len | 125 | 1 | 127 | u16_be(len)` بەکار دەهێنێت.
- `IndexSpec::entry`: بەپێی `UNIQUE NULLS [NOT] DISTINCT` ئارەزووی دەکات کە هاندڵ زیاد بکرێتەوە و نیشانەی نرخی دایە؛ `IndexSpec::key_of` تەنیا کلیلی کۆد دەکات، بۆ بەکارهێنانەوە لە سڕینەوە و ئیندیکسی کۆڤەرەردا.
- `IndexSpec` لە بەکارهێنانی یەکەمدا پێشکەوتی کلیلی هاوبەشی پاشەکەوت دەکات، تۆمەرەکانی داهاتوو و دیکۆدکردن جارێکی تر ساختەڕەوی دیارەندە ناکەن.
- `IndexSpec::decode`: ستۆنە کلیلەکان، ستۆنە `INCLUDE`ـەکان و هاندڵ دەگەڕێنێتەوە.
- `supports_tikv_index_pushdown`: کاتێک ستۆنە `INCLUDE`ـەکان هەن `false` دەگەڕێنێتەوە.

### ئیندیکسی پارتیاڵ و ئیندیکسی ئیكسپرێشۆن

- `ExprPlan`: بە `compile_expr` لە بایتەکانی دایرەکتۆری ڕازدەکرێتەوە، پێشانەی IR تەختی `anydb_expr` بەکار دەهێنێتەوە.
- `Maintainer::on_update`: کاتێک پێشۆڕک لە `false/NULL <-> true` گۆڕانکاری بۆتەوە، تەنیا ئەو تۆمەرانەی پەیوەندیدار زیاد دەکرێنەوە یان دەسڕدرێنەوە.

### ئیندیکسی ڤێکتۆری

- `KvHnsw`: ڕێژە کلیدەکانی هێڵە ئاڤانسییەکان، هێڵە ڤێکتۆرییەکان، هێڵە مۆبۆنییەکان و ڕیزی کۆدەستەوەکردنی چاوەڕوانکراو؛ دۆمەینی Mode A بە شێوەی سروشتی جیابووەتەوە.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: نووسین، کۆدەستەوەکردن، مۆبۆن و گەڕان؛ گەڕان لەسەر گرافی سکارس بە ناوچەی سنووردار تەواو دەکات، ناکرێت ببێتە وەرگێڕانەوە بۆ سکانی تەواوی ڤێکتۆری.
- `KvHnswIndex::with_logical_prefix`: پێشکەوتی لۆجیکیی ڕاوەدێنەری لە جیاتی پێشکەوتی تەبڵی فیزیکیی SQL دەسەپێنێت، بۆ ئەوەی ئەنجنە نە-SQLـەکان وەکی Valkey Search لە ڕێکخستن و ڕاوێژی جیاوازدا هەمان جۆشبوون بەکاربهێنن.
- `KvHnswIndex::with_hnsw_params`: `M` و `EF_CONSTRUCTION`ـەکە دیاری دەکات کە لە نووسینی یەکەمی هێڵی ڕێکخستندا بەکاردێن.
- `UpperLayerCache`: کشی تەنیا-خوێندنەوەی هێڵە ئاڤانسییەکان لەسەر بنەمای `BoundedLru`؛ لە کاتی تێکشوودا هێڵی مۆبۆن بە زیاد نەخوێندرێتەوە، کۆدەستەوەکردن تەنیا کلیلە گۆڕدراوەکانی نایار دەکات.

### پڕکردنەوەی ئۆنلاین

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: بەپێی دۆخ دیاری دەکات کە نووسین و سڕینەوە ڕابگیرێت یان نا.
- `write_reorg_batch`: لە ناو یەک ڕاوێژی TiKVـدا ژمارەی سنووردارێکی تۆمەرە مێژوویییەکان دەنووسێت؛ کاتێک ڕاوێژی یەک-قۆناغی `one_pc_commit_ts` دەگەڕێنێتەوە، بێر کۆتایی دەهێنێت و `Commit` ڕەوانە ناکاتەوە. ڕاوێژی دوو-قۆناغی گەورەترین `min_commit_ts` و `tso` وەردەگرێت، کاتێک ڕاوێژکردن سەرکەوتوو نەبێت، هەوڵ دەدرێت قوفڵەکان ڕابگێڕدرێنەوە. تۆمەرە دابەشکراوەکانی `NULLS DISTINCT` نیشانەی `Assertion::NotExist` نەزیاد دەکەن، پڕکردنەوەی دووبارە هەڵەی دیارکردنی کۆنفلیکتی یەکەتیی نادات.

# anydb_index

የanydb ሁለተኛ ደረጃ ኢንዴክሶች፣ የክላስተር እሴቶች፣ የቬክተር ኢንዴክሶች እና በመስመር ላይ ዳግም ማሞላት።

የቁልፍ-እሴት ኢንኮዲንግ ከTiKV 9 `IndexScanExecutor` ጋር በፍጹም ይጣፋል፤ ልዩ የክላስተር ኢንዴክስ ወደ `IndexValueForClusteredIndexVersion1` ይጻፋል፣ መደበኛ ኢንዴክሶች ደግሞ ሃንድልን በቁልፉ መጨረሻ ላይ ይጨምራሉ፤ የPostgreSQL `NULLS DISTINCT` እና `NULLS NOT DISTINCT` ሁለቱም የተወሰነ ትርጉም አላቸው። አካል ኢንዴክሶች እና የአገላለጽ ኢንዴክሶች ከመጻፍ በፊት በአካባቢው ይሰላሉ፤ `INCLUDE` የሸፈነባቸው ኮሎሞች እንደ አካባቢያዊ እሴቶች ይቀመጣሉ፣ `KvScan` ደግሞ ይነቅናቸዋል፤ ወደ TiKV አይላኩም።

የቬክተር ኢንዴክሶች የKV ጎረቤትነት ሰንጠረዥ እና የ`VectorFloat32` ባይነሪ አወቃቀር ይሰጣሉ፤ በMode A የ`[0x04, scope]` ፓርቲሽን መሠረት ይከፋፈላሉ፣ L2፣ ኮሳይን እና ውስጣዊ ውጤት ፍለጋዎችን ይደግፋሉ። በመስመር ላይ ኢንዴክስ ማዘጋጀት የ`Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` የሁኔታ ማሽንን ይጠቀማል፤ `Public` ብቻ ለኦፕቲማይዘር ይታያል።

## አጠቃቀም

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

  // ቁልፍ ኮሎሞችን፣ INCLUDE ኮሎሞችን እና ሃንድልን ይነቅናል፤ ወደ ገጽ መመለስ አያስፈልግም።
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## መገናኛዎች

### ቁልፍ እና እሴት

- `index_key`፦ `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`።
- `Handle`፦ `Int` ቋሚ ስምንት ባይቶች ነው፤ `Common` (ሁሉንም Mode A ገጾች የሚያካትት) ደግሞ የታየት ራስ `tail_len | 125 | 1 | 127 | u16_be(len)`ን ይጠቀማል።
- `IndexSpec::entry`፦ `UNIQUE NULLS [NOT] DISTINCT` መሠረት ሃንድልን እና የእሴት ምልክት መጨመር ወይም አለመጨመር ይወስናል፤ `IndexSpec::key_of` ቁልፉን ብቻ ይኮዳል፣ ይህም ለማስወገድ እና ለኢንዴክስ ማሸጋገር እንደገና ለመጠቀም ነው።
- `IndexSpec` ለመጀመሪያ ጊዜ ሲጠቀም የጋራ የቁልፍ ቅድመ መለያን ያስቀምጣል፤ ቀጣዮቹ አባላት እና የማነብ ሂደቶች ደግሞ አወቃቀሩን እንደገና አይፈትሹም።
- `IndexSpec::decode`፦ የቁልፍ ኮሎሞችን፣ `INCLUDE` ኮሎሞችን እና ሃንድልን ይመልሳል።
- `supports_tikv_index_pushdown`፦ `INCLUDE` ኮሎሞች ሲኖሩ `false` ይመልሳል።

### አካል ኢንዴክሶች እና የአገላለጽ ኢንዴክሶች

- `ExprPlan`፦ `compile_expr` ከመለኪያ ውስጥ ከሚገኙት ባይቶች ይሰራል፣ የ`anydb_expr`ን ጠፍጣፋ IR ለመሥራት ደግሞ ይጠቀማል።
- `Maintainer::on_update`፦ ፕሪዲኬቱ `false/NULL <-> true` መካከል ሲለወጥ፣ ተጓዳኙን አባል ብቻ ይጨምራል ወይም ይሰርዛል።

### የቬክተር ኢንዴክሶች

- `KvHnsw`፦ የጎረቤት መስመሮች፣ የቬክተር መስመሮች፣ የቀብር ምልክት መስመሮች እና ለማዋሃድ በመጠበቅ ላይ ያሉት የቁልፍ ክልሎች፤ Mode A የሥራ ወሰን በተፈጥሮ ይነጣጥራል።
- `KvHnswIndex::put_node`፣ `enqueue`፣ `flush_delta`፣ `mark_tombstone`፣ `search`፦ ለመጻፍ፣ ለማዋሃድ፣ ለቀብር ምልክት እና ለመፈለግ ናቸው፤ ፍለጋው በሰፊ ግራፍ ላይ በተወሰነ ጎረቤትነት ይሙላል፣ ሙሉ የቬክተር ስካን ሆኖ አይወርድም።
- `KvHnswIndex::with_logical_prefix`፦ የSQLን የአካል ገጽ ቅድመ መለያ በጠራሚው የሎጂክ ቅድመ መለያ ይተካል፤ ይህም Valkey Search እና ሌሎች ያልሆኑ SQL ኢንጂኖች በተናጠል የተደራጁ የማከማቻ እና የማጽዳት ዓውዶች ውስጥ ተመሳሳይ አተገባበርን እንዲጋሩ ያስችላል።
- `KvHnswIndex::with_hnsw_params`፦ ለመጀመሪያ ጊዜ የመጻፍ የቅንብር መስመር ሲጠቀም የሚጠቀሙትን `M` እና `EF_CONSTRUCTION` ይወስናል።
- `UpperLayerCache`፦ `BoundedLru` ላይ የተመሠረተ የጎረቤት መስመሮች ለማንበብ ብቻ የሚሆን ካሽ ነው፤ ሲገኝ ተጨማሪ የቀብር ምልክት መስመሮችን አይነብም፣ ማዋሃዱም የተሻሻሉትን ቁልፎች ብቻ ያስተካክላል።

### በመስመር ላይ ዳግም ማሞላት

- `IndexState`፦ `Absent`፣ `DeleteOnly`፣ `WriteOnly`፣ `WriteReorg`፣ `Public`።
- `Maintainer::on_insert`፣ `on_delete`፣ `backfill`፦ በሁኔታው መሠረት ጽሑፍ እና ማስወገድን መጠበቅ ወይም አለመጠበቅ ይወስናሉ።
- `write_reorg_batch`፦ በአንድ TiKV ትራንዝክሽን ውስጥ የተወሰነ ብዛት ያላቸውን የታሪክ አባላት ይጽፋል፤ በመጀመሪያው ደረጃ `one_pc_commit_ts` ሲመለስ በቀጥታ ይጠናቀቃል፣ ተጨማሪ `Commit` አይልክም። በሁለት ደረጃ ምትረባ `min_commit_ts` እና `tso` ከሁለቱ የሚበልጠውን ይወስናል፤ ምትረባው ሲከሽፍም ሉክን በተቻለ መጠን ይመልሳል። `NULLS DISTINCT` የተቀነሱ አባላት ከእንግዲህ `Assertion::NotExist`ን አያካትቱም፤ ዳግም ማሞላትም የልዩነት ግጭትን በስህተት አይገልጽም።

# anydb_autoid

የ anydb ራስ-ማላመድ ራስ-ጨምሪያ ID ማከፋፈያና ወሰን ያለው የሜሞሪ መስኮት።

እያንዳንዱ ቅደም ተከተል በሜሞሪ ውስጥ ከተወሰዱ IDዎች አንድ ጎባጠሚያ ይይዛል፤ መደበኛ ማስገቢያዎች TiKVን ዳግም አይጠይቁ። መስኮቱ ሲጠናቀቅ ብቻ አንድ የሁኔታ ማዘመን በመጠቀም ቀጣዩን ጎባጠሚያ ይወስዳል። እርምጃ ከ 8 ጀምሮ በ 1 ደቂቃ ውስጥ ከጠናቀቀ ይደገፋል፤ ከንቅት ጊዜ ወሰን ካለፈ በተጠቀመው መጠን መሠረት ይቀንሳል። ይህም የቡድን ማስገቢያዎች ጥቂት RPCዎችን እንዲጠቀሙ ሲያደርግ፣ ከእንደገና መጀመር ወይም ከመሰረዝ በኋላ የሚቀሩ ባዶ ቦታዎችንም በጣም ያነሰ ያደርጋል።

መስኮቶቹ በቋሚ አቅም ያለው LRU ውስጥ ይቀመጣሉ፤ አንድ ኮር ቢበዛ `65536` ቅደም ተከተሎችን በቋሚነት ይይዛል፣ ስለዚህ የተከላ ብዛት መጨመር የሂፕ ሜሞሪን አያሳድግም።

## አጠቃቀም

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // ግጭት ሲከሰት ያልተጠቀሰውን የመጨረሻ ID በቦታው ለመመለስ ግን ባዶ ቦታ አይተድ።
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // በብዙ መስመር INSERT አንድ ጊዜ ቀጣይ ክልል ይወሰዳል።
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` በጠራሚው ይላካል፤ ሙከራዎች የTTL ወሰኖችን በትክክል መቆጣጠር ይችላሉ፤ በምርት አካባቢ ሞኖቶኒካል ሚሊሰከንድ ሰዓት ይጠቀማል።

## መገናኛ

### መስኮትና እርምጃ

- `AutoIdKey`፦ በ `AutoIdKey::system(kind, tenant_id, db_id)` ወይም `AutoIdKey::column(tenant_id, db_id, table_id, col_id)` ይገነባል፤ የኮለም ቅደም ተከተል 31-ቢት የሰንጠረዥ ቁጥርንና 32-ቢት የኮለም ቁጥርን ወደ `seq_id` ይኮዳል፤ የስርዓት መለያ ክልል ከፍተኛውን ቢት ይጠቀማል። `from_raw(tenant_id, db_id, seq_id)` ከ `SYS_AUTOID` የተገኘውን ሦስትዮሽ ተጠቅሞ ተመሳሳይ ቁልፍን ዳግም ይገነባል።
- `AutoIdKind`፦ `Int2` / `Int4` / `Int8` ከSQL ቅደም ተከተሎች ጋር ይዛመዳሉ፤ `Oid`፣ `PhysTable`፣ `Tenant`፣ `Database`፣ `Schema`፣ `Table`፣ `Scope`፣ `View`፣ `Sequence`፣ `RowId`፣ `GinDoc`፣ `GcTask`፣ `DdlJob` ደግሞ ከክላስተር አጠቃላይ መለያ ክልሎች ጋር ይዛመዳሉ።
- `AutoIdCfg`፦ `max_entry = 65536`፣ `ttl_ms = 60000`፣ `min_step = 8`፣ `max_step = 32768`፣ `max_step_i32 = 4096`።
- በቀዝቃዛ ማስጀመር ጊዜ `step = 8`፤ መስኮቱ በTTL ውስጥ ከጠናቀቀ `step = (step * 2).min(max_step)` ይሆናል።
- TTL ጊዜው ሲያልቅ መስኮቱ ግን ገና ካልጠናቀቀ የቀሩትን IDዎች ይጥላል፤ ያልተጠቀሙ ወይም ከሁለት TTL በላይ ከንቅትነት ያሉ 8 ወደ ይመለሳሉ፤ ከግማሽ በላይ የተጠቀሙ ግን ያለፈውን እርምጃ ይጠብቃሉ፣ ይህም በወሰን አካባቢ የሚኖር መዋዠቅን ይከላከላል፤ በሌላኛው ጉዳይ `used.next_power_of_two()` መሠረት በአንድ ደረጃ ይቀንሳል።
- እያንዳንዱ ማንሳት በ `type_max - current` ይገደባል፣ የኮለም ዓይነት ከፍተኛ ወሰን ፈጽሞ አይበልጥም፤ በእውነት ከጠናቀቀ `AutoIdErr::Overflow` ይመለሳል፣ SQLSTATE ደግሞ `22003` ነው።

### ወሰን ያለው ካሽ

- `BoundedAutoIdCache`፦ የ `hio_slab::Slab` ስሎቶች፣ በውስጥ የሚገባ `u32` ሁለት-አቅጣጫዊ የተሳሰረ ዝርዝርና `ihash::HashMap` ኢንዴክስ ይጠቀማል፤ ማግኘት፣ ማስገባትና ማስወገድ ሁሉም O(1) ናቸው።
- `hio::try_register_reclaim`ን ይመዝግባል፤ የሜሞሪ ጫና ሲኖር ወደ ግማሽ አቅም ይቀንሳል፤ `reclaim(target_cnt)` በእጅ ወጥ ማቅረጽ ያስችላል።
- `sweep_expired(now_ms)` ከንቅትነት የቆዩ መስኮቶችን ያጽዳል፤ `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` ለDROPና ለርቀት DDL ማሳሰር ይጠቀማሉ፣ `clear()` ደግሞ መላውን ካሽ ያጽዳል።
- ለአንድ ትኩስ ቁልፍ የሚከናወኑ ተመሳሳይ ማከፋፈያዎች በአካባቢያዊ `SingleFlight` አማካይነት ወደ አንድ የማከማቻ RPC ይዋሃዳሉ፤ የሚጠብቁትም አዲሱን መስኮት በጋራ ይጠቀማሉ።

### ቡድንና የሕይወት ዑደት

- `alloc_batch(key, kind, count, now_ms)`፦ በካሽ ውስጥ በቂ ቀሪ ካለ በቀጥታ ይከፋፍላል፤ በቂ ካልሆነ `step.max(count.next_power_of_two()).max(count)` መሠረት አንድ ጊዜ ይወስዳል፣ ይህም ቀጣይና ጥብቅ በሆነ የጨማሪ ቅደም ተከተል ክልል እንዲመለስ ያረጋግጣል፤ የዓይነት ቀሪ ካልበቃ `Overflow` ይመለሳል፣ በካሽ ውስጥ ያሉትን የቀሩ IDዎች ግን ለነጠላ-መስመር ማከፋፈያ ይጠብቃል።
- `try_rollback_last(key, allocated_id)`፦ ይህ ID አሁንም በአካባቢያዊው መስኮት ውስጥ የተሰጠው የመጨረሻ እሴት ከሆነ ብቻ `next`ን ወደ ኋላ ይመልሳል፤ ለ `ON CONFLICT` ዳግም ላይ ለመሞከር ይጠቅማል።
- `rebase(key, kind, min_next_val, now_ms)`፦ የማከማቻውን የመነሻ ደረጃ በሞኖቶኒካል ሁኔታ ወደፊት ይገፋል፣ በተመለሰው የመነሻ ደረጃም አካባቢያዊውን መስኮት ያስማማል፤ ግልጽ `INSERT`፣ `setval` ወይም `RESTART` ከተከናወነ በኋላ ግጭት አይከሰትም። የአካባቢያዊው መስኮት መጨረሻ ወደ የመነሻ ደረጃው ይገፋል፤ የዓይነቱ ከፍተኛ ወሰን ከደረሰ ግን ጠቃሚ የማይሆኑ የማከማቻ ጥያቄዎችን አይልክም።

### ማከማቻ

- ቁልፉ `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be` ነው።
- `TiKvAutoIdStore`፦ በ `SYS_AUTOID` ላይ በተመሳሳይ `start_ts` መጀመሪያ ያንብባል ከዚያ ይጽፋል፤ የሌለው ረድፍ `Assertion::NotExist`ን፣ የሚኖር ረድፍ ደግሞ `Assertion::Exist`ን ይጠቀማል፤ ግጭት ከተከሰተ በ 1–16 ሚሊሰከንድ ወሰን ያለው ያደገ ጊዜ በመጠቀም ዳግም ይሞክራል፣ ቢበዛ 16 ዙሮች፤ ሁሉም ከጠናቀቁ `40001` ይመለሳል።
- `AutoIdStore::fetch_add_budget`፦ የጠራሚውን `TimeoutBudget` ለንባብ፣ ለቅድመ-ጽሑፍና ለማስረጃ ማስገባት ይላካል፤ በእያንዳንዱ ዙር መጀመሪያ የጊዜ ወሰን ይፈትሻል፣ ጊዜው ካለፈ `57014` ይመለሳል።
- `MemAutoIdStore`፦ ለሙከራና ለነጠላ-ማሽን አሠራር የሚውል ቀላል-መስመር የሜሞሪ አፈጻጸም ነው፤ `pause_next_fetch()` በሜሞሪ አፈጻጸም ብቻ የሚቀርብ የተወሰነ የሙከራ ጉድጓድ ነው።
- `SysIdAllocator`፦ በተመሳሳይ ራስ-ማላመድ የመስኮት ካሽ ላይ የሰንጠረዥ፣ የስኬማ፣ የእይታ፣ የቅደም ተከተል፣ OID፣ የመስመር ቁጥር፣ የGIN ሰነድ ቁጥር፣ የGC ተግባር ቁጥርና የDDL ሥራ ቁጥር ማከፋፈያን ይሰጣል፤ ሁሉም ሁኔታ የሌላቸው ኖዶች አንድ የመነሻ ደረጃ ረድፍን በጋራ ይጠቀማሉ።

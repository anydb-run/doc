# anydb_index

anydb ၏ ဒုတိယအဆင့် index များ၊ clustered value များ၊ vector index များနှင့် online backfill။

Key-value encoding သည် TiKV 9 `IndexScanExecutor` နှင့် တင်းကျပ်စွာ ကိုက်ညီသည် - unique clustered index ကို `IndexValueForClusteredIndexVersion1` သို့ ရေးသွင်းပြီး၊ သာမန် index များတွင် handle ကို key ၏ နောက်ဆုံးပိုင်းတွင် ထပ်ဆောင်းသည်။ PostgreSQL ၏ `NULLS DISTINCT` နှင့် `NULLS NOT DISTINCT` နှစ်မျိုးစလုံးတွင် သတ်မှတ်ထားသော အဓိပ္ပာယ်ရှိသည်။ Partial index နှင့် expression index များကို ရေးသွင်းမီ local တွင် evaluate လုပ်ပြီး၊ `INCLUDE` ဖြင့် ဖုံးအုပ်ထားသော ကော်လံများကို local value အဖြစ် သိမ်းဆည်းကာ `KvScan` ဖြင့် decode လုပ်သည်၊ TiKV သို့ pushdown မလုပ်ပါ။

Vector index သည် KV adjacency table နှင့် `VectorFloat32` binary layout ကို ပံ့ပိုးပေးပြီး Mode A ၏ `[0x04, scope]` ဖြင့် partition ခွဲကာ L2၊ cosine နှင့် inner product search များကို ပံ့ပိုးသည်။ Online index build တွင် `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` state machine ကို အသုံးပြုပြီး `Public` state သာ optimizer အတွက် မြင်သာသည်။

## အသုံးပြုပုံ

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

  // key ကော်လံများ၊ INCLUDE ကော်လံများနှင့် handle ကို decode လုပ်ပြီး ပြန်ရယူသည်၊ table သို့ ပြန်လည်ဖတ်ရှုရန် မလိုပါ။
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interface

### Key နှင့် Value

- `index_key`：`t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`။
- `Handle`：`Int` သည် byte ၈ ခုဖြင့် သေချာစွာ သတ်မှတ်ထားသည်။ `Common`（Mode A ဇယားအားလုံး ပါဝင်）သည် versioned header `tail_len | 125 | 1 | 127 | u16_be(len)` ကို အသုံးပြုသည်။
- `IndexSpec::entry`：`UNIQUE NULLS [NOT] DISTINCT` အရ handle နှင့် value marker ကို ထပ်ဆောင်းမည်/မထပ်ဆောင်းမည်ကို ဆုံးဖြတ်သည်။ `IndexSpec::key_of` သည် key ကိုသာ encode လုပ်ပြီး delete နှင့် covering index တွင် ပြန်အသုံးပြုရန် ဖြစ်သည်။
- `IndexSpec` ကို ပထမဆုံး အသုံးပြုသည့်အခါ shared key prefix ကို cache ထားပြီး နောက်ပိုင်း entry များနှင့် decoding တွင် layout ကို ထပ်တလဲလဲ ချစ်ဆေးမှု မပြုတော့ပါ။
- `IndexSpec::decode`：key ကော်လံများ၊ `INCLUDE` ကော်လံများနှင့် handle ကို ပြန်လည်ဖော်ထုတ်သည်။
- `supports_tikv_index_pushdown`：`INCLUDE` ကော်လံ ပါဝင်ပါက `false` ပြန်ပေးသည်။

### Partial Index နှင့် Expression Index

- `ExprPlan`：`compile_expr` ဖြင့် catalog တွင်ရှိသော byte များမှ compile လုပ်ပြီး `anydb_expr` ၏ flat IR evaluation ကို ပြန်အသုံးပြုသည်။
- `Maintainer::on_update`：predicate သည် `false/NULL <-> true` ကြားတွင် ပြောင်းလဲသည့်အခါ သက်ဆိုင်ရာ entry ကိုသာ ထည့်သွင်းခြင်း သို့မဟုတ် ဖျက်ခြင်း ပြုလုပ်သည်။

### Vector Index

- `KvHnsw`：adjacency row များ၊ vector row များ၊ tombstone row များနှင့် pending merge queue များ၏ key range များဖြစ်ပြီး Mode A scope သည် သဘာဝအလျောက် သီးခြားဖြစ်နေသည်။
- `KvHnswIndex::put_node`၊ `enqueue`၊ `flush_delta`၊ `mark_tombstone`၊ `search`：write၊ merge၊ tombstone နှင့် search။ search သည် sparse graph ပေါ်တွင် bounded neighborhood ဖြင့် ပြည့်စုံပေးသဖြင့် full vector scan အဖြစ် မဆုတ်ယုတ်ပါ။
- `KvHnswIndex::with_logical_prefix`：caller ၏ logical prefix ဖြင့် SQL physical table prefix ကို အစားထိုးသည်။ Valkey Search စသည်တို့ကဲ့သို့သော non-SQL engine များအတွက် သီးခြား organization နှင့် reclamation domain တွင် တူညီသော implementation ကို မျှဝေအသုံးပြုနိုင်ရန်။
- `KvHnswIndex::with_hnsw_params`：ပထမဆုံး config row ရေးသွင်းသည့်အခါ အသုံးပြုမည့် `M` နှင့် `EF_CONSTRUCTION` ကို သတ်မှတ်သည်။
- `UpperLayerCache`：`BoundedLru` အပေါ် တည်ဆောက်ထားသော adjacency row read-only cache။ cache hit ဖြစ်ပါက tombstone row ကို ထပ်မံဖတ်ရှုမှု မရှိသလို၊ merge လုပ်သည့်အခါ ပြောင်းလဲခံရသော key များတွင်သာ invalidate ဖြစ်သည်။

### Online Backfill

- `IndexState`：`Absent`၊ `DeleteOnly`၊ `WriteOnly`၊ `WriteReorg`၊ `Public`။
- `Maintainer::on_insert`၊ `on_delete`၊ `backfill`：state အလိုက် write နှင့် delete ထိန်းသိမ်းမှု ပြုလုပ်မည်/မပြုလုပ်မည်ကို ဆုံးဖြတ်သည်။
- `write_reorg_batch`：TiKV transaction တစ်ခုအတွင်း သတ်မှတ်အရေအတွက်ရှိ historical entry များကို ရေးသွင်းသည်။ Phase 1 commit တွင် `one_pc_commit_ts` ပြန်ပေးပါက တိုက်ရိုက်ပြီးဆုံးပြီး `Commit` ကို ထပ်မံပို့မည်မဟုတ်ပါ။ Phase 2 commit တွင် `min_commit_ts` နှင့် `tso` တို့အနက် ပိုမိုကြီးသောတန်ဖိုးကို ရွေးချယ်ပြီး commit မအောင်မြင်ပါက lock ကို အစွမ်းကုန် rollback လုပ်သည်။ `NULLS DISTINCT` ဖြင့် downgrade လုပ်ထားသော entry များတွင် `Assertion::NotExist` ကို ထပ်မံထည့်တော့မည်မဟုတ်သဖြင့် ထပ်ခါထပ်ခါ backfill လုပ်ခြင်းကြောင့် unique conflict အမှားအယွင်း မဖြစ်ပေါ်ပါ။

# anydb_ddl

anydb ၏ အွန်လိုင်း DDL နှင့် materialized view refresh layer။

`DdlJob` များကို `hash64(org_id)` အရ `SYS_DDL_JOB` ၏ shard အများအပြားထဲသို့ ဖြန့်ဝေထားသည်။ အဖွဲ့အစည်းအသီးသီး၏ `CREATE`၊ `ALTER`၊ `DROP` များသည် ကိုယ်ပိုင် key များဖြင့် လမ်းကြောင်းဝေးပြီး global lock မရှိသလို hotspot row မှလည်း မရှိပါ။

`TRUNCATE` နှင့် `DROP TABLE` တို့သည် catalog transaction တစ်ခုတည်းအတွင်း physical table ID သို့မဟုတ် scope ကို လဲလှယ်ခြင်း၊ table description ကို ဖယ်ရှားခြင်းနှင့် အဟောင်း row range များနှင့် index range အားလုံးကို GC queue ထဲသို့ ရေးသွင်းခြင်းသာ ပြုလုပ်သည်။ range များ ဖျက်သိမ်းမှုကို Keyspace တစ်ခုစီ၏ `GcCoordinator` က မောင်းနှင်သည်။ PD API v2 ၏ GC safe point နှင့် service safe point နှစ်ခုစလုံး `drop_ts` ကို ကျော်လွန်ပြီးနောက်မှသာ `unsafe_destroy_range` ကို ခေါ်ဆိုသဖြင့် foreground latency သည် table size နှင့် မသက်ဆိုင်ပေ။

`CREATE INDEX` သည် `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` ဟူသော အဆင့်လေးဆင့်ဖြင့် ရှေ့ဆက်သည်။ `WriteOnly` အဆင့်မှစ၍ new write များက index ကို ထိန်းသိမ်းပြီး `WriteReorg` အတွင်း bounded transaction များဖြင့် existing row များကို backfill လုပ်သည်။ `Public` အဆင့်သာ optimizer အတွက် မြင်တွေ့နိုင်ပြီး အဆင့်တစ်ခုစီ၏ progress ကို `SYS_DDL_JOB` တွင် ရေးသွင်းထားသည်。

`ADD COLUMN DEFAULT <constant>` သည် `ColumnMeta::default_val` ကိုသာ အပ်ဒိတ်ပြုလုပ်ကာ `table_version` ကို တိုးမြှင့်သည်။ read side က default value အရ column ကို ဖြည့်စွက်သဖြင့် scan လုပ်စရာမလိုပေ။ `random()`၊ sequence စသည့် volatile default value များကို bounded batch backfill ပုံစံသို့ ပြောင်းလဲထားသည်။

`ALTER TABLE` သည် catalog description နှင့် OID mapping ကိုသာ ပြန်ရေးသည်။ physical table ID သို့မဟုတ် scope ကို ပြောင်းလဲခြင်းကို တားမြစ်ထားပြီး physical identity ကို ပြောင်းလိုပါက `TRUNCATE` ကိုသုံးရမည်。

shared Region ကို အသုံးပြုသော Mode A table များသည် `StaleRead(target_ts)` နှင့် transactional delta backwrite ကို အသုံးပြုပြီး Region ကို freeze မလုပ်ပေ။ exclusively owned physical table သာ admin authorization ရပြီး `target_ts >= gc_safe_point` ဖြစ်လျှင် Region-level flashback ကို ခေါ်ဆိုသည်။

materialized view များသည် atomic table-swap full refresh နှင့် unique-key outer join အခြေခံ concurrent refresh တို့ကို ထောက်ပံ့သည်။ concurrent refresh တွင် unique key အရ နှစ်ဘက် snapshot များကို paged read ဖတ်ပြီး bounded transaction များဖြင့် minimal diff ကို commit သဖြင့် snapshot တစ်ခုလုံးကို memory ထဲသို့ ဖတ်ထည့်စရာမလိုပေ။ CDC incremental maintenance သည် algebraically maintainable query များကိုသာ လက်ခံပြီး `SYS_IVM_LEASE` ၏ single-writer lease fence ကို အသုံးပြုကာ multi-node refresh များကို စီမံသည်။

catalog write အားလုံးသည် ၎င်းတို့၏ `commit_ts` နှင့် တစ် transaction အတွင်း commit လုပ်သည်။ CDC မှ မြင်တွေ့ရသော structural change များနှင့် DML များသည် commit order အတိုင်း အစဉ်လိုက် ဖြစ်နေသည်။

## အသုံးပြုပုံ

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
  // တစ်ဖွဲ့အစည်းအတွင်း DDL များကို serial လုပ်ဆောင်ပြီး အခြား shard များသည် ထိခိုက်မည်မဟုတ်။
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## API

### Shard queue

- `DdlQueue::new`၊ `shard_of`：အဖွဲ့အစည်းအလိုက် fixed shard များထဲသို့ hash ဖြန့်ဝေသည်။
- `DdlQueue::submit`၊ `next`၊ `pending`၊ `complete`：shard အတွင်းရှိ task များကို ရေးသွင်းခြင်း၊ ဖတ်ခြင်းနှင့် ဖျက်ခြင်းတို့ ပြုလုပ်သည်။
- `DdlQueue::try_lease`：shard တစ်ခုကို lease လုပ်သည်။ shard အသီးသီးကို တစ်ပြိုင်နက် lease လုပ်နိုင်သည်။

### Table rebuild နှင့် reclamation

- `DdlExecutor::truncate_table`：Mode B တွင် new physical table ID ကို ခွဲဝေပြီး Mode A တွင် scope ကို ရှေ့ဆက်သွင်းကာ old range များနှင့် သက်ဆိုင်သော GC task များကို ပြန်ပေးသည်။
- `DdlExecutor::drop_table`：table description နှင့် OID mapping ကို ဖယ်ရှားပြီး range အားလုံးကို စာရင်းသွင်းသည်။
- `DdlExecutor::alter_table`：table version ကို တိုးမြှင့်ပြီး description နှင့် OID mapping ကို atomic လုပ်ကာ ပြန်ရေးသည်။ physical identity ပြောင်းလဲမှုကို ပယ်ချမည်。
- `DdlExecutor::create_index`：အွန်လိုင်း index တည်ဆောက်ပြီး final description၊ backfill row count၊ `job_id` နှင့် shard တို့ကို ပြန်ပေးသည်။ မအောင်မြင်ပါက task ကို `Failed` အဖြစ် အမှတ်အသားပြုပြီး commit ပြီးသော အဆင့်များကို အခြေခံ၍ ဆက်လက် run နိုင်သည်။
- `DdlOutcome.reset_byte_li` / `ResetTableByte`：`DROP`၊ `TRUNCATE` တို့သည် commit သည့်အခါ သက်ဆိုင်ရာ table ၏ logical byte count ကို သုညသို့ ပြန်လည်သတ်မှတ်သဖြင့် billing side တွင် drift reconciliation ကို စောင့်ဆိုင်းစရာမလိုပေ။
- `GcQueue::enqueue`၊ `drain`၊ `advance_and_drain`：safe point က `drop_ts` ကို ကျော်လွန်ပြီးနောက်မှသာ range များကို ဖျက်သည်။
- `GcQueue::acquire_lease`：catalog row များ၏ compare-and-write မှတစ်ဆင့် lease ကို ရယူသို့မဟုတ် renew လုပ်သည်။ concurrent contention တွင် core တစ်ခုတည်းသာ အောင်မြင်နိုင်ပြီး expired lease များကို ပိုမိုမြင့်မားသော `lease_epoch` ဖြင့် fence လုပ်သည်။
- `prefix_next`၊ `table_range`：overflow မရှိသော range upper bound ဖြစ်ပြီး `i64::MAX` ဖြစ်လျှင် `b'u'` တွင် ပြီးဆုံးသည်။

### Column များနှင့် recovery

- `DdlExecutor::add_column`：constant default value ကို catalog တွင် တိုက်ရိုက်ရေးသည်။ volatile default value ကိုမူ `BackfillJob` အဖြစ် ပြန်ပေးသည်။
- `DdlExecutor::run_backfill`：local Region cache အတိုင်း scan task များကို ခွဲဝေပြီး batch များဖြင့် existing row များကို ပြန်ရေးသည်။ request တွင် `not_fill_cache` နှင့် `internal_ddl` source ကို ထည့်သွင်းထားပြီး write conflict ဖြစ်ပါက batch size ကို လျှော့ချပြီး ပြန်လည်ကြိုးစားသည်။ loop များကြားတွင် cooperation ဖြင့် scheduler ကို အချိန်ပေးပြီး စုစုပေါင်းအချိန်ကို `TimeoutBudget` က ကန့်သတ်ထားသည်။
- `DdlExecutor::flashback_shared`：`StaleRead` scan နှင့် delta backwrite ကို အသုံးပြုပြီး row များနှင့် secondary index အားလုံးကို တစ် transaction အတွင်း ပြန်လည်ထူထောင်သဖြင့် Region ကို freeze မလုပ်ပေ။
- `DdlExecutor::flashback_isolated`：admin authorization နှင့် safety condition များကို စစ်ဆေးပြီးနောက် `RegionFlashbackHook` ကို ခေါ်ဆိုသည်။
- `load_table`：catalog object key အရ table description အသစ်ဆုံးကို ဖတ်ယူသည်။

### Materialized view နှင့် incremental maintenance

- `MatView`：view identifier၊ နာမည်၊ မြင်တွေ့နိုင်သော physical table၊ monotonic refresh generation၊ data ပြန်လည်ဖြည့်ထားပြီး/မဖြစ်နှင့် candidate unique index စာရင်းတို့ ပါဝင်သည်။ `MatView::new` သည် data ပြည့်သော view ကို ဖန်တီးပြီး `MatView::new_without_data` သည် data မပြည့်သော view ကို ဖန်တီးသည်။
- `UniqueIndex`၊ `UniqueIndexSpec`：concurrent refresh အတွက် လိုအပ်သော unique index description များဖြစ်သည်။ valid၊ non-partial၊ non-deferred နှင့် non-expression simple column unique index များသာ diff matching အတွက် အသုံးပြုနိုင်သည်။
- `validate_concurrent`：data မဖြည့်ထားသော view သို့မဟုတ် သင့်လျော်သော unique index မရှိသည့် concurrent refresh ကို ပယ်ချကာ `55000` ကို ပြန်ပေးသည်။
- `refresh_full`：`phys_table_id` ကို atomic လုပ်ကာ လဲလှယ်ပြီး old table range များကို `DestroyHost` ထံ လွှဲပြောင်းကာ deferred reclamation ပြုလုပ်သည်။ refresh generation ကိုလည်း ရှေ့ဆက်သွင်းသည်။
- `refresh_concurrently`：ယူနစ် key ဖြင့် paging ကြည့်ရှုရန် အသစ်နှင့်ဟောင်း snapshot များကို စာရွက်ပေါ်ကြည့်ရှုပြီး၊ transaction အကန့်အသတ်ဖြင့် အနည်းငယ်ဆုံး diff ကို ပေးပို့သည်။ `begin_refresh` သည် view တစ်ခုချင်းအတွက် refresh fence ကို အရင်ဆုံး လက်ခံရယူရမည်၊ ဒုတိယ parallel refresh သည် `RefreshEpochChanged` ကို တိုက်ရိုက်ရရှိမည်၊ အလယ်အလတ်တွင် မောင်ရှင်ဖြစ်ပါက fence ကို ချွေတာပြီး view ကို full reload လိုအပ်သည်ဟု ခေါင်းစဉ်ပြသမည်၊ မြင်ရသော table သည် မမြောက်ထားသော လက်ဆွတ် refresh အခြေအနေတွင် ဆက်တိုက် ရှိနေခြင်းကို ကာကွယ်ရန်။
- `MatViewHost`：table နှိုင်းရောင်းခြင်း၊ shared read timestamp၊ paging snapshot scan၊ single transaction diff apply၊ refresh fence occupy နှင့် failure release ၏ host role။ diff apply သည် `expected_phys_table_id` နှင့် `expected_refresh_epoch` ကို ကျစ်လျင်စစ်ဆေးရမည်။
- `ViewShape`、`action_for`：query ကို incremental maintain လုပ်နိုင်မလား ဆုံးဖြတ်ရန်။ Single table filter projection၊ bounded primary-foreign key inner join နှင့် `COUNT`/`SUM`/`AVG` များမှ `Delta` ဖြစ်ပေါ်စေပြီး၊ ကျန်အခြေအနေများတွင် full refresh သို့ ပြန်လည်ဆုတ်ခွာမည်။
- `ivm_lease_key`：incremental maintain lease သည် `SYS_IVM_LEASE` တွင် တည်ရှိပြီး၊ key သည် organization၊ database နှင့် view မှ ဖွဲ့စည်းထားသည်။
- `acquire`、`renew`、`mark_applied`、`release`：compare-and-write ဖြင့် maintain lease ကို လုပ်ဆောင်ရန်။ `acquire` သည် zero owner sentinel ကို ငြင်းပယ်မည် (`22023` ပြန်ပေးမည်)၊ expired lease သည် ပိုမြင့်သော epoch ဖြင့် ကိုယ်တိုင်သိမ်းယူမည်၊ ဟောင်း writer သည် နောက်တစ်ကြိမ် write ၌ fence ခံရမည်။

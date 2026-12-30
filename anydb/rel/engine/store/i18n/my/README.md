# anydb_store

anydb ၏ Row Storage နှင့် Transaction Routing။

Row data သည် TiKV Row Format v2 ဖြင့် encode လုပ်ပြီး CRC32 checksum ပါဝင်သည်။ `values` အတွင်းတွင် untagged v2 payload (integer များ minimum-width little-endian၊ float များ 8-byte comparable encoding၊ text နှင့် vector များ raw bytes) ရှိပြီး TiKV ၏ `write_v2_as_datum` နှင့် align လုပ်ထားသည်။ Checksum bytes များကို `encode_for_checksum` ၏ `i64_le`၊ `u64_le`၊ `u32_le(len) || raw` spec ဖြင့် တွက်ချက်သည်။ Checksum သည် raw payload slice အပေါ် တိုက်ရိုက် ပြန်တွက်ပြီး၊ partial column projection တွင် မတောင်းထားသော column များကို decode သို့မဟုတ် copy မလုပ်ပါ။ ဖတ်သောအခါ column mask ဖြင့် project လုပ်ပြီး၊ မရှိသော column များသည် အလိုအလျောက် `ColumnMeta::default_val` ကို ယူသည်။ ထို့ကြောင့် `ADD COLUMN DEFAULT <ကိန်းသေ>` သည် ရှိပြီးသား row များကို ပြန်ရေးရန် မလိုအပ်ပါ။

Mode A shared table တွင် ပတ်သက်သော read/write key တိုင်းတွင် `_scope_id` ပါဝင်ပြီး，scan range သည် `[0x04 || scope, 0x04 || (scope + 1))` အတွင်း clamp လုပ်ထားကာ，organization အကြား cross-read မဖြစ်ရန် ကာကွယ်သည်။

Transaction layer သည် pessimistic၊ optimistic၊ pipeline mode (၃) များကို ပေါင်းစပ် drive လုပ်သည်။ Single-key point lock က `WakeUpModeForceLock` အသုံးပြုပြီး၊ multi-key batch lock က `WakeUpModeNormal` အသုံးပြုသည်။ `FOR SHARE` / `FOR KEY SHARE` သည် TiKV 9 shared lock သို့ map ဖြစ်ပြီး，`FOR UPDATE` / `FOR NO KEY UPDATE` သည် exclusive lock သို့ map ဖြစ်ကာ၊ နှစ်မျိုးလုံး `NOWAIT`，`SKIP LOCKED` ကို support လုပ်သည်။

`READ COMMITTED` သည် default ဖြင့် `RcCheckTs` ကို enable လုပ်သည်။ Conflict များသည် `TimeoutBudget` အတွင်း bounded retry လုပ်သည်။ Paginated scan သည် timestamp refresh လုပ်သောအခါ scan ပြန်လည် ဖွင့်ပြီး၊ same statement တွင် page ကျော်၍ snapshot မတူညီသော အခြေအနေ ကာကွယ်သည်။

`SAVEPOINT` သည် local overlay layer တွင် depth အလိုက် write များ၊ `NOTIFY` နှင့် key တစ်ခုချင်းစီ၏ lock strength ကို save လုပ်သည်။ Sub-transaction rollback လုပ်သောအခါ ထို layer တွင် အသစ်ထည့်ထားသော row lock များကိုသာ release လုပ်သည်။ ထို layer တွင် outer shared lock ကို exclusive သို့ upgrade လုပ်ထားလျှင်，rollback သည် shared lock သို့ ပြန် downgrade လုပ်ပြီး，outer lock များ မပြောင်းလဲပါ။ Release လုပ်ရန် lock များကို hash set ဖြင့် deduplicate လုပ်ပြီး，rollback cost သည် ထို layer တွင်ရှိသော lock အရေအတွက် နှင့် proportional ဖြစ်သည်။

`SERIALIZABLE` သည် point-read key ၏ `Mutation::Lock` နှင့် table-level `SYS_SSI_EPOCH` version row verification ဖြင့်，commit အခါ concurrent write skew ကို reject လုပ်ပြီး `40001` return လုပ်သည်။ Read set lock များနှင့် epoch row pre-write များလုံးတွင် `DoConstraintCheck` ပါဝင်ပြီး，TiKV 9 က version conflict check ကို skip လုပ်ခြင်း ကာကွယ်သည်။ `SqlTxn::scan*` ကို တိုက်ရိုက် call လုပ်သောအခါ range prefix ဖြင့် epoch register လုပ်သည်။ Unsigned သို့မဟုတ် public handle primary key နှင့် Mode A scope သည် byte-level တွင် ကွာခြားမှုမရှိသောကြောင့်，unscoped နှင့် candidate scope နှစ်မျိုးလုံးကို epoch register လုပ်ပြီး，Mode B scan တွင် table-level phantom read မပျောက်ဆုံးစေရန် ကာကွယ်သည်။ Same table သို့မဟုတ် scope ၏ epoch ကို တစ်ကြိမ်တည်း read လုပ်သည်။

## အသုံးပြုနည်း

အောက်ပါ example တွင် `mock` feature ကို enable လုပ်ပြီး，in-process simulation cluster ကို တိုက်ရိုက် drive လုပ်သည်။

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Write များသည် local overlay layer တွင် ကျန်ရှိပြီး၊ commit လုပ်မှသာ TiKV သို့ ဝင်ရောက်သည်။
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## API

### Row Storage

- `TableStore::new`：table schema နှင့် primary key column များကို bind လုပ်ပြီး，physical table number နှင့် Mode A scope ကို validate လုပ်သည်။
- `TableStore::row_key`၊ `row_range`：scope ပါဝင်သော row key နှင့် range။
- `TableStore::get`၊ `batch_get`၊ `scan`：column mask ဖြင့် read လုပ်ပြီး၊ မရှိသော column များကို catalog default value ဖြင့် ပြည့်စွက်သည်။ `batch_get` သည် ပထမ transaction overlay layer တွင် ဖော်ထုတ်ပြီး၊ ကျန်သော key များကို single snapshot batch read တွင် ပေါင်းစပ်ကာ，`BatchPointGet` နှင့် `IndexLookUp` table-lookback အတွက် အသုံးပြုသည်။
- `TableStore::scan_index`：secondary index ကို scan လုပ်သည်။ `SERIALIZABLE` တွင် table-level predicate version ကို တစ်ပြိုင်နက် register လုပ်သည်။ Key range တွင် `Included` / `Excluded` endpoint များကို half-open scan boundary သို့ convert လုပ်သည်။
- `TableStore::put_row`၊ `insert`၊ `update`၊ `delete`：write နှင့် secondary index maintenance။ `put_row` သည် index မaintain မလုပ်ပါ။ `tier_policy` ကို reject လုပ်သောအခါ `Error::ReadOnlyTier`（`25006`）return လုပ်သည်။ `insert` သည် primary row key နှင့် non-degraded `NULL` unique index key တွင် `Assertion::NotExist` ထပ်ထည့်ပြီး，duplicate insert ကို pre-write တွင် reject လုပ်သည်။ Delete နှင့် update သည် ရှိပြီးသား read လုပ်ထားသော raw row length ကို ပြန်သုံးပြီး，delete သည် key နှင့် predicate က လိုအပ်သော column များကိုသာ decode လုပ်သည်။ Covering index delete သည် `IndexSpec::key_of` ဖြင့် key တည်ဆောက်ပြီး，ထို့ကြောင့် `INCLUDE` column များသည် delete projection တွင် မလိုအပ်ပါ။
- `TableStore::prepare_backfill`：online index creation အတွက် reusable index spec ဖန်တီးကာ，DDL backfill row-by-row ပြန်သုံးရန် ပံ့ပိုးသည်။
- `encode_row`၊ `decode_row`：Row v2 encode/decode။ Payload သည် untagged ဖြစ်ပြီး，`decode_row` သည် TiKV spec အတိုင်း raw payload ပေါ်တွင် CRC32 ပြန်တွက်သည်။

### Transaction

- `SqlTxn::begin_mock`၊ `begin_tikv`：transaction ဖန်တီးသည်။ `SqlTxnCfg` တွင် isolation level၊ concurrency mode၊ `txn_source` နှင့် timeout budget ကို သတ်မှတ်သည်။ `begin_mock` သည် `mock` feature ကို enable လုပ်ထားမှသာ compile လုပ်ပြီး，production build တွင် default ဖြင့် in-process simulation cluster ကို မထည့်ပါ။
- `SqlTxn::get`၊ `batch_get`၊ `scan`၊ `put`၊ `delete`：point-read သည် ပထမ overlay layer တွင် ဖော်ထုတ်ပြီး၊ နောက်မှ TiKV snapshot ကို read လုပ်သည်။ `batch_get` သည် overlay layer တွင် မမီသော key များကိုသာ single batch snapshot read သို့ ပို့သည်။ Scan pagination ဖြင့် read လုပ်ပြီး local write များကို merge လုပ်ကာ，local delete သည် result က `limit` ထက်နည်းအောင် မဖြစ်စေပါ။ Pipeline flush နောက် range scan သည် support မလုပ်ပါ။
- `SqlTxn::lock_key_li`၊ `get_for_update`：`LockStrength` နှင့် `LockWait` အတိုင်း lock ထည့်သည်။ `NoWait` သည် `55P03` return လုပ်ပြီး，`SkipLocked` သည် conflict key များကို skip လုပ်သည်။
- `SqlTxn::savepoint`၊ `release_savepoint`၊ `rollback_to_savepoint`၊ `notify`：sub-transaction write နှင့် notification buffer။ Base depth သည် overlay upper-layer undo log ကို မrecord ပါ။ `RELEASE` နှင့် `ROLLBACK TO` သည် sub-transaction log ကို တိုက်ရိုက် ဖယ်ထုတ်ပြီး parent layer သို့ merge လုပ်ကာ，key တစ်ခုချင်းစီအတွက် clone မလုပ်ပါ。
- `SqlTxn::flush_chunk` : ပက်စဝစ်မာ့ခ်မရှိပြီး စေ့စပ်ချက်မရှိပါကသာ pipeline ဖလပ်ရှ်ကို အသုံးပြုမည်။ ဖလပ်ရှ်ပြီးပါက `ROLLBACK TO SAVEPOINT` ကို ငြင်းပယ်မည်။
- `SqlTxn::commit`၊ `rollback` : အတည်ပြုမည့်အစဉ်တွင် SSI စစ်ဆေးမှုကို ပြုလုပ်ပြီး၊ ပြန်လည်ပယ်ဖျက်ပါက လော့ခ်အားလုံးကို ချက်ချင်းလွှတ်ပေးမည်။ တကယ့် TiKV တွင် `start_ts` ပေါ်ရှိ `RcCheckTs` ဖြင့် point-read set ကို အသုံးပြု၍ တစ်ကြိမ်တည်းတွင် ပြိုင်ဆိုင်အတည်ပြုမှုများကို တွေ့ရှိနိုင်ပြီး၊ PD timestamp ကို ထပ်တိုးတောင်းဆိုခြင်းမရှိတော့။ စမူလေတာကမူ ဒေသတွင်း ဗားရှင်းဇယားကို အသုံးပြု၍ ရှာဖွေမည်။
- `SqlTxn::attach_schema_validator` : နိုဒ်၏ ဒေသတွင်း lease သက်သေကို ချိတ်ဆက်မည်။ Lease သက်တမ်းရှိပြီး ဗားရှင်းကိုက်ညီပါက အတည်ပြုချိန်တွင် directory read ကို ချန်ချထားမည်။ သက်တမ်းကုန်ခြင်း သို့မဟုတ် ဗားရှင်းမကိုက်ညီခြင်းဖြစ်ပါက အာဏာပြု directory fence စစ်ဆေးမှုသို့ ပြန်လည်ဆုတ်ယူမည်။
- `SqlTxn::record_usage`၊ `usage_pending`၊ `TxnUsageBuf` : စေ့စပ်ချက်၏ အနက်အလိုက် `UsageDelta` (row bytes၊ index bytes၊ ရေးသွင်းထားသော row count) ကို မှတ်တမ်းတင်မည်။ `RELEASE` တွင် ပေါင်းစည်းပြီး၊ `ROLLBACK TO` တွင် ပယ်ဖျက်ကာ၊ `COMMIT` ၏ `TxnOutcome.usage` တွင်သာ fold လုပ်မည်။

### အခြေအနေနှင့် အမှားများ

- `IsolationLevel` : `ReadCommitted`၊ `RepeatableRead`၊ `Serializable`။
- `TxnStateTag` : `Idle`၊ `Active`၊ `Failed`။ အမှားဖြစ်ပြီးနောက် rollback ကိုသာ ခွင့်ပြုပြီး၊ အမှားကုဒ်မှာ `25P02` ဖြစ်သည်။
- `Error::sqlstate` : `40001` serialization မအောင်မြင်ခြင်း၊ `55P03` လော့ခ်အသုံးပြု၍မရခြင်း၊ `57014` statement timeout၊ `25P04` transaction timeout၊ `25P03` transaction အတွင်း idle timeout၊ `25006` read-only layer၊ `0A000` မထောက်ပံ့ခြင်း။ ထုပ်ပိုးထားသော directory နှင့် index အမှားများသည် ၎င်းတို့၏ ကိုယ်ပိုင် SQLSTATE ကို ဆက်လက်အသုံးပြုပြီး၊ `to_pg_diag().sqlstate` နှင့်လည်း ကိုက်ညီသည်။

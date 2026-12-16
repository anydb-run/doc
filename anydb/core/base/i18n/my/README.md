# anydb_base

anydb ၏ အလွှာအားလုံးတွင် အတူတကွအသုံးပြုသည့် အခြေခံအမျိုးအစားများ: org နှင့် object identifier များ၊ privilege bit များ၊ key range များ၊ version stamp များ၊ PostgreSQL numeric များ၊ zero-copy `Datum` များ၊ columnar micro-batch များနှင့် ပေါင်းစည်းထားသော error များ။

၎င်းသည် `anydb_int` ကိုသာ မှီခိုပြီး I/O တစ်စုံတစ်ရာ မပြုလုပ်ပါ။ အထက်လွှာများက org isolation၊ keyspace boundary များ၊ wire type များနှင့် failure semantics များကို ဖော်ပြရန် ၎င်းကို အသုံးပြုကြသည်။

`OwnedDatum`၊ `SqlDecimal` နှင့် timestamp အမျိုးအစားများကို SQL engine၊ `core/tuple` row encoding နှင့် `kv/tikv` decode path တို့က တစ်ပြိုင်နက်အသုံးပြုကြသည်။ ထို့ကြောင့် high-precision decimal နှင့် time မှီခိုမှုများသည် crate အဆင့်တွင် အတူတကွထားရှိပြီး SQL dialect တစ်ခုစီအတွက် feature များအဖြစ် ခွဲထုတ်ထားခြင်း မရှိပါ။

## အသုံးပြုပုံ

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 ကို system catalog အတွက် သီးသန့်ထားရှိထားပြီး business org များသည် သုညမဟုတ်ရပါ။
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Half-open interval [prefix, strinc(prefix)) ဖြစ်ပြီး 0xFF အားလုံးဖြင့်ဖွဲ့ထားသော prefix သည် keyspace ၏ အဆုံးအထိ ဆန့်ထွက်သွားသည်။
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric သည် NaN နှင့် positive/negative infinity တို့ကို ထောက်ပံ့သည်။
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Columnar micro-batch များသည် fixed-width column များကို သိမ်းဆည်းပြီး null များကို မှတ်တမ်းတင်ရန် သီးခြား bitmap တစ်ခုကို အသုံးပြုသည်။
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identity နှင့် Privilege များ

- `OrgId`: `u64` org identifier ဖြစ်သည်။ `SYS` သည် 0 ဖြစ်ပြီး system catalog အတွက် သီးသန့်ထားရှိသည်။ `check_user` သည် system org ကို ငြင်းပယ်သည်။
- `DatabaseId`၊ `SchemaId`၊ `TableId`၊ `ScopeId`၊ `ColId`၊ `IndexId`၊ `RoleId`၊ `Oid`: လေးအဆင့် namespace နှင့် catalog object identifier များ (`ScopeId` သည် Mode A shared template များအတွက် ဦးစွာ isolation ကို ပံ့ပိုးပေးသည်။ `ColId` သည် Fory Tag ID အဖြစ်လည်း အသုံးဝင်သည်)။
- `RoleScope`: role တစ်ခု၏ အုပ်ချုပ်မှုအကျယ်အဝန်း — `ClusterSuperuser`၊ `OrgAdmin`၊ `DatabaseScoped`။ ၎င်းသည် repository တစ်ခုလုံးတွင် တစ်မျိုးတည်းသော အဓိပ္ပာယ်ဖွင့်ဆိုချက်ဖြစ်ပြီး metadata encoding နှင့် decoding အတွက် `to_u8` / `from_u8` တို့ကို ပံ့ပိုးပေးထားသည်။
- `StorageEpoch`: storage generation ဖြစ်သည်။ `advance` ကို O(1) truncation နှင့် stale task များကို သီးခြားခွဲထုတ်ရန် အသုံးပြုသည်။
- `PrivFlag`: `USAGE`၊ `CREATE`၊ `CONNECT`၊ `SELECT`၊ `INSERT`၊ `UPDATE`၊ `DELETE`၊ `TRUNCATE`၊ `REFERENCES`၊ `TRIGGER` နှင့် `MAINTAIN` တို့အတွက် privilege bit များဖြစ်ပြီး bitwise operation များနှင့် `ALL` ပေါင်းစပ်မှုကို ထောက်ပံ့သည်။

### Storage layering

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; ဟော့လမ်းကြောင်း၏ မူလတန်ဖိုးမှာ `Hot` ဖြစ်သည်။
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`။
- `TierPolicy`: `Copy` အတွက် အလွှာခင်းနည်းနှင့် ရေးသားမှုမူဝါဒ; `HOT_ONLY` သည် အပိုဆောင်းကုန်ကျစရိတ်မရှိသော မူလတန်ဖိုးဖြစ်သည်; `is_hot_only` နှင့် `allows_write` တို့သည် `const fn` ဖြစ်သည်; `Cold` သို့မဟုတ် `ReadOnly` နှစ်မျိုးစလုံးသည် ရေးသားမှုများကို ငြင်းပယ်သည်။

### ကီးအပိုင်းအခြားများ

- `KeyBound`: အဆုံးအတွက်အမျိုးအစား သုံးမျိုး — `Unbounded`, `Included`, `Excluded`။
- `KeyRange`: တစ်ဖက်ပိတ်ကာလ `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` နှင့် `fingerprint` တို့ကို ပံ့ပိုးသည်။
- `strinc`: ပရီဖစ်စ်တစ်ခု၏ နီးစပ်ဆုံးနောက်တိုက်ဆက်သော တန်ဖိုး; ပရီဖစ်စ်အလွတ် သို့မဟုတ် `0xFF` များဖြင့်ဖွဲ့စည်းထားသော ပရီဖစ်စ်အတွက် `None` ကို ပြန်ပေးသည်။

### ဗားရှင်းနှင့် ကီးစပေ့စ်

- `Tso`: TiKV PD မှ အပ်ဝင်ပေးသော 64-ဘစ်တ် တစ်သမတ်တည်း တိုးလာသည့် Timestamp Oracle (အထက်ဘက် 46 ဘစ်တ်မှာ physical-millisecond နှင့် အောက်ဘက် 18 ဘစ်တ်မှာ logical-counter); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` တို့ကို ပံ့ပိုးသည်။
- `KeyspaceId`: TiKV API v2 အတွက် 24-ဘစ်တ် cluster keyspace ID ကို စစ်ဆေးသည် (အထက်ကန့်သတ်ချက် `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` သည် ဘိုက် ၄ ခု `[b'x', b2, b1, b0]` ကို ထုတ်ပေးပြီး `api_v2_upper_bound` သည် အပိတ်မပါသော အထက်ကန့်သတ်ချက်ကို ပေးကာ TiKV ၏ အလွတ်မဟုတ်သော `end_key` စည်းမျဉ်းနှင့် ကိုက်ညီအောင် နောက်ဆုံး keyspace အတွက် `[b'y']` ကို ပြန်ပေးသည်။
- `KeyPrefix`: inline stack တစ်ခုအတွင်းရှိ physical key prefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` နှင့် `range` တို့ကို ပံ့ပိုးသည်။
- `RootScope`: TiKV cluster အဆင့် root isolation scope; `Default` (`"anydb"`), `Named` (`named` ဖြင့် ဖန်တီးပြီး အလွတ်မဟုတ်ကြောင်းနှင့် `'/'` မပါကြောင်း စစ်ဆေးထားသည်) နှင့် `Id(KeyspaceId)` တို့ကို ပါဝင်သည်။

### ကိန်းဂဏန်းနှင့် အမျိုးအစားများ

- `PgNumeric`: အကန့်အသတ်ရှိသော ဒက်စစ်မယ်များအပြင် `NaN`, `Infinity`, `-Infinity` တို့လည်း ပါဝင်သည်; အစဉ်စီမှုသည် PostgreSQL နှင့် ကိုက်ညီပြီး parsing၊ formatting နှင့် သုညမှဝေးသောဘက်သို့ rounding ကို ပံ့ပိုးသည်။
- `SqlType`: PostgreSQL 19 ၏ မူလအမျိုးအစားများ၊ unsigned နှင့် wide extended အမျိုးအစားများ (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`)၊ ထို့ပြင် MariaDB နှင့် Oracle ၏ `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` တို့လည်း ပါဝင်သည်; `oid` / `from_oid` တို့သည် နှစ်ဖက်သွားဖြစ်ပြီး extended အမျိုးအစားများတွင် forward/reverse array-OID mapping များလည်း ပါဝင်သည်။
- `OidMap`: PostgreSQL native OID နှင့် fixed extension range `EXT_BASE`။

### ဒေတာမော်ဒယ်

- `Datum<'a>`: zero-copy decoding အတွက် text၊ byte string နှင့် ကိန်းဂဏန်းတန်ဖိုးများကို borrow လုပ်သည်; ထို့ပြင် `Date` (Unix epoch မှ နေ့ရက်အရေအတွက်), `Time` / `TimeTz` (မိုက်ခရိုစကင်း), `Interval`, `Vector`, `Oid` နှင့် `Jsonb` တို့လည်း ပါဝင်သည်။
- `OwnedDatum`: text၊ byte string နှင့် vector များကို ပိုင်ဆိုင်ပြီး `Datum` အဖြစ် ပြန်လည် borrow လုပ်နိုင်သည်။
- `PgInterval`: PostgreSQL `interval` ကို လ၊ ရက်နှင့် မိုက်ခရိုစကင်တို့ဖြင့် ဖော်ပြသည့် အစိတ်အပိုင်းသုံးပိုင်းပုံစံ။ လနှင့် ရက်တို့သည် သတ်မှတ်အချိန်ကာလများမဟုတ်ဘဲ နေ့စွဲအခြေပြု ပမာဏများဖြစ်သည်။
- `RowSlice<'a>`: `SmallVec` အတွင်း တန်ဖိုး 16 ခုကို တိုက်ရိုက်ထည့်သွင်းထားသော row တစ်ခု။
- `BatchChunk`: အကျယ်သတ်မှတ်ထားသော column buffer၊ null bitmap နှင့် active-row ရွေးချယ်မှုအတွက် `SelVec` တို့။ `SelVec` သည် အားလုံးရွေးချယ်ခြင်းနှင့် bitmask ကို ပံ့ပိုးပေးသည်။

### အချိန်ကန့်သတ်ချက်

- `TimeoutKind`: အချိန်ကန့်သတ်ချက်အမျိုးအစားငါးမျိုး—statement၊ transaction၊ idle-in-transaction၊ lock wait နှင့် session idle။ `sqlstate` နှင့် `message` တို့သည် PostgreSQL 19 ၏ SQLSTATE နှင့် မူလ message text တို့နှင့် ကိုက်ညီသည်။ `is_fatal` သည် `ERROR` နှင့် `FATAL` ကို ခွဲခြားပေးသည်။
- `TimeoutCeiling`: org၊ database သို့မဟုတ် role အဆင့်တွင် သတ်မှတ်ထားသော အမြင့်ဆုံးကန့်သတ်ချက်ဖြစ်သည်။ `strict_multi_org` သည် multi-org isolation အတွက် အခြေခံတန်ဖိုးကို ပေးသည်။ `0` သည် ထိုအဆင့်တွင် ကန့်သတ်ချက်မရှိကြောင်း ဆိုလိုသည်။ `validate_child` သည် မိဘအဆင့်ထက် ပိုမိုလျော့ရဲသော child-level setting ကို ငြင်းပယ်သည်။ `validate_explicit_set` သည် အပြင်အားကျော်လွန်သော တန်ဖိုးများနှင့် မိဘတန်ဖိုးသည် သုညမဟုတ်သည့်အခါ တိုက်ရိုက်သတ်မှတ်ထားသော `0` ကို ငြင်းပယ်သည် (ထိုအစား `RESET` ဖြင့် မိဘတန်ဖိုးကို လက်ခံရယူရန်)။ `clamp_to` သည် မိဘ၏ အမြင့်ဆုံးကန့်သတ်ချက်နှင့် ကိုက်ညီစေရန် လက်ရှိ settings များကို runtime တွင် တင်းကျပ်စေသည်။
- `TimeoutCfg`: session က တောင်းဆိုထားသော အချိန်ကန့်သတ်ချက်တန်ဖိုး။ `0` သည် တောင်းဆိုထားခြင်းမရှိကြောင်းနှင့် သုညမဟုတ်သော မည်သည့်အမြင့်ဆုံးကန့်သတ်ချက်ကိုမျှ ဖောက်ဖျက်၍မရကြောင်း ဆိုလိုသည်။
- `EffectiveTimeout`: `resolve` သည် session request၊ org၊ database နှင့် role ဟူ၍ အဆင့်လေးဆင့်အနက် သုညမဟုတ်သည့် အနည်းဆုံးတန်ဖိုးကို ရွေးချယ်သည်။ `lock_ttl_cap_ms` ကိုမူ နောက်အဆင့်သုံးဆင့်ဖြင့်သာ သတ်မှတ်ပြီး process-level global cap မရှိပေ။
- `resolve_conn_limit`: org၊ database နှင့် role အဆင့်များအနက် အသုံးဝင်သော connection cap အနည်းဆုံးကို ရွေးချယ်သည်။ `0` သို့မဟုတ် အနုတ်တန်ဖိုးသည် ထိုအဆင့်တွင် ကန့်သတ်ချက်မရှိခြင်း သို့မဟုတ် မိဘတန်ဖိုးကို လက်ခံရယူခြင်းကို ဆိုလိုသည်။ အဆင့်သုံးဆင့်စလုံးတွင် ကန့်သတ်ချက်မသတ်မှတ်ထားပါက `0` ကို ပြန်ပေးသည်။
- `TimeoutBudget`: statement၊ transaction နှင့် lock တို့အတွက် `Instant` အဆုံးသတ်ချိန် သုံးစု။ `effective_deadline`၊ `remaining_ms`၊ `remaining_dur` နှင့် `expired_kind` တို့ကို ဖော်ပြပေးသည်။ တန်ဖိုးတူညီပါက lock timeout များကို ဦးစားပေးသည်။ transaction timeout များသည် `FATAL` ဖြစ်သောကြောင့် ပထမဆုံး ဖော်ထုတ်ပေးသည်။

### အမှားများနှင့် အသုံးဝင်ပစ္စည်းများ

- `Error`: အမျိုးအစားခွဲထားသော အမှားများ။ `sqlstate` သည် PostgreSQL SQLSTATE နှင့် ကိုက်ညီပြီး `is_retryable` သည် ပြန်လည်ကြိုးစားနိုင်သော conflict များကို အညွှန်းပေးသည်။ `to_pg_diag` သည် on-wire diagnostic အဖြစ် ပြောင်းလဲပေးသည်။
- `PgDiag`: PostgreSQL v3 `ErrorResponse` ၏ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ဖီးလ်များနှင့် ကိုက်ညီစေသည်။ `with_detail`၊ `with_hint`၊ `with_position`၊ `with_object` နှင့် အမှားအများအပြားအတွက် constructor များကို ပံ့ပိုးပေးသည်။
- `pg_err`: PostgreSQL 19 မှ `tool/pgErrSync.js` ကိုသုံး၍ ထုတ်လုပ်ထားသော SQLSTATE ကိန်းသေ 269 ခုနှင့် အမှားအမည်းအကြောင်းကြားချက် မော်ဒယ် 3,603 ခု; `lookup_errmsg_sqlstate` သည် အကြောင်းကြားချက်များကို စာလုံးတိုက်ရိုက် အစိတ်အပိုင်းများဖြင့် တိုက်ဆိုင်ရှာဖွေပြီး SQLSTATE ကို ပြန်လည်ပေးပို့သည်။
- `Result<T>`: အမြဲတမ်း `Error` ကိုသာ အသုံးပြုသော ရလဒ်အမည်အစားတစ်ခု။
- `crc32`, `now_us`: စင်ကမ့်စက်များကို မှတ်တမ်းတင်ခြင်းနှင့် မိုက်ခရိုစကန့် အတိကျဆီးရှိသော အကြမ်းဖျင်း နာရီချိန်။

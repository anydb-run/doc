# anydb_base

anydb ၏ အလွှာအားလုံးအတူတကွ အသုံးပြုသော အခြေခံအမျိုးအစားများ—tenant နှင့် object identifier များ၊ permission bit များ၊ key interval များ၊ version timestamp များ၊ PostgreSQL numeric များ၊ zero-copy `Datum` များ၊ columnar micro-batch များနှင့် unified error များ။

၎င်းသည် `anydb_int` ကိုသာ မှီခိုပြီး IO မပြုလုပ်ပါ။ အထက်အလွှာများက ၎င်းကို tenant isolation၊ key space boundary များ၊ online အမျိုးအစားများနှင့် failure semantics များကို ဖော်ပြရန် အသုံးပြုသည်။

`OwnedDatum`၊ `SqlDecimal` နှင့် timestamp အမျိုးအစားများကို SQL engine၊ `core/tuple` row encoding နှင့် `kv/tikv` decoding path တို့မှ တစ်ပြိုင်နက် အသုံးပြုသောကြောင့် high-precision decimal နှင့် time dependency များကို crate-level sharing တွင် maintain လုပ်ထားပြီး SQL dialect အလိုက် feature များကို မခွဲထားပါ။

## အသုံးပြုပုံ

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant ID 0 ကို system directory အတွက် reserve လုပ်ထားပြီး business tenant များသည် non-zero ဖြစ်ရမည်။
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Half-open interval [prefix, strinc(prefix)) ဖြစ်သည်။ 0xFF အားလုံးဖြင့်ဖွဲ့ထားသော prefix သည် key space ၏ အဆုံးအထိ extend လုပ်သည်။
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric သည် NaN နှင့် positive/negative infinity ကို support လုပ်သည်။
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Columnar micro-batch သည် fixed-width column များကို store လုပ်ပြီး null value များကို separate bitmap ဖြင့် record လုပ်သည်။
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## API များ

### Identifier နှင့် permission များ

- `TenantId`—`u64` tenant identifier ဖြစ်ပြီး `SYS` သည် 0 ဖြစ်ကာ system directory အတွက် reserve လုပ်ထားသည်။ `check_user` သည် system tenant များကို reject လုပ်သည်။
- `DatabaseId`၊ `SchemaId`၊ `TableId`၊ `ScopeId`၊ `ColId`၊ `IndexId`၊ `RoleId`၊ `Oid`—လေးအဆင့် namespace နှင့် directory object identifier များ (`ScopeId` ကို Mode A shared template prefix isolation အတွက် အသုံးပြုပြီး `ColId` သည် Fory Tag ID အဖြစ်လည်း အသုံးဝင်သည်)။
- `RoleScope`—role ၏ administrative scope ဖြစ်ပြီး `ClusterSuperuser`၊ `TenantAdmin`၊ `DatabaseScoped` တို့ပါဝင်သည်။ repository တစ်ခုလုံးတွင် တစ်ခုတည်းသာ define လုပ်ထားပြီး `to_u8` / `from_u8` တို့ကို metadata encoding/decoding အတွက် အသုံးပြုသည်။
- `StorageEpoch`—storage generation ဖြစ်ပြီး `advance` ကို O(1) truncation နှင့် old task များကို isolate လုပ်ရန် အသုံးပြုသည်။
- `PrivFlag`—`USAGE`၊ `CREATE`၊ `CONNECT`၊ `SELECT`၊ `INSERT`၊ `UPDATE`၊ `DELETE`၊ `TRUNCATE`၊ `REFERENCES`၊ `TRIGGER`၊ `MAINTAIN` permission bit များဖြစ်ပြီး bitwise operations နှင့် `ALL` combination ကို support လုပ်သည်။

### Storage tier များ

- `StorageTier`—`Hot`၊ `Hybrid`၊ `Cold` တို့ဖြစ်ပြီး hot path သည် default အဖြစ် `Hot` ဖြစ်သည်။
- `TierWritePolicy`—`ReadWrite`၊ `AppendOnly`၊ `ReadOnly` တို့ဖြစ်သည်။
- `TierPolicy`—`Copy` ၏ tier နှင့် write policy ဖြစ်ပြီး `HOT_ONLY` သည် zero-overhead default ဖြစ်သည်။ `is_hot_only` နှင့် `allows_write` တို့သည် `const fn` ဖြစ်သည်။ `Cold` သို့မဟုတ် `ReadOnly` တို့သည် write ကို reject လုပ်ကြသည်။

### Key interval များ

- `KeyBound`—`Unbounded`၊ `Included`၊ `Excluded` ဟူ၍ endpoint အမျိုးအစား သုံးမျိုးရှိသည်။
- `KeyRange`—half-open interval `[begin, end)` ဖြစ်ပြီး `new`၊ `checked`၊ `all`၊ `prefix_range`၊ `contains`၊ `is_empty` နှင့် `fingerprint` တို့ကို provide လုပ်သည်။
- `strinc`—prefix ၏ immediate successor ဖြစ်သည်။ empty prefix သို့မဟုတ် 0xFF အားလုံးဖြင့်ဖွဲ့ထားသော prefix အတွက် `None` ကို return လုပ်သည်။

### Version နှင့် key space များ

- `Tso`—TiKV PD မှ allocate လုပ်သော 64-bit monotonic Timestamp Oracle ဖြစ်ပြီး (high 46 bit သည် physical millisecond + low 18 bit သည် logical counter)၊ `compose`၊ `physical_ms`၊ `logical`၊ `to_be_bytes` / `from_be_bytes` တို့ကို provide လုပ်သည်။
- `KeyspaceId`—TiKV API v2 ၏ 24-bit cluster keyspace ID ကို validate လုပ်သည် (upper limit `MAX_KEYSPACE_ID = 0x00FF_FFFF`)။ `api_v2_prefix` သည် byte 4 ခု `[b'x', b2, b1, b0]` ကို output လုပ်ပြီး `api_v2_upper_bound` သည် exclusive upper bound ကို give လုပ်သည်။ last keyspace အတွက် `[b'y']` ကို return လုပ်ကာ TiKV ၏ non-empty `end_key` rule နှင့် match လုပ်စေသည်။
- `KeyPrefix`—inline stack storage တွင် သိမ်းဆည်းထားသော physical key prefix ဖြစ်ပြီး (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`)၊ `from_keyspace`၊ `from_slice`၊ `pack` / `strip`၊ `pack_range` နှင့် `range` တို့ကို provide လုပ်သည်။
- `RootScope`—TiKV cluster-level root isolation domain ဖြစ်ပြီး `Default` (`"anydb"`)၊ `Named` (construct လုပ်ပြီး non-empty ဖြစ်ကာ `'/'` မပါကြောင်း validate လုပ်သည်) နှင့် `Id(KeyspaceId)` တို့ပါဝင်သည်။

### Numeric နှင့် type များ

- `PgNumeric`—finite decimal နှင့် `NaN`၊ `Infinity`၊ `-Infinity` တို့ပါဝင်ပြီး sorting သည် PostgreSQL ကို follow လုပ်သည်။ parsing၊ formatting နှင့် half-away-from-zero rounding တို့ကို support လုပ်သည်။
- `SqlType`—PostgreSQL 19 ၏ built-in types၊ unsigned နှင့် high-width extended types (`i8`၊ `u8`၊ `u16`၊ `u32`၊ `u64`၊ `i128`၊ `u128`၊ `vector`)၊ ထို့ပြင် MariaDB နှင့် Oracle တို့၏ `year`၊ `set64`၊ `binary_float`၊ `binary_double`၊ `raw`၊ `blob`၊ `clob` တို့ပါဝင်သည်။ `oid` / `from_oid` တို့သည် bidirectional mapping ပြုလုပ်ပြီး extended types အတွက် array OID ၏ forward/reverse mapping တို့ကိုလည်း provide လုပ်သည်။
- `OidMap`—PostgreSQL native OID များနှင့် fixed extended range `EXT_BASE` ဖြစ်သည်။

### Data model များ

- `Datum<'a>`—text၊ byte string နှင့် numeric တို့ကို borrow ပြီး zero-copy decoding ပြုလုပ်သည်။ ထို့ပြင် `Date` (Unix epoch days)၊ `Time` / `TimeTz` (microseconds)၊ `Interval`၊ `Vector`၊ `Oid` နှင့် `Jsonb` တို့လည်း ရှိသည်။
- `OwnedDatum`—text၊ byte string နှင့် vector တို့ကို own လုပ်ထားပြီး `Datum` အဖြစ် re-borrow လုပ်နိုင်သည်။
- `PgInterval`—PostgreSQL `interval` ၏ month၊ day နှင့် microsecond ဟူ၍ အပိုင်းသုံးပိုင်းဖြင့် represent လုပ်ထားသည်။ month နှင့် day တို့သည် fixed duration မဟုတ်ဘဲ calendar-based quantity များဖြစ်သည်။
- `RowSlice<'a>`-သည် `SmallVec` အတွင်း တိုက်ရိုက်ထည့်သွင်းထားသော တန်ဖိုး 16 ခုပါသည့် အတန်းဖြစ်သည်။
- `BatchChunk`-သည် ပုံသေအကျယ်ကော်လံဘတ်ဖာ၊ null တန်ဖိုး ဘစ်မက်နှင့် `SelVec` အသက်ဝင်အတန်းရွေးချယ်မှုတို့ဖြစ်သည်။ `SelVec`-သည် အားလုံးရွေးချယ်ခြင်းနှင့် ဘစ်မက်ကို ပံ့ပိုးသည်။

### အချိန်ကုန်ဆုံးမှု

- `TimeoutKind`-တွင် စတိတ်မင့်၊ ထရန်ဇက်ရှင်း၊ ထရန်ဇက်ရှင်းအတွင်း ပျက်ကွက်နေချိန်၊ လော့ခ်စောင့်ဆိုင်းမှုနှင့် ဆက်ရှင်ပျက်ကွက်နေချိန် ဟူသော အချိန်ကုန်ဆုံးမှုငါးမျိုးရှိသည်။ `sqlstate` နှင့် `message`-သည် PostgreSQL 19 ၏ SQLSTATE နှင့် မူရင်းစာသားတို့နှင့် ကိုက်ညီပြီး `is_fatal`-သည် `ERROR` နှင့် `FATAL` ကို ခွဲခြားသည်။
- `TimeoutCeiling`-သည် တенаန့်၊ ဒေတာဘေ့စ် သို့မဟုတ် ရိုးလ်မည်သည့်အဆင့်တွင်မဆို ချမှတ်ထားသော တင်းကျပ်သည့် အမြင့်ဆုံးကန့်သတ်ချက်ဖြစ်ပြီး `strict_multi_tenant`-သည် ဘက်စုံတенаန့် ခွဲထုတ်မှုအတွက် မူလတန်ဖိုးကို ပေးသည်။ `0`-သည် ထိုအဆင့်တွင် ကန့်သတ်ချက်မရှိကြောင်း ဖော်ပြသည်။ `validate_child`-သည် မိခင်အဆင့်ထက် ပိုလျော့ရဲသော သားအဆင့်ဖွဲ့စည်းမှုကို ငြင်းပယ်ပြီး `validate_explicit_set`-သည် မိခင်အဆင့်တွင် သုညမဟုတ်ပါက ကန့်သတ်ချက်ကျော်လွန်သောတန်ဖိုးများနှင့် တိုက်ရိုက်သတ်မှတ်ထားသော `0` ကို တစ်ပြိုင်နက် ငြင်းပယ်သည် (အစား `RESET` ဖြင့် အမွေဆက်ခံ)။ `clamp_to`-သည် လည်ပတ်နေစဉ်အတွင်း မိခင်အဆင့်အတိုင်း လက်ရှိဖွဲ့စည်းမှုကို တင်းကျပ်စေသည်။
- `TimeoutCfg`-သည် ဆက်ရှင်မှ တောင်းဆိုထားသော အချိန်ကုန်ဆုံးမှုတန်ဖိုးဖြစ်ပြီး `0`-သည် တောင်းဆိုမှုမရှိကြောင်း ဖော်ပြသည်။ သုညမဟုတ်သော မည်သည့်အမြင့်ဆုံးကန့်သတ်ချက်ကိုမျှ ကျော်လွှား၍မရပါ။
- `EffectiveTimeout`-တွင် `resolve`-သည် ဆက်ရှင်တောင်းဆိုမှုနှင့် တенаန့်၊ ဒေတာဘေ့စ်၊ ရိုးလ်ဟူသော အဆင့်လေးဆင့်အနက် အနည်းဆုံး သုညမဟုတ်တန်ဖိုးကို ယူသည်။ `lock_ttl_cap_ms`-ကို နောက်ဆုံးအဆင့်သုံးဆင့်ကသာ ဆုံးဖြတ်ပြီး ပရိုဆက်အဆင့် ကမ္ဘာလုံးဆိုင်ရာ အမြင့်ဆုံးကန့်သတ်ချက်မရှိပါ။
- `resolve_conn_limit`-သည် တенаန့်၊ ဒေတာဘေ့စ်နှင့် ရိုးလ် အဆင့်သုံးဆင့်အနက် အနည်းဆုံး ထိရောက်သော ချိတ်ဆက်မှုအမြင့်ဆုံးကန့်သတ်ချက်ကို ယူသည်။ `0` နှင့် အနုတ်ကိန်းများသည် ထိုအဆင့်တွင် ကန့်သတ်ချက်မရှိခြင်း သို့မဟုတ် အမွေဆက်ခံခြင်းကို ဖော်ပြပြီး အဆင့်သုံးဆင့်စလုံး ကန့်သတ်ချက်မသတ်မှတ်ပါက `0` ကို ပြန်ပေးသည်။
- `TimeoutBudget`-သည် စတိတ်မင့်၊ ထရန်ဇက်ရှင်းနှင့် လော့ခ် အုပ်စုသုံးခုအတွက် `Instant` နောက်ဆုံးသတ်မှတ်ချိန်များဖြစ်ပြီး `effective_deadline`၊ `remaining_ms`၊ `remaining_dur` နှင့် `expired_kind` တို့ကို ပံ့ပိုးသည်။ တန်းတူဖြစ်ပါက လော့ခ်ကို ဦးစားပေးပြီး ထရန်ဇက်ရှင်း အချိန်ကုန်ဆုံးမှုသည် `FATAL` ဖြစ်သောကြောင့် ဦးစွာ အစီရင်ခံသည်။

### အမှားများနှင့် ကိရိယာများ

- `Error`-သည် အမျိုးအစားခွဲထားသော အမှားဖြစ်ပြီး `sqlstate`-သည် PostgreSQL SQLSTATE သို့ ပြောင်းလဲပေးကာ `is_retryable`-သည် ပြန်လည်ကြိုးစားနိုင်သော ကွဲလွဲမှုများကို အမှတ်အသားပြုပြီး `to_pg_diag`-သည် အွန်လိုင်းရောဂါစစ်ဆေးမှုအဖြစ် ပြောင်းလဲပေးသည်။
- `PgDiag`-သည် PostgreSQL v3 `ErrorResponse` ၏ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ဖီးလ်များကို ပြောင်းလဲပေးပြီး `with_detail`၊ `with_hint`၊ `with_position`၊ `with_object` နှင့် မကြာခဏဖြစ်ပေါ်သော အမှားများအတွက် ဖန်တီးသူများကို ပံ့ပိုးသည်။
- `pg_err`-သည် `tool/pgErrSync.js` မှ PostgreSQL 19 ကို အခြေခံ၍ ဖန်တီးထားသော SQLSTATE ကိန်းသေ 269 ခုနှင့် အမှားအသိမ်းပုံစံ 3603 ခုဖြစ်သည်။ `lookup_errmsg_sqlstate`-သည် စာသားအပိုင်းအစများဖြင့် မက်ဆေ့ချ်များကို ကိုက်ညီစေပြီး SQLSTATE ကို ပြန်ပေးသည်။
- `Result<T>`-သည် `Error` ကို အမြဲအသုံးပြုသော ရလဒ်အမည်ခံဖြစ်သည်။
- `crc32`၊ `now_us`-သည် မှတ်တမ်းစစ်ဆေးမှုနှင့် မိုက်ခရိုစက္ကန့်အဆင့် အကြမ်းဖျင်းနာရီဖြစ်သည်။

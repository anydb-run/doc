# anydb_tuple

PostgreSQL တန်ဖိုးများနှင့် TiKV 9 သိုလှောင်ပုံစံ (Row Format v2) တို့အကြား အင်ကုဒ်/ဒီကုဒ်လွှာဖြစ်ပြီး Comparable Datum၊ `VectorFloat32` နှင့် အပြန်အလှန်ဆက်နွှယ်သော လော့ဂျစ်ကီးများကို ပါဝင်သည်။

ဒေသတွင်း အကောင်အထည်ဖော်စက်၊ TiKV ကော်လံသိုလှောင်မှုနှင့် Coprocessor DAG တို့သည် ဤလွှာကို အတူအသုံးပြုကြပြီး ရေးသွင်းမှုနှင့် ဖတ်ယူမှုတို့အကြား ဘိုက်အလိုက် တစ်ထပ်တည်းဖြစ်မှုကို အာမခံပေးသည်။ ကီးများသည် အမြဲတမ်း အပြန်အလှန်ဆက်နွှယ်သော လော့ဂျစ်ကီးများဖြစ်ပြီး `x{keyspace}` ဦးစောင့်စာလုံးကို `kv/tikv` မှသာ ထည့်သွင်းသည် သို့မဟုတ် ဖယ်ရှားသည်။

## အသုံးပြုပုံ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ကော်လံတန်ဖိုးများသည် ကျဉ်းမြောင်းသော v2 payload များကို အသုံးပြုပြီး NULL ကော်လံများတွင် ကော်လံ ID ကိုသာ မှတ်တမ်းတင်သည်။
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3
  parsed(3) သည် null ဖြစ်ကြောင်း အတည်ပြုပါ။
  parsed(4) သည် null မဟုတ်ကြောင်း အတည်ပြုပါ။

  // TiKV တွင်ကဲ့သို့ပင် အကွာအဝေး kernel များကို f32 ဖြင့် စုဆောင်းထားသည်။
  left ကို [1.0, 2.0] မှ f32 ဖြင့် ဖန်တီးထားသော VectorFloat32Ref အဖြစ် သတ်မှတ်ပါ။
  right ကို [4.0, 6.0] မှ f32 ဖြင့် ဖန်တီးထားသော VectorFloat32Ref အဖြစ် သတ်မှတ်ပါ။
  left နှင့် right တို့၏ l2 အကွာအဝေးသည် 5.0 နှင့် ညီမျှကြောင်း အတည်ပြုပါ။

  // နှိုင်းယှဉ်နိုင်သော Datum: အရာပိုင်းဘစ်ကို ပြောင်းပြန်လှန်ထားပြီး floating-point NaN ကို အပေါင်းအနန္တထက် အထက်တွင် စီရှိနိုင်ရန် ပုံမှန်ပြုထားသည်။
  key ကို အစပြု၍ Vec ဖြစ်သော key ကို ဖန်တီးပါ။
  KeyDatum::Int(-1) ကို key ထဲသို့ encode_key ဖြင့် encode ပါ။
  key သည် [0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF] နှင့် ညီမျှကြောင်း အတည်ပြုပါ။
  အောင်မြင်မှုအဖြစ် Ok(()) ကို ပြန်ပေးပါ။
}
```

## အင်တာဖေ့စ်များ

### Row Format v2

- `RowColumn`: ကော်လံတစ်ခု၏ ID နှင့် ကျဉ်းမြောင်းသော payload; `None` သည် NULL ကို ဖော်ပြသည်။
- `encode_row`: အသေးစား row များတွင် `u8`/`u16_le` ကို အသုံးပြုသည်; ကော်လံ ID သည် 255 ကျော်သွားခြင်း သို့မဟုတ် payload သည် 65535 ဘိုက်ကျော်သွားခြင်းတွင် large-row `u32_le` သို့ အလိုအလျောက် ပြောင်းသည်။
- `encode_row_with_checksum_stream`: ပုံမှန်ပြုထားသော ကော်လံတန်ဖိုးများကို ကော်လံ-ID တိုးလာသည့်အစဉ်အတိုင်း streaming CRC32 ထဲသို့ ရေးသားပြီး 5 ဘိုက် သို့မဟုတ် 9 ဘိုက် trailer ကို နောက်ဆုံးတွင် ထည့်သွင်းသည်။ အလယ်အလတ် buffer တစ်ခုမျှလည်း မခွဲဝေဘဲ ဆောင်ရွက်သည်။
- `RowV2`: parse ပြီးနောက် ကော်လံ-ID အလိုက် binary search ဆောင်ရွက်သည်။ `get` နှင့် `is_null` တို့သည် အခြားကော်လံများကို deserialize မလုပ်ပါ။ `verify_checksum_stream` သည် checksum ကို streaming ဖြင့် ပြန်လည်တွက်ချက်ပြီး trailer နှင့် နှိုင်းယှဉ်သည်။

### နှိုင်းယှဉ်နိုင်သော Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`။
- `encode_key` / `encode_value`: နှိုင်းယှဉ်နိုင်သော key encoding နှင့် ကျဉ်းမြောင်းသော value encoding ကို အသီးသီး ဖန်တီးသည်။ `encode_key_li` သည် တန်ဖိုးများစွာကို အစဉ်လိုက် encode လုပ်သည်။
- Comparable key encoding သည် ပထမဦးစွာ `-0.0` ကို `+0.0` အဖြစ် ပုံမှန်ပြုပြီး၊ ထို့နောက် `NaN` အားလုံး (negative NaN ပါ) ကို ပုံမှန်အပေါင်း `NaN` အဖြစ် ပြောင်းလဲကာ နောက်ဆုံးတွင် sign bit ကို ပြောင်းပစ်သည်။ ထို့ကြောင့် `NaN` သည် အပေါင်းအနန္တထက် ကြီးမားပြီး ကိုယ်တိုင်နှင့် ညီမျှသည်။ Value encoding သည် `-0.0` ၏ sign နှင့် မူလ NaN payload ကို ထိန်းသိမ်းထားသဖြင့် TiKV နှင့် byte-by-byte ကိုက်ညီမှုရှိစေသည်။
- `COMPACT_BYTES` တွင် အလျားကို TiKV ၏ signed zig-zag varint ဖြင့် အသုံးပြုထားပြီး unsigned varint မဟုတ်ပါ။

### ဗက်တာများ

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` အတိုင်းအတာနောက်တွင် ဆက်တိုက် `f32_le` တန်ဖိုးများ နေရာယူသည်။ ဗက်တာအလွတ်တစ်ခုမှာ `[0, 0, 0, 0]` ဖြစ်သည်။
- တည်ဆောက်ခြင်းနှင့် ဖတ်ရှုဖော်ထုတ်ခြင်းတို့တွင် `NaN` နှင့် အပေါင်း/အနုတ်အနန္တတို့ကို တင်းကျပ်စွာ ငြင်းပယ်သည်။
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV တွင်ကဲ့သို့ပင် `f32` ဖြင့် စုဆောင်းသည်။
- `l2_norm`: pgvector တွင်ကဲ့သို့ပင် `f64` ဖြင့် စုဆောင်းသည်။
- `cosine_distance`: သုညဗက်တာများအတွက် `NaN` ကို ပြန်ပေးသည်။

### လော့ဂျစ်ကီးများ

- `encode_i64` / `decode_i64`: အရေးပါဆုံး sign bit ကို ပြောင်းထားသော big-endian ကိန်းပြည့်များ။
- တန်းကီး: `b't' || encode_i64(table_id) || b"_r" || handle`။
- အညွှန်းကီး: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`။
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` ကို `tail_len | 125 | 1 | 127 | u16_be(length) | handle` အဖြစ် ကုဒ်ဖွင့်ထားသည်။ အလျားသည် 9 ဘိုက် သို့မဟုတ် ယင်းထက်တိုသောအခါ TiKV သည် ၎င်းကို ရှေးဟောင်းကုဒ်ဖွင့်ပုံအဖြစ် မှားယွင်းဖတ်ရှုနိုင်သဖြင့် အလွန်တိုသော handle များကို ငြင်းပယ်သည်။
- `encode_scope_datum`: Mode A တွင် `_scope_id` ကို `[0x04, u64_be(scope_id)]` အဖြစ် ကုဒ်ဖွင့်ထားသည်။ `scope_range` / `scope_index_range` သည် ထို scope အတွက် ဖွင့်ထားသော အပိုင်းအခြားကို ပေးပြီး အထက်ကန့်သတ်ချက် `u64::MAX` ကို `[0x05]` အဖြစ် ကုဒ်ဖွင့်ထားသည်။
- `encode_memcmp` / `decode_memcmp`: TiKV မှတ်ဉာဏ်အတွင်း နှိုင်းယှဉ်နိုင်သော စာတန်းများကို 8-ဘိုက်အစုများအဖြစ် စုစည်းပြီး သုညများဖြင့် ဖြည့်ထားကာ `0xFF - pad_bytes` မှတ်သားချက်နောက်တွင် ထားရှိသည်။

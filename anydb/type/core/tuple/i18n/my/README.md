# anydb_tuple

PostgreSQL တန်ဖိုးများ နှင့် TiKV 9 storage format (row format v2, Comparable Datum, `VectorFloat32` နှင့် relative logical key) တို့ကြား encoding/decoding layer။

Local execution engine, TiKV row storage နှင့် Coprocessor DAG တို့သည် ဤ layer ကို ချင်း share လုပ်၍ write နှင့် read တွေ၏ byte-level consistency ကို သေချာစေသည်။ Key များမှာ အမြဲ relative logical key ဖြစ်ပြီး `x{keyspace}` prefix သည် `kv/tikv` မှသာ inject သို့မဟုတ် strip လုပ်သည်။

## အသုံးပြုနည်း

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Row values သည် compact v2 payload ကို အသုံးပြုသည်။ NULL columns မှာ column ID တစ်ခုတည်းသာ record လုပ်သည်။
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

  // Distance kernels သည် f32 ဖင့် accumulate လုပ်ပြီး TiKV နှင့် အတူတူပင်။
  left ကို [1.0, 2.0] မှ f32 ဖြင့် ဖန်တီးထားသော VectorFloat32Ref အဖြစ် သတ်မှတ်ပါ။
  right ကို [4.0, 6.0] မှ f32 ဖြင့် ဖန်တီးထားသော VectorFloat32Ref အဖြစ် သတ်မှတ်ပါ။
  left နှင့် right တို့၏ l2 အကွာအဝေးသည် 5.0 နှင့် ညီမျှကြောင်း အတည်ပြုပါ။

  // Comparable Datum။ Symbol bit ကို flip လုပ်သည်။ Floating-point NaN များကို positive infinity အထက်တွင် sort လုပ်ရန် normalize လုပ်သည်။
  key ကို အစပြု၍ Vec ဖြစ်သော key ကို ဖန်တီးပါ။
  KeyDatum::Int(-1) ကို key ထဲသို့ encode_key ဖြင့် encode ပါ။
  key သည် [0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF] နှင့် ညီမျှကြောင်း အတည်ပြုပါ။
  အောင်မြင်မှုအဖြစ် Ok(()) ကို ပြန်ပေးပါ။
}
```

## အင်တာဖေ့စ်များ

### Row Format v2

- `RowColumn`။ Column ID နှင့် compact payload။ `None` သည် NULL ကို ကိုယ်စားသည်။
- `encode_row`။ သေးငယ်သော rows အတွက် `u8`/`u16_le` ကို အသုံးပြုသည်။ Column ID သည် 255 ကျော်လွန်သော သို့မဟုတ် payload သည် 65535 bytes ကျော်လွန်သောအခါ၊ ကြီးသော row format `u32_le` သို့ အလိုအလျောက် ပြောင်းလဲသည်။
- `encode_row_with_checksum_stream`။ Column ID တိုးတိုးလျှင် normalized column values များကို streaming CRC32 သို့ ရေးသားပြီး 5 bytes သို့မဟုတ် 9 bytes trailing ကို ထပ်ဆောင်းပြုလုပ်သည်။ တစ်လျှောက်လုံးတွင် intermediate buffer မခွဲဝေပါ။
- `RowV2`။ Parse ပြီးနောက် column ID အလိုက် binary search လုပ်သည်။ `get` နှင့် `is_null` သည် အခြား columns များကို deserialize မလုပ်ပါ။ `verify_checksum_stream` သည် streaming ဖင့် checksum ကို ပြန်လည်တွက်ချက်ပြီး trailing checksum နှင့် နှိုင်းယှဉ်သည်။

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`။
- `encode_key` / `encode_value`။ Comparable key encoding နှင့် compact value encoding တို့ကို ချင်းခွဲသက်သက် ထုတ်ပေးသည်။ `encode_key_li` သည် values များကို ဆက်တိုက် encode လုပ်နိုင်သည်။
- Comparable key encoding သည် မဏ္ဍိုင်တွင် `-0.0` ကို `+0.0` သို့ normalize လုပ်ပြီး၊ နောက်မှ `NaN` များအားလုံး (negative NaN ပါဝင်သည်) ကို canonical positive `NaN` သို့ normalize လုပ်ပြီး၊ နောက်ဆုံးတွင် symbol bit ကို flip လုပ်သည်။ ထို့ကြောင့် `NaN` သည် positive infinity ထက် ကြီးပြီး မိူင်းကိုယ်တိုင်နှင့် ညီမျှသည်။ Value encoding သည် `-0.0` ၏ symbol နှင့် မူလ NaN payload ကို ထိန်းသိမ်းထားပြီး TiKV နှင့် byte-by-byte အတူတူ ဖြစ်စေရန် သေချာစေသည်။
- `COMPACT_BYTES` တွင် length သည် TiKV ၏ signed zig-zag variable-length integer ကို အသုံးပြုပြီး unsigned variable-length integer မဟုတ်ပါ။

### ဗက်တာများ

- `VectorFloat32` / `VectorFloat32Ref`။ `u32_le` dimension ပေါ်တွင် ဆက်တိုက် `f32_le` values များဖြင့် ဖွဲ့စည်းထားသည်။ လွတ်သော vector သည် `[0, 0, 0, 0]` ဖြစ်သည်။
- Construct နှင့် decode လုပ်သောအခါ `NaN` နှင့် positive/negative infinity များကို တင်းစုံ ငြင်းပယ်သည်။
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`။ TiKV နှင့် အတူတူ၊ `f32` ဖင့် accumulate လုပ်သည်။
- `l2_norm`။ pgvector နှင့် အတူတူ၊ `f64` ဖင့် accumulate လုပ်သည်။
- `cosine_distance`။ Zero vector အတွက် `NaN` ကို ပြန်လည်ပေးသည်။

### လော့ဂျစ်ကီးများ

- `encode_i64` / `decode_i64`။ Big-endian integer၊ အမြင့်ဆုံး significant symbol bit ကို flip လုပ်ထားသည်။
- တန်းကီး: `b't' || encode_i64(table_id) || b"_r" || handle`။
- Index key။ `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`။
- `encode_common_handle_index_value`။ `IndexValueForClusteredIndexVersion1`၊ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` အဖြစ် encode လုပ်သည်။ Length သည် 9 bytes သို့မဟုတ် ပိုတိုသောအခါ TiKV သည် old version encoding အဖြစ် misread ချုပ်နိုင်သဖြင့် ပိုတိုသော handles များကို ငြင်းပယ်သည်။
- `encode_memcmp` / `decode_memcmp`။ TiKV in-memory comparable string၊ 8 bytes ချက် ချက် ချက် လုပ်ပြီး၊ မပြည့်သောနေရာများကို zero ဖြင့် fill လုပ်ပြီး `0xFF - pad_bytes` marker ကို ထပ်ဆောင်းပါ။

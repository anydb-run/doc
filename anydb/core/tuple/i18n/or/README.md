# anydb_tuple

PostgreSQL ମୂଲ୍ୟ ଏବଂ TiKV 9 ଷ୍ଟୋରେଜ୍ ଫର୍ମାଟ୍ ମଧ୍ୟରେ ଏନ୍‌କୋଡିଂ-ଡିକୋଡିଂ ସ୍ତର: Row Format v2, ତୁଳନାଯୋଗ୍ୟ Datum, `VectorFloat32` ଏବଂ ଆପେକ୍ଷିକ ଲଜିକାଲ୍ କୀ।

ଲୋକାଲ୍ ଏକ୍ଜିକ୍ୟୁସନ୍ ଇଞ୍ଜିନ୍, TiKV ରୋ ଷ୍ଟୋରେଜ୍ ଏବଂ Coprocessor DAG ଏହି ସ୍ତରକୁ ସେୟାର୍ କରନ୍ତି, ଯାହା ଲେଖା ଓ ପଢ଼ାର ବାଇଟ୍-ସ୍ତରୀୟ ସମାନତା ସୁନିଶ୍ଚିତ କରେ। ସମସ୍ତ କୀ ଆପେକ୍ଷିକ ଲଜିକାଲ୍ କୀ; `x{keyspace}` ପ୍ରିଫିକ୍ କେବଳ `kv/tikv` ଦ୍ୱାରା ଯୋଡ଼ାଯାଏ କିମ୍ବା ଅପସାରିତ ହୁଏ।

## ବ୍ୟବହାର

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ଧାଡ଼ି ମୂଲ୍ୟ ସଂକୁଚିତ v2 ପେଲୋଡ୍ ବ୍ୟବହାର କରେ, NULL କଲମ୍‌ରେ କେବଳ କଲମ୍ ID ରେକର୍ଡ କରାଯାଏ।
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // ଦୂରତା କର୍ନ TiKV ପରି f32ରେ ସଂଗତ କରେ।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // ତୁଳନାଯୋଗ୍ୟ Datum: ଚିହ୍ନ ବିଟ୍ ଓଲଟାଯାଏ, ଫ୍ଲୋଟିଂ NaNକୁ ନର୍ମାଲାଇଜ୍‌କରଣ ପରେ ଧନାତ୍ମକ ଅସୀମର ଉପରେ ରଖାଯାଏ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ଇଣ୍ଟରଫେସ୍

### ଧାଡ଼ି ଫର୍ମାଟ୍ v2

- `RowColumn`: ଗୋଟିଏ କଲମ୍‌ର କଲମ୍ ID ଏବଂ ସଂକୁଚିତ ପେଲୋଡ୍, `None` ଅର୍ଥ NULL।
- `encode_row`: ଛୋଟ ଧାଡ଼ି ପାଇଁ `u8`/`u16_le` ବ୍ୟବହୃତ, କଲମ୍ ID 255 ଅତିକ୍ରମ କଲେ କିମ୍ବା ପେଲୋଡ୍ 65535 ବାଇଟ୍ ଅତିକ୍ରମ କଲେ ସ୍ୱୟଂକ୍ରିୟ ଭାବେ ବଡ଼ ଧାଡ଼ି `u32_le`କୁ ଟ୍ରାନ୍ସିଟ୍ ହୁଏ।
- `encode_row_with_checksum_stream`: କଲମ୍ IDର ଆରୋହୀ କ୍ରମରେ ନର୍ମାଲାଇଜ୍‌ଡ୍ କଲମ୍ ମୂଲ୍ୟଗୁଡ଼ିକୁ ଷ୍ଟ୍ରିମିଂ CRC32ରେ ଲେଖାଯାଏ, 5 ବାଇଟ୍ କିମ୍ବା 9 ବାଇଟ୍ ଟେଲ୍ ଯୋଡ଼ାଯାଏ, ସମସ୍ତ ପ୍ରକ୍ରିୟାରେ କୌଣସି ମଧ୍ୟବର୍ତ୍ତୀ ବଫର୍ ଆବଣ୍ଟନ କରାଯାଏ ନାହିଁ।
- `RowV2`: ପାର୍ସିଂ ପରେ କଲମ୍ ID ଅନୁସାରେ ବାଇନାରି ସର୍ଚ୍ଚ କରାଯାଏ, `get` ଓ `is_null` କୌଣସି ଅନ୍ୟ କଲମ୍‌କୁ ଡିସିରିଆଲାଇଜ୍ କରନ୍ତି ନାହିଁ; `verify_checksum_stream` ଷ୍ଟ୍ରିମ୍‌ରେ ପୁନଃ ଗଣନା କରି ଟେଲ୍ ସହ ତୁଳନା କରେ।

### ତୁଳନାଯୋଗ୍ୟ Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ଯଥାକ୍ରମେ ତୁଳନାଯୋଗ୍ୟ କୀ ଏନକୋଡିଂ ଓ ସଂକୁଚିତ ମୂଲ୍ୟ ଏନକୋଡିଂ ତିଆରି କରେ; `encode_key_li` ଏକାଧିକ ମୂଲ୍ୟକୁ ଲଗାତାର ଏନକୋଡ୍ କରେ।
- ତୁଳନାଯୋଗ୍ୟ କୀ ଏନକୋଡିଂ ପ୍ରଥମେ `-0.0`କୁ `+0.0`ରେ ନର୍ମାଲାଇଜ୍ କରେ, ତା'ପରେ ସମସ୍ତ `NaN` (ଋଣାତ୍ମକ NaN ସମେତ)କୁ ଧନାତ୍ମକ ମାନକ `NaN`ରେ ନର୍ମାଲାଇଜ୍ କରେ, ଶେଷରେ ଚିହ୍ନ ବିଟ୍ ଓଲଟାଏ; ତେଣୁ `NaN` ଧନାତ୍ମକ ଅସୀମଠାରୁ ବଡ଼ ଏବଂ ନିଜ ସହ ସମାନ। ମୂଲ୍ୟ ଏନକୋଡିଂ `-0.0`ର ଚିହ୍ନ ଓ ମୂଳ NaN ପେଲୋଡ୍‌କୁ ସଂରକ୍ଷଣ କରେ, TiKV ସହ ବାଇଟ୍-ଦର୍-ବାଇଟ୍ ସମାନ।
- `COMPACT_BYTES`ର ଦୈର୍ଘ୍ୟ ପାଇଁ TiKVର ସାଇନଡ୍ zig-zag varint ବ୍ୟବହୃତ ହୁଏ, ଅସାଇନଡ୍ varint ନୁହେଁ।

### ଭେକ୍ଟର

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ଡାଇମେନ୍ସନ୍ ସହ ଲଗାତାର `f32_le`, ଖାଲି ଭେକ୍ଟର ହେଉଛି `[0, 0, 0, 0]`।
- କନଷ୍ଟ୍ରକ୍ଟିଂ ଓ ଡିକୋଡିଂ `NaN` ଓ ଧନାତ୍ମକ/ଋଣାତ୍ମକ ଅସୀମକୁ କଠୋର ଭାବେ ପ୍ରତ୍ୟାଖ୍ୟା କରେ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ପରି `f32`ରେ ସଂଗତ କରେ।
- `l2_norm`: pgvector ପରି `f64`ରେ ସଂଗତ କରେ।
- `cosine_distance`: ଶୂନ୍ୟ ଭେକ୍ଟର ପାଇଁ `NaN` ଫେରାଏ।

### ଲଜିକାଲ୍ କୀ

- `encode_i64` / `decode_i64`: ସର୍ବୋଚ୍ଚ ଚିହ୍ନ ବିଟ୍ ଓଲଟାଯାଇଥିବା ବିଗ୍-ଏଣ୍ଡିଆନ୍ ପୂର୍ଣ୍ଣାଙ୍କ।
- ଧାଡ଼ି କୀ: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ଇଣ୍ଡେକ୍ସ କୀ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || କଲମ୍ ମୂଲ୍ୟ || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(ଦୈର୍ଘ୍ୟ) | handle`; ଦୈର୍ଘ୍ୟ 9 ବାଇଟ୍‌ରୁ କମ୍ କିମ୍ବା ସମାନ ହେଲେ TiKV ଏହାକୁ ପୁରୁଣା ଏନକୋଡିଂ ଭାବେ ଭୁଲ୍‌ରେ ପଢ଼ିପାରେ, ତେଣୁ ଅତି ଛୋଟ handleକୁ ପ୍ରତ୍ୟାଖ୍ୟା କରାଯାଏ।
- `encode_scope_datum`: Mode Aର `_scope_id`କୁ `[0x04, u64_be(scope_id)]` ଭାବେ ଏନକୋଡ୍ କରାଯାଏ; `scope_range` / `scope_index_range` ସେହି scopeର ଅର୍ଦ୍ଧ-ଖୋଲା ଅନ୍ତରାଳ ଦିଏ, `u64::MAX`ର ଉପର ସୀମା ହେଉଛି `[0x05]`।
- `encode_memcmp` / `decode_memcmp`: TiKV ମେମୋରୀ-ତୁଳନାଯୋଗ୍ୟ ଷ୍ଟ୍ରିଂ, ପ୍ରତି 8 ବାଇଟ୍‌କୁ ଗୋଟିଏ ଗ୍ରୁପ୍, ଶୂନ୍ୟରେ ପୂରଣ କରାଯାଏ ଏବଂ `0xFF - ପୂରଣ କରାଯାଇଥିବା ବାଇଟ୍ ସଂଖ୍ୟା` ଚିହ୍ନ ଲେଖାଯାଏ।

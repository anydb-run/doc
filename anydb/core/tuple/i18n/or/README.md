# anydb_tuple

PostgreSQL ମୂଲ୍ୟ ଏବଂ TiKV 9 ଷ୍ଟୋରେଜ୍ ଫର୍ମାଟ୍—Row Format v2, ତୁଳନାଯୋଗ୍ୟ Datum, `VectorFloat32` ଏବଂ ସାପେକ୍ଷ ଲଜିକାଲ୍ କୀ—ମଧ୍ୟରେ ଏନ୍‌କୋଡିଂ/ଡିକୋଡିଂ ସ୍ତର।

ସ୍ଥାନୀୟ ନିର୍ବାହ ଇଞ୍ଜିନ୍, TiKV ରୋ ଷ୍ଟୋରେଜ୍ ଏବଂ Coprocessor DAG—all three share this layer, guaranteeing byte-for-byte consistency between writes and reads. Keys are always relative logical keys; the `x{keyspace}` prefix is injected or stripped only by `kv/tikv`.

## ବ୍ୟବହାର

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ରୋ ମୂଲ୍ୟଗୁଡ଼ିକ କମ୍ପାକ୍ଟ v2 ପେଲୋଡ୍ ବ୍ୟବହାର କରନ୍ତି; NULL କଲମ୍‌ଗୁଡ଼ିକ କେବଳ କଲମ୍ ID ରେକର୍ଡ କରନ୍ତି।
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

  // TiKV ପରି, ଡିଷ୍ଟାନ୍ସ କର୍ଣ୍ଣେଲ୍‌ଗୁଡ଼ିକ f32ରେ ସଂକଳନ କରନ୍ତି।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // ତୁଳନାଯୋଗ୍ୟ Datum: ସାଇନ୍ ବିଟ୍ ଓଲଟାଯାଏ; ଫ୍ଲୋଟିଂ-ପଏଣ୍ଟ NaNକୁ ଧନାତ୍ମକ ଅସୀମଠାରୁ ଉପରେ ସର୍ଟ ହେବା ପାଇଁ ସାମାନ୍ୟୀକୃତ କରାଯାଏ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ଇଣ୍ଟରଫେସ୍‌ଗୁଡ଼ିକ

### Row Format v2

- `RowColumn`: ଏକ କଲମ୍‌ର ID ଏବଂ କମ୍ପାକ୍ଟ ପେଲୋଡ୍; `None` NULLକୁ ସୂଚାଏ।
- `encode_row`: ଛୋଟ ରୋଗୁଡ଼ିକ `u8`/`u16_le` ବ୍ୟବହାର କରନ୍ତି; କୌଣସି କଲମ୍ ID 255 ଅତିକ୍ରମ କିମ୍ବା ପେଲୋଡ୍ 65535 ବାଇଟ୍ ଅତିକ୍ରମ କଲେ, ଏହା ସ୍ୱୟଂଚାଳିତ ଭାବେ ବଡ଼-ରୋ `u32_le`କୁ ସ୍ୱିଚ୍ କରେ।
- `encode_row_with_checksum_stream`: ସାମାନ୍ୟୀକୃତ କଲମ୍ ମୂଲ୍ୟଗୁଡ଼ିକୁ ଉର୍ଦ୍ଧ୍ୱଗାମୀ କଲମ୍-ID କ୍ରମରେ ଏକ ଷ୍ଟ୍ରିମିଂ CRC32ରେ ଲେଖେ, 5-ବାଇଟ୍ କିମ୍ବା 9-ବାଇଟ୍ ଟ୍ରେଲର୍ ଯୋଡ଼େ, ଏବଂ ସମଗ୍ର ପ୍ରକ୍ରିୟାରେ କୌଣସି ମଧ୍ୟବର୍ତ୍ତୀ ବଫର୍ ଆବଣ୍ଟନ କରେ ନାହିଁ।
- `RowV2`: ପାର୍ସିଂ ପରେ କଲମ୍ ID ଅନୁସାରେ ବାଇନାରି ସର୍ଚ୍ଚ କରେ; `get` ଏବଂ `is_null` ଅନ୍ୟ କଲମ୍‌ଗୁଡ଼ିକୁ ଡିସିରିଆଲାଇଜ୍ କରେ ନାହିଁ। `verify_checksum_stream` ଷ୍ଟ୍ରିମିଂ ଢଙ୍ଗରେ ଚେକସମ୍ ପୁନର୍ଗଣନା କରେ ଏବଂ ତାହାକୁ ଟ୍ରେଲର୍ ସହ ତୁଳନା କରେ।

### ତୁଳନାଯୋଗ୍ୟ Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ଯଥାକ୍ରମେ ତୁଳନାଯୋଗ୍ୟ କୀ ଏନ୍‌କୋଡିଂ ଏବଂ କମ୍ପାକ୍ଟ ମୂଲ୍ୟ ଏନ୍‌କୋଡିଂ ତିଆରି କରେ; `encode_key_li` ଏକାଧିକ ମୂଲ୍ୟକୁ ଲଗାତାର ଏନ୍‌କୋଡ୍ କରେ।
- ତୁଳନୀୟ କୀ ଏନ୍‌କୋଡିଂ ପ୍ରଥମେ `-0.0`କୁ `+0.0`ରେ ସାମାନ୍ୟୀକରଣ କରେ, ତା'ପରେ ସମସ୍ତ `NaN`କୁ (ଋଣାତ୍ମକ NaN ସମେତ) ମାନକ ଧନାତ୍ମକ `NaN`ରେ ସାମାନ୍ୟୀକରଣ କରେ, ଏବଂ ଶେଷରେ ଚିହ୍ନ ବିଟ୍‌କୁ ଓଲଟାଏ; ତେଣୁ `NaN` ଧନାତ୍ମକ ଅସୀମଠାରୁ ବଡ଼ ଏବଂ ନିଜ ସହିତ ସମାନ ବୋଲି ତୁଳନା ହୁଏ। ମୂଲ୍ୟ ଏନ୍‌କୋଡିଂ `-0.0`ର ଚିହ୍ନ ଏବଂ ମୂଳ NaN ପେଲୋଡ୍‌କୁ ସଂରକ୍ଷଣ କରେ, ଯାହା TiKV ସହିତ ବାଇଟ୍-ଦ୍ୱାରା-ବାଇଟ୍ ସୁସଙ୍ଗତତା ସୁନିଶ୍ଚିତ କରେ।
- `COMPACT_BYTES`ରେ ଥିବା ଦୈର୍ଘ୍ୟ ଅଣ-ଚିହ୍ନିତ varint ନୁହେଁ, ବରଂ TiKVର ଚିହ୍ନିତ zig-zag varint ବ୍ୟବହାର କରେ।

### ଭେକ୍ଟର୍

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ମାପ ପରେ ସଂଲଗ୍ନ `f32_le` ମୂଲ୍ୟଗୁଡ଼ିକ; ଏକ ଖାଲି ଭେକ୍ଟର୍ ହେଉଛି `[0, 0, 0, 0]`।
- ନିର୍ମାଣ ଏବଂ ଡିକୋଡିଂ ସମୟରେ `NaN` ଓ ଧନାତ୍ମକ/ଋଣାତ୍ମକ ଅସୀମକୁ କଠୋର ଭାବେ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯାଏ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ପରି `f32`ରେ ସଞ୍ଚିତ ହୁଏ।
- `l2_norm`: pgvector ପରି `f64`ରେ ସଞ୍ଚିତ ହୁଏ।
- `cosine_distance`: ଶୂନ୍ୟ ଭେକ୍ଟର୍ ପାଇଁ `NaN` ଫେରାଏ।

### ଲଜିକାଲ୍ କୀଗୁଡ଼ିକ

- `encode_i64` / `decode_i64`: ସର୍ବୋଚ୍ଚ-ମହତ୍ତ୍ୱପୂର୍ଣ୍ଣ ଚିହ୍ନ ବିଟ୍‌କୁ ଓଲଟାଯାଇଥିବା ବିଗ୍-ଏଣ୍ଡିଆନ୍ ପୂର୍ଣ୍ଣାଙ୍କ।
- ରୋ କୀ: `b't' || encode_i64(table_id) || b"_r" || handle`।
- ଇଣ୍ଡେକ୍ସ କୀ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, ଏହାକୁ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ଭାବେ ଏନ୍‌କୋଡ୍ କରାଯାଏ; ଦୈର୍ଘ୍ୟ 9 ବାଇଟ୍ କିମ୍ବା ତା'ଠାରୁ କମ୍ ହେଲେ TiKV ଏହାକୁ ପୁରୁଣା ଏନ୍‌କୋଡିଂ ଭାବେ ଭୁଲରେ ପଢ଼ିପାରେ, ତେଣୁ ଅତ୍ୟଧିକ ଛୋଟ ହ୍ୟାଣ୍ଡଲ୍‌ଗୁଡ଼ିକୁ ପ୍ରତ୍ୟାଖ୍ୟାନ କରାଯାଏ।
- `encode_scope_datum`: Mode Aରେ, `_scope_id`କୁ `[0x04, u64_be(scope_id)]` ଭାବେ ଏନ୍‌କୋଡ୍ କରାଯାଏ; `scope_range` / `scope_index_range` ସେହି ସ୍କୋପ୍ ପାଇଁ ଅର୍ଦ୍ଧ-ଖୋଲା ଅନ୍ତରାଳ ଦିଏ, ଯେଉଁଥିରେ ଉପର ସୀମା `u64::MAX`କୁ `[0x05]` ଭାବେ ଏନ୍‌କୋଡ୍ କରାଯାଏ।
- `encode_memcmp` / `decode_memcmp`: TiKVର ଇନ୍-ମେମୋରି ତୁଳନାଯୋଗ୍ୟ ଷ୍ଟ୍ରିଙ୍ଗ୍‌ଗୁଡ଼ିକ, 8-ବାଇଟ୍ ବ୍ଲକ୍‌ରେ ଗୋଷ୍ଠୀକୃତ, ଶୂନ୍ୟରେ ପ୍ୟାଡ୍ କରାଯାଇଛି, ଏବଂ ପରେ `0xFF - pad_bytes` ମାର୍କର୍ ରହିଛି।

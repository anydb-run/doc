# anydb_tuple

PostgreSQL ମୂଲ୍ୟ ଏବଂ TiKV 9 ସ୍ଟୋରେଜ୍ ଫର୍ମାଟ୍ (ରୋ ଫର୍ମାଟ୍ v2, Comparable Datum, `VectorFloat32` ଏବଂ ପ୍ରାତିଶାସ୍ତ୍ରୀୟ ଲଢ଼ିକାଲ୍ କି) ମଧ୍ୟରେ ଥିବା encoding/decoding ସ୍ତର।

ସ୍ଥାନୀୟ ଏକ୍ଜେକ୍ୟୁସନ୍ ଇଞ୍ଜିନ୍, TiKV ରୋ ସ୍ଟୋରେଜ୍ ଏବଂ Coprocessor DAG ସବୁ ଏହି ସ୍ତରକୁ ସହଭାଗ କରନ୍ତି, ଯାହା ଲେଖିବା ଏବଂ ପଢ଼ିବାର byte-level ସଂଗତି ନିଶ୍ଚିତ କରେ। କି ସମସ୍ତ ସମୟରେ ପ୍ରାତିଶାସ୍ତ୍ରୀୟ ଲଢ଼ିକାଲ୍ କି ଅଟେ; `x{keyspace}` ପ୍ରେଫିକ୍ସ କେବଳ `kv/tikv` ଦ୍ୱାରା ଯୋଡ଼ାଯାଏ କିମ୍ବା ହଟାଯାଏ।

## ବ୍ୟବହାର

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // ରୋ ମୂଲ୍ୟ ଚଢ଼ା v2 payload ବ୍ୟବହାର କରେ; NULL କଲମ୍ କେବଳ କଲମ୍ ID ରେକର୍ଡ କରେ।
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

  // ଦୂରତା କର୍ଣ୍ଣ f32 ଦ୍ୱାରା ସଂକଳନ କରେ, TiKV ସହ ମେଳ ଖାଉଛି।
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: sign bit ଫ୍ଲିପ୍ କରାଯାଏ; floating-point NaN positive infinity ର ଉପରେ ସଜ୍ଜିତ ହେବା ପାଇଁ normalize କରାଯାଏ।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ଇଣ୍ଟରଫେସ୍‌ଗୁଡ଼ିକ

### Row Format v2

- `RowColumn`: କଲମ୍ ID ଏବଂ ଚଢ଼ା payload; `None` ମାନେ NULL।
- `encode_row`: ଛୋଟ ରୋ `u8`/`u16_le` ବ୍ୟବହାର କରେ; କଲମ୍ ID 255 ରୁ ଅଧିକ ଥିଲେ କିମ୍ବା payload 65535 byte ରୁ ଅଧିକ ଥିଲେ, ସ୍ୱୟଂଚାଳିତ ଭାବେ ବଡ଼ ରୋ ଫର୍ମାଟ୍ `u32_le` କୁ ସ୍ୱିଚ୍ କରେ।
- `encode_row_with_checksum_stream`: କଲମ୍ ID ବୃଦ୍ଧିକ୍ରମରେ normalize କରାଯାଇଥିବା କଲମ୍ ମୂଲ୍ୟଗୁଡ଼ିକୁ streaming CRC32 ରେ ଲେଖାଯାଏ, 5 byte କିମ୍ବା 9 byte ର tail ଯୋଡ଼ାଯାଏ, ସମଗ୍ର ପ୍ରକ୍ରିୟାରେ intermediate buffer ଆଲୋକେଟ୍ ନ ହୁଏ।
- `RowV2`: parse ପରେ କଲମ୍ ID ଅନୁଯାୟୀ binary search କରାଯାଏ; `get` ଏବଂ `is_null` ଅନ୍ୟ କଲମ୍ ଦେ- deserialize କରେ ନାହିଁ। `verify_checksum_stream` streaming ଭାବେ checksum ପୁଣି ଗଣନା କରେ ଏବଂ ତାହାକୁ tail checksum ସହ ତୁଳନା କରେ।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`।
- `encode_key` / `encode_value`: ଯଥାକ୍ରମେ comparable key encoding ଏବଂ ଚଢ଼ା value encoding ସୃଷ୍ଟି କରେ; `encode_key_li` ଅନେକ ମୂଲ୍ୟକୁ ଲଗାହାଲେ encode କରିପାରେ।
- Comparable key encoding ପ୍ରଥମେ `-0.0` କୁ `+0.0` ରେ normalize କରେ, ତାପରେ ସବୁ `NaN` (negative NaN ସମେତ) କୁ standard positive `NaN` ରେ normalize କରେ, ଶେଷରେ sign bit ଫ୍ଲିପ୍ କରେ; ତେଣୁ `NaN` positive infinity ରୁ ବଡ଼ ଏବଂ ନିଜ ସହ ସମାନ। Value encoding `-0.0` ର sign ଏବଂ original NaN payload ରଖେ, TiKV ସହ byte-by-byte ସଂଗତି ନିଶ୍ଚିତ କରେ।
- `COMPACT_BYTES` ରେ length TiKV ର signed zig-zag variable-length integer ବ୍ୟବହାର କରେ, unsigned variable-length integer ନୁହେଁ।

### ଭେକ୍ଟର୍

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimension ପରେ continuous `f32_le` ମୂଲ୍ୟଦ୍ୱାରା ଗଠିତ; ଖାଲି ଭେକ୍ଟର `[0, 0, 0, 0]`।
- Construction ଏବଂ decoding ସମୟରେ `NaN` ଏବଂ positive/negative infinity କୁ କଠୋର ଭାବେ ପ୍ରତିହତ କରେ।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV ସହ ମେଳ ଖାଇ, `f32` ଦ୍ୱାରା ସଂକଳନ କରେ।
- `l2_norm`: pgvector ସହ ମେଳ ଖାଇ, `f64` ଦ୍ୱାରା ସଂକଳନ କରେ।
- `cosine_distance`: zero vector ପାଇଁ `NaN` ଫେରାଏ।

### ଲଜିକାଲ୍ କୀଗୁଡ଼ିକ

- `encode_i64` / `decode_i64`: big-endian integer, ଏବଂ MSB sign bit ଫ୍ଲିପ୍ କରାଯାଏ।
- ରୋ କୀ: `b't' || encode_i64(table_id) || b"_r" || handle`।
- Index key: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`।
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ଭାବେ encode କରାଯାଏ; length 9 byte କିମ୍ବା ତାହାଠାରୁ ଛୋଟ ଥିଲେ, TiKV ତାହାକୁ old encoding ଭାବେ ମନେ କରିପାରେ, ତେଣୁ ଅଧିକ ଛୋଟ handle ପ୍ରତିହତ ହୁଏ।
- `encode_memcmp` / `decode_memcmp`: TiKV in-memory comparable string, 8 byte chunk ରେ, ଉପରାମ୍ବଳୀ portion zero-fill କରାଯାଏ, ତାପରେ `0xFF - pad_bytes` marker ଯୋଡ଼ାଯାଏ।

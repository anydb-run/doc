# anydb_tuple

Tabaka ya kubadilisha na kuundisha msimbo kati ya thamani za PostgreSQL na muundo wa uhifadhi wa TiKV 9: Muundo wa Safu v2, Datum inayolinganishwa, `VectorFloat32` na funguo za kimantiki za kulinganisha.

Chombo cha utekelezaji cha ndani, uhifadhi wa safu wa TiKV na Coprocessor DAG watumia tabaka hili kwa pamoja, wakihakikisha uandikishaji na usomaji vinakubaliana baiti kwa baiti. Funguo zote ni funguo za kimantiki za kulinganisha; kiambishi `x{keyspace}` huingizwa au kuondolewa na `kv/tikv` pekee.

## Matumizi

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Thamani za safu hutumia mizigo midogo ya v2; safu za NULL hurekodi kitambulisho cha safu pekee.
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

  // Kiini cha umbali huhesabiwa kwa kuongeza kwa f32 kama ilivyo katika TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum inayolinganishwa: bit ya ishara hupinduliwa; NaN za kiasi hupangwa juu ya ukomo chanya baada ya kuziweka sanifu.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Vifundo

### Muundo wa safu v2

- `RowColumn`: kitambulisho cha safu na mzigo mdogo wa safu moja; `None` inamaanisha NULL.
- `encode_row`: safu ndogo hutumia `u8`/`u16_le`; kitambulisho cha safu kinapozidi 255 au mzigo unapozidi baiti 65535, hushuka kwenye safu kubwa `u32_le` kiotomatiki.
- `encode_row_with_checksum_stream`: huandika thamani zilizokamilika za safu kwa mpangilio wa kuongezeka wa vitambulisho vya safu kwenye CRC32 ya mkondo, huzuia mwisho wa baiti 5 au 9, bila kutenga kumbukumbu ya kati katika mchakato mzima.
- `RowV2`: baada ya uchanganuzi, hutumia utafutaji wa mbili kwa vitambulisho vya safu; `get` na `is_null` hazifasiri safu nyingine; `verify_checksum_stream` huhesabu tena kwa mkondo na kulinganisha mwisho.

### Datum inayolinganishwa

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: huzalisha mtawalia msimbo wa funguo inayolinganishwa na msimbo mdogo wa thamani; `encode_key_li` husimbia thamani nyingi mfululizo.
- Msimbo wa funguo inayolinganishwa huanza kwa kurekebisha `-0.0` kuwa `+0.0`, kisha kurekebisha NaN zote (hata NaN hasi) kuwa NaN sanifu chanya, na hatimaye kupindua bit ya ishara; hivyo `NaN` ni kubwa kuliko ukomo chanya na ni sawa na yenyewe. Msimbo wa thamani huhifadhi ishara ya `-0.0` na mzigo halisi wa NaN, huku ukikubaliana baiti kwa baiti na TiKV.
- Urefu wa `COMPACT_BYTES` hutumia varint yenye ishara ya zig-zag ya TiKV, badala ya varint isiyo na ishara.

### Vekta

- `VectorFloat32` / `VectorFloat32Ref`: vipimo vya `u32_le` pamoja na `f32_le` mfululizo; vekta tupu ni `[0, 0, 0, 0]`.
- Uundaji na ufasiri hukataa kwa ukali `NaN` na ukomo chanya na hasi.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: huhesabiwa kwa kuongeza kwa `f32` kama ilivyo katika TiKV.
- `l2_norm`: huhesabiwa kwa kuongeza kwa `f64` kama ilivyo katika pgvector.
- `cosine_distance`: inarudisha `NaN` kwa vekta sifuri.

### Funguo za kimantiki

- `encode_i64` / `decode_i64`: nambari kamili ya mwisho-kuu ambayo bit ya juu kabisa ya ishara imepinduliwa.
- Funguo ya safu: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Funguo ya fahirisi: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || thamani ya safu || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(urefu) | handle`; ikiwa urefu hauzidi baiti 9, TiKV inaweza kuusoma kama msimbo wa zamani, hivyo inakataa handle fupi mno.
- `encode_scope_datum`: katika Mode A, `_scope_id` husimbwa kama `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` hutoa kipindi cha nusu-fungu cha scope hiyo, na ukomo wa juu wa `u64::MAX` ni `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: mfululizo wa herufi unaozinganishwa katika kumbukumbu ya TiKV; kila kundi la baiti 8 hujazwa kwa sifuri na kisha huandikwa alama `0xFF - idadi ya baiti zilizojazwa`.

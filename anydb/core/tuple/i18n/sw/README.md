# anydb_tuple

Tabaka la uwasilishaji na ukopeshaji kati ya thamani za PostgreSQL na muundo wa hifadhi wa TiKV 9: Muundo wa Safu v2, Datum inayolinganishwa, `VectorFloat32`, na ufunguo wa kimantiki wa kulinganisha.

Chombo cha utekelezaji wa ndani, hifadhi ya safu ya TiKV, na Coprocessor DAG vyote vinashiriki tabaka hili, hivyo kuhakikisha uthabiti wa byte kwa byte kati ya uandikishaji na usomaji. Ufunguo daima ni ufunguo wa kimantiki wa kulinganisha; kiambishi `x{keyspace}` huongezwa au kuondolewa na `kv/tikv` pekee.

## Matumizi

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Thamani za safu hutumia mizigo midogo ya v2; safu za NULL hurekodi tu utambulisho wa safu.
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

  // Kernels za umbali hujumuishwa katika f32, kama ilivyo katika TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum inayolinganishwa: biti ya ishara hupinduliwa; NaN ya nukta-safii hurekebishwa ili ibaki juu ya infinite chanya katika mpangilio.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Vizio

### Muundo wa Safu v2

- `RowColumn`: utambulisho wa safu na mzigo wake mdogo; `None` huashiria NULL.
- `encode_row`: safu ndogo hutumia `u8`/`u16_le`; utambulisho wa safu unapozidi 255 au mzigo unapozidi byte 65535, hubadilika kiotomatiki kwenda `u32_le` ya safu kubwa.
- `encode_row_with_checksum_stream`: huandika thamani zilizorekebishwa za safu katika mpangilio wa kukuza wa utambulisho wa safu ndani ya CRC32 ya mtiririko, huongeza mwisho wa byte 5 au 9, na haigawi kumbukumbu ya kati yoyote.
- `RowV2`: baada ya uchanganuzi, hutenda utafutaji wa binary kwa utambulisho wa safu; `get` na `is_null` hazichanganui safu nyingine. `verify_checksum_stream` hahesabu upya checksum kwa mtiririko na kulinganisha na mwisho.

### Datum inayolinganishwa

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: huzalisha uwasilishaji wa ufunguo unaolinganishwa na uwasilishaji wa thamani iliyochemka, mtawalia; `encode_key_li` huwasilisha thamani nyingi mfululizo.
- Ukodishaji wa ufunguo unaolinganishika kwanza hurekebisha `-0.0` kuwa `+0.0`, kisha hurekebisha `NaN` zote (akiwemo NaN hasi) kuwa `NaN` chanya ya kawaida, na hatimaye hugeuza biti ya ishara; hivyo `NaN` inalinganishwa kuwa kubwa kuliko ukomo chanya na sawa na yenyewe. Ukodishaji wa thamani huhifadhi ishara ya `-0.0` na payload ya asili ya NaN, kuhakikisha usawa wa byte kwa byte na TiKV.
- Urefu katika `COMPACT_BYTES` hutumia varint ya zig-zag iliyo na ishara ya TiKV, si varint isiyo na ishara.

### Veki

- `VectorFloat32` / `VectorFloat32Ref`: vipimo vya `u32_le` vinazifuatiwa na thamani za `f32_le` zinazofuatana; veki tupu ni `[0, 0, 0, 0]`.
- Uundaji na utatuzi hukataa kikamilifu `NaN` na ukomo chanya/hasi.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: hujumlisha katika `f32`, kama ilivyo katika TiKV.
- `l2_norm`: hujumlisha katika `f64`, kama ilivyo katika pgvector.
- `cosine_distance`: hurudisha `NaN` kwa veki sifuri.

### Ufunguo wa Kimantiki

- `encode_i64` / `decode_i64`: nambari kamili za big-endian zenye biti ya ishara ya thamani kubwa zaidi imegeuzwa.
- Ufunguo wa safu: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ufunguo wa fahirisi: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, inakodishwa kama `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wakati urefu ni byte 9 au chini, TiKV inaweza kuusoma vibaya kama ukodishaji wa zamani, hivyo handles fupi mno hukataliwa.
- `encode_scope_datum`: katika Mode A, `_scope_id` inakodishwa kama `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` hutoa kipindi cha nusu-fungu cha scope hiyo, huku kikomo cha juu cha `u64::MAX` kikikodishwa kama `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: mifuatano ya stringi inayolinganishika ya TiKV iliyo kwenye kumbukumbu, iliyogawanywa katika vizuizi vya byte 8, iliyopuziwa kwa sifuri, na kufuatiwa na alama ya `0xFF - pad_bytes`.

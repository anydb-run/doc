# anydb_tuple

Sloj za kodiranje in dekoding med vrednostmi PostgreSQL in shranjevalno obliko TiKV 9 (oblika vrstice v2, Comparable Datum, `VectorFloat32` ter relativni logični ključi).

Lokalni izvedbeni pogon, shranjevanje vrstic TiKV in Coprocessor DAG delijo ta sloj, kar zagotavlja byte-stopsko usklajenost med zapisovanjem in branjem. Ključi so vedno relativni logični ključi; predpono `x{keyspace}` vgradi ali odstrani le `kv/tikv`.

## Uporaba

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vrednosti vrstic uporabljajo kompakten v2 payload; NULL stolpci zabeležijo le ID stolpca.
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

  // Jedra razdalj se seštevajo v f32, skladno s TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bit predznaka se prevede; plavajoči NaN se normalizira tako, da se razvršča nad pozitivno neskončnostjo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Vmesniki

### Format vrstice v2

- `RowColumn`: ID stolpca in kompakten payload; `None` pomeni NULL.
- `encode_row`: manjše vrstice uporabljajo `u8`/`u16_le`; ko ID stolpca preseže 255 ali payload preseže 65535 bajtov, se samodejno preide v obliko večjih vrstic `u32_le`.
- `encode_row_with_checksum_stream`: normalizirane vrednosti stolpcev zapiše v stremlju CRC32 v naraščajočem vrstnem redu ID stolpcev, doda repni del s 5 ali 9 bajti, brez prireditve vmesnega medpomnilnika.
- `RowV2`: po razlagi izvede binarno iskanje po ID stolpca; `get` in `is_null` ne razkodirajo drugih stolpcev. `verify_checksum_stream` ponovno izračuna kontrolno vsoto na stremlju in jo primerja s kontrolno vsoto v repu.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ustvarita primerljivo kodiranje ključa oziroma kompaktno kodiranje vrednosti; `encode_key_li` lahko zaporedno kodira več vrednosti.
- Primerljivo kodiranje ključev najprej normalizira `-0.0` v `+0.0`, nato vse `NaN` (vključno z negativnim NaN) normalizira v kanonični pozitivni `NaN`, na koncu pa prevede bit predznaka; zato je `NaN` večji od pozitivne neskončnosti in enak samemu sebi. Kodiranje vrednosti ohrani predznak `-0.0` in izvirni payload NaN, kar zagotovi byte-stopsko skladnost s TiKV.
- Dolžine v `COMPACT_BYTES` uporabljajo znano zig-zag spremenljivo dolžino TiKV namesto nesignirane spremenljive dolžine.

### Vektorji

- `VectorFloat32` / `VectorFloat32Ref`: sestavljeno iz `u32_le` dimenzije, za katero sledijo zaporedni `f32_le` vrednosti; prazen vektor je `[0, 0, 0, 0]`.
- Med konstruiranjem in dekodiranjem se strogo zavrnejo `NaN` ter pozitivna/negativna neskončnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: skladno s TiKV, uporablja seštev v `f32`.
- `l2_norm`: skladno s pgvector, uporablja seštev v `f64`.
- `cosine_distance`: za ničelni vektor vrne `NaN`.

### Logični ključi

- `encode_i64` / `decode_i64`: celoštevilke v veliki konci, s prevedenim najvišjim bitom predznaka.
- Ključ vrstice: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ključ indeksa: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodirano kot `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ko je dolžina 9 bajtov ali manj, TiKV lahko napačno razloži kot starejše kodiranje, zato se prekratki ročki zavrnejo.
- `encode_memcmp` / `decode_memcmp`: TiKV pomnilniško primerljivi nizki, razdeljeni v bloke po 8 bajtov, preostanek dopolnjen z ničlami, za katerim sledi oznaka `0xFF - pad_bytes`.

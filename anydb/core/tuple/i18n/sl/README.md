# anydb_tuple

Plast za kodiranje in odkodiranje med vrednostmi PostgreSQL in formatom shranjevanja TiKV 9: format vrstice v2, primerljivi Datum, `VectorFloat32` in relativni logični ključi.

Lokalni izvajalni mehanizem, shranjevanje vrstic TiKV in Coprocessor DAG skupno uporabljajo to plast, kar zagotavlja bajtno doslednost med zapisovanjem in branjem. Ključi so vedno relativni logični ključi; predpono `x{keyspace}` vstavi ali odstrani izključno `kv/tikv`.

## Uporaba

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vrednosti vrstic uporabljajo kompaktne podatke v2; za stolpce z vrednostjo NULL se zapiše samo ID stolpca.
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

  // Jedra za izračun razdalj seštevajo vrednosti kot f32, podobno kot v TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Primerljivi Datum: bit predznaka se invertira; NaN pri pomičnem vejici se normalizira tako, da se uvršči nad pozitivno neskončnostjo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Vmesniki

### Format vrstice v2

- `RowColumn`: ID stolpca in kompaktne podatke; `None` označuje NULL.
- `encode_row`: majhne vrstice uporabljajo `u8`/`u16_le`; ko ID stolpca preseže 255 ali ko podatki presežejo 65535 bajtov, se samodejno preklopi na `u32_le` za velike vrstice.
- `encode_row_with_checksum_stream`: normalizirane vrednosti stolpcev zapiše v naraščajočem vrstnem redu ID-jev stolpcev v pretočni CRC32, doda 5-bajtni ali 9-bajtni končni zapis in med postopkom ne dodeli nobenega vmesnega pomnilnika.
- `RowV2`: po razčlenitvi izvede binarno iskanje po ID-ju stolpca; `get` in `is_null` ne razčlenjujeta drugih stolpcev. `verify_checksum_stream` ponovno izračuna kontrolno vsoto v pretočnem načinu in jo primerja s končnim zapisom.

### Primerljivi Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ustvarita primerljivo kodiranje ključa oziroma kompaktno kodiranje vrednosti; `encode_key_li` zaporedoma kodira več vrednosti.
- Enkodiranje primerljivih ključev najprej normalizira `-0.0` v `+0.0`, nato vse vrednosti `NaN` (vključno z negativnim NaN) normalizira v kanonični pozitivni `NaN` in nazadnje obrne znakovni bit; zato se `NaN` primerja kot večji od pozitivne neskončnosti in enak samemu sebi. Enkodiranje vrednosti ohrani znak `-0.0` in izvorno podatkovno polje NaN ter zagotovi popolno bajtno skladnost s TiKV.
- Dolžina v `COMPACT_BYTES` uporablja TiKV-jevo predznakovano zig-zag varint, ne pa neoznačeno varint.

### Vektorji

- `VectorFloat32` / `VectorFloat32Ref`: dimenzija `u32_le`, ki ji sledijo zaporedne vrednosti `f32_le`; prazen vektor je `[0, 0, 0, 0]`.
- Izdelava in dekodiranje strogo zavračata `NaN` ter pozitivno/negativno neskončnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: se seštevajo v `f32`, tako kot v TiKV.
- `l2_norm`: se sešteva v `f64`, tako kot v pgvector.
- `cosine_distance`: za ničelne vektorje vrne `NaN`.

### Logični ključi

- `encode_i64` / `decode_i64`: celoštevila v velikem endianu z obrnjenim najvišjim signifikantnim bitom.
- Ključ vrstice: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekski ključ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodiran kot `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; ko je dolžina 9 bajtov ali manj, ga TiKV lahko napačno prebere kot zastarelo kodiranje, zato so prekratki ročaji zavrženi.
- `encode_scope_datum`: v načinu A je `_scope_id` kodiran kot `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` vrne polodprt interval za ta obseg, pri čemer je zgornja meja `u64::MAX` kodirana kot `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-jevi primerljivi nizovi v pomnilniku, združeni v bloke po 8 bajtov, dopolnjeni z ničlami, jim pa sledi označevalec `0xFF - pad_bytes`.

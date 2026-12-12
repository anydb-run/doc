# anydb_tuple

Plast za kodiranje in dekodiranje med vrednostmi PostgreSQL in formatom shranjevanja TiKV 9: Row Format v2, primerljivi Datum, `VectorFloat32` in relativni logični ključi.

Lokalni izvedbeni motor, shranjevanje vrstic TiKV in Coprocessor DAG skupno uporabljajo to plast, kar zagotavlja po bajtno ujemanje zapisovanja in branja. Vsi ključi so relativni logični ključi; predpono `x{keyspace}` vnaša oziroma odstranjuje izključno `kv/tikv`.

## Uporaba

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vrednosti vrstic uporabljajo kompaktno polno v2; pri stolpcih NULL se zabeleži samo ID stolpca.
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

  // Razdalje se po TiKV seštevajo z f32.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Primerljivi Datum: obrne se predznakovni bit; po normalizaciji se NaN-ji uvrstijo nad pozitivno neskončnost.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Vmesniki

### Format vrstic v2

- `RowColumn`: ID in kompaktno polno enega stolpca; `None` pomeni NULL.
- `encode_row`: za majhne vrstice uporablja `u8`/`u16_le`; ko ID stolpca preseže 255 ali ko polno preseže 65535 bajtov, samodejno preklopi na velike vrstice z `u32_le`.
- `encode_row_with_checksum_stream`: normalizirane vrednosti stolpcev po naraščajočem ID stolpca zapise v pretočni CRC32, doda 5- ali 9-bajtovski zaključek, pri čemer ne priredi nobenega vmesnega pomnilnika.
- `RowV2`: po razčlenitvi uporabi binarno iskanje po ID stolpca; `get` in `is_null` ne dekodirata drugih stolpcev; `verify_checksum_stream` pretočno ponovno izračuna in primerja zaključek.

### Primerljivi Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ustvarjata oziroma primerljivo kodiranje ključev in stisnjeno kodiranje vrednosti; `encode_key_li` zaporedoma kodira več vrednosti.
- Primerljivo kodiranje ključev najprej normalizira `-0.0` v `+0.0`, nato vse `NaN` (vključno z negativnim NaN) normalizira v pozitivni standardni `NaN`, na koncu pa obrne bit predznaka; zato je `NaN` večji od pozitivne neskončnosti in enak samemu sebi. Kodiranje vrednosti ohrani predznak `-0.0` in izvorno obremenitev NaN, kar je po bajtah skladno s TiKV.
- Dolžina `COMPACT_BYTES` uporablja predznakovan TiKV-jev zig-zag varint, ne pa nepredznakovanega varint.

### Vektorji

- `VectorFloat32` / `VectorFloat32Ref`: dimenzija `u32_le` z zaporednimi `f32_le`; prazen vektor je `[0, 0, 0, 0]`.
- Konstrukcija in dekodiranje strogo zavračata `NaN` ter pozitivno in negativno neskončnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: seštevanje poteka v `f32` v skladu s TiKV.
- `l2_norm`: seštevanje poteka v `f64` v skladu s pgvector.
- `cosine_distance`: za ničelni vektor vrne `NaN`.

### Logični ključi

- `encode_i64` / `decode_i64`: velikokonečna cela števila z obrnjenim najvišjim bitom predznaka.
- Vrstični ključ: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indekski ključ: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || vrednosti stolpcev || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(dolžina) | handle`; če dolžina ne presega 9 bajtov, jo TiKV napačno prebere kot staro kodiranje, zato so prekratki handle zavrnjeni.
- `encode_scope_datum`: v načinu A se `_scope_id` kodira kot `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` podajata polodprt interval za ta obseg, zgornja meja `u64::MAX` pa je `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV-jeve pomnilniške primerljive nize; vsakih 8 bajtov oblikuje skupino, ki se dopolni z ničlami in označi s `0xFF - število dopolnilnih bajtov`.

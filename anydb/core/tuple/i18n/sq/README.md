# anydb_tuple

Shtresa e kodifikimit dhe dekodifikimit midis vlerave PostgreSQL dhe formatit të ruajtjes TiKV 9: Row Format v2, Datum i krahasueshëm, `VectorFloat32` dhe kyçe logjike relative.

Motori i ekzekutimit lokal, ruajtja e rreshtave TiKV dhe DAG e Coprocessor ndajnë këtë shtresë, duke garantuar njëkohësi byte-për-byte midis shkrimit dhe leximit. Kyçet janë gjithmonë kyçe logjike relative; prefiksi `x{keyspace}` futet ose hiqet vetëm nga `kv/tikv`.

## Përdorim

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vlerat e rreshtit përdorin përmbajtje v2 të ngjeshur; shtyllat NULL regjistrojnë vetëm ID-në e shtyllës.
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

  // Bërthamat e distancës përdorin akumulim f32 sipas TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum i krahasueshëm: bit-i i shenjës përkulhet, NaN fluturak normalizohet dhe renditet mbi plus-pafundësinë.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaqe

### Format i rreshtit v2

- `RowColumn`: ID e shtyllës dhe përmbajtje e ngjeshur për një shtyllë; `None` tregon NULL.
- `encode_row`: rreshtat e vegjël përdorin `u8`/`u16_le`; kur ID e shtyllës tejkalon 255 ose përmbajtja tejkalon 65535 bajte, kalohet automatikisht në rresht të madh `u32_le`.
- `encode_row_with_checksum_stream`: shkruan vlerat e normalizuara të kolonave, sipas rendit rritës të ID-së së kolonave, në CRC32 të rrjedhës; shton një bisht prej 5 ose 9 bajtesh dhe nuk alokon asnjë buffër të mesëm gjatë gjithë procesit.
- `RowV2`: pas analizimit, përdor kërkim binar sipas ID-së së kolonave; `get` dhe `is_null` nukdeserialize-ohen kolonat e tjera; `verify_checksum_stream` ripërllogaron në mënyrë të rrjedhshme dhe krahason bishtin.

### Datum i krahasueshëm

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gjenerojnë përkatësisht kodimin e çelësit të krahasueshëm dhe kodimin e ngushtë të vlerave; `encode_key_li` kodon në vazhdimësi disa vlera.
- Kodimi i çelësit të krahasueshëm së pari normalizon `-0.0` në `+0.0`, më pas normalizon të gjitha `NaN` (përfshirë NaN-negativ) në `NaN` standarde positive, dhe më në fund kthen bitin e shenjës; prandaj `NaN` është më e madhe se plus-pafundësia dhe e barabartë me vetveten. Kodimi i vlerave ruaj shenjën e `-0.0` dhe ngarkesën origjinale të NaN, në përputhje të plotë bajte-për-bajte me TiKV.
- Gjatësia e `COMPACT_BYTES` përdor varint zig-zag me shenjë të TiKV, jo varint pa shenjë.

### Vektor

- `VectorFloat32` / `VectorFloat32Ref`: dimension `u32_le` plus `f32_le` në vazhdimësi; vektori bosh është `[0, 0, 0, 0]`.
- Ndërtimi dhe çdekodimi i refuzojnë me rreptësi `NaN` si dhe pafundësitë pozitive dhe negative.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: mbledhje me `f32` sipas TiKV.
- `l2_norm`: mbledhje me `f64` sipas pgvector.
- `cosine_distance`: vektori zero kthen `NaN`.

### Çelës logjik

- `encode_i64` / `decode_i64`: numra big-endian me bitin më të lartë të shenjës të kthyer.
- Çelësi i radhës: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Çelësi i indeksit: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || vlera e kolonës || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(gjatësia) | handle`; kur gjatësia nuk kalon 9 bajte, TiKV e lexon gabimisht si kodim të vjetër, prandaj refuzohet handle-i shumë i shkurtër.
- `encode_scope_datum`: `_scope_id` në Mode A kodohet si `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` japin intervalin gjysmëhapur të këtij scope; kufiri i sipërm i `u64::MAX` është `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: zinxhir i krahasueshëm në memorien e TiKV, në grupe prej 8 bajtesh, mbushur me zero dhe me shenjën `0xFF - numri i bajteve shtesë`.

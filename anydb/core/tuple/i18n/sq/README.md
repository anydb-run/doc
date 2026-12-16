# anydb_tuple

Shtresa e kodimit/dekodimit mes vlerave të PostgreSQL-it dhe formatit të ruajtjes TiKV 9: Formati i Rreshtit v2, Datum-i krahasueshëm, `VectorFloat32` dhe çelësat logjikë relativë.

Makina vendore e ekzekutimit, ruajtja e rreshtave e TiKV-it dhe Coprocessor DAG-i përdorin të gjithë këtë shtresë, duke garantuar përputhje byte për byte mes shkrimeve dhe leximeve. Çelësat janë gjithmonë çelësa logjikë relativë; parashtesa `x{keyspace}` futet ose hiqet vetëm nga `kv/tikv`.

## Përdorimi

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vlerat e rreshtit përdorin ngarkesa kompakte v2; kolonat NULL regjistrojnë vetëm ID-në e kolonës.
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

  // Bërthamat e largësisë grumbullohen në f32, si në TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum-i krahasueshëm: biti i shenjës përmbyset; NaN-i me pikë të lëvizshme normalizohet që të renditet mbi pafundësinë pozitive.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Ndërfaqet

### Formati i Rreshtit v2

- `RowColumn`: ID-ja e kolonës dhe ngarkesa e saj kompakte; `None` tregon NULL.
- `encode_row`: rreshtat e vegjël përdorin `u8`/`u16_le`; kur ID-ja e kolonës tejkalon 255 ose ngarkesa tejkalon 65535 baitë, kalon automatikisht te `u32_le` për rreshtat e mëdhenj.
- `encode_row_with_checksum_stream`: shkruan vlerat e normalizuara të kolonave sipas rendit rritës të ID-ve të kolonave në një CRC32 rrjedhës, shton një fundor prej 5 ose 9 baitësh dhe nuk alokon asnjë tampon ndërmjetës gjatë gjithë procesit.
- `RowV2`: pas analizimit, kryen kërkim binar sipas ID-së së kolonës; `get` dhe `is_null` nuk dekodarojnë kolona të tjera. `verify_checksum_stream` rillogarit verifikimin e shumës në mënyrë rrjedhëse dhe e krahason me fundorin.

### Datum-i Krahasueshëm

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gjenerojnë përkatësisht kodimin e krahasueshëm të çelësit dhe kodimin kompakt të vlerës; `encode_key_li` kodon disa vlera njëra pas tjetrës.
- Kodimi i çelësave të krahasueshëm fillimisht normalizon `-0.0` në `+0.0`, pastaj normalizon të gjitha `NaN`-et (përfshirë NaN-in negativ) në `NaN`-in pozitiv kanonik dhe, së fundi, e përmbys bitin e shenjës; kështu, `NaN` krahasohet si më i madh se pafundësia pozitive dhe i barabartë me veten. Kodimi i vlerave e ruan shenjën e `-0.0` dhe ngarkesën origjinale të NaN-it, duke garantuar përputhje byte për byte me TiKV.
- Gjatësia në `COMPACT_BYTES` përdor varintin me shenjë zig-zag të TiKV, jo një varint pa shenjë.

### Vektorët

- `VectorFloat32` / `VectorFloat32Ref`: dimensioni `u32_le` i pasuar nga vlera të vazhdueshme `f32_le`; një vektor bosh është `[0, 0, 0, 0]`.
- Ndërtimi dhe dekodimi i refuzojnë rreptësisht `NaN`-in dhe pafundësitë pozitive/negative.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: grumbullojnë në `f32`, si në TiKV.
- `l2_norm`: grumbullon në `f64`, si në pgvector.
- `cosine_distance`: kthen `NaN` për vektorët zero.

### Çelësat logjikë

- `encode_i64` / `decode_i64`: numra të plotë me renditje të madhe, me bitin më të rëndësishëm të shenjës të përmbysur.
- Çelësi i rreshtit: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Çelësi i indeksit: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, i koduar si `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kur gjatësia është 9 byte ose më pak, TiKV mund ta lexojë gabimisht si kodimin e vjetër, ndaj dorezat tepër të shkurtra refuzohen.
- `encode_scope_datum`: në Modalitetin A, `_scope_id` kodohet si `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` jep intervalin gjysmë të hapur për atë skop, me kufirin e sipërm `u64::MAX` të koduar si `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: vargje të krahasueshme në memorie të TiKV, të grupuara në blloqe 8-byte, të mbushura me zero dhe të pasuara nga një shenjë `0xFF - pad_bytes`.

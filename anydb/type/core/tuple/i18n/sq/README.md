# anydb_tuple

Shtresa e kodimit/dekodimit midis vlerave të PostgreSQL-it dhe formatit të ruajtjes TiKV 9 (formati i rreshtave v2, Comparable Datum, `VectorFloat32` dhe çelësat logjikë relativë).

Motori lokal i ekzekutimit, ruajtja e rreshtave e TiKV dhe Coprocessor DAG e ndajnë këtë shtresë, duke garantuar konsistencë në nivel byte-sh për shkrimet dhe leximet. Çelësat janë gjithmonë çelësa logjikë relativë; parashtresa `x{keyspace}` injektohet ose hiqet vetëm nga `kv/tikv`.

## Përdorimi

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Vlerat e rreshtave përdorin një ngarkesë të kompaktë v2; kolonat NULL regjistrojnë vetëm ID-në e kolonës.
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

  // Bërthama e distancës përmblidhet me f32, në përputhje me TiKV-in.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: biti i shenjës invertohet; NaN-et me presje llogaritëse normalizohen në mënyrë që të renditen mbi pafundësinë pozitive.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Ndërfaqet

### Formati i Rreshtit v2

- `RowColumn`: ID-ja e kolonës dhe ngarkesa e kompaktë; `None` tregon NULL.
- `encode_row`: rreshtat e vegjël përdorin `u8`/`u16_le`; kur ID-ja e kolonës tejkalon 255 ose ngarkesa tejkalon 65535 byte, kalon automatikisht në formatin e rreshtave të mëdhenj `u32_le`.
- `encode_row_with_checksum_stream`: shkruan vlerat e normalizuara të kolonave sipas rendit rritës të ID-ve të kolonave në një CRC32 rrjedhës, duke shtuar në fund 5 ose 9 byte, pa alokuar fare tamponë ndërmjetës.
- `RowV2`: pas analizimit, kryhet kërkim binar sipas ID-ve të kolonave; `get` dhe `is_null` nuk e deserializojnë kolonat e tjera. `verify_checksum_stream` rillogarit kontrollin në mënyrë rrjedhëse dhe e krahason me kontrollin në fund.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: gjenerojnë përkatësisht kodimin e krahasueshëm të çelësave dhe kodimin e kompaktë të vlerave; `encode_key_li` mund të kodërojë vazhdimisht disa vlera.
- Kodimi i krahasueshëm i çelësave fillimisht e normalizon `-0.0` në `+0.0`, pastaj i normalizon të gjitha `NaN`-et (përfshirë NaN-et negative) në `NaN`-in standard pozitiv dhe më në fund e inverton bitin e shenjës; kështu, `NaN` është më i madh se pafundësia pozitive dhe i barabartë me veten. Kodimi i vlerave, nga ana tjetër, e ruan shenjën e `-0.0` dhe ngarkesën
- Gjatësia në `COMPACT_BYTES` përdor numra me gjatësi të ndryshueshme me shenjë zig-zag të TiKV, jo numra me gjatësi të ndryshueshme pa shenjë.

### Vektorët

- `VectorFloat32` / `VectorFloat32Ref`: Përbëhet nga përmasa `u32_le` e pasuar nga vlera të njëpasnjëshme `f32_le`; vektori bosh është `[0, 0, 0, 0]`.
- Gjatë ndërtimit dhe dekodimit, `NaN` dhe pafundësitë pozitive/negative refuzohen rreptësisht.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Në përputhje me TiKV, përdorin grumbullim me `f32`.
- `l2_norm`: Në përputhje me pgvector, përdor grumbullim me `f64`.
- `cosine_distance`: Për vektorët zero kthen `NaN`.

### Çelësat logjikë

- `encode_i64` / `decode_i64`: Numra të plotë me renditje të madhe, ku biti më i rëndësishëm i shenjës është përmbysur.
- Çelësi i rreshtit: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Çelësi i indeksit: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, i koduar si `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; kur gjatësia është 9 bajte ose më pak, TiKV mund ta interpretojë gabimisht si kodim të versionit të vjetër, prandaj dorëzat tepër të shkurtra refuzohen.
- `encode_memcmp` / `decode_memcmp`: Vargje të krahasueshme në memorie të TiKV, të ndara në blloqe prej 8 bajtesh; pjesa e pamjaftueshme plotësohet me zero dhe pas saj vendoset shenja `0xFF - pad_bytes`.

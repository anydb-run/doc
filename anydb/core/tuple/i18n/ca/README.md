# anydb_tuple

Capa de codificació/descodificació entre els valors de PostgreSQL i el format d'emmagatzematge de TiKV 9 (format de fila v2, Comparable Datum, `VectorFloat32` i claus lògiques relatives).

Tant el motor d'execució local com l'emmagatzematge de files de TiKV i el Coprocessor DAG comparteixen aquesta capa, cosa que garanteix la coherència a nivell de byte entre les escriptures i les lectures. Les claus són sempre claus lògiques relatives; el prefix `x{keyspace}` només l'injecta o l'elimina `kv/tikv`.

## Ús

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Els valors de fila utilitzen una càrrega útil v2 compacta; les columnes NULL només registren l'ID de la columna.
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

  // El nucli de distància acumula amb f32, de manera coherent amb TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: s'inverteix el bit de signe; els NaN de coma flotant es normalitzen perquè es classifiquin per damunt de l'infinit positiu.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfícies

### Format de filera v2

- `RowColumn`: ID de la columna i càrrega útil compacta; `None` indica NULL.
- `encode_row`: les files petites utilitzen `u8`/`u16_le`; quan l'ID de la columna supera 255 o la càrrega útil supera 65535 bytes, passa automàticament al format de fila gran `u32_le`.
- `encode_row_with_checksum_stream`: escriu els valors de les columnes normalitzats en ordre creixent d'ID de columna en un CRC32 en flux i hi afegeix un sufix de 5 o 9 bytes sense reservar cap búfer intermedi durant tot el procés.
- `RowV2`: després de l'anàlisi, realitza una cerca binària per ID de columna; `get` i `is_null` no descodifiquen altres columnes. `verify_checksum_stream` recalcula la suma de comprovació en flux i la compara amb la suma de comprovació del sufix.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generen, respectivament, una codificació de clau comparable i una codificació de valor compacta; `encode_key_li` permet codificar seqüencialment diversos valors.
- La codificació de clau comparable primer normalitza `-0.0` a `+0.0`, després normalitza tots els `NaN` (inclosos els NaN negatius) al `NaN` positiu canònic i, finalment, inverteix el bit de signe; per tant, els `NaN` són més grans que l'infinit positiu i iguals a si mateixos. La codificació de valors, en canvi, conserva el signe de `-0.0` i la càrrega útil original del NaN, garantint la coherència byte per byte amb TiKV.
- La longitud dins de `COMPACT_BYTES` utilitza els enteros de longitud variable amb signe zig-zag de TiKV, no pas enteros de longitud variable sense signe.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: consten d'una dimensió `u32_le` seguida de valors `f32_le` consecutius; el vector buit és `[0, 0, 0, 0]`.
- Durant la construcció i la descodificació, es rebutgen estrictament el `NaN` i els infinits positiu i negatiu.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: per coherència amb TiKV, s'acumula amb `f32`.
- `l2_norm`: per coherència amb pgvector, s'acumula amb `f64`.
- `cosine_distance`: retorna `NaN` per a vectors nuls.

### Claus lògiques

- `encode_i64` / `decode_i64`: enters en big-endian, amb el bit de signe més significatiu invertit.
- Clau de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clau d'índex: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificat com a `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; quan la longitud és de 9 bytes o menys, TiKV pot interpretar-lo erròniament com una codificació antiga, per la qual cosa es rebutxen els handles massa curts.
- `encode_memcmp` / `decode_memcmp`: cadenes comparables en memòria de TiKV, dividides en blocs de 8 bytes; la part incompleta s'omple amb zeros i va acompanyada del marcador `0xFF - pad_bytes`.

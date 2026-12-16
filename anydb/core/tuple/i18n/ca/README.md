# anydb_tuple

La capa de codificació/descodificació entre els valors de PostgreSQL i el format d'emmagatzematge TiKV 9: Format de filera v2, Datum comparable, `VectorFloat32` i claus lògiques relatives.

Tant el motor d'execució local com l'emmagatzematge de files de TiKV i el Coprocessor DAG comparteixen aquesta capa, garantint una coherència byte per byte entre les escriptures i les lectures. Les claus són sempre claus lògiques relatives; el prefix `x{keyspace}` només l'afegeix o el suprimeix `kv/tikv`.

## Ús

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Els valors de les files utilitzen càrregues útils compactes v2; les columnes NULL només registren l'identificador de la columna.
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

  // Els nuclis de distància s'acumulen en f32, com a TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable: el bit de signe s'inverteix; els NaN de coma flotant es normalitzen perquè es classifiquin per damunt de l'infinit positiu.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfícies

### Format de filera v2

- `RowColumn`: l'identificador d'una columna i la seva càrrega útil compacta; `None` indica NULL.
- `encode_row`: les files petites utilitzen `u8`/`u16_le`; quan l'identificador d'una columna supera 255 o una càrrega útil supera 65535 bytes, passa automàticament a `u32_le` per a files grans.
- `encode_row_with_checksum_stream`: escriu els valors normalitzats de les columnes en ordre creixent d'identificador de columna en un flux CRC32, hi afegeix un remat de 5 o 9 bytes i no reserva cap búfer intermedi durant tot el procés.
- `RowV2`: després d'analitzar, realitza una cerca binària per identificador de columna; `get` i `is_null` no deserialitzen altres columnes. `verify_checksum_stream` torna a calcular la suma de comprovació de manera incremental i la compara amb el remat.

### Datum comparable

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generen, respectivament, una codificació de clau comparable i una codificació de valor compacta; `encode_key_li` codifica diversos valors consecutivament.
- La codificació de claus comparables primer normalitza `-0.0` a `+0.0`, després normalitza tots els `NaN` (inclosos els NaN negatius) al `NaN` positiu canònic i, finalment, inverteix el bit de signe; per tant, `NaN` es considera més gran que l'infinit positiu i igual a si mateix. La codificació de valors conserva el signe de `-0.0` i la càrrega útil original del NaN, garantint la coherència byte per byte amb TiKV.
- La longitud en `COMPACT_BYTES` utilitza el varint zig-zag amb signe de TiKV, no pas un varint sense signe.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: dimensió `u32_le` seguida de valors `f32_le` contigus; un vector buit és `[0, 0, 0, 0]`.
- La construcció i la descodificació rebutgen estrictament els `NaN` i els infinits positiu i negatiu.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: s'acumulen en `f32`, igual que a TiKV.
- `l2_norm`: s'acumula en `f64`, igual que a pgvector.
- `cosine_distance`: retorna `NaN` per als vectors nuls.

### Claus lògiques

- `encode_i64` / `decode_i64`: enters en format big-endian amb el bit de signe més significatiu invertit.
- Clau de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clau d'índex: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificat com `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; quan la longitud és de 9 bytes o menys, TiKV pot interpretar-lo erròniament com la codificació antiga, de manera que es rebutxen els identificadors excessivament curts.
- `encode_scope_datum`: en el mode A, `_scope_id` es codifica com `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` genera l'interval semiobert per a aquest àmbit, amb un límit superior de `u64::MAX` codificat com `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: cadenes comparables en memòria de TiKV, agrupades en blocs de 8 bytes, emplenades amb zeros i seguides d'un marcador `0xFF - pad_bytes`.

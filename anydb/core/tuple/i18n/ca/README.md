# anydb_tuple

Capa de codificació i descodificació entre els valors de PostgreSQL i el format d'emmagatzematge de TiKV 9: Row Format v2, Datum comparable, `VectorFloat32` i claus lògiques relatives.

El motor d'execució local, l'emmagatzematge de files de TiKV i el Coprocessor DAG comparteixen aquesta capa per garantir una coherència byte a byte tant en l'escriptura com en la lectura. Totes les claus són claus lògiques relatives; el prefix `x{keyspace}` només l'injecta o el treu `kv/tikv`.

## Ús

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Els valors de fila utilitzen una càrrega útil v2 compacta; les columnes NULL només registren l'ID de columna.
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

  // El nucli de distància s'acumula amb f32 segons TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable: s'inverteix el bit de signe i, després de normalitzar els NaN de coma flotant, es col·loquen per damunt de l'infinit positiu.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfície

### Format de fila v2

- `RowColumn`: l'ID de columna i la càrrega útil compacta d'una columna; `None` indica NULL.
- `encode_row`: per a files petites s'utilitzen `u8`/`u16_le`; quan l'ID de columna supera 255 o la càrrega útil supera 65535 bytes, es passa automàticament a les files grans amb `u32_le`.
- `encode_row_with_checksum_stream`: escriu els valors de les columnes normalitzades en ordre creixent d'ID de columna en un CRC32 en flux i hi afegeix un sufix de 5 o 9 bytes, sense reservar cap búfer intermedi durant tot el procés.
- `RowV2`: després de l'anàlisi, realitza una cerca binària per ID de columna; tant `get` com `is_null` no descodifiquen altres columnes; `verify_checksum_stream` recalcula el sumari de comprovació en flux i el compara amb el sufix.

### Datum comparable

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generen, respectivament, la codificació de clau comparable i la codificació de valor compacta; `encode_key_li` codifica seqüencialment diversos valors.
- La codificació de clau comparable primer normalitza `-0.0` a `+0.0`, després normalitza tots els `NaN` (inclosos els NaN negatius) al NaN estàndard positiu i, finalment, inverteix el bit de signe; per tant, els `NaN` són més grans que l'infinit positiu i iguals a si mateixos. La codificació de valors conserva el signe de `-0.0` i la càrrega útil original del NaN, de manera que coincideix byte a byte amb TiKV.
- La longitud de `COMPACT_BYTES` utilitza el varint amb signe zig-zag de TiKV, no pas un varint sense signe.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: dimensió `u32_le` seguida de `f32_le` consecutius; un vector buit és `[0, 0, 0, 0]`.
- La construcció i la descodificació rebutgen estrictament els `NaN` i els infinits positius i negatius.
- `l1_distance`, `l2_distance`, `inner_product` i `negative_inner_product`: s'acumulen amb `f32` segons TiKV.
- `l2_norm`: s'acumula amb `f64` segons pgvector.
- `cosine_distance`: retorna `NaN` per a vectors nuls.

### Claus lògiques

- `encode_i64` / `decode_i64`: enters en format big-endian amb el bit de signe més significatiu invertit.
- Clau de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clau d'índex: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valors de columna || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, amb `tail_len | 125 | 1 | 127 | u16_be(longitud) | handle`; quan la longitud no supera 9 bytes, TiKV la llegiria erròniament com a codificació antiga, per la qual cosa es rebutxen els handle massa curts.
- `encode_scope_datum`: en el Mode A, `_scope_id` es codifica com `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` defineixen l'interval semiobert d'aquest scope, i el límit superior `u64::MAX` es codifica com `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: cadenes comparables en memòria de TiKV, agrupades en blocs de 8 bytes, completades amb zeros i amb el marcador `0xFF - nombre_de_bytes_de_rempliment`.

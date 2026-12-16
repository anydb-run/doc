# anydb_tuple

La capa de codificación/decodificación entre los valores de PostgreSQL y el formato de almacenamiento de TiKV 9: Formato de fila v2, Datum comparable, `VectorFloat32` y claves lógicas relativas.

El motor de ejecución local, el almacenamiento de filas de TiKV y el DAG de Coprocessor comparten esta capa, lo que garantiza una consistencia byte a byte entre escrituras y lecturas. Las claves son siempre claves lógicas relativas; el prefijo `x{keyspace}` solo se inyecta o elimina a través de `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Los valores de las filas utilizan cargas útiles compactas v2; las columnas NULL solo registran el ID de la columna.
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

  // Los núcleos de distancia se acumulan en f32, como en TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable: el bit de signo se invierte; los NaN de punto flotante se normalizan para ordenarse por encima del infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Formato de fila v2

- `RowColumn`: el ID de una columna y su carga útil compacta; `None` indica NULL.
- `encode_row`: las filas pequeñas utilizan `u8`/`u16_le`; cuando un ID de columna supera 255 o una carga útil excede 65535 bytes, cambia automáticamente a `u32_le` para filas grandes.
- `encode_row_with_checksum_stream`: escribe los valores de columna normalizados en orden ascendente de ID de columna en un CRC32 de flujo, añade un trailer de 5 o 9 bytes y no asigna ningún búfer intermedio durante todo el proceso.
- `RowV2`: tras el análisis, realiza una búsqueda binaria por ID de columna; `get` e `is_null` no deserializan otras columnas. `verify_checksum_stream` recalcula la suma de comprobación de forma continua y la compara con el trailer.

### Datum comparable

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generan, respectivamente, la codificación de clave comparable y la codificación de valor compacta; `encode_key_li` codifica varios valores consecutivamente.
- La codificación de claves comparables primero normaliza `-0.0` a `+0.0`, luego normaliza todos los `NaN` (incluidos los NaN negativos) al `NaN` positivo canónico y, finalmente, invierte el bit de signo; por lo tanto, `NaN` se considera mayor que el infinito positivo e igual a sí mismo. La codificación de valores preserva el signo de `-0.0` y el payload original del NaN, garantizando consistencia byte por byte con TiKV.
- La longitud en `COMPACT_BYTES` utiliza el varint zig-zag con signo de TiKV, no un varint sin signo.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: dimensión `u32_le` seguida de valores contiguos `f32_le`; un vector vacío es `[0, 0, 0, 0]`.
- La construcción y la decodificación rechazan estrictamente `NaN` y el infinito positivo/negativo.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: se acumulan en `f32`, como en TiKV.
- `l2_norm`: se acumula en `f64`, como en pgvector.
- `cosine_distance`: devuelve `NaN` para vectores nulos.

### Claves lógicas

- `encode_i64` / `decode_i64`: enteros en big-endian con el bit de signo más significativo invertido.
- Clave de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificado como `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; cuando la longitud es de 9 bytes o menos, TiKV podría leerlo erróneamente como la codificación heredada, por lo que se rechazan los identificadores excesivamente cortos.
- `encode_scope_datum`: en el modo A, `_scope_id` se codifica como `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` genera el intervalo semiabierto para ese ámbito, con un límite superior de `u64::MAX` codificado como `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: cadenas comparables en memoria de TiKV, agrupadas en bloques de 8 bytes, rellenas con ceros y seguidas de un marcador `0xFF - pad_bytes`.

# anydb_tuple

Capa de codificación/decodificación entre los valores de PostgreSQL y el formato de almacenamiento de TiKV 9 (formato de fila v2, Comparable Datum, `VectorFloat32` y claves lógicas relativas).

Tanto el motor de ejecución local como el almacenamiento de filas de TiKV y el Coprocessor DAG comparten esta capa, lo que garantiza la consistencia a nivel de byte tanto en la escritura como en la lectura. Las claves son siempre claves lógicas relativas; el prefijo `x{keyspace}` solo es inyectado o eliminado por `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Los valores de fila utilizan una carga útil compacta v2; las columnas NULL solo registran el ID de columna.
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

  // La distancia se acumula con f32, de forma coherente con TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: se invierte el bit de signo; los NaN de punto flotante se normalizan para ordenarse por encima del infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Formato de fila v2

- `RowColumn`: ID de la columna y carga útil compacta; `None` indica NULL.
- `encode_row`: las filas pequeñas utilizan `u8`/`u16_le`; cuando el ID de columna supera 255 o la carga útil excede los 65535 bytes, se cambia automáticamente al formato de fila grande `u32_le`.
- `encode_row_with_checksum_stream`: escribe los valores de columna normalizados en orden ascendente de ID de columna en un CRC32 por flujo, añade un sufijo de 5 o 9 bytes y no asigna búferes intermedios en ningún momento.
- `RowV2`: tras el análisis, realiza una búsqueda binaria por ID de columna; `get` e `is_null` no deserializan otras columnas. `verify_checksum_stream` recalcula la suma de comprobación de forma por flujo y la compara con la suma de comprobación del sufijo.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generan, respectivamente, la codificación de clave comparable y la codificación de valor compacta; `encode_key_li` puede codificar varios valores de forma consecutiva.
- La codificación de clave comparable primero normaliza `-0.0` a `+0.0`, luego normaliza todos los `NaN` (incluidos los NaN negativos) al `NaN` positivo canónico y, finalmente, invierte el bit de signo; por tanto, `NaN` es mayor que el infinito positivo e igual a sí mismo. La codificación de valor, en cambio, conserva el signo de `-0.0` y la carga útil original del NaN, garantizando la consistencia byte a byte con TiKV.
- La longitud en `COMPACT_BYTES` utiliza el entero de longitud variable con signo zig-zag de TiKV, en lugar del entero de longitud variable sin signo.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: consta de una dimensión `u32_le` seguida de valores `f32_le` consecutivos; el vector vacío es `[0, 0, 0, 0]`.
- Se rechazan estrictamente los `NaN` y los infinitos positivos/negativos durante la construcción y la decodificación.
- `l1_distance`, `l2_distance`, `inner_product` y `negative_inner_product`: son coherentes con TiKV y acumulan con `f32`.
- `l2_norm`: es coherente con pgvector y acumula con `f64`.
- `cosine_distance`: devuelve `NaN` para vectores nulos.

### Claves lógicas

- `encode_i64` / `decode_i64`: enteros big-endian, con el bit de signo más significativo invertido.
- Clave de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificado como `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; cuando la longitud es de 9 bytes o menos, TiKV podría interpretarla erróneamente como una codificación de versión antigua, por lo que se rechazan los identificadores demasiado cortos.
- `encode_memcmp` / `decode_memcmp`: cadenas comparables en memoria de TiKV, divididas en bloques de 8 bytes; los bloques incompletos se rellenan con ceros y se les añade el marcador `0xFF - pad_bytes`.

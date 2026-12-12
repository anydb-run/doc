# anydb_tuple

Capa de codificación y decodificación entre los valores de PostgreSQL y el formato de almacenamiento de TiKV 9: Row Format v2, Datum comparable, `VectorFloat32` y claves lógicas relativas.

El motor de ejecución local, el almacenamiento de filas de TiKV y el Coprocessor DAG comparten esta capa para garantizar la consistencia byte a byte entre escrituras y lecturas. Todas las claves son claves lógicas relativas; el prefijo `x{keyspace}` solo lo inyecta o lo elimina `kv/tikv`.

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

  // La distancia al núcleo se acumula con f32, tal como lo hace TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable: se invierte el bit de signo y, tras normalizar los NaN de punto flotante, se colocan por encima del infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaz

### Formato de fila v2

- `RowColumn`: ID de columna y carga útil compacta de una columna; `None` indica NULL.
- `encode_row`: para filas pequeñas utiliza `u8`/`u16_le`; cuando el ID de columna supera 255 o la carga útil excede los 65535 bytes, cambia automáticamente a filas grandes con `u32_le`.
- `encode_row_with_checksum_stream`: escribe los valores de columna normalizados en orden ascendente de ID de columna en un CRC32 por flujo, añade un sufijo de 5 o 9 bytes y no asigna búferes intermedios en ningún momento.
- `RowV2`: tras el análisis, realiza una búsqueda binaria por ID de columna; `get` e `is_null` no deserializan otras columnas. `verify_checksum_stream` recalcula el checksum por flujo y lo compara con el sufijo.

### Datum comparable

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generan, respectivamente, la codificación de clave comparable y la codificación de valor compacta; `encode_key_li` codifica consecutivamente varios valores.
- La codificación de clave comparable primero normaliza `-0.0` a `+0.0`, luego normaliza todos los `NaN` (incluidos los NaN negativos) al NaN estándar positivo y, finalmente, invierte el bit de signo; por tanto, los `NaN` son mayores que el infinito positivo y iguales a sí mismos. La codificación de valor conserva el signo de `-0.0` y la carga útil original del NaN, manteniendo la consistencia byte a byte con TiKV.
- La longitud de `COMPACT_BYTES` utiliza el varint con signo zig-zag de TiKV, no un varint sin signo.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: dimensión `u32_le` seguida de `f32_le` consecutivos; un vector vacío es `[0, 0, 0, 0]`.
- La construcción y la decodificación rechazan estrictamente los `NaN` y los infinitos positivos y negativos.
- `l1_distance`, `l2_distance`, `inner_product` y `negative_inner_product`: se acumulan con `f32`, tal como lo hace TiKV.
- `l2_norm`: se acumula con `f64`, tal como lo hace pgvector.
- `cosine_distance`: devuelve `NaN` para vectores nulos.

### Claves lógicas

- `encode_i64` / `decode_i64`: enteros big-endian con el bit de signo más significativo invertido.
- Clave de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valores_de_columna || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(longitud) | handle`; cuando la longitud no supera 9 bytes, TiKV la interpretará erróneamente como una codificación antigua, por lo que se rechaza un handle demasiado corto.
- `encode_scope_datum`: el `_scope_id` del modo A se codifica como `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` proporcionan el intervalo semiabierto de dicho scope, y el límite superior de `u64::MAX` es `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: cadenas de memoria comparables de TiKV, agrupadas en bloques de 8 bytes; se rellenan con ceros y se escribe la marca `0xFF - número de bytes de relleno`.

# anydb_tuple

A capa de codificación/descodificación entre os valores de PostgreSQL e o formato de almacenamento TiKV 9: formato de fila v2, Datum comparable, `VectorFloat32` e claves lóxicas relativas.

O motor de execución local, o almacenamento de filas de TiKV e o Coprocessor DAG comparten esta capa, o que garante unha consistencia byte a byte entre as escrituras e as lecturas. As claves son sempre claves lóxicas relativas; o prefixo `x{keyspace}` só é inxectado ou eliminado por `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Os valores das filas empregan cargas útiles compactas v2; as columnas NULL rexistran só o ID da columna.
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

  // Os núcleos de distancia acumulan en f32, como en TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable: invértese o bit de signo; os NaN de punto flotante normalízanse para ordenarse por riba do infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Formato de fila v2

- `RowColumn`: o ID dunha columna e a súa carga útil compacta; `None` indica NULL.
- `encode_row`: as filas pequenas empregan `u8`/`u16_le`; cando un ID de columna supera 255 ou unha carga útil supera 65535 bytes, cambia automaticamente ao formato de fila grande `u32_le`.
- `encode_row_with_checksum_stream`: escribe os valores normalizados das columnas en orde ascendente de ID nun fluxo CRC32, engade un remate de 5 ou 9 bytes e non asigna ningún búfer intermedio durante todo o proceso.
- `RowV2`: tras a análise, realiza unha busca binaria por ID de columna; `get` e `is_null` non descodifican outras columnas. `verify_checksum_stream` volve calcular a suma de control de maneira secuencial e compáraa co remate.

### Datum comparable

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: xeran, respectivamente, a codificación comparable da clave e a codificación compacta do valor; `encode_key_li` codifica varios valores consecutivamente.
- A codificación de claves comparables primeiro normaliza `-0.0` a `+0.0`, despois normaliza todos os `NaN` (incluído o NaN negativo) ao `NaN` positivo canónico e, finalmente, inverte o bit de signo; así, un `NaN` considérase maior ca o infinito positivo e igual a si mesmo. A codificación de valores conserva o signo de `-0.0` e a carga útil orixinal do NaN, garantindo a consistencia byte por byte con TiKV.
- A lonxitude en `COMPACT_BYTES` emprega o varint zig-zag con signo de TiKV, non un varint sen signo.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: dimensión `u32_le` seguida de valores contiguos `f32_le`; un vector baleiro é `[0, 0, 0, 0]`.
- A construción e a decodificación rexeitan estritamente os `NaN` e os infinitos positivo e negativo.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: acumúlase en `f32`, como en TiKV.
- `l2_norm`: acumúlase en `f64`, como en pgvector.
- `cosine_distance`: devolve `NaN` para vectores nulos.

### Claves lóxicas

- `encode_i64` / `decode_i64`: enteiros en big-endian co bit de signo máis significativo invertido.
- Clave de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificado como `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; cando a lonxitude é de 9 bytes ou menos, TiKV pode lela erroneamente como a codificación antiga, polo que se rexeitan os identificadores excesivamente curtos.
- `encode_scope_datum`: no Modo A, `_scope_id` codifícase como `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` produce o intervalo semiaberto para ese ámbito, cun límite superior de `u64::MAX` codificado como `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: cadeas comparables en memoria de TiKV, agrupadas en bloques de 8 bytes, recheas con ceros e seguidas dun marcador `0xFF - pad_bytes`.

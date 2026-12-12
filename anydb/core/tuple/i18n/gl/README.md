# anydb_tuple

Capa de codificación e decodificación entre os valores de PostgreSQL e o formato de almacenamento de TiKV 9: Row Format v2, Datum comparables, `VectorFloat32` e claves lóxicas relativas.

O motor de execución local, o almacenamento de filas de TiKV e o Coprocessor DAG comparten esta capa, garantindo unha consistencia byte a byte entre as escrituras e as lecturas. Todas as claves son claves lóxicas relativas; o prefixo `x{keyspace}` só é inxectado ou eliminado por `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Os valores das filas empregan unha carga útil compacta v2; as columnas NULL só rexistran o ID da columna.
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

  // A distancia ao núcleo acumúlase con f32, conforme fai TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparables: invértese o bit de signo e, tras normalizar os NaN de punto flotante, estes sitúanse por riba do infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaz

### Formato de fila v2

- `RowColumn`: ID da columna e carga útil compacta dunha columna; `None` indica NULL.
- `encode_row`: as filas pequenas usan `u8`/`u16_le`; cando o ID da columna supera 255 ou a carga útil supera 65535 bytes, cambia automaticamente a filas grandes con `u32_le`.
- `encode_row_with_checksum_stream`: escribe os valores normalizados das columnas en orde ascendente de ID nun CRC32 por fluxo, engade un remate de 5 ou 9 bytes e non asigna ningún búfer intermedio durante todo o proceso.
- `RowV2`: tras a análise, realiza unha busca binaria segundo o ID da columna; tanto `get` como `is_null` non descodifican outras columnas; `verify_checksum_stream` volve calcular o checksum por fluxo e compárao co remate.

### Datum comparables

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: xeran, respectivamente, a codificación da clave comparable e a codificación compacta do valor; `encode_key_li` codifica consecutivamente varios valores.
- A codificación da clave comparable normaliza primeiro `-0.0` a `+0.0`, despois normaliza todos os `NaN` (incluídos os NaN negativos) ao `NaN` estándar positivo e, finalmente, inverte o bit de signo; por iso, o `NaN` é maior ca o infinito positivo e igual a si mesmo. A codificación do valor conserva o signo de `-0.0` e a carga útil orixinal do NaN, mantendo a consistencia byte a byte con TiKV.
- A lonxitude de `COMPACT_BYTES` emprega o varint con signo zig-zag de TiKV, non un varint sen signo.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: dimensión `u32_le` seguida de `f32_le` consecutivos; un vector baleiro é `[0, 0, 0, 0]`.
- A construción e a descodificación rexeitan estritamente o `NaN` e os infinitos positivos e negativos.
- `l1_distance`, `l2_distance`, `inner_product` e `negative_inner_product`: acumúlase con `f32`, conforme fai TiKV.
- `l2_norm`: acumúlase con `f64`, conforme fai pgvector.
- `cosine_distance`: devolve `NaN` para un vector nulo.

### Claves lóxicas

- `encode_i64` / `decode_i64`: enteiros big-endian co bit de signo máis significativo invertido.
- Chave de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valor_da_columna || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lonxitude) | handle`; cando a lonxitude non supera os 9 bytes, TiKV pode interpretala erroneamente como a codificación antiga, polo que se rexeitan handles demasiado curtos.
- `encode_scope_datum`: o `_scope_id` do Modo A codifícase como `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` indican o intervalo semiaberto dese scope, e o límite superior de `u64::MAX` é `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: cadeas comparables en memoria de TiKV, agrupadas en conxuntos de 8 bytes, recheadas con ceros e marcadas con `0xFF - número_de_bytes_de_recheo`.

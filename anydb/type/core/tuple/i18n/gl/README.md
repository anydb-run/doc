# anydb_tuple

Capa de codificación/descodificación entre os valores de PostgreSQL e o formato de almacenamento de TiKV 9 (formato de fila v2, Comparable Datum, `VectorFloat32` e claves lóxicas relativas).

Tanto o motor de execución local como o almacenamento de filas de TiKV e o Coprocessor DAG comparten esta capa, o que garante a consistencia a nivel de byte tanto nas escrituras como nas lecturas. As claves son sempre claves lóxicas relativas; o prefixo `x{keyspace}` só é inxectado ou eliminado por `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Os valores das filas empregan unha carga útil v2 compacta; as columnas NULL só rexistran o ID da columna.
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

  // A distancia acumúlase en f32, de maneira coherente con TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: invértese o bit de signo; os NaN de punto flotante normalízanse para ordenarse por riba do infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Formato de fila v2

- `RowColumn`: ID da columna e carga útil compacta; `None` indica NULL.
- `encode_row`: as filas pequenas empregan `u8`/`u16_le`; cando o ID da columna supera 255 ou a carga útil supera 65535 bytes, cambia automaticamente ao formato de fila grande `u32_le`.
- `encode_row_with_checksum_stream`: escribe os valores normalizados das columnas en orde ascendente de ID nun CRC32 por fluxo, engade un remate de 5 ou 9 bytes e non asigna ningún búfer intermedio durante todo o proceso.
- `RowV2`: tras a análise, realiza unha busca binaria segundo o ID da columna; `get` e `is_null` non descodifican outras columnas. `verify_checksum_stream` recalcula a suma de comprobación por fluxo e compáraa coa suma de comprobación do remate.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: xeran, respectivamente, a codificación de claves comparables e a codificación compacta de valores; `encode_key_li` permite codificar varios valores de maneira consecutiva.
- A codificación de claves comparables normaliza primeiro `-0.0` a `+0.0`, despois normaliza todos os `NaN` (incluídos os NaN negativos) ao `NaN` positivo canónico e, finalmente, inverte o bit de signo; por iso, `NaN` é maior ca o infinito positivo e igual a si mesmo. A codificación de valores conserva o signo de `-0.0` e a carga útil orixinal dos NaN, garantindo a consistencia byte a byte con TiKV.
- A lonxitude en `COMPACT_BYTES` emprega o enteiro de lonxitude variable con signo zig-zag de TiKV, non o enteiro de lonxitude variable sen signo.

### Vectores

- `VectorFloat32` / `VectorFloat32Ref`: constan dunha dimensión `u32_le` seguida de valores `f32_le` consecutivos; o vector baleiro é `[0, 0, 0, 0]`.
- Durante a construción e a descodificación, rexeítanse estritamente os `NaN` e os infinitos positivos e negativos.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: son coherentes con TiKV e acumulan os resultados en `f32`.
- `l2_norm`: é coherente con pgvector e acumula os resultados en `f64`.
- `cosine_distance`: devolve `NaN` para vectores nulos.

### Claves lóxicas

- `encode_i64` / `decode_i64`: enteiros en big-endian, co bit de signo máis significativo invertido.
- Clave de fila: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Cl
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codifícase como `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; cando a lonxitude é de 9 bytes ou menos, TiKV pode interpretala erroneamente como unha codificación de versión antiga, polo que se rexeitan os identificadores demasiado curtos.
- `encode_memcmp` / `decode_memcmp`: as cadeas comparables en memoria de TiKV divídense en bloques de 8 bytes; as partes insuficientes recheánse con ceros e seguíndolles o marcador `0xFF - pad_bytes`.

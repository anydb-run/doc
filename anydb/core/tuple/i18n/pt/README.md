# anydb_tuple

Camada de codificação/decodificação entre valores PostgreSQL e o formato de armazenamento TiKV 9: Row Format v2, Datum comparável, `VectorFloat32` e chaves lógicas relativas.

O motor de execução local, o armazenamento de linhas TiKV e a DAG do Coprocessor compartilham esta camada, garantindo consistência byte a byte entre gravação e leitura. As chaves são sempre chaves lógicas relativas; o prefixo `x{keyspace}` é injetado ou removido exclusivamente por `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Os valores de linha usam o payload compacto v2; colunas NULL registram apenas o ID da coluna.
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

  // Os kernels de distância acumulam em f32 conforme o TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparável: bit de sinal invertido; NaN em ponto flutuante é normalizado e ordenado acima do infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interface

### Formato de linha v2

- `RowColumn`: ID da coluna e payload compacto de uma coluna; `None` representa NULL.
- `encode_row`: linhas pequenas usam `u8`/`u16_le`; quando o ID da coluna excede 255 ou o payload excede 65535 bytes, troca automaticamente para o formato de linha grande `u32_le`.
- `encode_row_with_checksum_stream`: escreve os valores de coluna normalizados em ordem ascendente de ID da coluna em um CRC32 em streaming, anexando um sufixo de 5 ou 9 bytes, sem alocar buffers intermediários em todo o processo.
- `RowV2`: após a análise, busca binária por ID da coluna; `get` e `is_null` não desserializam outras colunas; `verify_checksum_stream` recalcula em streaming e compara o sufixo.

### Datum comparável

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: geram respectivamente a codificação de chave comparável e a codificação compacta de valor; `encode_key_li` codifica vários valores consecutivamente.
- A codificação de chave comparável primeiro normaliza `-0.0` para `+0.0`, depois normaliza todos os `NaN` (incluindo NaN negativo) para o `NaN` padrão positivo, e por fim inverte o bit de sinal; portanto, `NaN` é maior que o infinito positivo e igual a si mesmo. A codificação de valor preserva o sinal de `-0.0` e o payload original do NaN, consistente byte a byte com o TiKV.
- O comprimento de `COMPACT_BYTES` usa o varint zig-zag com sinal do TiKV, em vez do varint sem sinal.

### Vetores

- `VectorFloat32` / `VectorFloat32Ref`: dimensão em `u32_le` seguida de `f32_le` contíguos; vetor vazio é `[0, 0, 0, 0]`.
- Construção e decodificação rejeitam estritamente `NaN` e infinito positivo/negativo.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: acumulam em `f32` conforme o TiKV.
- `l2_norm`: acumula em `f64` conforme o pgvector.
- `cosine_distance`: vetores nulos retornam `NaN`.

### Chave lógica

- `encode_i64` / `decode_i64`: inteiro big-endian com o bit de sinal mais significativo invertido.
- Chave de linha: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valor da coluna || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(comprimento) | handle`; quando o comprimento não ultrapassa 9 bytes, o TiKV pode interpretá-lo erroneamente como codificação antiga, portanto, handles muito curtos são rejeitados.
- `encode_scope_datum`: no Mode A, o `_scope_id` é codificado como `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` fornecem o intervalo semiaberto desse scope, e o limite superior `u64::MAX` é `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: strings comparáveis em memória do TiKV, em grupos de 8 bytes, preenchidas com zeros e marcadas com `0xFF - número de bytes de preenchimento`.

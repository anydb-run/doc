# anydb_tuple

A camada de codificação/decodificação entre os valores do PostgreSQL e o formato de armazenamento TiKV 9: Row Format v2, Datum comparável, `VectorFloat32` e chaves lógicas relativas.

O motor de execução local, o armazenamento de linhas do TiKV e o DAG de Coprocessor compartilham esta camada, garantindo consistência byte a byte entre gravações e leituras. As chaves são sempre chaves lógicas relativas; o prefixo `x{keyspace}` é inserido ou removido apenas por `kv/tikv`.

## Uso

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Os valores das linhas usam payloads compactos v2; colunas NULL registram apenas o ID da coluna.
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

  // Os kernels de distância acumulam em f32, como no TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: o bit de sinal é invertido; NaN de ponto flutuante é normalizado para se ordenar acima do infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Row Format v2

- `RowColumn`: o ID de uma coluna e seu payload compacto; `None` indica NULL.
- `encode_row`: linhas pequenas usam `u8`/`u16_le`; quando um ID de coluna ultrapassa 255 ou um payload ultrapassa 65535 bytes, alterna automaticamente para o formato de linha grande `u32_le`.
- `encode_row_with_checksum_stream`: grava valores de coluna normalizados em ordem crescente de ID de coluna em um fluxo CRC32, anexa um trailer de 5 ou 9 bytes e não aloca nenhum buffer intermediário durante todo o processo.
- `RowV2`: após a análise, realiza uma busca binária pelo ID da coluna; `get` e `is_null` não desserializam outras colunas. `verify_checksum_stream` recalcula o checksum de forma contínua e o compara com o trailer.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: geram, respectivamente, a codificação de chave comparável e a codificação de valor compacta; `encode_key_li` codifica múltiplos valores consecutivamente.
- A codificação de chaves comparáveis primeiro normaliza `-0.0` para `+0.0`, depois normaliza todos os `NaN` (incluindo NaN negativo) para o `NaN` positivo canônico e, por fim, inverte o bit de sinal; assim, `NaN` é considerado maior que o infinito positivo e igual a si mesmo. A codificação de valores preserva o sinal de `-0.0` e o payload original do NaN, garantindo consistência byte a byte com o TiKV.
- O comprimento em `COMPACT_BYTES` utiliza o varint com sinal zig-zag do TiKV, e não um varint sem sinal.

### Vetores

- `VectorFloat32` / `VectorFloat32Ref`: dimensão `u32_le` seguida por valores contíguos de `f32_le`; um vetor vazio é `[0, 0, 0, 0]`.
- A construção e a decodificação rejeitam estritamente `NaN` e os infinitos positivo e negativo.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: acumulam em `f32`, assim como no TiKV.
- `l2_norm`: acumula em `f64`, assim como no pgvector.
- `cosine_distance`: retorna `NaN` para vetores nulos.

### Chaves Lógicas

- `encode_i64` / `decode_i64`: inteiros big-endian com o bit de sinal mais significativo invertido.
- Chave de linha: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificado como `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; quando o comprimento é de 9 bytes ou menos, o TiKV pode interpretá-lo erroneamente como a codificação legada, portanto, handles excessivamente curtos são rejeitados.
- `encode_scope_datum`: no Modo A, `_scope_id` é codificado como `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` gera o intervalo semiaberto para esse escopo, com um limite superior de `u64::MAX` codificado como `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: strings comparáveis em memória do TiKV, agrupadas em blocos de 8 bytes, preenchidas com zeros e seguidas por um marcador `0xFF - pad_bytes`.

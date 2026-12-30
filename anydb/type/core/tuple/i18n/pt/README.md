# anydb_tuple

Camada de codificação/descodificação entre os valores do PostgreSQL e o formato de armazenamento do TiKV 9 (formato de linha v2, Comparable Datum, `VectorFloat32` e chaves lógicas relativas).

O motor de execução local, o armazenamento de linhas do TiKV e o Coprocessor DAG partilham esta camada, garantindo consistência ao nível dos bytes nas gravações e leituras. As chaves são sempre chaves lógicas relativas; o prefixo `x{keyspace}` é injetado ou removido exclusivamente por `kv/tikv`.

## Utilização

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Os valores de linha utilizam uma carga útil compacta v2; as colunas NULL registam apenas o ID da coluna.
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

  // O kernel de distância acumula com f32, em conformidade com o TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: o bit de sinal é invertido; os NaNs de ponto flutuante são normalizados para ficarem ordenados acima do infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Row Format v2

- `RowColumn`: ID da coluna e carga útil compacta; `None` indica NULL.
- `encode_row`: as linhas pequenas utilizam `u8`/`u16_le`; quando o ID da coluna ultrapassa 255 ou a carga útil ultrapassa 65535 bytes, alterna automaticamente para o formato de linha grande `u32_le`.
- `encode_row_with_checksum_stream`: escreve os valores de coluna normalizados em ordem crescente de ID de coluna num CRC32 de fluxo, acrescentando um sufixo de 5 ou 9 bytes, sem alocar buffers intermédios durante todo o processo.
- `RowV2`: após a análise, realiza uma busca binária por ID de coluna; `get` e `is_null` não descodificam outras colunas. `verify_checksum_stream` recalcula a soma de verificação em modo de fluxo e compara-a com a soma de verificação do sufixo.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: geram, respetivamente, a codificação de chave comparável e a codificação de valor compacta; `encode_key_li` permite codificar consecutivamente vários valores.
- A codificação de chave comparável normaliza primeiro `-0.0` para `+0.0`, depois normaliza todos os `NaN` (incluindo NaNs negativos) para o `NaN` positivo canónico e, por fim, inverte o bit de sinal; assim, o `NaN` é maior que o infinito positivo e igual a si mesmo. A codificação de valor preserva o sinal de `-0.0` e a carga útil original do NaN, garantindo consistência byte a byte com o TiKV.
- O comprimento em `COMPACT_BYTES` utiliza o inteiro variável com sinal zig-zag do TiKV, e não um inteiro variável sem sinal.

### Vetores

- `VectorFloat32` / `VectorFloat32Ref`: composto por uma dimensão `u32_le` seguida por valores `f32_le` contínuos; um vetor vazio é `[0, 0, 0, 0]`.
- A construção e a descodificação recusam estritamente `NaN` e infinitos positivos/negativos.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: em conformidade com o TiKV, utilizam acumulação com `f32`.
- `l2_norm`: em conformidade com o pgvector, utiliza acumulação com `f64`.
- `cosine_distance`: retorna `NaN` para vetores nulos.

### Chaves Lógicas

- `encode_i64` / `decode_i64`: inteiros big-endian, com o bit de sinal mais significativo invertido.
- Chave de linha: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chave de índice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificado como `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; quando o comprimento é de 9 bytes ou menos, o TiKV pode interpretá-lo erroneamente como uma codificação de versão antiga, pelo que handles demasiado curtos são recusados.
- `encode_memcmp` / `decode_memcmp`: strings comparáveis em memória do TiKV, divididas em blocos de 8 bytes, com zeros de preenchimento quando insuficientes, seguidas do marcador `0xFF - pad_bytes`.

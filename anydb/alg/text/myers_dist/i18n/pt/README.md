# myers_dist

Biblioteca de distância de edição em paralelo por bits de Myers e distância de Levenshtein ponderada em faixa de Ukkonen com suporte a `no_std`, com remoção integrada de prefixos e sufixos compartilhados baseada em [fearless_simd](https://crates.io/crates/fearless_simd).

Cenários de custo unitário utilizam o caminho em paralelo por bits de Myers; cenários com pesos personalizados não negativos e truncamento por limiar utilizam a programação dinâmica assimétrica em faixa de Ukkonen, mantendo a semântica compatível com `levenshtein` e `levenshtein_less_equal` do PostgreSQL.

## Avaliação de desempenho

O ambiente de avaliação é Apple M2 Max, testado com o perfil `bench` (otimizado com linkagem completa ativada); todos os fingerprints de verificação de caminho são consistentes.

- Comprimento ASCII 16: Myers 63.12 ns, programação dinâmica escalar 250.68 ns (aceleração de 3,97×)
- Comprimento ASCII 64: Myers 277.41 ns, programação dinâmica escalar 3581.13 ns (aceleração de 12,91×)
- Comprimento ASCII 128: Myers 857.79 ns, programação dinâmica escalar 18604.90 ns (aceleração de 21.69x)
- Comprimento ASCII 255: Myers 2176.60 ns, programação dinâmica escalar 69448.55 ns (aceleração de 31.91x)
- Comprimento Unicode 16: fatia de caracteres 80.02 ns, string 122.71 ns, programação dinâmica escalar 337.07 ns (aceleração de 4.21x)
- Comprimento Unicode 64: fatia de caracteres 369.12 ns, string 650.58 ns, programação dinâmica escalar 4393.22 ns (aceleração de 11.90x)
- Comprimento Unicode 128: fatia de caracteres 1620.96 ns, string 1163.87 ns, programação dinâmica escalar 18795.30 ns (aceleração de 11.60x)
- Comprimento Unicode 255: fatia de caracteres 3309.11 ns, string 4949.59 ns, programação dinâmica escalar 72872.69 ns (aceleração de 22.02x)
- Prefixo comum de 256 bytes (desalinhamento na posição 240): caminho vetorial 6.69 ns, caminho escalar 95.93 ns (aceleração de 14.33x)

## Recursos

- O prefixo e o sufixo comuns são primeiro removidos via SIMD; strings UTF-8 convergem nas fronteiras de caracteres, reduzindo o comprimento do cálculo central
- O custo unitário usa o algoritmo bit-parallel de Myers: entradas curtas seguem o caminho de palavra única, entradas médias usam blocos de múltiplas palavras na pilha, e entradas muito longas regridem para alocação em heap quando `alloc` está habilitado
- Suporta pesos arbitrários não negativos para inserção, exclusão e substituição, além de truncamento por limiar; restringe a largura de banda com base no deslocamento real da diagonal e trata corretamente custos nulos e pesos assimétricos
- Implementação Rust puramente segura, sem `unsafe`; mesmo com `alloc` desabilitado, continua a operar sem alocações dentro da capacidade da pilha

## Demonstração de uso

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distância de edição de bytes com custo unitário (Myers bit-parallel).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Comprimentos do prefixo e sufixo comuns via SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distância de edição Unicode para strings UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distância de Levenshtein ponderada, alinhada à semântica do PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Recusa pesos negativos.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Descrição da interface

- `Cost`: estrutura de pesos de operação não negativos, contendo os campos `ins`, `del`, `sub` e `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enumeração de erros, abrangendo `NegativeCost`, `InputTooLong`, `Overflow`, implementando `Display` e `core::error::Error`
- `edit_bytes`: distância de edição de fatias de bytes com custo unitário (requer a feature `alloc` ativada)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: distâncias de edição de custo unitário que podem retornar erros, compatíveis com chamadas `no_std` sem alocação
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: distâncias de edição ponderadas exatas sob quaisquer pesos não negativos
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: distâncias de edição ponderadas com truncamento por limiar, retornando `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: computam, por meio de instruções vetoriais, os comprimentos do maior prefixo comum e do maior sufixo comum em bytes

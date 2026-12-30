# ultra_loglog

Biblioteca de estimativa de cardinalidade UltraLogLog compatível com `no_std` e `alloc`, implementando a codificação de registradores de 8 bits e o estimador FGRA de forma fechada propostos por Otmar Ertl no VLDB 2024.

Utiliza [fearless_simd](https://crates.io/crates/fearless_simd) para acelerar a fusão de registradores por vetorização, [libm](https://crates.io/crates/libm) para cálculos matemáticos sem dependência da biblioteca padrão e [ihash](https://crates.io/crates/ihash) para fornecer um hash de bytes padrão.

## Avaliação de desempenho

A seguir, os resultados medidos dos testes de benchmark executados em builds publicadas para Apple Silicon.

Taxa de transferência de fusão (comparação entre implementações vetorial e escalar de referência):

- `p=10` (registradores de 1024 bytes): vetorizado `91.5 ns` (`11.19 GB/s`), escalar `941.9 ns`, aceleração `10.30x`
- `p=12` (registradores de 4096 bytes): vetorizado `370.9 ns` (`11.04 GB/s`), escalar `4150.9 ns`, aceleração `11.19x`
- `p=14` (registradores de 16384 bytes): vetorizado `1488.4 ns` (`11.01 GB/s`), escalar `26190.1 ns`, aceleração `17.60x`

Taxa de transferência de inserção em unidade e em lote com expansão de quatro vias (1 milhão de hashes aleatórios de 64 bits):

- `p=10`: única `1.75 ns/op` (`570.5 M/s`), em lote `1.59 ns/op` (`630.5 M/s`)
- `p=12`: única `2.32 ns/op` (`431.2 M/s`), em lote `2.16 ns/op` (`463.4 M/s`)
- `p=14`: única `3.79 ns/op` (`263.6 M/s`), em lote `3.44 ns/op` (`290.7 M/s`)

Avaliação de precisão (cardinalidade `100000`, 256 experimentos independentes):

- `p=10` (memória de 1024 bytes): desvio médio `-0.034%`, erro padrão relativo medido `2.304%`, valor teórico `2.444%`, valor teórico do HyperLogLog com a mesma memória `3.250%`
- `p=12` (memória de 4096 bytes): desvio médio `-0.162%`, erro padrão relativo medido `1.200%`, valor teórico `1.222%`, valor teórico do HyperLogLog com a mesma memória `1.625%`

## Recursos

- O intervalo do parâmetro de precisão é limitado a `4..=20`; fora desse intervalo ou com precisão incompatível, retorna explicitamente um erro
- Registradores de um byte são codificados como `(k << 2) | h`, em que `0` indica uma posição vazia, os 6 bits superiores registram a ordem principal e os 2 bits inferiores registram os bits de histórico secundário
- Inserção e fusão compartilham o mesmo conjunto de regras de transferência de registradores, satisfazendo as leis da comutatividade, associatividade e idempotência
- O núcleo de fusão é implementado com instruções vetoriais sem desvios e é equivalente, byte a byte, à implementação escalar de referência
- Inclui um formato de serialização com número mágico, versão, campos reservados e verificação de validade dos registradores, permitindo estimativas diretas por meio de visualizações emprestadas com zero cópia
- Implementação totalmente segura em Rust, com zero `unsafe`

## Demonstração de uso

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Escreve um conjunto de chaves com interseção em dois esboços independentes.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Utiliza a fusão vetorial de registradores.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializa e verifica e lê por meio de uma visualização emprestada com zero cópia.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Descrição da interface

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: constantes que definem os limites de precisão e o tamanho do cabeçalho de serialização
- `UltraLogLog`: esboço de estimativa de cardinalidade variável, oferece `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` e `as_ref`
- `UltraLogLogRef`: visualização somente leitura com zero cópia baseada em bytes serializados, oferece `from_bytes`, `precision`, `estimate`, `as_bytes` e `is_empty`
- `merge_bytes`: função de fusão de bytes de registradores in-place baseada em instruções vetoriais
- `merge_bytes_scalar` e `merge_reg_scalar`: funções de fusão escalares de referência, usadas para verificação de equivalência e avaliação comparativa
- `Error`: enumeração de erros retornada em caso de falha na validação de parâmetros, fusão ou desserialização; implementa `Display` e `core::error::Error`

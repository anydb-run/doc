# burr_map

Implementação do Bumped Ribbon Retrieval (BuRR) para mapeamentos estáticos de apenas leitura de chaves e valores, com suporte a armazenamento de valores de qualquer largura de bits (de 1 a 64 bits), sobrecarga de espaço próxima ao limite inferior da teoria da informação, visualizações de cópia zero sem requisitos de alinhamento e consultas de produto vetorial em GF(2) em faixas baseadas em `fearless_simd`.

${ ./bench.md }

## Recursos

- Implementação puramente `no_std` + `alloc`, sem código `unsafe`
- Utiliza um sistema linear em faixas multinível e um limiar de transbordamento por agrupamento (bump threshold); os itens finais são alocados em uma zona de recuo ordenada e exata, garantindo a construção bem-sucedida do conjunto de chaves únicas
- Os valores escritos são automaticamente truncados de acordo com a máscara da largura de bits; ao consultar uma chave não registrada, retorna-se um valor arbitrário com a mesma largura de bits
- Formato de serialização estritamente versionado; durante a decodificação, são verificados integralmente o número mágico, a versão, a largura de bits, o layout, os bits de preenchimento e a redundância final, permitindo o empréstimo de cópia zero de fatias de bytes com qualquer alinhamento
- Para larguras de bits comuns alinhadas a bytes (8, 16, 32 e 64 bits), oferece produto ponto SIMD sem ramificação e consultas em lote entrelaçadas em quatro vias; em ambientes `no_std`, recua para o nível vetorial de referência em tempo de compilação

## Exemplo de uso

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Constrói um mapeamento estático de apenas leitura com largura de valor de 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Após a serialização, a visualização é emprestada diretamente por meio de cópia zero para consultas
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Documentação da interface

### BurrMap

- `from_pairs`: constrói o mapeamento a partir de pares pré-hashed `(hash, val)` e rejeita hashes duplicados ou larguras de bits fora do intervalo
- `from_key_vals`: constrói o mapeamento após aplicar `ihash::hash64` às chaves de bytes
- `get_hash` / `get_key`: consulta de chave única
- `get_batch`: consulta em lote por hash, escrevendo o prefixo comum entre as fatias de entrada e saída
- `len` / `is_empty` / `bits`: retorna o número de chaves, se o mapeamento está vazio e a largura de bits dos valores
- `bytes` / `overhead_ratio`: retorna o número total de bytes serializados e a proporção de espaço adicional em relação ao limite inferior ideal
- `to_bytes` / `from_bytes`: codifica e decodifica um formato binário sujeito a verificação estrita
- `as_ref`: empresta o mapeamento como uma visualização de cópia zero `BurrMapRef`

### BurrMapRef

- `from_bytes`: verifica e empresta uma fatia de bytes sem alocação de heap, sem requisitos de alinhamento
- `get_hash` / `get_key` / `get_batch`: interfaces de consulta idênticas às de `BurrMap`
- `len` / `is_empty` / `bits`: retorna o número de chaves, se o mapeamento está vazio e a largura de bits dos valores

### Error

- `DuplicateKey`: ocorreu um hash de chave duplicado na entrada
- `InvalidBits`: a largura de bits do valor não está no intervalo `1..=64`
- `InvalidFormat`: o número mágico, a versão, os flags reservados, os bits de preenchimento ou os bytes finais são inválidos
- `Truncated`: o buffer de entrada terminou prematuramente
- `InvalidLayout`: as restrições do cabeçalho, dos parâmetros de nível ou da zona de recuo foram violadas

## Dependências relacionadas

- [ihash](https://crates.io/crates/ihash): hash determinístico, rápido, de 64 bits e não criptográfico
- [fearless_simd](https://crates.io/crates/fearless_simd): abstração SIMD multiplataforma sem `unsafe`

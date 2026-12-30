# ordkey

Biblioteca de codificação de chaves tupla bijetiva e ordenada para motores de armazenamento, camada de índice e metadados de objetos, compatível com `no_std` e Rust puramente seguro, acelerando a varredura de bytes zero e a inversão bit a bit com [fearless_simd](https://crates.io/crates/fearless_simd).

Garante injetividade, ausência de prefixos e isomorfismo estritamente ordenado; qualquer tupla concatenada pode ser decodificada de forma única e reversível, sem delimitadores heurísticos nem suposições de truncamento.

## Recursos

- Mapeamento totalmente ordenado de valores de largura fixa: cobre inteiros sem sinal, inteiros com sinal com inversão do bit de sinal, ponto flutuante totalmente ordenado IEEE-754 e valores booleanos, além de variantes estritamente decrescentes com inversão bit a bit
- Codificação de bytes variáveis sem escape de zero: em ordem crescente, `0x00` é escapado como `0x00 0xFF` e finalizado com `0x00 0x00`; entradas sem bytes zero adicionam apenas 2 bytes de overhead, enquanto em ordem decrescente corresponde ao complemento exato por bit
- Limite superior de prefixo preciso: `prefix_end` e `bytes_prefix_bounds` calculam o menor limite superior mutuamente exclusivo; entradas com todos os bits `0xFF` retornam explicitamente `None`, evitando overflow silencioso
- Decodificação estritamente normativa: `KeyCursor` e o decodificador de bytes rejeitam truncamento, escapes inválidos, valores booleanos inválidos e bytes residuais no final
- Implementação sem `unsafe`, executável em ambientes `no_std` com `alloc`

## Exemplo de uso

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codifica uma tupla de versão de objeto composto: (rótulo de domínio, número do bucket, chave do objeto, timestamp decrescente).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Calcula o intervalo de prefixo semifechado preciso, permitindo varredura com salto e colapso de delimitadores.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Descrição da interface

- `KeyEncoder`: codificador de tuplas encadeável, suportando variantes crescentes e decrescentes para tipos básicos, além da escrita de strings terminadas e prefixos não terminados
- `KeySink`: abstração para a saída do codificador; a implementação padrão usa `Vec<u8>`
- `KeyCursor`: decodificador sequencial sem cópia; `finish` valida rigorosamente a ausência de bytes residuais no final
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: funções independentes para codificar e decodificar campos de bytes
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funções para calcular limites superiores de prefixo semifechados, incrementos no local, sucessores diretos e intervalos
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funções de codificação e decodificação para arrays de pilha de tamanho fixo, sem alocação
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: funções auxiliares para varredura vetorial de bytes e inversão bit a bit
- `Error`: enumeração de erros de codificação e decodificação, implementando `Display` e `core::error::Error`

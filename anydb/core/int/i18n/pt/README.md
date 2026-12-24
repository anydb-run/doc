# anydb_int

Núcleo de inteiros de largura fixa compartilhado pelo motor anydb.

Abrange `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Todas as operações são verificadas: estouro, divisão por zero e deslocamento inválido retornam erros distintos.

Os nomes dos tipos wrapper são baseados na largura em bits; `Int16` representa um inteiro com sinal de 16 bits. Nos dialetos SQL, `int2`, `int4` e `int8` são nomeados pelo número de bytes, o que difere da convenção de largura em bits deste módulo — ao mapear entre camadas, atente-se a essa diferença.

Sem dependências externas de tempo de execução; compilado com `#![no_std]`. A formatação decimal utiliza um buffer na pilha, e o destino da saída é especificado pelo chamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Retorna None em caso de estouro; try_* preserva o motivo específico do erro.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A codificação/decodificação binária usa o formato big-endian de largura fixa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // A representação textual decimal é emitida por meio de Display, reutilizando internamente o buffer na pilha.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operações aritméticas verificadas, operações bit a bit e de deslocamento compartilhadas por todas as dez larguras, além de codificação e decodificação textual e binária.
- `checked_*`: retorna `None` em caso de estouro ou divisão por zero, de forma consistente com o comportamento da biblioteca padrão.
- `try_*`: adição, subtração, multiplicação, divisão e módulo retornam `ExtIntError`, distinguindo `OutOfRange` e `DivisionByZero`.
- `parse_text`: análise decimal com suporte a sinal opcional; tipos sem sinal rejeitam o sinal de menos, e espaços em branco ASCII no início e no final são ignorados.
- `ExtIntError`: `InvalidInput` (texto com formato inválido), `OutOfRange` (fora do intervalo), `DivisionByZero` (divisão por zero), `InvalidShift` (deslocamento inválido) e `BufferTooSmall` (buffer de destino pequeno demais).
- `encode_be` / `decode_be`: codificação/decodificação de bytes big-endian de largura fixa; retorna erro em caso de incompatibilidade de comprimento.
- `encode_memcmp` / `decode_memcmp`: codificação big-endian que preserva a ordem, reutilizável para chaves de índice e cenários similares.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversões entre larguras; retorna `OutOfRange` quando está fora do intervalo.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

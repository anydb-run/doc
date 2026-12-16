# anydb_int

Núcleo de inteiros de largura fixa compartilhado pelo motor anydb.

Cobre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Todas as operações são verificadas: estouro, divisão por zero e deslocamentos inválidos retornam erros distintos.

Os nomes dos tipos wrapper seguem a largura em bits; `Int16` é um inteiro com sinal de 16 bits. Em dialetos SQL, `int2`, `int4` e `int8` são nomeados pela contagem de bytes, o que difere da nomenclatura por largura de bits deste módulo — mantenha essa distinção em mente ao mapear entre as camadas.

Sem dependências externas de tempo de execução; compilado com `#![no_std]`. A formatação decimal utiliza um buffer na pilha, com o destino da saída escolhido pelo chamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Estouro retorna None; try_* preserva o motivo específico.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Codificação/descodificação binária usa big-endian de largura fixa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O texto decimal é emitido via Display, reutilizando um buffer na pilha internamente.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmética verificada, operações bit a bit, deslocamentos e codificação/descodificação de texto/binário compartilhadas entre todas as dez larguras.
- `checked_*`: retorna `None` em caso de estouro ou divisão por zero, de forma consistente com a biblioteca padrão.
- `try_*`: adição, subtração, multiplicação, divisão e resto retornam `ExtIntError`, distinguindo `OutOfRange` de `DivisionByZero`.
- `parse_text`: análise decimal com sinal opcional; tipos sem sinal rejeitam o sinal de menos, e espaços em branco ASCII no início e no final são ignorados.
- `ExtIntError`: `InvalidInput` (texto malformado), `OutOfRange` (fora do intervalo), `DivisionByZero`, `InvalidShift` e `BufferTooSmall` (buffer de destino muito pequeno).
- `encode_be` / `decode_be`: codificação/descodificação de bytes big-endian de largura fixa; uma incompatibilidade de comprimento retorna um erro.
- `encode_memcmp` / `decode_memcmp`: codificação big-endian que preserva a ordem, reutilizável para chaves de índice e casos de uso semelhantes.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversões entre larguras; valores fora do intervalo retornam `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

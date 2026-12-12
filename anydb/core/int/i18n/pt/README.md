# anydb_int

Núcleo de inteiro de largura fixa compartilhado pelo motor anydb.

Cobre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Todas as operações incluem verificações: estouro, divisão por zero e deslocamento inválido retornam erros explícitos.

Os nomes dos tipos de empacotamento são baseados na largura de bits; `Int16` representa um número com sinal de 16 bits. Nos dialectos SQL, `int2`, `int4` e `int8` são nomeados pelo número de bytes, diferentemente da nomenclatura por largura de bits deste módulo; atente-se à distinção ao realizar o mapeamento entre camadas.

Nenhuma dependência externa em tempo de execução; utiliza `#![no_std]`. A formatação decimal usa um buffer na pilha, e o destino da saída é definido pelo chamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Estouro retorna None; try_* preserva o motivo específico.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Codificação e decodificação binária em big-endian de largura fixa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // A representação textual decimal é gerada via Display, reutilizando internamente o buffer da pilha.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaces

- `ExtInt`: operações verificadas, operações bit a bit, deslocamento, codificação textual e binária compartilhadas pelas dez larguras.
- `checked_*`: estouro ou divisão por zero retornam `None`, de forma consistente com a biblioteca padrão.
- `try_*`: adição, subtração, multiplicação, divisão e resto retornam `ExtIntError`, distinguindo `OutOfRange` de `DivisionByZero`.
- `parse_text`: análise decimal com suporte a sinal opcional; tipos sem sinal rejeitam o sinal negativo, e espaços em branco ASCII no início e no final são ignorados.
- `ExtIntError`: `InvalidInput` (texto inválido), `OutOfRange` (fora do intervalo), `DivisionByZero`, `InvalidShift` e `BufferTooSmall` (buffer de destino insuficiente).
- `encode_be` / `decode_be`: codificação e decodificação de bytes em big-endian de largura fixa; comprimento incompatível retorna erro.
- `encode_memcmp` / `decode_memcmp`: codificação big-endian que preserva a ordem, reutilizável em cenários como chaves de índice.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversão entre larguras; fora do intervalo retorna `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

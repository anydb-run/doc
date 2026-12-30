# anydb_int

Núcleo de enteiros de ancho fixo compartido polo motor anydb.

Inclúe `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Todas as operacións están verificadas: o desbordamento, a división por cero e os desprazamentos inválidos devolven erros distintos.

Os nomes dos tipos envoltorios baséanse no ancho en bits; `Int16` representa un enteiro con signo de 16 bits. Nos dialectos SQL, `int2`, `int4` e `int8` nómbranse segundo o número de bytes, o que difire do sistema de nomenclatura por ancho en bits deste módulo; cómpre ter en conta esta diferenza ao realizar mapeos entre capas.

Non ten dependencias externas en tempo de execución; compílase con `#![no_std]`. A formatación decimal utiliza un búfer na pila, e o destino de saída é especificado polo chamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Devolve None en caso de desbordamento; try_* conserva a causa concreta do erro.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A codificación/decodificación binaria utiliza un formato big-endian de ancho fixo.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O texto decimal emítese mediante Display, reutilizando internamente un búfer na pila.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operacións aritméticas verificadas, operacións bit a bit, desprazamentos e codificación/decodificación textual/binaria compartidas polos dez anchos.
- `checked_*`: devolve `None` en caso de desbordamento ou división por cero, de maneira coherente coa biblioteca estándar.
- `try_*`: a suma, a resta, a multiplicación, a división e o módulo devolven `ExtIntError` e distinguen entre `OutOfRange` e `DivisionByZero`.
- `parse_text`: análise decimal que admite un signo opcional; os tipos sen signo rexeitan o signo negativo e ignoranse os espazos en branco ASCII inicial e final.
- `ExtIntError`: `InvalidInput` (texto con formato incorrecto), `OutOfRange` (fóra de rango), `DivisionByZero` (división por cero), `InvalidShift` (desprazamento inválido) e `BufferTooSmall` (búfer de destino demasiado pequeno).
- `encode_be` / `decode_be`: codificación/decodificación de bytes big-endian de ancho fixo; devolven un erro se as lonxitudes non coinciden.
- `encode_memcmp` / `decode_memcmp`: codificación big-endian que preserva a orde, reutilizable para claves de índice e escenarios semellantes.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversións entre anchos; devolven `OutOfRange` cando o valor queda fóra de rango.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

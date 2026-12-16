# anydb_int

Núcleo de enteiros de ancho fixo compartido polo motor anydb.

Abarca `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Todas as operacións se comprueban: o desbordamento, a división por cero e os desprazamentos inválidos devolven cada un un erro distinto.

Os nomes dos tipos envoltorios seguen o ancho en bits; `Int16` é un enteiro con signo de 16 bits. Nos dialectos SQL, `int2`, `int4` e `int8` denomínanse segundo o número de bytes, o que difire da denominación por ancho de bits deste módulo; téñase en conta esta distinción ao realizar o mapeo entre capas.

Sen dependencias externas en tempo de execución; compílase con `#![no_std]`. A formatación decimal utiliza un búfer de pila, e o chamador escolle o destino da saída.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // O desbordamento devolve None; try_* conserva o motivo específico.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A codificación/decodificación binaria utiliza big-endian de ancho fixo.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O texto decimal emítese mediante Display, reutilizando un búfer de pila internamente.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmética comprobada, operacións lóxicas bit a bit, desprazamentos e codificación/decodificación de texto/binario compartidas polos dez anchos.
- `checked_*`: devolve `None` en caso de desbordamento ou división por cero, de maneira coherente coa biblioteca estándar.
- `try_*`: a suma, a resta, a multiplicación, a división e o resto devolven `ExtIntError`, distinguindo `OutOfRange` de `DivisionByZero`.
- `parse_text`: análise decimal cun signo opcional; os tipos sen signo rexeitan o signo menos, e ignórase o espazo en branco ASCII inicial e final.
- `ExtIntError`: `InvalidInput` (texto mal formado), `OutOfRange` (fóra de rango), `DivisionByZero`, `InvalidShift` e `BufferTooSmall` (o búfer de destino é demasiado pequeno).
- `encode_be` / `decode_be`: codificación/decodificación de bytes big-endian de ancho fixo; unha discrepancia de lonxitude devolve un erro.
- `encode_memcmp` / `decode_memcmp`: codificación big-endian que preserva a orde, reutilizable para claves de índice e casos de uso semellantes.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversións entre anchos; se o valor está fóra de rango, devolve `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

# anydb_int

Núcleo de enteiros de ancho fixo compartido polo motor anydb.

Cobrre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` e `u128`. Todas as operacións inclúen comprobacións: o desbordamento, a división por cero e o desprazamento inválido devolven erros explícitos.

Os nomes dos tipos envoltos baséanse no ancho en bits; `Int16` é un número con signo de 16 bits. Nos dialectos SQL, `int2`, `int4` e `int8` nómbranse segundo o número de bytes, polo que difiren da denominación por ancho de bits deste módulo; cómpre distinguilos ao realizar mapeos entre capas.

Non ten dependencias externas en tempo de execución e emprega `#![no_std]`. A formatación decimal usa un búfer na pila, e o destino da saída determínano o chamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // O desbordamento devolve None; as funcións try_* conservan o motivo concreto.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A codificación e descodificación binarias usan o formato big-endian de ancho fixo.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // O texto decimal emítese mediante Display, reutilizando internamente o búfer da pila.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaz

- `ExtInt`: operacións con comprobación, operacións bit a bit, desprazamentos e codificación e descodificación textual e binaria compartidas polos dez anchos.
- `checked_*`: devolve `None` en caso de desbordamento ou división por cero, de maneira coherente coa biblioteca estándar.
- `try_*`: a suma, a resta, a multiplicación, a división e o resto devolven `ExtIntError`, distinguindo entre `OutOfRange` e `DivisionByZero`.
- `parse_text`: análise decimal que admite un signo opcional; os tipos sen signo rexeitan o signo negativo, e os espazos en branco ASCII inicial e final son ignorados.
- `ExtIntError`: `InvalidInput` (texto inválido), `OutOfRange` (fuera de rango), `DivisionByZero`, `InvalidShift` e `BufferTooSmall` (búfer de destino insuficiente).
- `encode_be` / `decode_be`: codificación e descodificación de bytes big-endian de ancho fixo; se a lonxitude non coincide, devolve un erro.
- `encode_memcmp` / `decode_memcmp`: codificación big-endian que preserva a orde, reutilizable en escenarios como as claves de índice.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversións entre anchos; se se supera o rango, devolve `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128` e `Uint128`: tipos concretos.

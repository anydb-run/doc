# anydb_int

Núcleo de enteros de ancho fijo compartido por el motor anydb.

Cubre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` y `u128`. Todas las operaciones incluyen comprobaciones: desbordamiento, división por cero y desplazamientos inválidos devuelven errores explícitos, cada uno por separado.

Los nombres de los tipos envueltos se basan en el ancho en bits: `Int16` representa un entero con signo de 16 bits. En los dialectos SQL, `int2`, `int4` e `int8` se nombran según el número de bytes, lo cual difiere de la nomenclatura por ancho de bits de este módulo; al realizar el mapeo entre capas, hay que distinguirlos.

Sin dependencias externas en tiempo de ejecución; utiliza `#![no_std]`. El formateo decimal emplea un búfer en la pila y el destino de salida lo determina el llamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // El desbordamiento devuelve None; try_* conserva el motivo concreto.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codificación y decodificación binarias son big-endian de ancho fijo.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // El texto decimal se genera a través de Display, reutilizando internamente el búfer de la pila.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaz

- `ExtInt`: operaciones con comprobación, operaciones bit a bit, desplazamientos y codificación/decodificación de texto y binario, comunes a los diez anchos.
- `checked_*`: devuelve `None` en caso de desbordamiento o división por cero, de forma coherente con la biblioteca estándar.
- `try_*`: la suma, resta, multiplicación, división y módulo devuelven `ExtIntError`, distinguiendo entre `OutOfRange` y `DivisionByZero`.
- `parse_text`: análisis de texto decimal; admite opcionalmente un signo positivo o negativo. Los tipos sin signo rechazan el signo negativo y se ignoran los espacios ASCII en los extremos.
- `ExtIntError`: `InvalidInput` (texto inválido), `OutOfRange` (fuera de rango), `DivisionByZero`, `InvalidShift` y `BufferTooSmall` (búfer de destino insuficiente).
- `encode_be` / `decode_be`: codificación y decodificación de bytes en big-endian de ancho fijo; si la longitud no coincide, devuelven un error.
- `encode_memcmp` / `decode_memcmp`: codificación big-endian que preserva el orden, reutilizable en escenarios como claves de índice.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversiones entre anchos; en caso de desbordamiento, devuelven `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128` y `Uint128`: tipos concretos.

# anydb_int

Núcleo de enteros de ancho fijo compartido por el motor anydb.

Cubre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` y `u128`. Todas las operaciones son verificadas: el desbordamiento, la división por cero y los desplazamientos inválidos devuelven cada uno un error distinto.

Los nombres de los tipos envoltorios siguen el ancho en bits; `Int16` es un entero con signo de 16 bits. En los dialectos SQL, `int2`, `int4` e `int8` se nombran según el recuento de bytes, lo cual difiere de la nomenclatura por ancho en bits de este módulo; tenga en cuenta la distinción al realizar la correspondencia entre capas.

Sin dependencias externas en tiempo de ejecución; compilado con `#![no_std]`. El formato decimal utiliza un buffer de pila, siendo el destino de la salida elegido por el llamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // El desbordamiento devuelve None; try_* conserva la razón específica.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codificación/descodificación binaria usa big-endian de ancho fijo.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // El texto decimal se emite mediante Display, reutilizando un buffer de pila subyacente.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmética verificada, operaciones bit a bit, desplazamientos y codificación/descodificación de texto/binario compartidos en los diez anchos.
- `checked_*`: devuelve `None` en caso de desbordamiento o división por cero, de forma coherente con la biblioteca estándar.
- `try_*`: la suma, resta, multiplicación, división y resto devuelven `ExtIntError`, distinguiendo `OutOfRange` de `DivisionByZero`.
- `parse_text`: análisis decimal con signo opcional; los tipos sin signo rechazan un signo de menos, y los espacios en blanco ASCII iniciales y finales se ignoran.
- `ExtIntError`: `InvalidInput` (texto con formato incorrecto), `OutOfRange` (fuera de rango), `DivisionByZero`, `InvalidShift` y `BufferTooSmall` (buffer de destino demasiado pequeño).
- `encode_be` / `decode_be`: codificación/descodificación de bytes big-endian de ancho fijo; una discrepancia de longitud devuelve un error.
- `encode_memcmp` / `decode_memcmp`: codificación big-endian que preserva el orden, reutilizable para claves de índice y casos de uso similares.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversiones entre anchos; un valor fuera de rango devuelve `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

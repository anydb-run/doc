# anydb_int

Núcleo de enteros de ancho fijo compartido por el motor anydb.

Incluye `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` y `u128`. Todas las operaciones se validan: el desbordamiento, la división por cero y los desplazamientos inválidos devuelven errores distintos.

Los nombres de los tipos envoltorio se basan en el número de bits; `Int16` representa un entero con signo de 16 bits. En los dialectos SQL, `int2`, `int4` e `int8` se nombran según el número de bytes, lo que difiere del sistema de nomenclatura por bits de este módulo; debe tenerse en cuenta esta diferencia al realizar mapeos entre capas.

No tiene dependencias externas en tiempo de ejecución; se compila con `#![no_std]`. El formateo decimal utiliza un búfer de pila y el destino de salida lo especifica el llamador.

## Uso

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Devuelve None en caso de desbordamiento; try_* conserva el motivo concreto del error.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codificación/decodificación binaria utiliza el formato big-endian de ancho fijo.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // El texto decimal se genera a través de Display, reutilizando internamente un búfer de pila.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operaciones aritméticas con validación, operaciones bit a bit, desplazamientos y codificación/decodificación de texto y binario compartidas por los diez anchos.
- `checked_*`: devuelve `None` en caso de desbordamiento o división por cero, de forma coherente con la biblioteca estándar.
- `try_*`: la suma, la resta, la multiplicación, la división y el módulo devuelven `ExtIntError` y distinguen entre `OutOfRange` y `DivisionByZero`.
- `parse_text`: análisis decimal que admite un signo opcional; los tipos sin signo rechazan el signo negativo y se ignoran los espacios en blanco ASCII del principio y del final.
- `ExtIntError`: `InvalidInput` (texto con formato incorrecto), `OutOfRange` (fuera de rango), `DivisionByZero` (división por cero), `InvalidShift` (desplazamiento inválido) y `BufferTooSmall` (búfer de destino demasiado pequeño).
- `encode_be` / `decode_be`: codificación/decodificación de bytes big-endian de ancho fijo; devuelven un error si las longitudes no coinciden.
- `encode_memcmp` / `decode_memcmp`: codificación big-endian que preserva el orden, reutilizable para claves de índice y escenarios similares.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversiones entre anchos; devuelven `OutOfRange` si el valor está fuera de rango.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipos concretos.

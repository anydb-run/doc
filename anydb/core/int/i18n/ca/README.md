# anydb_int

Nucli d'enteros de mida fixa compartit pel motor anydb.

Abasta `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Totes les operacions es comproven: el desbordament, la divisió per zero i els desplaçaments no vàlids retornen cadascun un error diferent.

Els noms dels tipus envoltants segueixen la mida en bits; `Int16` és un enter amb signe de 16 bits. En els dialectes SQL, `int2`, `int4` i `int8` es nomenen segons el nombre d'octets, cosa que difereix de la nomenclatura per mida en bits d'aquest mòdul; tingueu present aquesta distinció en mapejar entre capes.

Cap dependència externa en temps d'execució; compilat amb `#![no_std]`. El formatatge decimal utilitza un búfer d'apilament, i el lloc de destinació de la sortida el tria qui fa la crida.

## Ús

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // El desbordament retorna None; try_* conserva el motiu específic.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codificació/descodificació binària utilitza big-endian de mida fixa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // El text decimal s'emeteix mitjançant Display, reutilitzant un búfer d'apilament internament.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: aritmètica comprovada, operacions bit a bit, desplaçaments i codificació/descodificació de text/binari compartides per a les deu mides.
- `checked_*`: retorna `None` en cas de desbordament o divisió per zero, de manera coherent amb la biblioteca estàndard.
- `try_*`: la suma, la resta, la multiplicació, la divisió i el residu retornen `ExtIntError`, distingint `OutOfRange` de `DivisionByZero`.
- `parse_text`: anàlisi de text decimal amb un signe opcional; els tipus sense signe rebutgen el signe menys, i s'ignoren els espais en blanc ASCII inicials i finals.
- `ExtIntError`: `InvalidInput` (text mal formatat), `OutOfRange` (fora de rang), `DivisionByZero`, `InvalidShift` i `BufferTooSmall` (búfer de destinació massa petit).
- `encode_be` / `decode_be`: codificació/descodificació de bytes big-endian de mida fixa; un desajust de longitud retorna un error.
- `encode_memcmp` / `decode_memcmp`: codificació big-endian que preserva l'ordre, reutilitzable per a claus d'índex i casos d'ús similars.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversions entre mides; fora de rang retorna `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipus concrets.

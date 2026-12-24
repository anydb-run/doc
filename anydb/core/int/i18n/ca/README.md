# anydb_int

Nucli d'enters de largura fixa compartit pel motor anydb.

Inclou `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Totes les operacions estan comprovades: el vessament, la divisió per zero i els desplaçaments invàlids retornen errors diferents.

Els noms dels tipus envoltants s'assignen segons la largura en bits; `Int16` representa un enter amb signe de 16 bits. En els dialectes SQL, `int2`, `int4` i `int8` es nomenen segons el nombre d'octets, de manera diferent de la nomenclatura per largura en bits d'aquest mòdul — cal tenir en compte aquesta diferència en el mapeig entre capes.

No té dependències externes en temps d'execució; es compila amb `#![no_std]`. La formatació decimal utilitza un búfer d'apilament, i l'objectiu de sortida el determina qui fa la crida.

## Ús

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // En cas de vessament, retorna None; try_* conserva el motiu concret de l'error.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codificació/descodificació binària utilitza un format big-endian de largura fixa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // El text decimal s'emet mitjançant Display, i el nivell inferior reutilitza el búfer d'apilament.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: operacions aritmètiques amb comprovació, operacions bit a bit, desplaçaments i codificació/descodificació textual i binària compartides per les deu largures.
- `checked_*`: en cas de vessament o divisió per zero, retorna `None`, d'acord amb el comportament de la biblioteca estàndard.
- `try_*`: la suma, la resta, la multiplicació, la divisió i el mòdul retornen `ExtIntError` i distingeixen entre `OutOfRange` i `DivisionByZero`.
- `parse_text`: anàlisi decimal que admet un signe opcional; els tipus sense signe rebutgen el signe negatiu, i s'ignoren els espais en blanc ASCII inicials i finals.
- `ExtIntError`: `InvalidInput` (text amb un format incorrecte), `OutOfRange` (fora de rang), `DivisionByZero` (divisió per zero), `InvalidShift` (desplaçament invàlid) i `BufferTooSmall` (búfer de destinació massa petit).
- `encode_be` / `decode_be`: codificació/descodificació d'octets big-endian de largura fixa; en cas de desajust de longitud, retorna un error.
- `encode_memcmp` / `decode_memcmp`: codificació big-endian que manté l'ordre i es pot reutilitzar per a claus d'índex i escenaris similars.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversions entre largures; en cas de fora de rang, retorna `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipus concrets.

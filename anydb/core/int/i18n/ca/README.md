# anydb_int

Nucli enter de mida fixa compartit pel motor anydb.

Cobrirt `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` i `u128`. Totes les operacions inclouen comprovacions: el desbordament, la divisió per zero i els desplaçaments no vàlids retornen errors explícits.

Els noms dels tipus envoltants es basen en l'amplada en bits: `Int16` representa un nombre amb signe de 16 bits. Els tipus SQL `int2`, `int4` i `int8` es nomenen segons el nombre d'octets i difereixen de la nomenclatura per amplada en bits d'aquest mòdul; cal distingir-los en el mapeig entre capes.

Sense dependències externes en temps d'execució, utilitza `#![no_std]`. La formatació decimal utilitza un búfer d'apilament i l'objectiu de sortida el determina qui crida.

## Ús

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // El desbordament retorna None; try_* conserva el motiu concret.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // La codificació i descodificació binàries fan servir l'ordre big-endian de mida fixa.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // El text decimal es genera mitjançant Display; la capa inferior reutilitza el búfer d'apilament.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfície

- `ExtInt`: operacions amb comprovació, operacions bit a bit, desplaçaments i codificació/descodificació textual i binària compartides per les deu amplades.
- `checked_*`: el desbordament o la divisió per zero retorna `None`, igual que a la biblioteca estàndard.
- `try_*`: la suma, la resta, la multiplicació, la divisió i el mòdul retornen `ExtIntError`, distingint entre `OutOfRange` i `DivisionByZero`.
- `parse_text`: analitza nombres decimals i admet un signe opcional; els tipus sense signe rebutgen el signe negatiu, i els espais en blanc ASCII inicials i finals s'ignoren.
- `ExtIntError`: `InvalidInput` (text no vàlid), `OutOfRange` (fora de rang), `DivisionByZero`, `InvalidShift` i `BufferTooSmall` (búfer de destinació massa petit).
- `encode_be` / `decode_be`: codificació i descodificació d'octets en ordre big-endian de mida fixa; una longitud incorrecta retorna un error.
- `encode_memcmp` / `decode_memcmp`: codificació big-endian que conserva l'ordre, reutilitzable en casos com les claus d'índex.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: conversions entre amplades; un desbordament retorna `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: tipus concrets.

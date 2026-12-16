# anydb_int

Az anydb motor által megosztott, szabályozott szélességű egész szám mag.

Lefedi az `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` és `u128` típusokat. Minden művelet ellenőrzött: a túlfolyás, a nullával való osztás és a hibás eltolás mindegyike eltérő hibát ad vissza.

A csomagolt típusnevek a bites szélességet követik; az `Int16` egy 16 bites előjeles egész szám. A SQL dialektusokban az `int2`, `int4` és `int8` a bájt szám alapján kap nevet, ami eltér ettől a modulból bites szélességi elnevezéstől — a rétegek közötti leképezésnél ezt a különbséget szem előtt kell tartani.

Külső futásidő-függőség nincsen; `#![no_std]`-val van buildelve. A tizedes formázás stack-en lévő puffert használ, a kimeneti célt a hívó határozza meg.

## Használat

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // A túlfolyás None-t ad vissza; a try_* megőrzi a konkrét okot.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A bináris kódolás-bontás szabályozott szélességű big-endian formátumot használ.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // A tizedes szöveg a Display interfész révén jelenik meg, alaphelyzetben egy stack buffer újrahasznosításával.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: ellenőrzött aritmetikai műveletek, bitműveletek, eltolások, valamint szöveges/bináris kódolás-bontás, megosztva mind a tíz szélesség között.
- `checked_*`: túlfolyás vagy nullával való osztás esetén `None`-t ad vissza, összhangban a szabványos könyvtárral.
- `try_*`: az összeadás, kivonás, szorzás, osztás és a maradékoperáció `ExtIntError`-t ad vissza, megkülönböztetve az `OutOfRange`-t a `DivisionByZero`-tól.
- `parse_text`: tizedes elemzés opcionális előjellel; az előjel nélküli típusok elutasítják a mínuszt, az eleji és záró ASCII szóközöket pedig figyelmen kívül hagyja.
- `ExtIntError`: `InvalidInput` (hibás szöveg), `OutOfRange` (tartományon kívül), `DivisionByZero`, `InvalidShift` és `BufferTooSmall` (a célbuffer túl kicsi).
- `encode_be` / `decode_be`: szabályozott szélességű big-endian bájt kódolás-bontás; a hossz eltérés hibat ad vissza.
- `encode_memcmp` / `decode_memcmp`: sorrendet megőrző big-endian kódolás, újrafelhasználható indexkulcsok és hasonló használati esetek esetén.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: szélességek közti konverziók; tartományon kívüli érték esetén `OutOfRange`-t ad vissza.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrét típusok.

# anydb_int

Jadro pevných celočíselných typov spoločné pre engin anydb.

Zahŕňa `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Všetky operácie sa kontrolujú: prekročenie rozsahu, delenie nulou a neplatné posuny každý vracajú odlišnú chybu.

Názvy obalových typov zodpovedajú počtu bitov; `Int16` je 16-bitové znamienkové celé číslo. V SQL dialektoch sa `int2`, `int4` a `int8` označujú podľa počtu bajtov, čo sa líši od označovania podľa počtu bitov v tomto module — pri mapovaní medzi vrstvami na tento rozdiel pamätajte.

Žiadne externé závislosti v čase spustenia; vytvorené s `#![no_std]`. Formátovanie desatinných čísel používa zásobníkový buffer a cieľ výstupu si zvolí volajúci.

## Použitie

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Prekročenie rozsahu vracia None; try_* zachováva konkrétnu príčinu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binárne kódovanie/dekódovanie používa pevnú šírku a veľký-endián.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desatinný text sa generuje cez Display, pričom sa pod ním opätovne používa zásobníkový buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: kontrolovaná aritmetika, bitové operácie, posuny a textové/binárne kódovanie/dekódovanie spoločné pre všetkých desať šírok.
- `checked_*`: v prípade prekročenia rozsahu alebo delenia nulou vracia `None`, v súlade so štandardnou knižnicou.
- `try_*`: sčítanie, odčítanie, násobenie, delenie a zvyšok vracajú `ExtIntError`, pričom rozlišujú `OutOfRange` od `DivisionByZero`.
- `parse_text`: desatinné parsovanie s voliteľným znamienkom; bezznamienkové typy odmietajú mínus a vedľajšie ASCII medzery na začiatku aj na konci sa ignorujú.
- `ExtIntError`: `InvalidInput` (nesprávne formátovaný text), `OutOfRange` (mimo rozsahu), `DivisionByZero`, `InvalidShift` a `BufferTooSmall` (cieľový buffer je príliš malý).
- `encode_be` / `decode_be`: kódovanie/dekódovanie bajtov v pevnej šírke a veľkom-endiáne; nesúlad dĺžok vracia chybu.
- `encode_memcmp` / `decode_memcmp`: kódovanie v veľkom-endiáne zachovávajúce poradie, použiteľné pre indexové kľúče a podobné prípady.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverzie medzi šírkami; v prípade mimo rozsahu vracia `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrétne typy.

# anydb_int

Jadro pevných celočíselných typov spoločné pre všetky enginy anydb.

Pokrýva `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Všetky operácie obsahujú kontroly: prekročenie rozsahu, delenie nulou a neplatné posuny vracajú jednoznačnú chybu.

Názvy obalových typov sa odvodzujú podľa bitovej šírky; `Int16` predstavuje 16-bitové číslo so znamienkom. Typy `int2`, `int4` a `int8` v SQL dialektoch sú pomenované podľa počtu bajtov a líšia sa od bitovo orientovaného názvoslovia tohto modulu; pri mapovaní medzi vrstvami je potrebné rozlišovať medzi nimi.

Nevyžaduje žiadne externé závislosti počas behu a používa `#![no_std]`. Desiatkové formátovanie využíva zásobníkový buffer a cieľ výstupu určuje volajúci.

## Použitie

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pri prekročení rozsahu sa vracia `None`; funkcie `try_*` zachovávajú konkrétnu príčinu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binárne kódovanie a dekódovanie používajú pevnú veľkosť a veľký-endián.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desiatkový text sa vypisuje cez `Display`, pričom spodná vrstva opätovne využíva zásobníkový buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Rozhrania

- `ExtInt`: kontrolované aritmetické operácie, bitové operácie, posuny, textové a binárne kódovanie a dekódovanie pre všetkých desať šírok.
- `checked_*`: pri prekročení rozsahu alebo delení nulou vracajú `None`, rovnako ako štandardná knižnica.
- `try_*`: sčítanie, odčítanie, násobenie, delenie a zvyšok vracajú `ExtIntError` s rozlíšením medzi `OutOfRange` a `DivisionByZero`.
- `parse_text`: desiatkové parsovanie s podporou voliteľného znamienka plus alebo mínus; bezznamienkové typy odmietajú mínus a úvodné i koncové ASCII medzery sa ignorujú.
- `ExtIntError`: `InvalidInput` (neplatný text), `OutOfRange` (prekročenie rozsahu), `DivisionByZero`, `InvalidShift` a `BufferTooSmall` (nedostatočný cieľový buffer).
- `encode_be` / `decode_be`: kódovanie a dekódovanie bajtov v pevnej veľkosti a veľkom-endiáne; nesúlad dĺžky vracia chybu.
- `encode_memcmp` / `decode_memcmp`: poradie zachovávajúce kódovanie v veľkom-endiáne, určené na opätovné použitie napríklad pri indexových kľúčoch.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konverzie medzi rôznymi šírkami; prekročenie rozsahu vracia `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrétne typy.

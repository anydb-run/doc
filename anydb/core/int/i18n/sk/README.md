# anydb_int

Jadro celočíselných hodnôt pevnej šírky zdieľané enginom anydb.

Zahŕňa `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` a `u128`. Všetky operácie sa kontrolujú: prekročenie rozsahu, delenie nulou a neplatný posun vracajú rôzne chyby.

Názvy obalových typov sa odvodzujú od bitovej šírky; `Int16` predstavuje 16-bitové znamienkové celé číslo. V SQL dialektoch sa `int2`, `int4` a `int8` pomenúvajú podľa počtu bajtov, čo sa líši od bitovo orientovaného názvoslovia tohto modulu — pri mapovaní medzi vrstvami treba na tento rozdiel dbať.

Neobsahuje žiadne externé závislosti v čase spustenia; kompiluje sa pomocou `#![no_std]`. Desiatkové formátovanie využíva zásobníkový buffer a cieľ výstupu určuje volajúci.

## Použitie

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pri prekročení rozsahu vracia None; try_* zachováva konkrétnu príčinu chyby.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binárne kódovanie a dekódovanie používajú pevnú šírku vo formáte big-endian.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desiatkový text sa výstupuje cez Display a v pozadí sa opakovane využíva zásobníkový buffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Skúšané aritmetické operácie, bitové operácie, posuny a textové/binárne kódovanie a dekódovanie pre všetkých desať šírok.
- `checked_*`: Pri prekročení rozsahu alebo delení nulou vracia `None`, rovnako ako štandardná knižnica.
- `try_*`: Sčítanie, odčítanie, násobenie, delenie a zvyšok vracajú `ExtIntError` a rozlišujú `OutOfRange` a `DivisionByZero`.
- `parse_text`: Desiatkové parsovanie s podporou voliteľného znamienka; bezznamienkové typy odmietnu mínus a úvodné i koncové ASCII medzery sa ignorujú.
- `ExtIntError`: `InvalidInput` (nesprávne formátovaný text), `OutOfRange` (mimo rozsahu), `DivisionByZero` (delenie nulou), `InvalidShift` (neplatný posun) a `BufferTooSmall` (cíľový buffer je príliš malý).
- `encode_be` / `decode_be`: Kódovanie a dekódovanie pevných bajtov vo formáte big-endian; pri nesúladnej dĺžke vracajú chybu.
- `encode_memcmp` / `decode_memcmp`: Big-endiánové kódovanie zachovávajúce poradie, ktoré možno opätovne použiť pri indexovacích kľúčoch a podobne.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Preklady medzi rôznymi šírkami; pri prekročení rozsahu vracajú `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrétne typy.

# anydb_int

Az anydb motor által megosztott, rögzített szélességű egész számok magja.

Az `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` és `u128` típusokat fogja magában. Minden művelet ellenőrzött: a túlcsordulás, a nullával történő osztás és az érvénytelen biteltolás külön-külön, eltérő hibát eredményez.

A csomagolótípusok neve a bitméret alapján készül; az `Int16` 16 bites előjeles egész számot jelöl. Az SQL-dialektusokban az `int2`, `int4` és `int8` a bájtszám alapján kap nevet, eltérően a jelen modul bitméret-alapú névadási módjától – ezt a különbséget érdemes figyelembe venni a rétegek közötti leképezéskor.

Nincs külső futásidejű függősége; `#![no_std]` mellett építhető. A tízes számrendszerű formázás veremalapú pufferrel dolgozik, a kimeneti célt pedig a hívó fél határozza meg.

## Használat

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Túlcsordulás esetén `None` kerül visszaadásra; a `try_*` funkciók megőrzik a konkrét hiba okát.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A bináris kódolás és dekódálás rögzített szélességű, big-endian formátumot használ.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // A tízes számrendszerű szöveg a `Display` segítségével kerül kimenetre, alul pedig a veremalapú puffer újrahasznosításra kerül.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: mind a tíz mérethez elérhető ellenőrzött számtani műveletek, bitműveletek, biteltolás, valamint szöveges és bináris kódolás és dekódolás.
- `checked_*`: túlcsordulás vagy nullával történő osztás esetén `None` kerül visszaadásra, a standard könyvtár viselkedésének megfelelően.
- `try_*`: az összeadás, kivonás, szorzás, osztás és maradékosztás `ExtIntError` hibát ad vissza, megkülönböztetve az `OutOfRange` és a `DivisionByZero` eseteket.
- `parse_text`: tízes számrendszerű beolvasás, amely támogatja az opcionális előjelet; az előjel nélküli típusok elutasítják a mínuszjelet, a szöveg elején és végén található ASCII-fehérek pedig figyelmen kívül maradnak.
- `ExtIntError`: `InvalidInput` (hibás formátumú szöveg), `OutOfRange` (tartományon kívüli érték), `DivisionByZero` (nullával történő osztás), `InvalidShift` (érvénytelen biteltolás) és `BufferTooSmall` (túl kicsi célbuffer).
- `encode_be` / `decode_be`: rögzített szélességű, big-endian bájtkódolás és -dekódolás; a hossz egyeztetlensége esetén hiba kerül visszaadásra.
- `encode_memcmp` / `decode_memcmp`: sorrendet megőrző big-endian kódolás, amely indexkulcsok és hasonló esetek esetén is újrahasznosítható.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: méretek közötti konverzió; túlcsordulás esetén `OutOfRange` hiba kerül visszaadásra.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrét típusok.

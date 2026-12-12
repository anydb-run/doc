# anydb_int

Az anydb motor által megosztott, rögzített szélességű egész számok magja.

Lefedezze az `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` és `u128` típusokat. Minden művelet ellenőrzött: a túlcsordulás, a nullával való osztás és az érvénytelen biteltolás egyértelmű hibát ad vissza.

A csomagoló típusok neve a bitméret alapján készül: az `Int16` egy 16 bites előjeles szám. Az SQL-dialektusokban az `int2`, `int4` és `int8` a bájtok száma szerint kapott nevet, ami eltér a modul bitméret-alapú elnevezésétől; a rétegek közötti leképezéskor figyelni kell a különbségre.

Nincs külső futásidejű függősége, a `#![no_std]` attribútumot használja. A tízes számrendszerű formázáshoz veremalapú puffer szolgál, a kimeneti célt a hívó fél határozza meg.

## Használat

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Túlcsordulás esetén `None` adódik; a `try_*` funkciók megőrzik a konkrét hibát.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // A bináris kódolás és dekódolás rögzített szélességű, nagy végű formátumot használ.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // A tízes számrendszerű szöveg a `Display` implementáción keresztül kerül kimenetre, az alacsonyabb réteg ugyanazt a veremalapú puffert használja.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfészek

- `ExtInt`: tíz különböző szélességhez közös ellenőrzött műveleteket, bitműveleteket, biteltolást, valamint szöveges és bináris kódolást és dekódolást biztosít.
- `checked_*`: túlcsordulás vagy nullával való osztás esetén `None` adódik, a standard könyvtárral megegyezően.
- `try_*`: az összeadás, kivonás, szorzás, osztás és maradékképzés `ExtIntError` értéket ad vissza, megkülönböztetve az `OutOfRange` és a `DivisionByZero` hibákat.
- `parse_text`: tízes számrendszerű elemzés, opcionális előjellel; az előjeles nélküli típusok elutasítják a mínuszjelet, a szöveg eleji és végi ASCII-szóközöket figyelmen kívül hagyja.
- `ExtIntError`: `InvalidInput` (érvénytelen szöveg), `OutOfRange` (határon túli érték), `DivisionByZero` (nullával való osztás), `InvalidShift` (érvénytelen biteltolás) és `BufferTooSmall` (túl kicsi célbuffer).
- `encode_be` / `decode_be`: rögzített szélességű, nagy végű bájtformátumú kódolás és dekódolás; a hossz eltérése esetén hiba adódik.
- `encode_memcmp` / `decode_memcmp`: sorrendet megőrző nagy végű kódolás, amely például indexkulcsok esetén is újrafelhasználható.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: különböző szélességű értékek közötti konverzió; a határon túli érték esetén `OutOfRange` adódik.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrét típusok.

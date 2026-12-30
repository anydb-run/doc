# anydb_int

Fikso pločio sveikųjų skaičių branduolys, bendrinamas anydb variklio.

Apima `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ir `u128`. Visos operacijos tikrinamos: perpildymas, dalyba iš nulio ir negalimas poslinkis grąžina skirtingas klaidas.

Įpakavimo tipų pavadinimai nurodomi bitų pločiu; `Int16` žymi 16 bitų žymėtą sveikąjį skaičių. SQL dialekto terminais `int2`, `int4` ir `int8` pavadinimai grindžiami baitų skaičiumi, skirtingai nuo šio modulio bitų pločio pavadinimo būdo — atliekant žemėlapiavimą tarp sluoksnių į šį skirtumą reikėtų atkreipti dėmesį.

Nėra išorinių paleidimo laiko priklausomybių; kuriama naudojant `#![no_std]`. Dešimtainiam formatavimui naudojamas krūvos buferis, o išvesties paskirtį nurodo kviečiantysis kodas.

## Naudojimas

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Perplūdimu grąžinamas `None`; try_* išsaugo konkrečią klaidos priežastį.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Dvinarė kodavimas / dekodavimas naudoja fikso pločio didžiojo galo formatą.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dešimtainis tekstas išvedamas per Display, apatiniame lygmenyje pakartotinai naudojamas krūvos buferis.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: bendros visoms dešimčiai pločių tikrinamos aritmetinės operacijos, bitų operacijos, poslinkiai, taip pat teksto ir dvinarės kodavimas bei dekodavimas.
- `checked_*`: perplūdimu arba dalyba iš nulio atveju grąžinamas `None`, kaip ir standartinėje bibliotekoje.
- `try_*`: sudėjimas, atimtis, daugyba, dalyba ir likutis grąžina `ExtIntError`, atskiriant `OutOfRange` nuo `DivisionByZero`.
- `parse_text`: dešimtainis analizavimas, palaikantis neprivalomą ženklą; neneigiami tipai atmeta minuso ženklą, o pradžios ir pabaigos ASCII tarpai ignoruojami.
- `ExtIntError`: `InvalidInput` (netinkamo formato tekstas), `OutOfRange` (už diapazono ribų), `DivisionByZero` (dalyba iš nulio), `InvalidShift` (negalimas poslinkis) ir `BufferTooSmall` (per mažas tikslinis buferis).
- `encode_be` / `decode_be`: fikso pločio didžiojo galo baitų kodavimas / dekodavimas; nesutampant ilgiui grąžinama klaida.
- `encode_memcmp` / `decode_memcmp`: didžiojo galo kodavimas, išsaugantis tvarką; gali būti pakartotinai naudojamas indeksų raktams ir panašioms situacijoms.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konvertavimas tarp skirtingų pločių; peržengus diapazoną grąžinamas `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretūs tipai.

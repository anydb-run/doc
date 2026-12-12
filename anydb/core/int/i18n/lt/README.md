# anydb_int

Bendras „anydb" variklio fiksuoto pločio sveikųjų skaičių branduolys.

Apima `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Visos operacijos vykdomos tikrinant: perpildymas, dalyba iš nulio ir neteisėtas poslinkis atitinkamai grąžina aiškią klaidą.

Pakuotės tipų pavadinimai grindžiami bitų pločiu: `Int16` – 16 bitų ženkintasis skaičius. SQL dialektuose `int2`, `int4`, `int8` pavadinimai grindžiami baitų skaičiumi, todėl skiriasi nuo šio modulio bitų pločio pavadinimų – atliekant tarp sluoksnių atitikimą verta tai atskirti.

Nėra išorinių paleidimo laiko priklausomybių, naudojamas `#![no_std]`. Dešimtainis formatavimas naudoja krūvinį buferį, o išvesties tašką nustato kviečiantysis kodas.

## Naudojimas

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Perpildymo atveju grąžinama None; try_* išsaugo konkrečią priežastį.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Dvinarė kodavimas ir dekodavimas – fiksuoto pločio didysis endianas.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dešimtainis tekstas išvedamas per Display, o apatinis lygis pakartotinai naudoja krūvinį buferį.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Sąsajos

- `ExtInt`: bendra visoms dešimties pločių operacijoms su tikrinimu, bitų operacijoms, poslinkiams, teksto ir dvinarės kodavimo bei dekodavimo.
- `checked_*`: perpildymo arba dalybos iš nulio atveju grąžinama `None`, kaip ir standartinėje bibliotekoje.
- `try_*`: sudėjimas, atimtis, daugyba, dalyba ir likutis grąžina `ExtIntError`, atskiriant `OutOfRange` nuo `DivisionByZero`.
- `parse_text`: dešimtainio skaičiaus analizė, palaikanti neprivalomą pliuso ar minuso ženklą; neneigiami tipai atmeta minuso ženklą, o pradžios ir pabaigos ASCII tarpai ignoruojami.
- `ExtIntError`: `InvalidInput` (netinkamas tekstas), `OutOfRange` (peržengta riba), `DivisionByZero`, `InvalidShift` ir `BufferTooSmall` (taikomojo buferio nepakanka).
- `encode_be` / `decode_be`: fiksuoto pločio didžiojo endiano baitų kodavimas ir dekodavimas; nesutampantis ilgis grąžina klaidą.
- `encode_memcmp` / `decode_memcmp`: tvarką išsaugantis didžiojo endiano kodavimas, skirtas pakartotiniam naudojimui indeksų raktams ir panašioms situacijoms.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konvertavimas tarp skirtingo pločio tipų; peržengus ribą grąžinama `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretūs tipai.

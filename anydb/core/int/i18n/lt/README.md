# anydb_int

Fiksuoto pločio sveikųjų skaičių branduolys, bendrinamas anydb variklio.

Apima `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` ir `u128`. Visos operacijos yra tikrinamos: per didelis skaičius, dalyba iš nulio ir netinkami poslinkiai kiekvienas grąžina atskirą klaidą.

Apvalkalo tipų pavadinimai atitinka bitų plotį; `Int16` yra 16 bitų žymėtasis sveikasis skaičius. SQL dialektuose `int2`, `int4` ir `int8` pavadinami pagal baitų skaičių, o tai skiriasi nuo šio modulio bitų pločio pavadinimo – žadant duomenis tarp sluoksnių, turėkite omenyje šį skirtumą.

Nėra išorinių veikimo laikotarpo priklausomybių; sukurtas naudojant `#![no_std]`. Dešimtainis formatavimas naudoja krūvinio buferį, o išvesties tikslingą vietą pasirenka kviečiantysis.

## Naudojimas

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Per didelis skaičius grąžina None; try_* išlaiko konkrečią priežastį.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Dvinis kodavimas ir dekodavimas naudoja fiksuoto pločio didžiąją pabaigą.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dešimtainis tekstas išvedamas per Display, iš esmės naudojant krūvinio buferį.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: tikrinama aritmetika, bitų operacijos, poslinkiai ir teksto/dvinio kodavimo bei dekodavimo funkcijos, bendros visoms dešimčiai pločių.
- `checked_*`: per didelio skaičiaus ar dalybos iš nulio atveju grąžina `None`, atitinkantį standartinę biblioteką.
- `try_*`: sudėjimas, atimtis, daugyba, dalyba ir liekana grąžina `ExtIntError`, atskirdami `OutOfRange` nuo `DivisionByZero`.
- `parse_text`: dešimtainio skaičiaus analizavimas su neprivalomu ženklu; neneigiami tipai atmeta minuso ženklą, o priekinės ir galutinės ASCII tarpinės simboliai ignoruojami.
- `ExtIntError`: `InvalidInput` (netinkamas tekstas), `OutOfRange` (už diapazono ribų), `DivisionByZero`, `InvalidShift` ir `BufferTooSmall` (per mažas tikslinis buferis).
- `encode_be` / `decode_be`: fiksuoto pločio didžiosios pabaigos baitų kodavimas ir dekodavimas; ilgio neatitikimas grąžina klaidą.
- `encode_memcmp` / `decode_memcmp`: didžiosios pabaigos kodavimas, išsaugantis tvarką, tinkamas indeksų raktams ir panašiems atvejams.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konvertavimas tarp skirtingų pločių; už diapazono ribų grąžina `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkretūs tipai.

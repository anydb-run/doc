# anydb_int

Fiksas platuma veselu skaitļu kodols, ko koplieto anydb dzinējs.

Aptver `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` un `u128`. Visas operācijas tiek pārbaudītas: pārplūdums, dalīšana ar nulli un nederīga bitu pārvietošana katrs atgriež atšķirīgu kļūdu.

Ietvēra tipu nosaukumi tiek veidoti pēc bitu platuma; `Int16` apzīmē 16 bitu zīmīgu veselu skaitli. SQL dialektos `int2`, `int4` un `int8` tiek nosaukti pēc baitu skaita, atšķirībā no šī moduļa bitu platumu nosaukšanas — šī atšķirība jāņem vērā, veidojot sasaistes starp slāņiem.

Nav ārēju izpildlaika atkarību; tiek kompilēts ar `#![no_std]`. Desmitnieka formatēšanai tiek izmantots steka buferis, un izvades mērķi norāda izsaukējs.

## Lietošana

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pārplūšanas gadījumā atgriež None; try_* saglabā konkrēto kļūdas iemeslu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binārā kodēšana/dekodēšana izmanto fiksas platuma lielā gala formātu.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desmitnieka teksts tiek izvadīts, izmantojot Display, apakšslānī atkārtoti izmantojot steka buferi.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: visām desmit platībām kopīgas aritmētiskās operācijas ar pārbaudēm, bitu operācijas, bitu pārvietošanas operācijas, kā arī teksta un binārās kodēšanas un dekodēšanas funkcijas.
- `checked_*`: pārplūšanas vai dalīšanas ar nulli gadījumā atgriež `None`, saskaņā ar standarta bibliotēkas darbību.
- `try_*`: saskaitīšana, atņemšana, reizināšana, dalīšana un atlikuma noteikšana atgriež `ExtIntError`, nošķirot `OutOfRange` un `DivisionByZero`.
- `parse_text`: desmitnieka parsēšana ar atbalstu opcionālam zīmju simbolam; nezīmīgiem tipiem negatīvā zīme tiek noraidīta, bet sākuma un beigās esošie ASCII tukšie simboli tiek ignorēti.
- `ExtIntError`: `InvalidInput` (nepareiza teksta formāta), `OutOfRange` (ārpus diapazona), `DivisionByZero` (dalīšana ar nulli), `InvalidShift` (nederīga bitu pārvietošana) un `BufferTooSmall` (mērķa buferis ir par mazu).
- `encode_be` / `decode_be`: fiksas platuma lielā gala baitu kodēšana/dekodēšana; garuma neatbilstības gadījumā tiek atgriezta kļūda.
- `encode_memcmp` / `decode_memcmp`: secību saglabājoša lielā gala kodēšana, ko var atkārtoti izmantot indeksu atslēgām un līdzīgiem scenārijiem.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pārvērtības starp dažādiem platumiem; ārpus diapazona gadījumā atgriež `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrēti tipi.

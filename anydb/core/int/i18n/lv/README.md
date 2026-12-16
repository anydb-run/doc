# anydb_int

Fiksēta izmēra veselo skaitļu kodols, ko kopīgi izmanto anydb dzinējs.

Apliek `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` un `u128`. Visas operācijas tiek pārbaudītas: pārplūšana, dalīšana ar nulli un nederīgi nobīdes darbi katrs atgriež atsevišķu kļūdu.

Apvalka tipu nosaukumi seko bitu skaitam; `Int16` ir 16 bitu zīmēts vesels skaitlis. SQL dialektos `int2`, `int4` un `int8` tiek nosaukti pēc baitu skaita, kas atšķiras no šī moduļa bitu plata nosaukumu sistēmas — pārrakstot sasaistes starp slāņiem, ņemiet vērā šo atšķirību.

Nulles ārējās izpildlaika atkarības; izveidots ar `#![no_std]`. Desmitnieka formatēšanai tiek izmantots steka buferis, un izvades vietu izvēlas izsaukējs.

## Izmantošana

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pārplūšanas gadījumā atgriež None; try_* saglabā konkrēto iemeslu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binārā kodēšana/dekodēšana izmanto fiksēta izmēra lielo gala kārtību.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desmitnieka teksts tiek izvadīts, izmantojot Display, apakšā atkārtoti izmantojot steka buferi.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: pārbaudīta aritmētika, bitu operācijas, nobīdes un teksta/binārās kodēšanas/dekodēšanas funkcijas, kas kopīgas visiem desmit izmēriem.
- `checked_*`: pārplūšanas vai dalīšanas ar nulli gadījumā atgriež `None`, saskaņā ar standarta bibliotēku.
- `try_*`: saskaitīšana, atņemšana, reizināšana, dalīšana un atlikums atgriež `ExtIntError`, nošķirot `OutOfRange` no `DivisionByZero`.
- `parse_text`: desmitnieka skaitļu parsēšana ar opcionālu zīmi; nenzīmēti tipi noraida mīnusa zīmi, un sākuma/beigu ASCII tukšās zīmes tiek ignorētas.
- `ExtIntError`: `InvalidInput` (nepareizi formatēts teksts), `OutOfRange` (ārpus diapazona), `DivisionByZero`, `InvalidShift` un `BufferTooSmall` (izvades buferis ir par mazu).
- `encode_be` / `decode_be`: fiksēta izmēra lielo gala kārtību baitu kodēšana/dekodēšana; garuma neatbilstība atgriež kļūdu.
- `encode_memcmp` / `decode_memcmp`: kārtību saglabājoša lielo gala kārtību kodēšana, ko var atkārtoti izmantot indeksu atslēgām un līdzīgiem lietojumiem.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: konversijas starp dažādiem izmēriem; ārpus diapazona atgriež `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrēti tipi.

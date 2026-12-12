# anydb_int

Visiem anydb dzinējiem kopīgs fiksēta izmēra veselo skaitļu kodols.

Pārklāj `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` un `u128`. Visas operācijas veic ar pārbaudēm: pārplūdums, dalīšana ar nulli un nelikumīga bitu pārvietošana atgriež skaidru kļūdu.

Iepakojuma tipu nosaukumi tiek veidoti pēc bitu platuma: `Int16` ir 16 bitu zīmēts skaitlis. SQL dialektu `int2`, `int4` un `int8` nosaukumi norāda baitu skaitu un atšķiras no šā moduļa bitu platumam atbilstošajiem nosaukumiem, tāpēc, veidojot sasaistes starp slāņiem, tās jānošķir.

Nav ārēju izpildlaika atkarību; tiek izmantots `#![no_std]`. Desmitnieka formatēšanai izmanto kaudzes buferi, bet izvades vietu nosaka izsaukējs.

## Lietošana

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Pārplūšanas gadījumā tiek atgriezts None; try_* saglabā konkrēto iemeslu.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binārā kodēšana un dekodēšana izmanto fiksēta izmēra lielo endiānu.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Desmitnieka teksts tiek izvadīts, izmantojot Display; apakšslānis atkārtoti izmanto kaudzes buferi.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Saskarnes

- `ExtInt`: desmitu izmēru kopīgās pārbaudes operācijas, bitu operācijas, bitu pārvietošana, kā arī teksta un binārās kodēšanas un dekodēšanas funkcijas.
- `checked_*`: pārplūšanas vai dalīšanas ar nulli gadījumā atgriež `None`, tāpat kā standarta bibliotēka.
- `try_*`: saskaitīšana, atņemšana, reizināšana, dalīšana un atlikuma noteikšana atgriež `ExtIntError`, nošķirot `OutOfRange` un `DivisionByZero`.
- `parse_text`: desmitnieka teksta parsēšana ar iespējamu plusa vai mīnusa zīmi; bezzīmju tipiem mīnusa zīme tiek noraidīta, bet sākuma un beigās esošie ASCII tukšie simboli tiek ignorēti.
- `ExtIntError`: `InvalidInput` (nelikumīgs teksts), `OutOfRange` (vērtība ārpus diapazona), `DivisionByZero` (dalīšana ar nulli), `InvalidShift` (nelikumīga bitu pārvietošana) un `BufferTooSmall` (mērķa buferis ir par mazu).
- `encode_be` / `decode_be`: fiksēta izmēra lielo endiānu baitu kodēšana un dekodēšana; neatbilstošs garums izraisa kļūdu.
- `encode_memcmp` / `decode_memcmp`: secību saglabājoša lielo endiānu kodēšana, kas paredzēta atkārtotai izmantošanai, piemēram, indeksu atslēgu gadījumos.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: pārvērtības starp dažāda izmēra tipiem; vērtībai ārpus diapazona tiek atgriezts `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrētie tipi.

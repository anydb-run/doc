# vacuum_filter

Dynamisk Vacuum Filter, med støtte for skrive-, forespørsels- og slettingstak under høy belastning, ment for `no_std`- og portabel vektoriseringsbruk.

Basert på Alternate Range-adressering og symmetrisk involutiv avbildning fra Wang & Zhou (VLDB), som sikrer høy slottutnyttelse samtidig som lokaliteten bevares. Når evikteringskjeden overskrides, tilbakestilles alle erstattninger i omvendt rekkefølge, og `Error::Full` returneres for å sikre at skrevne nøkler ikke tapes.

Tilbyr `Vf8` og `Vf16` med ulike fingeravtryksbredder, begge med innebygd vektortotmatching-kjerne helt uten `unsafe`; i `no_std`-miljøer benyttes automatisk målplattformens baslinjebakende.

${ ./bench.md }

## Bruk

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Fjerner én nøkkel; øvrige skrevne nøkler forblir nåbare.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batch-forespørsler gjenbruker forhånds-hasjerte verdier og benytter vekslende vektormatching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduserer falske treff; grensesnittet er symmetrisk med Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Grensesnitt

`Vf8` og `Vf16` eksponerer symmetriske metodesamlinger:

- `with_capacity(item_n)`: Allokerer tottmassen etter målkapasitet, håndterer automatisk tom kapasitet og svært lave kapasitetsgrenser.
- `insert_hash(hash)` / `insert_key(key)`: Skriver forhånds-hasjert verdi eller rå nøkkel; ved evikteringsgrense utføres full tilbakespoling og `Error::Full` returneres.
- `contains_hash(hash)` / `contains_key(key)`: Sammenligner fingeravtryksslott i primær- og reservetott parallelt.
- `contains_batch(hash_li, out)`: Batch-forespørsel basert på felles prefiks mellom inngangs- og utgangsslice.
- `delete_hash(hash)` / `delete_key(key)`: Fjerner ett samsvarende fingeravtrykkeksemplar, returnerer om slettingen lyktes.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Leser gjeldende tilstand og minneforbruk for fingeravtrykkslagring.
- `clear()`: Tømmer alle slott og beholder allokerert minne.

## Feiltyper

- `Error::Full`: Evikteringsgrensen er nådd og videre insetting er umulig; all tilbakespoling er fullført.
- `Error::CapacityOverflow`: Kapasitetsberegning overskrider adresserbart minnerom.

## Egenskaper og avhengigheter

`std`-egenskapen er aktiv som standard for å skru på kjørertidens vektorinstruktdistribusjon; når standard-egenskapene skrus av, berer bare av `alloc`.

- [ihash](https://crates.io/crates/ihash): Hasjberegning for rå nøkler.
- [fearless_simd](https://crates.io/crates/fearless_simd): Sikker, portabel vektormatching.

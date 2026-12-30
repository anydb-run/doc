# vacuum_filter

Dynamisk Vacuum Filter, støttar skriving, spørring og sletting under høg last, retta mot `no_std` og portabel vektorisering.

Basert på Alternate Range-adressing og symmetrisk involutiv avbilding frå Wang & Zhou (VLDB), støttar høg slotutnytting medan lokalitet er bevart. Når evikjerkjeda går utover grensa, tilbakerullar han alle erstatningar i omvendt rekkjefølgje og returnerer `Error::Full`, og sikrar at skrivne nøkkelar ikkje går tapt.

Tilbyr `Vf8` og `Vf16` med ulike fingarpelsbreiddar; begge inneber ein vektorisert boks-matching-kjerne utan `unsafe`. I `no_std`-miljø blir basisbackend for målplattformen brukt automatisk.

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

  // Slettar ein nøkkel; resten av skrivne nøklar forblir nåbare.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batch-spørring rebrukar forhånds-hasja verdiar og brukar fleta vektor-matching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 senkar falsk-positiv-raten; grensesnittet er symmetrisk med Vf8.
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

`Vf8` og `Vf16` legg fram symmetriske metadesett:

- `with_capacity(item_n)`: Allokerer boksarrayen etter målkapasitet og handterer automatisk tom kapasitet og ekstremt låge kapasitetsgrenser.
- `insert_hash(hash)` / `insert_key(key)`: Skriv inn ein forhånds-hasja verdi eller opphavleg nøkkel; ved evikjergrense tilbakerullar han fullstendig og returnerer `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: Parallell matching av fingarpelsluter i hovudboksen og reserveboksen.
- `contains_batch(hash_li, out)`: Batch-spørring basert på felles prefiks for innslags- og utslagssegment.
- `delete_hash(hash)` / `delete_key(key)`: Fjernar ein samsvarande fingarpelkopie og returnerer om slettinga var vellukka.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Les ut gjeldande tilstand og kostnad for fingarpelopplagring.
- `clear()`: Tømmar alle luter og held på allokeren minne.

## Feiltypar

- `Error::Full`: Evikjergrensa er nådd og insetting kan ikkje halde fram; heil tilbakerulling er fullført.
- `Error::CapacityOverflow`: Kapasitetsutrekninga går utover adresserbart minneområde.

## Eigenskapar og avhengigheiter

`std`-eigenskapen er aktivert som standard for å slå på køyretidspeldt vektorinstruksjonsfordeiling; når standardeigenskapane er stengde er den einaste avhengigheita `alloc`.

- [ihash](https://crates.io/crates/ihash): Hashutrekning for opphavlege nøklar.
- [fearless_simd](https://crates.io/crates/fearless_simd): Trygg og portabel vektor-matching.

# vacuum_filter

Dynamisk Vacuum Filter, der understøtter høj belastning ved indskrivning, forespørgsler og sletning, designet til `no_std` og portabel vektorisering.

Baseret på Alternate Range-adressering og symmetrisk involutiv afbiling fra Wang & Zhou (VLDB), der understøtter høj slotudnyttelse med bibehold af lokalitet. Overskrides eviktionssædets grænse, ruller alle udskiftninger tilbage i omvendt rækkefølge, og der returneres `Error::Full`, hvormed det sikres, at indskrevne nøgler ikke tabes.

Tilbyder `Vf8` og `Vf16` med forskellige fingeraftryksbredde; begge indeholder en indbygget vektoriseret bucket-matchningskerne med nul `unsafe`. I `no_std`-miljø bruges automatisk målplatformens baseline-backend.

${ ./bench.md }

## Anvendelse

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Fjerner en nøgle; andre indskrevne nøgler forbliver tilgængelige.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batch-forespørgsler genbruger forudberegnede hash-værdier og anvender krydsvist vektor-matching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reducerer falske positivraten; API'et forbliver symmetrisk med Vf8.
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

## API

`Vf8` og `Vf16` tilbyder et symmetrisk sæt metoder:

- `with_capacity(item_n)`: Allokerer bucket-arrays til målkapacitet og håndterer automatisk tom kapacitet og minimal kapacitet som grænsetilfælde.
- `insert_hash(hash)` / `insert_key(key)`: Indskriver forudberegnede hash-værdier eller rå nøgler; overskrides eviktionssædets grænse, udføres fuld rollback, og der returneres `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: Matcher fingeraftryks-slots i primær- og reserve-buckets parallelt.
- `contains_batch(hash_li, out)`: Batch-forespørgsler efter den fælles startdel af input- og output-slices.
- `delete_hash(hash)` / `delete_key(key)`: Fjerner en matchende fingeraftrykskopi og returnerer, om sletningen var vellykket.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Læser nuværende tilstand og fingeraftryk-lagringsomkostninger.
- `clear()`: Rydder alle slots og bevarer allokeret hukommelse.

## Fejltyper

- `Error::Full`: Eviktionssædets grænse er nået, og indskrivning kan ikke fortsætte; fuld rollback er udført.
- `Error::CapacityOverflow`: Kapacitetsberegning overskrider det adresserbare hukommelsesområde.

## Egenskaber og afhængigheder

`std`-egenskaben er aktiveret som standard for at aktivere runtime-dispatch af vektorinstruktioner; deaktiveres standardegenskaberne, kræves kun `alloc`.

- [ihash](https://crates.io/crates/ihash): Hash-beregning af rå nøgler.
- [fearless_simd](https://crates.io/crates/fearless_simd): Sikker og portabel vektor-matching.

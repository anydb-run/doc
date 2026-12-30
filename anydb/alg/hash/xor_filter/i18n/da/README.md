# xor_filter

Statisk Binary Fuse-filter til LSM's SST-partitionsfilterlags.

Ved skrivning hashes nøglerne til `u64` for at oprette tabellen; ved læsning besvares kun "sikkert fraværende" eller "muligvis til stede" — ingen falske negative. 8-bits fingeraftryk giver ca. 9 bits/nøgle ved 1 mio. nøgler, med ca. 0,4% falske positive og 3 mindevendelser pr. forespørgsel.

Ingen afhængighed af `std`, kun `alloc`. Filteret er ikke selvbeskrivende: deskriptor, nøgletal og fingeraftryksarray udgør det hele; magiske tal, header, byte-rækkefølge og kontrolsum håndteres af det ydre SST-sideslot. Læse-siden kan låne fingeraftryk direkte fra cache-blokke uden at dekode hele filteret.

## Præstation

1 mio. nøgler, 100.000 forespørgsler, Apple M2 Max, release-build. Hastighedstabellen er udtrykt som gennemsstrømningskapacitet i mio. operationer pr. sekund — højere er bedre; minde-tabellen: lavere er bedre. Den præhashede sti modtager `u64`-værdier beregnet af det øverste lag; ihash-key-stien starter hashing fra de rå nøgler.

<!-- BENCH:BEGIN -->

![Præstationsjæfning](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementering | Opbygning M nøgler/s | Træffer M forespørgsler/s | Misser M forespørgsler/s |
| --- | ---: | ---: | ---: |
| xor_filter (forhåndshashet) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (cachevisning) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementering | bits/nøgle | Falsk positiv | Minde |
| --- | ---: | ---: | ---: |
| xor_filter (forhåndshashet) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Sammenligning af tværplatform-baseret vektoracceleration

Målt på Apple M2 Max med `cargo +nightly bench -p xor_filter --bench simd` (262144 nøgler, 100.000 forespørgsler; alle resultater for vektor- og skalarveje er fuldstændig identiske):

- `FastLocalBloom` træf: skalar 197,35 M forespørgsler/s, vektor 368,69 M forespørgsler/s, batch 405,07 M forespørgsler/s
- `FastLocalBloom` miss: skalar 72,76 M forespørgsler/s, vektor 379,43 M forespørgsler/s, batch 429,46 M forespørgsler/s
- `Ribbon` 7 bits træf: skalar 22,09 M forespørgsler/s, vektor 93,79 M forespørgsler/s, batch 110,89 M forespørgsler/s
- `Ribbon` 7 bits miss: skalar 22,57 M forespørgsler/s, vektor 93,92 M forespørgsler/s, batch 112,53 M forespørgsler/s
- `Ribbon` 8 bits træf: skalar 26,56 M forespørgsler/s, vektor 175,78 M forespørgsler/s, batch 247,82 M forespørgsler/s
- `Ribbon` 8 bits miss: skalar 26,70 M forespørgsler/s, vektor 175,50 M forespørgsler/s, batch 253,93 M forespørgsler/s
- `Bf8` batch-probe: træf 1046,87 M forespørgsler/s, miss 982,24 M forespørgsler/s

"Præhash" betyder, at input allerede er `ihash::hash64`'s `u64`; filteret udfører kun én bitrotation efter seed og beregner ikke en fuldstændig hash. Sammenlign med `xorf` og `xorfilter-rs` i denne rækkesøjle — alle tre måler kun selve filteret. "ihash key" inkluderer hash-omkostningen pr. nøgle og repræsenterer det end-to-end forbrug fra rå nøglebytes ind i filteret.

Forespørgselsstien har pr. nøgle fast 3 fingeraftrykslæsninger, 3 XOR og én sammenligning — ingen grene. 4-vejs batch-forespørgsel fletter de 12 læsninger sammen og er ca. 10% hurtigere end enkeltvis, når små partitioner ligger i L1.

Ved opbygning nulinitialiseres fingeraftryksarrayet; ubesatte slots forbliver 0, hvilket sparer én fuld array-påfyldning. Ved mislykket opbygning forsøges op til 1000 gange, hvor kun tællearray, slot-besættelsesmarkører og fingeraftryksarray nulstilles — ingen omallokering.

Ved partitionsopbygning: 4K nøgler ≈ 11 bits/nøgle, 32K ≈ 9.75 bits/nøgle, 64K ≈ 9.5 bits/nøgle, 1M ≈ 9.0 bits/nøgle; forespørgselsgennemsstrømningskapacitet er næsten uændret fra 4K til 64K. Ved kontiguere lager kan man gå op til 64K nøgler; ved 4 KiB-slots kan man gå op til 32K nøgler, hvor et 3 KiB probevindue spænder over maks. 2 slots, mens 64K altid spænder over 2 slots.

Sammenligningsobjekter er [xorf 0.13](https://crates.io/crates/xorf) og [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 og `xorfilter-rs` bruger samme kramenavn; `fusefilter` 0.1.0 kan ikke kompileres på den aktuelle nightly; begge er udeladt fra de automatiske benchmarks.

`./bench.sh` kører Criterion, læser `target/criterion`, genererer SVG og erstatter ovenstående tabeller og billeder. Ved uploadfejl behares `i18n/zh/bench.svg` som lokal fil.

## Brug

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

Den samme nøgle skal bruge den samme hash-funktion ved både skrivning og forespørgsel. Nøgletolkens grænseflade bruger fast `ihash::hash64`. Hvis det øverste lag allerede har beregnet hashen, bør man bruge den præhashede grænseflade for at undgå en gentaget hash.

## Grænseflade

### Opbygning

- `Bf8::from_keys(&keys)`: modtager rå nøgler, hasher internt med `ihash::hash64`, sorterer og deduplicerer.
- `Bf8::try_from_hashes(&hash_li)`: modtager hashes i vilkårlig rækkefølge, sorterer og deduplicerer internt — egnet når det øverste lag allerede har beregnet hashene.
- `Bf8::from_sorted_hashes(&hashes)`: kræver strengt stigende rækkefølge, undgår sortering og kopi — egnet til SST-opbygningsfasen hvor hashes allerede er sorterede.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: genopbygger et owned filter fra kallerens deskriptor og fingeraftryk. Kalleren skal først verificere den ydre crc32 og længde.
- `Scratch::with_capacity(key_n)` reserverer genbrugelig midlertidig plads. `from_keys_with`, `try_from_hashes_with` og `from_sorted_hashes_with` genbruger samme midlertidige plads og undgår gentaget allokering af peeling-arrayet pr. partition. Midlertidig plads serialiseres ikke; rene opbygningsarray er ca. 26 B/nøgle, inklusive hashbuffer ca. 34 B/nøgle.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (eller `with_key_count_and_bits`): En blokbaseret Bloom-filter-bygger beregnet til strømmende, éngen-gennem-bygning med 64-bytesjustering; kald af `push_hash` sætter bits direkte uden at cache det komplette hash-array, `finish()` returnerer `None` ved tom input, og `byte_len_for_keys` kan bruges til at estimere antallet af tildelte bytes på forhånd.

### Forespørgsler

- `contains(hash)`: forespørgser en allerede hashet `u64`, hasher ikke igen.
- `contains_key(key)`: forespørgser en rå nøgle, hasher internt med `ihash::hash64`.
- `contains_keys(keys, out)`: batch-forespørgser rå nøgler, hver nøgle hashes kun én gang, 4-vejs flettet.
- `contains_batch(hashes, out)`: batch-forespørgser præhashede værdier, resultat skrives til `out`.
- `contains_batch_vec(hashes)`: batch-forespørgser præhashede værdier, returnerer en nyallokeret `Vec<bool>`.

Batch-grænsefladerne behandler kun det fælles prefix for `keys` og `out`; overskydende indhold forbliver ubeskadet.

### Lån og genopbygning

- `as_ref()`: nul-kopi lån af filteret.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: genopbygger en view fra deskriptor og fingeraftryks-slice i en cache-blok; verificerer kun layout og længde.
- `Filter::from_parts` modtager `Vec`, `Ref::from_parts` modtager en slice; den første ejer fingeraftrykkene, den anden låner dem.
- `desc()` returnerer `Desc`, `fingerprint_li()` returnerer det rå fingeraftryksarray.

`Bf8`, `Bf16`, `Bf32`, `Bf64` er aliase for fire fingeraftryksbredder. Standard er `Bf8`; brug `Bf16` for lavere falsk-positiv-sats, ca. 18 bits/nøgle, falsk positiv ca. 0.0015%.

### Slot-baseret probe

SST's fingeraftryksarray kan opbevares i ikke-kontinuerlige 4 KiB rå slots. I dette tilfælde konstrueres ingen `Ref`; man prober direkte med `Desc`:

- `Desc::probe::<T>(hash)` returnerer `Probe { fingerprint, index_li }`; de tre indekser falder i tre på hinanden følgende segmenter, vinduet er `3 * seg_len`.
- Lagersplanet beregner byte-forskydning via `index * size_of::<T>()`, dividerer med `slot_bytes` for at få slotnummer og in-slot-forskydning, loader kun de slots der dækker vinduet (32K typisk 1–2, 64K maks. 3), verificerer slot-crc og læser de tre fingeraftryk med XOR.
- `Desc::fingerprint_len()` returnerer det totale antal fingeraftryk, brugt til at verificere slot-dækning.

Med Bf8 har en 32K-nøgler-partition `seg_len` = 1024, vindue 3 KiB, spænder over maks. 2 4 KiB-slots; en 64K-nøgler-partition har vindue 6 KiB og spænder altid over 2 slots (Bf16 vindue 12 KiB, spænder over 3 slots).

### Metadata

- `len()`: antal indsatte hashes.
- `is_empty()`: om filteret er tomt.
- `bits_per_key()`: antal fingeraftryksbits pr. nøgle.
- `bytes()`: byteantal i fingeraftryksarrayet, excl. ydre header og kontrolsum.

## Eksponeret format

Filteret skriver ingen header og ingen magiske tal. Det ydre SST-sideslot er ansvarlig for type, partitionsnummer, længde og crc32, så samme fingeraftryk kan placeres i SST-side, cache eller mmap uden gen-dekodning.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: antal indsatte hashes
- Fingeraftryksarray: `seg_count_len + 2 * seg_len` elementer, bredde 8, 16, 32 eller 64 bits
- Byte-rækkefølge og integritet: bestemmes af det ydre lag; skrivning og læsning skal være konsistente

Fingeraftryksarrayets længde er entydigt bestemt af deskriptoren. `seg_len` er en 2-potens ≥ 4, maks. 1048576; `seg_count_len` er en heltalsmultiple af `seg_len`.

Tomt filter har `n` = 0, tomt fingeraftryksarray, kan stadig forespørges.

## Opbygningsfejl og korruption

Binary Fuse-opbygning kan fejle ved ekstreme inputs og returnerer `Error::BuildFailed` uden at panicke. Ved partitionsfejl opdeles partitionen i to halvdele og opbygges på ny; fejler det stadig, opbygges intet filter for partitionen, og læsestien undersøger datasiderne direkte. Ingen fallback til Bloom.

Korruption i fingeraftryksindhold kan ikke opdages via layout-verifikation. Læsesiden skal først verificere den ydre crc32, derefter kalde `Ref::from_parts`; springer verificeringen over kan eksisterende nøgler misjudges som fraværende. Inkonsekvent layout returnerer `Error::InvalidLayout` eller `Error::LengthMismatch`.

Implementeringen afhænger af [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) og [ihash](https://crates.io/crates/ihash), alle understøtter `no_std`. Når `std`-feature't er aktiveret, aktiveres tværplatform-baseret vektoracceleration automatisk for `FastLocalBloom`, `FastBloom` og `Ribbon` via `fearless_simd`; ellers falder der tilbage på skalarimplementation.

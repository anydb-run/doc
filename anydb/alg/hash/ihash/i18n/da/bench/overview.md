## Ydeevnsvurdering

Følgende opsummerer de tværplatformgeometriske gennemsnit for 6 testede værtsmaskiner (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Den fulde rangering over de 16 algoritmesæt samt fejllisten finder du i [smhasher3](https://crates.io/crates/smhasher3).

Detaljer for hver platformtier samt tilhørende diagrammer kan findes i [Ydeevnsdetaljer](#ydeevnsdetaljer) i slutningen af dokumentet.

![Sammenligning af tværgående geometrisk gennemsnitstrøm](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

De sammenlignede biblioteker omfatter [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-udgave `lh_aes` og ren aritmetisk udgave `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` og `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) samt standardbiblioteket `std`.

Gennemstrømning for skive-scenarier, tværmaskingens geometriske gennemsnit (enhed GiB/s; højere tal = hurtigere):

| Algoritme     | Kort slice 4..=128 B | Lang slice 256 B..=256 KiB | Tilfældig kort slice | Geometrisk gennemsnit |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                 6.92 |                      39.40 |                 4.15 |                 17.66 |
| gxhash4       |                 6.26 |                      37.50 |                 4.02 |                 16.42 |
| foldhash_fast |                 5.31 |                      13.77 |                 3.51 |                  8.87 |
| lh_aes        |                 2.30 |                      27.62 |                 1.85 |                  8.76 |
| lanehash64    |                 2.94 |                      19.97 |                 2.11 |                  8.25 |
| xxh3          |                 4.04 |                      13.93 |                 2.59 |                  7.86 |
| ahash         |                 4.20 |                      13.00 |                 3.30 |                  7.71 |

`HashMap` med multiple nøgler – tværmaskingens geometriske gennemsnit for gennemstrømning (10.000 nøgler, heriblandt URL'er på 32..=59 B, enhed Mop/s; højere tal = hurtigere):

| Hasher           | u64 læs/skriv | Kort string læs/skriv | URL læs/skriv | Samlet geometrisk gennemsnit |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |         139.0 |                  33.6 |          24.6 |                         48.6 |
| ihash            |         128.6 |                  33.3 |          24.9 |                         47.4 |
| foldhash_fast    |         122.4 |                  33.0 |          23.7 |                         45.7 |
| ahash            |         110.7 |                  30.8 |          23.6 |                         43.2 |
| foldhash_quality |         111.3 |                  31.3 |          22.4 |                         42.7 |
| gxhash4          |         105.9 |                  29.8 |          23.1 |                         41.8 |
| rapidhash        |         106.9 |                  29.6 |          21.3 |                         40.7 |
| std              |          61.6 |                  26.3 |          16.4 |                         29.9 |

Kvalitet og scenariobeskrivelse:

- `gxhash4` bestod ikke `SMHasher3`s 4 testsæt (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` og `foldhash_fast` udelader eller forenkler avalanche-afslutningen for hurtigere læs/skriv af korte nøgler og bestod ikke `SMHasher3`-testene; fulde fejldetaljer i [smhasher3](https://crates.io/crates/smhasher3).
- `ihash`'s 32/64/128/256-bit-udgaver bestod alle 20 testsæt med nul fejl; se [Hashkvalitet](#hashkvalitet).

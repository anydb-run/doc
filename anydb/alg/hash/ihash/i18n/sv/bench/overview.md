## Prestandautvärdering

Följande sammanfattar det geometriska medelvärdet för tvärfö Plattformsprestanda från sex mätta värdar (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); de fullständiga rankinglistorna för 16 algoritmgrupper och felskatter finns i [smhasher3](https://crates.io/crates/smhasher3).

Detaljerade prestandanivåer och diagram för varje plattform finns i slutet av dokumentet under [Detaljerad prestandautvärdering](#Detaljerad prestandautvärdering).

![Tvärfö Plattforms jämförelse av genomströmning (geometriskt medel)](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Jämförelsebiblioteken inkluderar [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-versionen `lh_aes` och ren aritmetisk version `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` och `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) samt standardbiblioteket `std`.

Geometriskt medelthroughput för slice-scenarier över maskiner (enhet GiB/s, högre värde = snabbare):

| Algoritm      | Korta skivor 4..=128 B | Långa skivor 256 B..=256 KiB | Slumpmässiga korta skivor | Geometriskt medelvärde |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                        39.40 |                      4.15 |                  17.66 |
| gxhash4       |                   6.26 |                        37.50 |                      4.02 |                  16.42 |
| foldhash_fast |                   5.31 |                        13.77 |                      3.51 |                   8.87 |
| lh_aes        |                   2.30 |                        27.62 |                      1.85 |                   8.76 |
| lanehash64    |                   2.94 |                        19.97 |                      2.11 |                   8.25 |
| xxh3          |                   4.04 |                        13.93 |                      2.59 |                   7.86 |
| ahash         |                   4.20 |                        13.00 |                      3.30 |                   7.71 |

Geometriskt medelthroughput för flernyckels-`HashMap` över maskiner (10 000 nycklar, inklusive URL:er på 32..=59 B, enhet Mop/s, högre värde = snabbare):

| Hashfunktion     | u64-läsning/skrivning | Läsning/skrivning av korta strängar | URL-läsning/skrivning | Totalt geometriskt medelvärde |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                 139.0 |                                33.6 |                  24.6 |                          48.6 |
| ihash            |                 128.6 |                                33.3 |                  24.9 |                          47.4 |
| foldhash_fast    |                 122.4 |                                33.0 |                  23.7 |                          45.7 |
| ahash            |                 110.7 |                                30.8 |                  23.6 |                          43.2 |
| foldhash_quality |                 111.3 |                                31.3 |                  22.4 |                          42.7 |
| gxhash4          |                 105.9 |                                29.8 |                  23.1 |                          41.8 |
| rapidhash        |                 106.9 |                                29.6 |                  21.3 |                          40.7 |
| std              |                  61.6 |                                26.3 |                  16.4 |                          29.9 |

Kvalitet och scenbeskrivning:

- `gxhash4` klarade inte de fyra testgrupperna i `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` och `foldhash_fast` har utelämnat eller förenklat den avslutande avlawinen för att optimera läsning/skrivning av korta nycklar och klarade inte `SMHasher3`-testerna. Fullständig lista över misslyckanden finns i [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` i 32 / 64 / 128 / 256 bitar klarade samtliga 20 testsamlingar med noll fel – se [Hashkvalitet](#hashkvalitet).

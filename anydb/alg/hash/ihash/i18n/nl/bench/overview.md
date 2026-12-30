## Prestatiemetingen

Hieronder volgt een overzicht van de cross-platform prestaties (geometrisch gemiddelde) van 6 gemeten hosts (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). De volledige ranglijst van 16 algoritmes en de lijst met mislukte runs zie je in [smhasher3](https://crates.io/crates/smhasher3).

Details en grafieken per platformcategorie vindt u onderaan in [Prestatiemetingen-details](#prestatiemetingen-details).

![Vergelijking van cross-platform doorvoer (geometrisch gemiddelde)](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

De referentiebibliotheken omvatten [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-versie `lh_aes` en puur aritmetische versie `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` en `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) en de standaardbibliotheek `std`.

Geometrisch gemiddeld doorput over hosts voor slice-scenario's (eenheid GiB/s; hoe hoger de waarde, hoe sneller):

| Algoritme     | Korte slices 4..=128 B | Lange slices 256 B..=256 KiB | Willekeurige korte slices | Geometrisch gemiddelde |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                        39.40 |                      4.15 |                  17.66 |
| gxhash4       |                   6.26 |                        37.50 |                      4.02 |                  16.42 |
| foldhash_fast |                   5.31 |                        13.77 |                      3.51 |                   8.87 |
| lh_aes        |                   2.30 |                        27.62 |                      1.85 |                   8.76 |
| lanehash64    |                   2.94 |                        19.97 |                      2.11 |                   8.25 |
| xxh3          |                   4.04 |                        13.93 |                      2.59 |                   7.86 |
| ahash         |                   4.20 |                        13.00 |                      3.30 |                   7.71 |

`HashMap` met meerdere sleuteltypen, geometrisch gemiddeld doorput over hosts (10.000 sleutels, inclusief URL's van 32..=59 B, eenheid Mop/s; hoe hoger de waarde, hoe sneller):

| Hasher           | u64 lezen/schrijven | Korte strings lezen/schrijven | URL lezen/schrijven | Totaal geometrisch gemiddelde |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |               139.0 |                          33.6 |                24.6 |                          48.6 |
| ihash            |               128.6 |                          33.3 |                24.9 |                          47.4 |
| foldhash_fast    |               122.4 |                          33.0 |                23.7 |                          45.7 |
| ahash            |               110.7 |                          30.8 |                23.6 |                          43.2 |
| foldhash_quality |               111.3 |                          31.3 |                22.4 |                          42.7 |
| gxhash4          |               105.9 |                          29.8 |                23.1 |                          41.8 |
| rapidhash        |               106.9 |                          29.6 |                21.3 |                          40.7 |
| std              |                61.6 |                          26.3 |                16.4 |                          29.9 |

Kwaliteit en scenariotoelichting:

- `gxhash4` is niet geslaagd voor 4 tests van `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` en `foldhash_fast` hebben de avalanche-afronding overgeslagen of vereenvoudigd om kort-sleutellezen/schrijven te versnellen en zijn niet geslaagd voor de `SMHasher3`-tests. Zie voor de volledige mislukkingsoverzicht [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` (32 / 64 / 128 / 256 bit) is zonder een enkele mislukking geslaagd voor alle 20 tests. Zie voor meer details [Hashkwaliteit](#hashkwaliteit).

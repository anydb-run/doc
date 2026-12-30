## Evaluare a performanței

Următoarele date prezintă media geometrică a performanței cross-platform pe 6 gazde testate (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); pentru clasamentul complet al celor 16 grupuri de algoritmi și lista eșecurilor, consultați [smhasher3](https://crates.io/crates/smhasher3).

Detaliile pe categorii și graficele pentru fiecare platformă se găsesc la final: [Detaliile evaluării de performanță](#detaliile-evaluarii-de-performance).

![Compararea throughput-ului mediu geometric cross-platform](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Bibliotecile de referință includ [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versiunea AES `lh_aes` și versiunea pur aritmetică `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` și `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) și biblioteca standard `std`.

Throughput mediu geometric cross-gazdă pentru scenarii de slice (unitate GiB/s, valori mai mari = mai rapid):

| Algoritm      | Slice-uri scurte 4..=128 B | Slice-uri lungi 256 B..=256 KiB | Slice-uri scurte aleatorii | Media geometrică |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                       6.92 |                           39.40 |                       4.15 |            17.66 |
| gxhash4       |                       6.26 |                           37.50 |                       4.02 |            16.42 |
| foldhash_fast |                       5.31 |                           13.77 |                       3.51 |             8.87 |
| lh_aes        |                       2.30 |                           27.62 |                       1.85 |             8.76 |
| lanehash64    |                       2.94 |                           19.97 |                       2.11 |             8.25 |
| xxh3          |                       4.04 |                           13.93 |                       2.59 |             7.86 |
| ahash         |                       4.20 |                           13.00 |                       3.30 |             7.71 |

Throughput mediu geometric cross-gazdă pentru `HashMap` multi-cheie (10.000 de chei, inclusiv URL-uri de 32..=59 B, unitate Mop/s, valori mai mari = mai rapid):

| Funcție de hash  | Citire/scriere u64 | Citire/scriere șiruri scurte | Citire/scriere URL | Media geometrică totală |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |              139.0 |                         33.6 |               24.6 |                    48.6 |
| ihash            |              128.6 |                         33.3 |               24.9 |                    47.4 |
| foldhash_fast    |              122.4 |                         33.0 |               23.7 |                    45.7 |
| ahash            |              110.7 |                         30.8 |               23.6 |                    43.2 |
| foldhash_quality |              111.3 |                         31.3 |               22.4 |                    42.7 |
| gxhash4          |              105.9 |                         29.8 |               23.1 |                    41.8 |
| rapidhash        |              106.9 |                         29.6 |               21.3 |                    40.7 |
| std              |               61.6 |                         26.3 |               16.4 |                    29.9 |

Detalii privind calitatea și scenarii:

- `gxhash4` nu a trecut 4 seturi de teste din `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` și `foldhash_fast` au omis sau simplificat finalul de avalanșă pentru a accelera citirea/scrierea cheilor scurte și nu au trecut testele `SMHasher3`; detalii complete privind eșecurile se găsesc în [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` a trecut cu succes toate cele 20 de seturi de teste pentru 32 / 64 / 128 / 256 de biți, fără nicio eroare; pentru detalii, consultați [Calitatea hash-ului](#Calitatea hash-ului).

## Vlerësimi i performancës

Më poshtë përmblidhen performancat mesatare gjeometrike ndër-platformëshe të 6 hosteve të testuara realisht (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); lista e plotë e 16 grupeve të algoritmeve dhe lista e dështimeve gjenden te [smhasher3](https://crates.io/crates/smhasher3).

Detajet e ndarjes në nivele për secilën platformë dhe grafikët gjenden në fund të dokumentit, te [Detajet e vlerësimit të performancës](#detajet-e-vleresimit-te-performances).

![Krahasim i throughput-it mesatar gjeometrik ndër-platformë](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Bibliotekat e krahasimit përfshijnë [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versioni AES `lh_aes` dhe versioni me llogaritje aritmetike `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` dhe `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) dhe bibliotekën standarde `std`.

Përpjetë mesatare gjeometrike ndër-pritës për skenat e copëve (në GiB/s, sa më e madhe aq më e shpejtë):

| Algoritma     | Pjeshë të shkurtra 4..=128 B | Pjeshë të gjata 256 B..=256 KiB | Pjeshë të shkurtra të rastësishme | Mesatarja gjeometrike |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                         6.92 |                           39.40 |                              4.15 |                 17.66 |
| gxhash4       |                         6.26 |                           37.50 |                              4.02 |                 16.42 |
| foldhash_fast |                         5.31 |                           13.77 |                              3.51 |                  8.87 |
| lh_aes        |                         2.30 |                           27.62 |                              1.85 |                  8.76 |
| lanehash64    |                         2.94 |                           19.97 |                              2.11 |                  8.25 |
| xxh3          |                         4.04 |                           13.93 |                              2.59 |                  7.86 |
| ahash         |                         4.20 |                           13.00 |                              3.30 |                  7.71 |

`HashMap` përpjetë mesatare gjeometrike ndër-pritës për tip me shumë çelës (10,000 çelës, duke përfshirë URL 32..=59 B, në Mop/s, sa më i madh aq më i shpejtë):

| Hashuesi         | Lexim/shkruim u64 | Lexim/shkruim vargjesh të shkurtra | Lexim/shkruim URL | Mesatarja gjeometrike e përgjithshme |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |             139.0 |                               33.6 |              24.6 |                                 48.6 |
| ihash            |             128.6 |                               33.3 |              24.9 |                                 47.4 |
| foldhash_fast    |             122.4 |                               33.0 |              23.7 |                                 45.7 |
| ahash            |             110.7 |                               30.8 |              23.6 |                                 43.2 |
| foldhash_quality |             111.3 |                               31.3 |              22.4 |                                 42.7 |
| gxhash4          |             105.9 |                               29.8 |              23.1 |                                 41.8 |
| rapidhash        |             106.9 |                               29.6 |              21.3 |                                 40.7 |
| std              |              61.6 |                               26.3 |              16.4 |                                 29.9 |

Shënime për cilësinë dhe skenat:

- `gxhash4` nuk ka kaluar 4 teste të `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` dhe `foldhash_fast` kanë lënë anash ose thjeshtuar finalizimin e valës (avalanche) për të ngritur shpejtësinë e leximit/shkrimit të çelëseve të shkurtra; nuk kanë kaluar testet e `SMHasher3`, për detajet e plota të dështimeve shihni [smhasher3](https://crates.io/crates/smhasher3).
- Të gjitha variantet 32 / 64 / 128 / 256-bitëshe të `ihash` i kaluan të gjitha 20 suitat e testeve pa asnjë dështim; për detaje shihni [Cilësia e hash-it](#cilesia-e-hash-it).

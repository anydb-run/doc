## Pagsusukat ng Performance

Nasa ibaba ang cross-platform geometric mean performance ng 6 na host (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Para sa kumpletong 16-set na algorithm leaderboard at listahan ng mga nabigo, tingnan ang [smhasher3](https://crates.io/crates/smhasher3).

Ang detalye ng bawat platform tier at mga chart ay nasa [Detalye ng Pagsusuri ng Performance](#detalye-ng-pagsusuri-ng-performance) sa dulo.

![Cross-platform geometric mean throughput comparison](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Kasama sa reference libraries ang [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES version `lh_aes` at pure arithmetic version `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` at `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) at standard library `std`.

Cross-machine geometric mean throughput para sa slice scenarios (unit: GiB/s; mas mataas ang value, mas mabilis):

| Algoritmo     | Maikling slice 4..=128 B | Mahabang slice 256 B..=256 KiB | Random na maikling slice | Geometric mean |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                     6.92 |                          39.40 |                     4.15 |          17.66 |
| gxhash4       |                     6.26 |                          37.50 |                     4.02 |          16.42 |
| foldhash_fast |                     5.31 |                          13.77 |                     3.51 |           8.87 |
| lh_aes        |                     2.30 |                          27.62 |                     1.85 |           8.76 |
| lanehash64    |                     2.94 |                          19.97 |                     2.11 |           8.25 |
| xxh3          |                     4.04 |                          13.93 |                     2.59 |           7.86 |
| ahash         |                     4.20 |                          13.00 |                     3.30 |           7.71 |

`HashMap` multi-key cross-machine geometric mean throughput (10,000 keys, kasama ang 32..=59 B URL, unit: Mop/s; mas mataas ang value, mas mabilis):

| Hasher           | Pagbasa/pagsulat ng u64 | Pagbasa/pagsulat ng maikling string | Pagbasa/pagsulat ng URL | Pangkalahatang geometric mean |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                   139.0 |                                33.6 |                    24.6 |                          48.6 |
| ihash            |                   128.6 |                                33.3 |                    24.9 |                          47.4 |
| foldhash_fast    |                   122.4 |                                33.0 |                    23.7 |                          45.7 |
| ahash            |                   110.7 |                                30.8 |                    23.6 |                          43.2 |
| foldhash_quality |                   111.3 |                                31.3 |                    22.4 |                          42.7 |
| gxhash4          |                   105.9 |                                29.8 |                    23.1 |                          41.8 |
| rapidhash        |                   106.9 |                                29.6 |                    21.3 |                          40.7 |
| std              |                    61.6 |                                26.3 |                    16.4 |                          29.9 |

Paliwanag sa quality at scenario:

- `gxhash4` ay hindi pumasa sa 4 set ng `SMHasher3` na pagsusulit (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` at `foldhash_fast` ay nagsaad o nag-simplify ng avalanche finishing para sa mabilis na short-key read/write, hindi pumasa sa `SMHasher3` pagsusulit; ang kumpletong failure detalye ay nasa [smhasher3](https://crates.io/crates/smhasher3).
- Ang 32 / 64 / 128 / 256-bit ng `ihash` ay lahat zero-failure pumasa sa lahat ng 20 set ng pagsusulit; tingnan ang [Quality ng Hash](#quality-ng-hash).

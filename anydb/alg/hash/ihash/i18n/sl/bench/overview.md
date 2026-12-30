## Ocenjevanje zmogljivosti

Naslednji povzetek prikazuje rezultate geometrijskega povprečja prek platform za 6 preizkanih strojev (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Popoln ranglist 16 skupin algoritmov in seznam neuspehov glejte v [smhasher3](https://crates.io/crates/smhasher3).

Za podrobnosti o razvrščanju po posameznih platformah in grafike glej konec besedila: [Podrobnosti testov zmogljivosti](#Podrobnosti_testov_zmogljivosti).

![Primerjava geometrijskega povprečja pretovnosti prek platform](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Primerjalne knjižnice vključujejo [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES različica `lh_aes` in čisto aritmetična različica `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` in `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) ter standardno knjižnico `std`.

Geometrično povprečje pretoka med napravami v scenarijih rezin (enote GiB/s, večja vrednost pomeni hitrejši):

| Algoritem     | Kratki razseki 4..=128 B | Dolgi razseki 256 B..=256 KiB | Naključni kratki razseki | Geometrijska sredina |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                     6.92 |                         39.40 |                     4.15 |                17.66 |
| gxhash4       |                     6.26 |                         37.50 |                     4.02 |                16.42 |
| foldhash_fast |                     5.31 |                         13.77 |                     3.51 |                 8.87 |
| lh_aes        |                     2.30 |                         27.62 |                     1.85 |                 8.76 |
| lanehash64    |                     2.94 |                         19.97 |                     2.11 |                 8.25 |
| xxh3          |                     4.04 |                         13.93 |                     2.59 |                 7.86 |
| ahash         |                     4.20 |                         13.00 |                     3.30 |                 7.71 |

Geometrično povprečje pretoka `HashMap` z več ključi med napravami (10.000 ključi, vključno z URL-ji 32..=59 B, enote Mop/s, večja vrednost pomeni hitrejši):

| Seglalnik        | Branje/zapisovanje u64 | Branje/zapisovanje kratkih nizov | Branje/zapisovanje URL | Skupna geometrijska sredina |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                  139.0 |                             33.6 |                   24.6 |                        48.6 |
| ihash            |                  128.6 |                             33.3 |                   24.9 |                        47.4 |
| foldhash_fast    |                  122.4 |                             33.0 |                   23.7 |                        45.7 |
| ahash            |                  110.7 |                             30.8 |                   23.6 |                        43.2 |
| foldhash_quality |                  111.3 |                             31.3 |                   22.4 |                        42.7 |
| gxhash4          |                  105.9 |                             29.8 |                   23.1 |                        41.8 |
| rapidhash        |                  106.9 |                             29.6 |                   21.3 |                        40.7 |
| std              |                   61.6 |                             26.3 |                   16.4 |                        29.9 |

Opombe o kakovosti in scenarijih:

- `gxhash4` ni uspešno opravil 4 setov preizkusov `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` in `foldhash_fast` sta zaradi pospeševanja branja/zapisa kratkih kljujev izpustila ali poenostavila snežinskega konca, zato nista uspešno opravila preizkusov `SMHasher3`. Podroben seznam neuspehov si oglejte v [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` v širinah 32 / 64 / 128 / 256 bitov je s nič neuspehov uspešno prestal vseh 20 testnih nizov; podrobnosti v [Kakovosti hasha](#kakovost-hash).

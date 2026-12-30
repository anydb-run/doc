## Avaluació de rendiment

A continuació es resumeix el rendiment mitjà geomètric entre plataformes de 6 màquines reals (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); per a la classificació completa dels 16 grups d'algorismes i la llista de fallides, vegeu [smhasher3](https://crates.io/crates/smhasher3).

Per als detalls de les categories per plataforma i els gràfics, vegeu al final del document [Detalls de l’avaluació de rendiment](#Detalls de l’avaluació de rendiment).

![Comparació de la taxa de transferència mitjana geomètrica entre plataformes](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Les biblioteques de referència inclouen [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versió AES `lh_aes` i versió purament aritmètica `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` i `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) i la biblioteca estàndard `std`.

Rendiment mitjà geomètric intermàquina per a escenaris de fragments (unitats: GiB/s; un valor més gran indica més velocitat):

| Algorisme     | Fragment curt 4..=128 B | Fragment llarg 256 B..=256 KiB | Fragment curt aleatori | Mitjana geomètrica |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                    6.92 |                          39.40 |                   4.15 |              17.66 |
| gxhash4       |                    6.26 |                          37.50 |                   4.02 |              16.42 |
| foldhash_fast |                    5.31 |                          13.77 |                   3.51 |               8.87 |
| lh_aes        |                    2.30 |                          27.62 |                   1.85 |               8.76 |
| lanehash64    |                    2.94 |                          19.97 |                   2.11 |               8.25 |
| xxh3          |                    4.04 |                          13.93 |                   2.59 |               7.86 |
| ahash         |                    4.20 |                          13.00 |                   3.30 |               7.71 |

Rendiment mitjà geomètric intermàquina per a `HashMap` amb múltiples claus (10.000 claus, incloses URL de 32..=59 B; unitats: Mop/s; un valor més gran indica més velocitat):

| Hash             | Lectura/escriptura u64 | Lectura/escriptura cadenes curtes | Lectura/escriptura URL | Mitjana geomètrica total |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                  139.0 |                              33.6 |                   24.6 |                     48.6 |
| ihash            |                  128.6 |                              33.3 |                   24.9 |                     47.4 |
| foldhash_fast    |                  122.4 |                              33.0 |                   23.7 |                     45.7 |
| ahash            |                  110.7 |                              30.8 |                   23.6 |                     43.2 |
| foldhash_quality |                  111.3 |                              31.3 |                   22.4 |                     42.7 |
| gxhash4          |                  105.9 |                              29.8 |                   23.1 |                     41.8 |
| rapidhash        |                  106.9 |                              29.6 |                   21.3 |                     40.7 |
| std              |                   61.6 |                              26.3 |                   16.4 |                     29.9 |

Notes sobre qualitat i escenaris:

- El `gxhash4` no ha superat les 4 sèries de proves de `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- El `fxhash` i el `foldhash_fast` ometen o simplifiquen la finalització de l'avalanxa per accelerar la lectura/escriptura de claus curtes i, per tant, no superen les proves de `SMHasher3`. Per als detalls complets de les fallides, vegeu [smhasher3](https://crates.io/crates/smhasher3).
- Les versions de 32 / 64 / 128 / 256 bits de `ihash` han superat sense cap fallida totes les 20 sèries de proves, vegeu [Qualitat del hash](#qualitat-del-hash).

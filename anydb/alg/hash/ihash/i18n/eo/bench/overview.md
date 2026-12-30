## Rendemo-Provo

Jen resumo de la tra-platforma geometria mezvalora rendimento sur 6 testitaj maŝinoj (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); por la plena ranga listo de 16 algoritmoj kaj la listo de fiaskoj, vidu [smhasher3](https://crates.io/crates/smhasher3).

Detaloj pri la niveligado sur ĉiuj platformoj kaj diagramoj troviĝas ĉe la fino de la dokumento, en [Detaloj pri rendimenta taksado](#detaloj-pri-rendimenta-taksado).

![Tra-platforma komparo de la geometria mezvalora fluo](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

La referencaj bibliotekoj enhavas [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-versio `lh_aes` kaj pura aritmetika versio `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` kaj `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) kaj la norma biblioteko `std`.

Traiĉeta scenaro – inter-maŝina geometria meza trafluo (unuo GiB/s, pli grandaj valoroj = pli rapide):

| Algoritmo     | Kurta tranĉo 4..=128 B | Longa tranĉo 256 B..=256 KiB | Hazarda kurta tranĉo | Geometria meza valoro |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                        39.40 |                 4.15 |                 17.66 |
| gxhash4       |                   6.26 |                        37.50 |                 4.02 |                 16.42 |
| foldhash_fast |                   5.31 |                        13.77 |                 3.51 |                  8.87 |
| lh_aes        |                   2.30 |                        27.62 |                 1.85 |                  8.76 |
| lanehash64    |                   2.94 |                        19.97 |                 2.11 |                  8.25 |
| xxh3          |                   4.04 |                        13.93 |                 2.59 |                  7.86 |
| ahash         |                   4.20 |                        13.00 |                 3.30 |                  7.71 |

`HashMap` multŝlosila inter-maŝina geometria meza trafluo (10,000 ŝlosiloj, enhavante URL-ojn de 32..=59 B, unuo Mop/s, pli grandaj valoroj = pli rapide):

| Haŝilo           | u64 legado/skrivado | Kurta ĉeno legado/skrivado | URL legado/skrivado | Tuta geometria meza valoro |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |               139.0 |                       33.6 |                24.6 |                       48.6 |
| ihash            |               128.6 |                       33.3 |                24.9 |                       47.4 |
| foldhash_fast    |               122.4 |                       33.0 |                23.7 |                       45.7 |
| ahash            |               110.7 |                       30.8 |                23.6 |                       43.2 |
| foldhash_quality |               111.3 |                       31.3 |                22.4 |                       42.7 |
| gxhash4          |               105.9 |                       29.8 |                23.1 |                       41.8 |
| rapidhash        |               106.9 |                       29.6 |                21.3 |                       40.7 |
| std              |                61.6 |                       26.3 |                16.4 |                       29.9 |

Kvalito- kaj scenaro-notoj:

- `gxhash4` ne pasis 4 arojn da `SMHasher3` kontroloj (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` kaj `foldhash_fast` forlasis aŭ simpligis la avalanĉan finaĵon por akceli kurlŝlosilan leg-/skribadon, kaj ne pasis `SMHasher3` kontrolon; por la plena malsukceslisto vidu [smhasher3](https://crates.io/crates/smhasher3).
- La 32 / 64 / 128 / 256-bitaj variantoj de `ihash` pasis ĉiujn 20 testarojn kun nul malsukcesoj; detaloj en [Haŝa kvalito](#haŝa-kvalito).

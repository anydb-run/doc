## Archwilio perfformiad

Dyma grynodeb o berfformiad cyfartaledd geometrig traws-lwyfan 6 host a brofwyd (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); gweler y rhestr lawn o 16 algorithmau a'r rhestr methiannau yn [smhasher3](https://crates.io/crates/smhasher3).

Gweler manyledd graddio platformau a diagramau ar ddiwedd y ddogfen [Manyledd gwerthfaoi perfformiad](#Manyledd-gwerthfaoi-perfformiad).

![Cymhariaeth trwyddiant cyfartaledd geometrig rhwng-blatform](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Mae'r llyfrgelloedd cyferlyniadol yn cynnwys [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (fersiwn AES `lh_aes` a fersiwn rifelyddol pur `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` a `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) a'r llyfrgell safonol `std`.

Thrwygwn cyfartaledd geomegig traws-meithrin senarios slio (unedau GiB/s; mwyaf y nifer, cyflymaf):

| Algoritm      | Tranc byr 4..=128 B | Tranc hir 256 B..=256 KiB | Tranc byr ar hap | Cyfartaledd geometryddol |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                6.92 |                     39.40 |             4.15 |                    17.66 |
| gxhash4       |                6.26 |                     37.50 |             4.02 |                    16.42 |
| foldhash_fast |                5.31 |                     13.77 |             3.51 |                     8.87 |
| lh_aes        |                2.30 |                     27.62 |             1.85 |                     8.76 |
| lanehash64    |                2.94 |                     19.97 |             2.11 |                     8.25 |
| xxh3          |                4.04 |                     13.93 |             2.59 |                     7.86 |
| ahash         |                4.20 |                     13.00 |             3.30 |                     7.71 |

Thrwygwn cyfartaledd geomegig traws-meithrin `HashMap` aml-allwedd (10,000 allwedd, gan gynnwys URL 32..=59 B; unedau Mop/s; mwyaf y nifer, cyflymaf):

| Hashwr           | Darllen/cludo u64 | Darllen/cludo string byr | Darllen/cludo URL | Cyfartaledd geometryddol cyffredinol |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |             139.0 |                     33.6 |              24.6 |                                 48.6 |
| ihash            |             128.6 |                     33.3 |              24.9 |                                 47.4 |
| foldhash_fast    |             122.4 |                     33.0 |              23.7 |                                 45.7 |
| ahash            |             110.7 |                     30.8 |              23.6 |                                 43.2 |
| foldhash_quality |             111.3 |                     31.3 |              22.4 |                                 42.7 |
| gxhash4          |             105.9 |                     29.8 |              23.1 |                                 41.8 |
| rapidhash        |             106.9 |                     29.6 |              21.3 |                                 40.7 |
| std              |              61.6 |                     26.3 |              16.4 |                                 29.9 |

Ansawdd a manylion senarios:

- Mae `gxhash4` wedi methu â 4 set o brofiadau `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- Mae `fxhash` a `foldhash_fast` wedi gadael i ffwrdd neu symleiddio gorffennu eglif er mwyn cyflymu darllen/ysgrifennu allweddau byr, ac wedi methu â phrofiadau `SMHasher3`; gweld [smhasher3](https://crates.io/crates/smhasher3) am fanylion cyflawn o fethiannau.
- Mae fersiynau 32 / 64 / 128 / 256 did `ihash` i gyd wedi pasio'r 20 set o brofion heb unrhyw fethiannau; am fanylion, gweler [Ansawdd hash](#ansawdd-hash).

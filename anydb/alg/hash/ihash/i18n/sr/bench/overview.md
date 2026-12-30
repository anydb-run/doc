## Евалуација перформанси

U nastavku je sažetak geometrijskog proseka među platformama za 6 testiranih domaćina (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); potpuna rang lista 16 algoritama i spisak neuspeha nalaze se u [smhasher3](https://crates.io/crates/smhasher3).

Детаљи о поделama по платформама и графикони налазе се на крају текста, у одељку [Детаљи перформанси](#Детаљи перформанси).

![Poređenje geometrijskog proseka propusne moći među platformama](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Контролне библиотеке обухватају [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES верзија `lh_aes` и чиста аритметска верзија `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` и `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) и стандардну библиотеку `std`.

Сценарио срезова — геометријска средина пропусне способности преко машина (јединица: GiB/s, већа вредност = брже):

| Algoritam     | Kratki srezovi 4..=128 B | Dugi srezovi 256 B..=256 KiB | Nasumični kratki srezovi | Geometrijska sredina |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                     6.92 |                        39.40 |                     4.15 |                17.66 |
| gxhash4       |                     6.26 |                        37.50 |                     4.02 |                16.42 |
| foldhash_fast |                     5.31 |                        13.77 |                     3.51 |                 8.87 |
| lh_aes        |                     2.30 |                        27.62 |                     1.85 |                 8.76 |
| lanehash64    |                     2.94 |                        19.97 |                     2.11 |                 8.25 |
| xxh3          |                     4.04 |                        13.93 |                     2.59 |                 7.86 |
| ahash         |                     4.20 |                        13.00 |                     3.30 |                 7.71 |

`HashMap` више-кључни тип — геометријска средина пропусне способности преко машина (10.000 кључева, укљ. URL-ови 32..=59 B, јединица: Mop/s, већа вредност = брже):

| Hešer            | u64 čitanje/pisanje | Kratki stringovi čitanje/pisanje | URL čitanje/pisanje | Ukupna geometrijska sredina |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |               139.0 |                             33.6 |                24.6 |                        48.6 |
| ihash            |               128.6 |                             33.3 |                24.9 |                        47.4 |
| foldhash_fast    |               122.4 |                             33.0 |                23.7 |                        45.7 |
| ahash            |               110.7 |                             30.8 |                23.6 |                        43.2 |
| foldhash_quality |               111.3 |                             31.3 |                22.4 |                        42.7 |
| gxhash4          |               105.9 |                             29.8 |                23.1 |                        41.8 |
| rapidhash        |               106.9 |                             29.6 |                21.3 |                        40.7 |
| std              |                61.6 |                             26.3 |                16.4 |                        29.9 |

Квалитет и опис сценарија:

- `gxhash4` није прешао 4 инспекције `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` и `foldhash_fast` су ради убрзавања чит/пис кратких кључева изоставили или поједноставили лавински завршетак, нису прешли `SMHasher3` инспекције; комплетну листу неуспеха погледајте у [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` је без иједне грешке прошао свих 20 тестова за 32 / 64 / 128 / 256 бита; детаље погледајте у одељку [Квалитет хаша](#Квалитет хаша).

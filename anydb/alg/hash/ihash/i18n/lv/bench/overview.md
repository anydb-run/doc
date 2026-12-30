## Veiktspējas izvērtējums

Tālāk apkopota 6 reālo testēšanas serveru (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) starpplatformu ģeometriskā vidējā veiktspēja; pilnu 16 algoritmu sarakstu un kļūdu sarakstu skatīt [smhasher3](https://crates.io/crates/smhasher3).

Katras platformas pakāpju detaļas un diagrammas skatīt raksta beigās sadaļā [Veiktspējas izvērtēšanas detaļas](#veiktspējas-izvērtēšanas-detaļas).

![Starpplatformu ģeometriskā vidējā caurlaides ātruma salīdzinājums](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Salīdzināšanai iekļautas bibliotēkas: [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES versija `lh_aes` un tīri aritmētiskā versija `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` un `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) un standarta bibliotēka `std`.

Šķēļu scenāriju starpgalu ģeometriskais vidējais caurlaidas ātrums (vienība: GiB/s; lielāks skaitlis = ātrāk):

| Algoritms     | Īss griezums 4..=128 B | Garš griezums 256 B..=256 KiB | Nejaušs īss griezums | Ģeometriskais vidējais |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                         39.40 |                 4.15 |                  17.66 |
| gxhash4       |                   6.26 |                         37.50 |                 4.02 |                  16.42 |
| foldhash_fast |                   5.31 |                         13.77 |                 3.51 |                   8.87 |
| lh_aes        |                   2.30 |                         27.62 |                 1.85 |                   8.76 |
| lanehash64    |                   2.94 |                         19.97 |                 2.11 |                   8.25 |
| xxh3          |                   4.04 |                         13.93 |                 2.59 |                   7.86 |
| ahash         |                   4.20 |                         13.00 |                 3.30 |                   7.71 |

`HashMap` ar daudzu atslēgu tipiem starpgalu ģeometriskais vidējais caurlaidas ātrums (10 000 atslēgas, tostarp 32..=59 B URL; vienība: Mop/s; lielāks skaitlis = ātrāk):

| Hēšs             | u64 lasīšana/rakstīšana | Īšu virkņu lasīšana/rakstīšana | URL lasīšana/rakstīšana | Kopējais ģeometriskais vidējais |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                   139.0 |                           33.6 |                    24.6 |                            48.6 |
| ihash            |                   128.6 |                           33.3 |                    24.9 |                            47.4 |
| foldhash_fast    |                   122.4 |                           33.0 |                    23.7 |                            45.7 |
| ahash            |                   110.7 |                           30.8 |                    23.6 |                            43.2 |
| foldhash_quality |                   111.3 |                           31.3 |                    22.4 |                            42.7 |
| gxhash4          |                   105.9 |                           29.8 |                    23.1 |                            41.8 |
| rapidhash        |                   106.9 |                           29.6 |                    21.3 |                            40.7 |
| std              |                    61.6 |                           26.3 |                    16.4 |                            29.9 |

Kvalitātes un scenāriju piezīmes:

- `gxhash4` neiziet 4 `SMHasher3` pārbaudes kopas (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` un `foldhash_fast` paātrinot īšu atslēgu lasīšanu/rakstīšanu, izlaiž vai vienkāršo aviānas finālo daļu un neiziet `SMHasher3` pārbaudi. Pilnu neizdevu sarakstu skatīt [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` 32 / 64 / 128 / 256 bitu versijas visas 20 pārbaudes kopas iziet bez kļūdām. Sīkāku informāciju skatīt sadaļā [Haiša kvalitāte](#haiša-kvalitāte).

## Performans baholash

Quyida 6 ta amaliy o'lchangan xostning (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) platformalararo geometrik o'rtacha unumdorligi jamlanib keltirilgan; to'liq 16 ta algoritmlar to'plami reytingi va muvaffaqiyatsizliklar ro'yxati [smhasher3](https://crates.io/crates/smhasher3) da mavjud.

Har bir platforma bo'yicha batafsil ma'lumotlar va diagrammalar hujjat oxiridagi [Performans baholash tafsilotlari](#performans-baholash-tafsilotlari) bo'limida keltirilgan.

![Platformalararo geometrik o'rtacha o'tkazuvchanlik solishtirishi](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Solishtirma kutubxonalar [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES versiyasi `lh_aes` va to'liq arifmetik versiyasi `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` va `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) va standart kutubxona `std` ni o'z ichiga oladi.

Slice senariylari bo'yicha platformalararo geometrik o'rtacha oqim tezligi (birlik GiB/s, qiymat qancha katta bo'lsa, shuncha tez):

| Algoritm      | Qisqa bo'lim 4..=128 B | Uzoq bo'lim 256 B..=256 KiB | Tasodifiy qisqa bo'lim | Geometrik o'rtacha |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                       39.40 |                   4.15 |              17.66 |
| gxhash4       |                   6.26 |                       37.50 |                   4.02 |              16.42 |
| foldhash_fast |                   5.31 |                       13.77 |                   3.51 |               8.87 |
| lh_aes        |                   2.30 |                       27.62 |                   1.85 |               8.76 |
| lanehash64    |                   2.94 |                       19.97 |                   2.11 |               8.25 |
| xxh3          |                   4.04 |                       13.93 |                   2.59 |               7.86 |
| ahash         |                   4.20 |                       13.00 |                   3.30 |               7.71 |

`HashMap` ko'p kalitli tur bo'yicha platformalararo geometrik o'rtacha oqim tezligi (10 000 kalit, 32..=59 B URL lar, birlik Mop/s, qiymat qancha katta bo'lsa, shuncha tez):

| Hashlashchi      | u64 o'qish/yozish | Qisqa matn o'qish/yozish | URL o'qish/yozish | Umumiy geometrik o'rtacha |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |             139.0 |                     33.6 |              24.6 |                      48.6 |
| ihash            |             128.6 |                     33.3 |              24.9 |                      47.4 |
| foldhash_fast    |             122.4 |                     33.0 |              23.7 |                      45.7 |
| ahash            |             110.7 |                     30.8 |              23.6 |                      43.2 |
| foldhash_quality |             111.3 |                     31.3 |              22.4 |                      42.7 |
| gxhash4          |             105.9 |                     29.8 |              23.1 |                      41.8 |
| rapidhash        |             106.9 |                     29.6 |              21.3 |                      40.7 |
| std              |              61.6 |                     26.3 |              16.4 |                      29.9 |

Sifat va senariylar haqida izoh:

- `gxhash4` `SMHasher3` ning 4 ta sinov to'plamidan (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`) o'ta olmedi.
- `fxhash` va `foldhash_fast` qisqa kalitlarni o'qish/yozish tezlashtirish uchun avalansh yakunlash qadamlarini chiqarib tashlagan yoki soddalashtirilgan, `SMHasher3` sinovidan o'ta olmedi. To'liq muvaffaqatsizlik tafsilotlari [smhasher3](https://crates.io/crates/smhasher3) da keltirilgan.
- `ihash` ning 32 / 64 / 128 / 256 bitliliklari barcha 20 ta sinov to'plamini xatosiz o'tkazdi, batafsil [Hashlash sifati](#hashlash-sifati) bo'limiga qarang.

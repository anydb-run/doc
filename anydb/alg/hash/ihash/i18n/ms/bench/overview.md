## Penilaian Prestasi

Berikut merangkumkan prestasi min geometri silang platform bagi 6 host ujian (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Senarai penuh 16 kumpulan algoritma dan senarai kegagalan terdapat dalam [smhasher3](https://crates.io/crates/smhasher3).

Perincian pengkelasan dan carta bagi setiap platform terdapat dalam [Perincian Penilaian Prestasi](#perincian-penilaian-prestasi) di bahagian akhir.

![Perbandingan laju laluan min geometri silang platform](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Perpustakaan rujukan merangkumi [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versi AES `lh_aes` dan versi aritmetik tulen `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` dan `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) dan pustaka standard `std`.

Throughput purata geometri rentas hos bagi senario potongan (unit GiB/s, nilai lebih besar = lebih laju):

| Algoritma     | Potongan pendek 4..=128 B | Potongan panjang 256 B..=256 KiB | Potongan pendek rawak | Purata geometri |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                      6.92 |                            39.40 |                  4.15 |           17.66 |
| gxhash4       |                      6.26 |                            37.50 |                  4.02 |           16.42 |
| foldhash_fast |                      5.31 |                            13.77 |                  3.51 |            8.87 |
| lh_aes        |                      2.30 |                            27.62 |                  1.85 |            8.76 |
| lanehash64    |                      2.94 |                            19.97 |                  2.11 |            8.25 |
| xxh3          |                      4.04 |                            13.93 |                  2.59 |            7.86 |
| ahash         |                      4.20 |                            13.00 |                  3.30 |            7.71 |

Throughput purata geometri rentas hos `HashMap` jenis pelbagai kunci (10,000 kunci, termasuk URL 32..=59 B, unit Mop/s, nilai lebih besar = lebih laju):

| Pemacu hash      | Baca/tulis u64 | Baca/tulis rantai pendek | Baca/tulis URL | Purata geometri keseluruhan |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |          139.0 |                     33.6 |           24.6 |                        48.6 |
| ihash            |          128.6 |                     33.3 |           24.9 |                        47.4 |
| foldhash_fast    |          122.4 |                     33.0 |           23.7 |                        45.7 |
| ahash            |          110.7 |                     30.8 |           23.6 |                        43.2 |
| foldhash_quality |          111.3 |                     31.3 |           22.4 |                        42.7 |
| gxhash4          |          105.9 |                     29.8 |           23.1 |                        41.8 |
| rapidhash        |          106.9 |                     29.6 |           21.3 |                        40.7 |
| std              |           61.6 |                     26.3 |           16.4 |                        29.9 |

Penjelasan kualiti dan senario:

- `gxhash4` tidak melepasi 4 set pengujian `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` dan `foldhash_fast` telah mengabaikan atau menyederhanakan pengakhiran avalanche bagi mempercepatkan baca/tulis kunci pendek, dan tidak melepasi pengujian `SMHasher3`; perincian kegagalan penuh terdapat dalam [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` 32 / 64 / 128 / 256 bit masing-masing melepasi semua 20 set pengujian tanpa sebarang kegagalan; lihat [Kualiti Hash](#kualiti-hash) untuk butiran.

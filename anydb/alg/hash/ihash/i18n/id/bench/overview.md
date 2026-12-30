## Evaluasi Performa

Berikut merangkum kinerja rata-rata geometris lintas platform dari 6 host yang diuji (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); daftar lengkap 16 algoritma dan daftar kegagalan tersedia di [smhasher3](https://crates.io/crates/smhasher3).

Detail dan grafik per tingkatan platform tersedia di bagian akhir [Detail Evaluasi Performa](#性能评测明细).

![Perbandingan Throughput Rata-rata Geometris Lintas Platform](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Perpustakaan pembanding mencakup [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versi AES `lh_aes` dan versi aritmetik murni `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` dan `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`), dan pustaka standar `std`.

Rata-rata geometris lebar bandwidth lintas host untuk skenario potongan (satuan GiB/s, semakin besar nilainya semakin cepat):

| Algoritma     | Slice pendek 4..=128 B | Slice panjang 256 B..=256 KiB | Slice pendek acak | Rata-rata geometris |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                         39.40 |              4.15 |               17.66 |
| gxhash4       |                   6.26 |                         37.50 |              4.02 |               16.42 |
| foldhash_fast |                   5.31 |                         13.77 |              3.51 |                8.87 |
| lh_aes        |                   2.30 |                         27.62 |              1.85 |                8.76 |
| lanehash64    |                   2.94 |                         19.97 |              2.11 |                8.25 |
| xxh3          |                   4.04 |                         13.93 |              2.59 |                7.86 |
| ahash         |                   4.20 |                         13.00 |              3.30 |                7.71 |

Rata-rata geometris lebar bandwidth lintas host untuk `HashMap` multi-kunci (10.000 kunci, termasuk URL 32..=59 B, satuan Mop/s, semakin besar nilainya semakin cepat):

| Hasher           | baca/tulis u64 | baca/tulis string pendek | baca/tulis URL | Rata-rata geometris total |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |          139.0 |                     33.6 |           24.6 |                      48.6 |
| ihash            |          128.6 |                     33.3 |           24.9 |                      47.4 |
| foldhash_fast    |          122.4 |                     33.0 |           23.7 |                      45.7 |
| ahash            |          110.7 |                     30.8 |           23.6 |                      43.2 |
| foldhash_quality |          111.3 |                     31.3 |           22.4 |                      42.7 |
| gxhash4          |          105.9 |                     29.8 |           23.1 |                      41.8 |
| rapidhash        |          106.9 |                     29.6 |           21.3 |                      40.7 |
| std              |           61.6 |                     26.3 |           16.4 |                      29.9 |

Penjelasan kualitas dan skenario:

- `gxhash4` tidak lolos 4 set pengujian `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` dan `foldhash_fast` mengabaikan atau menyederhanakan tahap akhir avalanche demi mempercepat baca/tulis kunci pendek, sehingga tidak lolos pengujian `SMHasher3`; detail kegagalan lengkap tersedia di [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` 32 / 64 / 128 / 256 bit semuanya lulus tanpa kegagalan dari 20 set pengujian; lihat [Kualitas Pengehash](#哈希质量).

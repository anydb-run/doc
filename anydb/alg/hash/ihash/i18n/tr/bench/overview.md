## Performans Değerlendirmesi

Aşağıda 6 test edilmiş ana bilgisayarın (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) platformlar arası geometrik ortalama performansı özetlenmektedir. Tam 16 algoritmik sıralama tablosu ve başarısızlık listesi için [smhasher3](https://crates.io/crates/smhasher3) adresine bakın.

Platform bazlı ayrıntılar ve grafikler sayfa sonunda [Performans Değerlendirmesi Ayrıntıları](#performans-değerlendirmesi-ayrıntıları) başlığında bulunabilir.

![Platformlar arası geometrik ortalama throughput karşılaştırması](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Karşılaştırma kütüphaneleri: [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES sürümü `lh_aes` ve saf aritmetik sürümü `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` ve `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) ve standart kütüphane `std`.

Dilim senaryosu platformlar arası geometrik ortalama geçirgenlik (birim GiB/s; değer ne kadar büyükse o kadar hızlı):

| Algoritma     | Kısa dilim 4..=128 B | Uzun dilim 256 B..=256 KiB | Rastgele kısa dilim | Geometrik ortalama |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                 6.92 |                      39.40 |                4.15 |              17.66 |
| gxhash4       |                 6.26 |                      37.50 |                4.02 |              16.42 |
| foldhash_fast |                 5.31 |                      13.77 |                3.51 |               8.87 |
| lh_aes        |                 2.30 |                      27.62 |                1.85 |               8.76 |
| lanehash64    |                 2.94 |                      19.97 |                2.11 |               8.25 |
| xxh3          |                 4.04 |                      13.93 |                2.59 |               7.86 |
| ahash         |                 4.20 |                      13.00 |                3.30 |               7.71 |

`HashMap` çok anahtarlı platformlar arası geometrik ortalama geçirgenlik (10.000 anahtar, 32..=59 B URL içerir; birim Mop/s; değer ne kadar büyükse o kadar hızlı):

| Özetleyici       | u64 okuma/yazma | Kısa dize okuma/yazma | URL okuma/yazma | Toplam geometrik ortalama |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |           139.0 |                  33.6 |            24.6 |                      48.6 |
| ihash            |           128.6 |                  33.3 |            24.9 |                      47.4 |
| foldhash_fast    |           122.4 |                  33.0 |            23.7 |                      45.7 |
| ahash            |           110.7 |                  30.8 |            23.6 |                      43.2 |
| foldhash_quality |           111.3 |                  31.3 |            22.4 |                      42.7 |
| gxhash4          |           105.9 |                  29.8 |            23.1 |                      41.8 |
| rapidhash        |           106.9 |                  29.6 |            21.3 |                      40.7 |
| std              |            61.6 |                  26.3 |            16.4 |                      29.9 |

Kalite ve senaryo açıklaması:

- `gxhash4`, `SMHasher3`'ün 4 kontrol setini (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`) geçememiştir.
- `fxhash` ve `foldhash_fast`, kısa anahtar okuma/yazmayı hızlandırmak için avalanch sonlandırma adımını atlamış veya sadeleştirmiştir; `SMHasher3` kontrolünden geçememişlerdir, tam başarısızlık ayrıntıları [smhasher3](https://crates.io/crates/smhasher3) adresindedir.
- `ihash` 32 / 64 / 128 / 256 bit tümünde sıfır başarısızlıkla 20 kontrol setinin tamamını geçmiştir; ayrıntılar [Özetleyici Kalitesi](#özetleyici-kalitesi) başlığında yer almaktadır.

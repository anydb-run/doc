## Performans qiymətləndirməsi

Aşağıda 6 test olunan hostun (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) platformalar arası geometrik orta performansı xülasə olunur; tam 16 alqoritm reytinqi və uğursuzluq siyahısı üçün [smhasher3](https://crates.io/crates/smhasher3)-ə baxın.

Hər platformanın təfərrüatlı qruplaşması və diaqramlar məqalənin sonunda [Performans qiymətləndirmə təfərrüatları](#performans-qiymətləndirmə-təfərrüatları) bölməsində yerləşir.

![Platformalar arası geometrik orta ötürmə sürəti müqayisəsi](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Müqayisə kitabxanaları [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES versiyası `lh_aes` və tamlıq aritmetik versiyası `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` və `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) və standart kitabxana `std`-ı əhatə edir.

Kəsilə ssenarilərində hostlar üzrə həndəsi orta ötürmə sürəti (vahid: GiB/s, rəqəm nə qədər böyüksə, o qədər sürətli):

| Alqoritm      | Qısa slis 4..=128 B | Uzun slis 256 B..=256 KiB | Təsadüfi qısa slis | Geometrik orta |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                6.92 |                     39.40 |               4.15 |          17.66 |
| gxhash4       |                6.26 |                     37.50 |               4.02 |          16.42 |
| foldhash_fast |                5.31 |                     13.77 |               3.51 |           8.87 |
| lh_aes        |                2.30 |                     27.62 |               1.85 |           8.76 |
| lanehash64    |                2.94 |                     19.97 |               2.11 |           8.25 |
| xxh3          |                4.04 |                     13.93 |               2.59 |           7.86 |
| ahash         |                4.20 |                     13.00 |               3.30 |           7.71 |

`HashMap` çoxlu açar tipli hostlar üzrə həndəsi orta ötürmə sürəti (10,000 açar, 32..=59 B URL-dan ibarət, vahid: Mop/s, rəqəm nə qədər böyüksə, o qədər sürətli):

| Heşləşdirici     | u64 oxuma/yazma | Qısa mətn oxuma/yazma | URL oxuma/yazma | Ümumi geometrik orta |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |           139.0 |                  33.6 |            24.6 |                 48.6 |
| ihash            |           128.6 |                  33.3 |            24.9 |                 47.4 |
| foldhash_fast    |           122.4 |                  33.0 |            23.7 |                 45.7 |
| ahash            |           110.7 |                  30.8 |            23.6 |                 43.2 |
| foldhash_quality |           111.3 |                  31.3 |            22.4 |                 42.7 |
| gxhash4          |           105.9 |                  29.8 |            23.1 |                 41.8 |
| rapidhash        |           106.9 |                  29.6 |            21.3 |                 40.7 |
| std              |            61.6 |                  26.3 |            16.4 |                 29.9 |

Keyfiyyət və ssenari izahları:

- `gxhash4` `SMHasher3`-ün 4 yoxlama dəstindən (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`) keçə bilməyib.
- `fxhash` və `foldhash_fast` qısa açarların oxuma-yazma sürətini artırmaq üçün suşin son təsnifatını (avalanche tail) atmayıb və ya sadələşdirib, `SMHasher3` yoxlamasından keçə bilməyib. Tam uğursuzluq təfərrüatları [smhasher3](https://crates.io/crates/smhasher3) səhifəsində mövcuddur.
- `ihash`-ın 32 / 64 / 128 / 256 bitlik variantlarının hamısı 20 yoxlama dəstini heç bir uğursuzluq qeyd edilmədən keçib. Ətraflı məlumat üçün baxın [Heş keyfiyyəti](#heş-keyfiyyəti).

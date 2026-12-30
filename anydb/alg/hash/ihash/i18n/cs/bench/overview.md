## Vyhodnocení výkonu

Níže je shrnutí geometrického průměru výkonu napříč platformami pro 6 testovaných hostů (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Úplné žebříčky 16 algoritmů a seznam selhání najdete v [smhasher3](https://crates.io/crates/smhasher3).

Podrobnosti o rozvržení jednotlivých platform a grafy najdete na konci dokumentu v sekci [Podrobnosti o vyhodnocení výkonu](#podrobnosti-o-vyhodnoceni-vykonu).

![Srovnání geometrického průměrného throughputu napříč platformami](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Srovací knihovny zahrnují [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (verze s AES `lh_aes` a čistě aritmetická verze `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` a `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) a standardní knihovnu `std`.

Geometrický průměr propustnosti napříč stroji pro scénáře se úseky (jednotka: GiB/s, vyšší hodnota = vyšší rychlost):

| Algoritmus    | Krátké slicy 4..=128 B | Dlouhé slicy 256 B..=256 KiB | Náhodné krátké slicy | Geometrický průměr |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                        39.40 |                 4.15 |              17.66 |
| gxhash4       |                   6.26 |                        37.50 |                 4.02 |              16.42 |
| foldhash_fast |                   5.31 |                        13.77 |                 3.51 |               8.87 |
| lh_aes        |                   2.30 |                        27.62 |                 1.85 |               8.76 |
| lanehash64    |                   2.94 |                        19.97 |                 2.11 |               8.25 |
| xxh3          |                   4.04 |                        13.93 |                 2.59 |               7.86 |
| ahash         |                   4.20 |                        13.00 |                 3.30 |               7.71 |

Geometrický průměr propustnosti napříč stroji pro `HashMap` s více klíči (10 000 klíčů, včetně URL 32..=59 B, jednotka: Mop/s, vyšší hodnota = vyšší rychlost):

| Hasovač          | u64 čtení/zápis | Čtení/zápis krátkých řetězců | Čtení/zápis URL | Celkový geometrický průměr |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |           139.0 |                         33.6 |            24.6 |                       48.6 |
| ihash            |           128.6 |                         33.3 |            24.9 |                       47.4 |
| foldhash_fast    |           122.4 |                         33.0 |            23.7 |                       45.7 |
| ahash            |           110.7 |                         30.8 |            23.6 |                       43.2 |
| foldhash_quality |           111.3 |                         31.3 |            22.4 |                       42.7 |
| gxhash4          |           105.9 |                         29.8 |            23.1 |                       41.8 |
| rapidhash        |           106.9 |                         29.6 |            21.3 |                       40.7 |
| std              |            61.6 |                         26.3 |            16.4 |                       29.9 |

Kvalita a popis scénářů:

- `gxhash4` neabsolvoval 4 testy v `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` a `foldhash_fast` pro urychlení čtení/zápisu krátkých klíčů opustily nebo zjednodušily závěrečné avalančování a neabsolvovaly testy `SMHasher3`. Úplné podrobnosti o selhání najdete v [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` v 32/64/128/256bitové verzi prošel všemi 20 testy s nulovým počtem selhání. Podrobnosti viz [Kvalita hashování](#kvalita-hashovani).

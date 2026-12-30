## Ocena wydajności

Poniżej zestawiono średnią geometryczną wyników z 6 testowanych hostów (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Pełny ranking 16 algorytmów oraz lista niepowodzeń znajduje się w [smhasher3](https://crates.io/crates/smhasher3).

Szczegóły podziału na klasy poszczególnych platform oraz wykresy znajdują się w sekcji [Szczegóły oceny wydajności](#szczegóły-oceny-wydajności) na końcu dokumentu.

![Porównanie średniej geometrycznej przepustowości międzyplatformowej](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Porównywane biblioteki obejmują [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (wersja AES `lh_aes` oraz czysto arytmetyczna `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` i `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) oraz bibliotekę standardową `std`.

Średnia geometryczna przepustowości scenariuszy slice między hostami (w GiB/s; im wyższa wartość, tym szybciej):

| Algorytm      | Krótki fragment 4..=128 B | Długi fragment 256 B..=256 KiB | Losowy krótki fragment | Średnia geometryczna |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                      6.92 |                          39.40 |                   4.15 |                17.66 |
| gxhash4       |                      6.26 |                          37.50 |                   4.02 |                16.42 |
| foldhash_fast |                      5.31 |                          13.77 |                   3.51 |                 8.87 |
| lh_aes        |                      2.30 |                          27.62 |                   1.85 |                 8.76 |
| lanehash64    |                      2.94 |                          19.97 |                   2.11 |                 8.25 |
| xxh3          |                      4.04 |                          13.93 |                   2.59 |                 7.86 |
| ahash         |                      4.20 |                          13.00 |                   3.30 |                 7.71 |

`HashMap` – średnia geometryczna przepustowości wielokluczowej między hostami (10 000 kluczy, w tym URL 32..=59 B, w Mop/s; im wyższa wartość, tym szybciej):

| Haszer           | Odczyt/zapis u64 | Odczyt/zapis krótkich łańcuchów | Odczyt/zapis URL | Całkowita średnia geometryczna |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |            139.0 |                            33.6 |             24.6 |                           48.6 |
| ihash            |            128.6 |                            33.3 |             24.9 |                           47.4 |
| foldhash_fast    |            122.4 |                            33.0 |             23.7 |                           45.7 |
| ahash            |            110.7 |                            30.8 |             23.6 |                           43.2 |
| foldhash_quality |            111.3 |                            31.3 |             22.4 |                           42.7 |
| gxhash4          |            105.9 |                            29.8 |             23.1 |                           41.8 |
| rapidhash        |            106.9 |                            29.6 |             21.3 |                           40.7 |
| std              |             61.6 |                            26.3 |             16.4 |                           29.9 |

Uwagi dotyczące jakości i scenariuszy:

- `gxhash4` nie przeszedł 4 zestawów testów `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` i `foldhash_fast` pomijają lub upraszczają fazę lawinową (avalanche) w celu przyspieszenia odczytu/zapisu krótkich kluczy; nie przeszły testów `SMHasher3`. Pełne szczegóły niepowodzeń: [smhasher3](https://crates.io/crates/smhasher3).
- Wszystkie warianty `ihash` (32 / 64 / 128 / 256-bitowe) przeszły wszystkie 20 zestawów testów z zerową liczbą niepowodzeń; szczegóły w sekcji [Jakość hashowania](#jakość-hashowania).

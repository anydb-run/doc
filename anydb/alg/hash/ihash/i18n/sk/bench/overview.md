## Testovanie výkonu

Toto je zhrnutie geometrického priemeru výkonu medzi platformami na 6 testovaných hostiteľoch (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U). Úplný rebríček 16 algoritmov a zoznam zlyhaní nájdete v [smhasher3](https://crates.io/crates/smhasher3).

Podrobnosti rozdelenia výkonu na tier pre jednotlivé platformy a grafy nájdete v koncovnej časti dokumentu [Podrobnosti testovania výkonu](#Podrobnosti_testovania_vykonu).

![Porovnanie geometrického priemeru priepustnosti medzi platformami](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Knižnice použité na poredenie zahŕňajú [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES verzia `lh_aes` a čisto aritmetická verzia `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` a `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) a štandardnú knižnicu `std`.

Prietlach v geometrickej priemere na viac strojov pre scenár fragmentácie (jednotka GiB/s, čím je hodnota vyššia, tým je rýchlejšie):

| Algoritmus    | Krátke úseky 4..=128 B | Dlhé úseky 256 B..=256 KiB | Náhodné krátke úseky | Geometrický priemer |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                   6.92 |                      39.40 |                 4.15 |               17.66 |
| gxhash4       |                   6.26 |                      37.50 |                 4.02 |               16.42 |
| foldhash_fast |                   5.31 |                      13.77 |                 3.51 |                8.87 |
| lh_aes        |                   2.30 |                      27.62 |                 1.85 |                8.76 |
| lanehash64    |                   2.94 |                      19.97 |                 2.11 |                8.25 |
| xxh3          |                   4.04 |                      13.93 |                 2.59 |                7.86 |
| ahash         |                   4.20 |                      13.00 |                 3.30 |                7.71 |

`HashMap` Prietlach v geometrickej priemere na viac strojov pre viaceré typy kľúčov (10,000 kľúčov, vrátane URL s veľkosťou 32..=59 B, jednotka Mop/s, čím je hodnota vyššia, tým je rýchlejšie):

| Hashovač         | čítanie/zápis u64 | čítanie/zápis krátkych reťazcov | čítanie/zápis URL | Celkový geometrický priemer |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |             139.0 |                            33.6 |              24.6 |                        48.6 |
| ihash            |             128.6 |                            33.3 |              24.9 |                        47.4 |
| foldhash_fast    |             122.4 |                            33.0 |              23.7 |                        45.7 |
| ahash            |             110.7 |                            30.8 |              23.6 |                        43.2 |
| foldhash_quality |             111.3 |                            31.3 |              22.4 |                        42.7 |
| gxhash4          |             105.9 |                            29.8 |              23.1 |                        41.8 |
| rapidhash        |             106.9 |                            29.6 |              21.3 |                        40.7 |
| std              |              61.6 |                            26.3 |              16.4 |                        29.9 |

Poznámka o kvalite a scenároch:

- `gxhash4` neprešiel 4 testami v `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` a `foldhash_fast` vynechávajú alebo zjednodušujú finálnu avalanšovú fázu za účelom zrýchlenia čítania a zápisu krátkych kľúčov, neprešili testy v `SMHasher3`, plné podrobnosti o neúspechu nájdete v [smhasher3](https://crates.io/crates/smhasher3).
- Variante `ihash` s veľkosťami 32 / 64 / 128 / 256 bitov prešli všetkými 20 testami bez akejkoľvek chyby, podrobnosti nájdete v časti [Kvalita hashovania](#Kvalita_hashovania).

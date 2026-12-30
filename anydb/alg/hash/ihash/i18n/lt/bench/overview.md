## Našumo vertinimas

Toliau apibendrinamas geometrinis našumo vidurkis įvairiose platformose, apskaičiuotas pagal 6 išbandytus kompiuterius (Apple M2 Max、Intel Xeon Platinum 8269CY、AMD EPYC、Qualcomm Technologies, Inc SDM845、ARM Neoverse-N1、Intel Core i7-10510U), o išsamų 16 algoritmų grupių reitingą ir nesėkmių sąrašą rasite [smhasher3](https://crates.io/crates/smhasher3).

Kiekvienos platformos išsamūs duomenys ir diagramos – žr. straipsnio pabaigoje: [Našumo vertinimo detalės](#našumo-vertinimo-detale).

![Geometrinio pralaidumo vidurkio palyginimas tarp platformų](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Palyginimo bibliotekos: [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES versija `lh_aes` ir gryna aritmetinė `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` ir `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) ir standartinė biblioteka `std`.

Segmentų scenarijaus tarp įrenginių geometrinio vidurkio pralaidumas (vienetai GiB/s, kuo didesnė – tuo greičiau):

| Algoritmas    | Trumpas skirtis 4..=128 B | Ilgas skirtis 256 B..=256 KiB | Atsitiktinis trumpas skirtis | Geometrinis vidurkis |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                      6.92 |                         39.40 |                         4.15 |                17.66 |
| gxhash4       |                      6.26 |                         37.50 |                         4.02 |                16.42 |
| foldhash_fast |                      5.31 |                         13.77 |                         3.51 |                 8.87 |
| lh_aes        |                      2.30 |                         27.62 |                         1.85 |                 8.76 |
| lanehash64    |                      2.94 |                         19.97 |                         2.11 |                 8.25 |
| xxh3          |                      4.04 |                         13.93 |                         2.59 |                 7.86 |
| ahash         |                      4.20 |                         13.00 |                         3.30 |                 7.71 |

`HashMap` kelių raktų tipų tarp įrenginių geometrinio vidurkio pralaidumas (10,000 raktų, įskaitant 32..=59 B URL, vienetai Mop/s, kuo didesnė – tuo greičiau):

| Hėšas            | u64 skaitymas ir rašymas | Trumpų eilučių skaitymas ir rašymas | URL skaitymas ir rašymas | Bendras geometrinis vidurkis |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                    139.0 |                                33.6 |                     24.6 |                         48.6 |
| ihash            |                    128.6 |                                33.3 |                     24.9 |                         47.4 |
| foldhash_fast    |                    122.4 |                                33.0 |                     23.7 |                         45.7 |
| ahash            |                    110.7 |                                30.8 |                     23.6 |                         43.2 |
| foldhash_quality |                    111.3 |                                31.3 |                     22.4 |                         42.7 |
| gxhash4          |                    105.9 |                                29.8 |                     23.1 |                         41.8 |
| rapidhash        |                    106.9 |                                29.6 |                     21.3 |                         40.7 |
| std              |                     61.6 |                                26.3 |                     16.4 |                         29.9 |

Kokybių ir scenarijų paaiškinimas:

- `gxhash4` nepraėjo 4 `SMHasher3` patikrinimų (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` ir `foldhash_fast`, norėdamos pagreitinti trumpų raktų skaitymą ir rašymą, praleido arba supaprastino lavinos užbaigimą, todėl nepraėjo `SMHasher3` patikrinimų; pilnas pralaimėjimų sąrašas – žr. [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` 32/64/128/256 bitų variantai be jokių pralaimėjimų praėjo visus 20 patikrinimų, žr. [Hešo kokybė](#hešo-kokybė).

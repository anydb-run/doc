## Jõudluse hindamine

Järgnev koondab 6 testitud hosti (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U) platvormideülest geomeetrilist keskmist; täielik 16 algoritmirühma edetabel ja ebaõnnestumiste loend on leitav siit: [smhasher3](https://crates.io/crates/smhasher3).

Iga platvormi tasemete üksikasjad ja diagrammid on esitatud artikli lõpus jaotises [Tõhususe hindamise üksikasjad](#Tõhususe hindamise üksikasjad).

![Platvormideülene geomeetrilise keskmise läbilaskevõime võrdlus](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Võrdlusbibliotekad hõlmavad [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES-versioon `lh_aes` ja puhtalt aritmeetiline versioon `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` ja `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) ning standardraamatukogu `std`.

Lõikude stsenaariumide platvormidevaheline geomeetriline keskmine läbilaskevõime (ühik GiB/s; mida suurem väärtus, seda kiirem):

| Algoritm      | Lühike viil 4..=128 B | Pikk viil 256 B..=256 KiB | Juhuslik lühike viil | Geomeetriline keskmine |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                     39.40 |                 4.15 |                  17.66 |
| gxhash4       |                  6.26 |                     37.50 |                 4.02 |                  16.42 |
| foldhash_fast |                  5.31 |                     13.77 |                 3.51 |                   8.87 |
| lh_aes        |                  2.30 |                     27.62 |                 1.85 |                   8.76 |
| lanehash64    |                  2.94 |                     19.97 |                 2.11 |                   8.25 |
| xxh3          |                  4.04 |                     13.93 |                 2.59 |                   7.86 |
| ahash         |                  4.20 |                     13.00 |                 3.30 |                   7.71 |

`HashMap` mitmevõtmelise tüübi platvormidevaheline geomeetriline keskmine läbilaskevõime (10 000 võtme, sealhulgas 32..=59 B URL-ide, ühik Mop/s; mida suurem väärtus, seda kiirem):

| Hasija           | u64 lugemine/kirjutamine | Lühike sõne lugemine/kirjutamine | URL-i lugemine/kirjutamine | Kokku geomeetriline keskmine |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                    139.0 |                             33.6 |                       24.6 |                         48.6 |
| ihash            |                    128.6 |                             33.3 |                       24.9 |                         47.4 |
| foldhash_fast    |                    122.4 |                             33.0 |                       23.7 |                         45.7 |
| ahash            |                    110.7 |                             30.8 |                       23.6 |                         43.2 |
| foldhash_quality |                    111.3 |                             31.3 |                       22.4 |                         42.7 |
| gxhash4          |                    105.9 |                             29.8 |                       23.1 |                         41.8 |
| rapidhash        |                    106.9 |                             29.6 |                       21.3 |                         40.7 |
| std              |                     61.6 |                             26.3 |                       16.4 |                         29.9 |

Kvaliteedi ja stsenaariumide selgitus:

- `gxhash4` ei läbinud `SMHasher3` 4 testi (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` ja `foldhash_fast` on lühikeste võtmete lugemise-kirjutamise kiirendamiseks vahele jäetud või lihtsustanud lawini viimistluse ning ei läbinud `SMHasher3` testi. Täielikud ebaõnnestumiste üksikasjad on leitav siin: [smhasher3](https://crates.io/crates/smhasher3).
- `ihash`i 32 / 64 / 128 / 256-bitised versioonid läbisid kõik 20 testikomplekti vigadeta, üksikasju vt jaotisest [Häšikvaliteet](#häšikvaliteet).

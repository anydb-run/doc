## Valutazione delle prestazioni

Di seguito si riepilogano le prestazioni medie geometriche cross-platform di 6 host sottoposti a test (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); per le 16 classifiche di algoritmi complete e l'elenco dei fallimenti, consultare [smhasher3](https://crates.io/crates/smhasher3).

Per i dettagli di classificazione per piattaforma e i relativi grafici, consultare [Dettaglio valutazione prestazioni](#dettaglio-valutazione-prestazioni) in fondo al documento.

![Confronto throughput medio geometrico cross-platform](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

Le librerie di confronto includono [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versione AES `lh_aes` e versione aritmetica pura `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` e `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) e la libreria standard `std`.

Banda media geometrica interpiattaforma nello scenario di slicing (unità: GiB/s, valori più alti indicano prestazioni migliori):

| Algoritmo     | Slice brevi 4..=128 B | Slice lunghe 256 B..=256 KiB | Slice brevi casuali | Media geometrica |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                        39.40 |                4.15 |            17.66 |
| gxhash4       |                  6.26 |                        37.50 |                4.02 |            16.42 |
| foldhash_fast |                  5.31 |                        13.77 |                3.51 |             8.87 |
| lh_aes        |                  2.30 |                        27.62 |                1.85 |             8.76 |
| lanehash64    |                  2.94 |                        19.97 |                2.11 |             8.25 |
| xxh3          |                  4.04 |                        13.93 |                2.59 |             7.86 |
| ahash         |                  4.20 |                        13.00 |                3.30 |             7.71 |

Banda media geometrica interpiattaforma per `HashMap` multi-chiave (10.000 chiavi, incluse URL da 32..=59 B, unità: Mop/s, valori più alti indicano prestazioni migliori):

| Hasher           | Lettura/scrittura u64 | Lettura/scrittura stringhe brevi | Lettura/scrittura URL | Media geometrica complessiva |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                 139.0 |                             33.6 |                  24.6 |                         48.6 |
| ihash            |                 128.6 |                             33.3 |                  24.9 |                         47.4 |
| foldhash_fast    |                 122.4 |                             33.0 |                  23.7 |                         45.7 |
| ahash            |                 110.7 |                             30.8 |                  23.6 |                         43.2 |
| foldhash_quality |                 111.3 |                             31.3 |                  22.4 |                         42.7 |
| gxhash4          |                 105.9 |                             29.8 |                  23.1 |                         41.8 |
| rapidhash        |                 106.9 |                             29.6 |                  21.3 |                         40.7 |
| std              |                  61.6 |                             26.3 |                  16.4 |                         29.9 |

Note sulla qualità e sugli scenari:

- `gxhash4` non supera 4 suite di test di `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` e `foldhash_fast` omettono o semplificano la fase finale di avalanche per accelerare la lettura/scrittura di chiavi brevi, e non superano i test di `SMHasher3`; per il dettaglio completo dei fallimenti, consultare [smhasher3](https://crates.io/crates/smhasher3).
- Le varianti a 32 / 64 / 128 / 256 bit di `ihash` superano tutte e 20 le suite di test con zero fallimenti; per i dettagli, consultare [Qualità dell'hash](#qualità-dell-hash).

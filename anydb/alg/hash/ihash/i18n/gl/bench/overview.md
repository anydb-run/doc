## Avaliación de rendemento

A continuación resúmese o rendemento medio xeométrico multiplataforma de 6 equipos probados (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, Intel Core i7-10510U); a listaxe completa dos 16 conxuntos de algoritmos e a listaxe de fallos atópanse en [smhasher3](https://crates.io/crates/smhasher3).

Os detalles dos trogos por plataforma e os gráficos figuran ao final do texto en [Detalles da avaliación de rendemento](#detalles-da-avaliación-de-rendemento).

![Comparación do rendemento medio xeométrico multiplataforma](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

As bibliotecas de referencia inclúen [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (versión AES `lh_aes` e versión puramente aritmética `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` e `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`) e a biblioteca estándar `std`.

Ancho de banda en media xeométrica entre máquinas para escenarios de fragmentos (unidade GiB/s; canto maior o valor, máis rápido):

| Algoritmo     | Corte curto 4..=128 B | Corte longo 256 B..=256 KiB | Corte curto aleatorio | Media xeométrica |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                       39.40 |                  4.15 |            17.66 |
| gxhash4       |                  6.26 |                       37.50 |                  4.02 |            16.42 |
| foldhash_fast |                  5.31 |                       13.77 |                  3.51 |             8.87 |
| lh_aes        |                  2.30 |                       27.62 |                  1.85 |             8.76 |
| lanehash64    |                  2.94 |                       19.97 |                  2.11 |             8.25 |
| xxh3          |                  4.04 |                       13.93 |                  2.59 |             7.86 |
| ahash         |                  4.20 |                       13.00 |                  3.30 |             7.71 |

`HashMap` con múltiples tipos de chave, ancho de banda en media xeométrica entre máquinas (10.000 chaves, incluíndo URLs de 32..=59 B, unidade Mop/s; canto maior o valor, máis rápido):

| Xerador de hash  | Lectura/escritura u64 | Lectura/escritura de cadeas curtas | Lectura/escritura URL | Media xeométrica total |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |                 139.0 |                               33.6 |                  24.6 |                   48.6 |
| ihash            |                 128.6 |                               33.3 |                  24.9 |                   47.4 |
| foldhash_fast    |                 122.4 |                               33.0 |                  23.7 |                   45.7 |
| ahash            |                 110.7 |                               30.8 |                  23.6 |                   43.2 |
| foldhash_quality |                 111.3 |                               31.3 |                  22.4 |                   42.7 |
| gxhash4          |                 105.9 |                               29.8 |                  23.1 |                   41.8 |
| rapidhash        |                 106.9 |                               29.6 |                  21.3 |                   40.7 |
| std              |                  61.6 |                               26.3 |                  16.4 |                   29.9 |

Notas sobre calidade e escenarios:

- `gxhash4` non superou as 4 suites de proba de `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` e `foldhash_fast` omiten ou simplifican o remate de avalancha para acelerar a lectura e escritura de chaves curtas, polo que non superan as probas de `SMHasher3`; a lista completa de fallos está en [smhasher3](https://crates.io/crates/smhasher3).
- `ihash` superou con éxito todas as 20 probas de verificación para 32 / 64 / 128 / 256 bits, sen ningún fallo; véxase [calidade do hash](#calidade-do-hash) para máis detalles.
